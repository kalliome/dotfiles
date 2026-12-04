---
name: pr-gate
description: Gate a PR with fixed checks and one verdict - NOT READY, YOUR DECISION or GOOD TO GO - then the defects to fix and the decisions for the user. Checks - tenancy (every query has the tenant key), migrations (valid, what they do, risk), blast radius (the joints with existing features), feature flags (what is hidden, what customers get). Each check lists every item first and judges each one; subagents do the checks and a second model examines every run. Use for "gate this PR", "pr-gate", "is this PR safe", "is this PR good to go", "check tenancy/migrations/flags/blast radius of this PR". Not a code review - no style or quality comments.
argument-hint: "[pr-number | branch]  (default: current branch)"
---

# PR gate

Answer the same fixed questions on every PR and report one short verdict.
Target: $ARGUMENTS — a PR number or branch. Empty = current branch against the
default branch.

`<skill>` below is the folder this file is in.

## Hard rules

- This is a gate, not a review. No bug hunting, style, naming or design
  comments. No praise, no narrative.
- Read-only. Never edit code in the repository, never approve, comment on or
  push to the PR. The verdict goes to the chat only.
- You (the main agent) do not do a check yourself. Subagents do the checks.
  You resolve the change, load the profile, start the agents, verify the
  second opinion, and print the verdict.
- **GOOD TO GO needs a complete list.** An item nobody could prove is a
  decision for the user, never a pass. "Probably fine" does not exist.
- Only the user accepts a finding. Never write `accepted.json` on your own.
- Never touch a database other than the throwaway database described in
  `checks/migrations.md`.
- Print the verdict in the exact format of step 5. Nothing before it except a
  profile confirmation on the first run; nothing after it.

## 1. Resolve the change

- PR number: `gh pr view <N> --json number,title,baseRefName,headRefName,headRefOid`.
  Branch or empty: head = that branch, base = the default branch
  (`gh repo view --json defaultBranchRef`), title = branch name.
- `base` = `git merge-base origin/<baseRef> <head>` (fetch first).
- Tree to read: if `HEAD` is the PR head commit, use the working directory.
  Otherwise `git fetch origin pull/<N>/head` and
  `git worktree add --detach .work/pr-gate/<slug>/tree <headOid>`; remove that
  worktree when the run ends. If the working directory has uncommitted
  changes, they are not covered: say so in the header line.
- Write to `.work/pr-gate/<slug>/` (`<slug>` = `pr-<N>` or the branch name in
  kebab-case):
  - `diff.patch` — `git diff <base>..<head>`
  - `files.txt` — `git diff --name-status <base>..<head>`
  - `meta.md` — title, base and head commits, the base branch and its
    current tip commit, tree path, whether the tree is the working directory.
  Leave `accepted.json` in that folder as it is. It holds what the user
  accepted on an earlier run (step 6).
- Empty diff: print `No changes against <base>.` and stop.

## 2. Load the project profile

The profile holds what the checks must not guess. It is
`<skill>/profiles/<repository>.md`, where `<repository>` is the repository name
from `git remote get-url origin`.

- Profile exists: use it as is. Do not re-derive it and do not ask.
- No profile: start one subagent to fill `<skill>/profiles/_template.md` from
  the code of the **base** commit (every value with a `path:line` as proof,
  `unknown` where the code does not say). Show the result to the user, ask
  them to confirm or correct it, save it, then continue with step 3.
- A PR cannot change the profile. If a check finds that the profile is wrong
  or incomplete (a new table, a new way to read flags), the check judges by
  what the code proves and reports the fact in `profile`. A missing profile
  fact alone is never a finding. Never edit the profile during a run.

## 3. Run every check, in parallel

List `<skill>/checks/*.md`. Start **one subagent per file, all in one batch**.
Do not name or special-case checks here; a new file is a new check.

Give each subagent:

- the check file path (it must read it and follow it exactly),
- the profile path, and the paths of `diff.patch`, `files.txt`, `meta.md`,
- the tree path to read code in,
- the path of `.work/pr-gate/<slug>/accepted.json`, when the file exists,
- the result contract below, and the output path
  `.work/pr-gate/<slug>/<check>.json`,
- these rules:
  - Read-only on the repository.
  - Enumerate every item before judging any.
  - Use the language server for definitions and references where one is
    available, text search as the fallback. Which tool was used is not a gap.
  - When a path cannot be followed to its end, record an `unknown` item at
    the last point reached. Never assume.
  - A **gap** is a specific item or path that the check file says to
    enumerate and that was not examined to its end. Name it with a
    `path:line`. These are not gaps: a limit that the check file states,
    files that the check file excludes, state outside the repository
    (production data, other repositories) unless the check file says to
    record it, and facts the profile lacks (those go in `profile`).
  - Every gap also has an `unknown` item at the same `path:line`.
  - Final message: the output path only. The result file is the answer.

### Result contract

```json
{
  "check": "tenancy",
  "kind": "gate",
  "items": [
    { "id": "q1", "where": "src/reports/query.ts:42", "what": "SELECT reports JOIN cards",
      "class": "scoped", "verdict": "pass",
      "evidence": "WHERE r.organization_id = $1, value from ctx.organizationId (auth.ts:18)",
      "summary": "reports  read  scoped by organization_id", "introduced": true },
    { "id": "q2", "where": "src/reports/share.ts:41", "what": "SELECT report_shares WHERE id = $1",
      "class": "not-scoped", "verdict": "fix", "key": "not-scoped:report_shares:read:getShare",
      "evidence": "filter is the id alone; the id comes from the route parameter (share.ts:30)",
      "summary": "report_shares  read  by id alone", "introduced": true }
  ],
  "counts": { "scoped": 7, "exempt": 1, "not-scoped": 1, "unknown": 0 },
  "findings": [
    { "verdict": "fix", "tag": "Tenancy", "items": ["q2"], "old": false,
      "where": "src/reports/share.ts:41",
      "problem": "report_shares is read by id alone, without organization_id.",
      "action": "Add organization_id from ctx to the filter." }
  ],
  "gaps": ["src/reports/legacy.ts:210 raw SQL built in a loop, not resolved"],
  "profile": ["Trusted sources: add ctx.organizationId, set in auth.ts:18"],
  "line": "7 queries scoped by organization_id, 1 exempt (plans)"
}
```

Items:

- `items` is the full inventory. Every item has a `where` the reader can open.
- `class` is one of the classes the check file defines. `unknown` is always
  allowed.
- `verdict` comes from the Judge table of the check file:
  - `pass` — nothing to do.
  - `fix` — a defect. The PR is not safe to merge as it is.
  - `decide` — can be the intent of the PR; only the user can say. Every
    `unknown` item is `decide`.
- `key` is on every item that is not `pass`. It names the thing, in the form
  the check file gives, without line numbers and item ids, so that the next
  run makes the same key for the same thing. When `accepted.json` has an
  entry for the same thing, use the key of that entry.
- `accepted: true` is on an item when `accepted.json` has its `key`; leave
  the field out in all other cases. An accepted item keeps its class and
  verdict and is in no finding.
- `introduced` is `true` when the diff adds or changes the item, `false`
  when the item is the same on the base commit and is in the inventory only
  because changed code reaches it.
- `summary` is the item in one line, at most 100 characters, in the form the
  check file gives.

Findings — what the verdict prints. The user reads only these, so write
them for a reader who did not see the code:

- One finding per distinct problem, made from the `fix` and `decide` items
  that are not accepted. Merge items as the "Findings" part of the check
  file says (11 routes of one feature without a flag are one finding, with
  the count in `problem`). Never merge items that have a different `verdict`
  or a different `introduced`.
- `tag`: from the check file, at most 10 characters.
- `problem`: one or two short sentences, at most 150 characters, plain
  words. Names of tables, routes and features, no class names. For a `fix`:
  what is wrong. For a `decide`: what happens on deploy that the user must
  confirm. For an `unknown` item: what the check could not prove.
- `action`: `fix` only. One imperative sentence: the smallest change that
  removes the problem.
- `where`: the `where` of the first item.
- `old`: `true` when every item has `introduced: false`. A finding from an
  `unknown` item is never old, whatever its `introduced`: the missing proof
  belongs to this run.

The rest:

- `gaps` is empty only when the inventory is complete (see the gap rule
  above).
- A `kind: measure` result also has `label` and `list`, as the check file
  says (`"label": "MEDIUM", "list": "Test: Report page, Share links"`).
- `line` follows the "Line" part of the check file. One line, at most 160
  characters: counts and names. It never repeats a finding.
- `profile` lists facts the profile lacks or has wrong, each with a
  `path:line` as proof. Empty when the profile was sufficient.

## 4. Second opinion — every run

After all checks return, start the `second-opinion` agent (a different model).
This step is not optional and does not depend on the results.

Give it: `diff.patch`, `files.txt`, the profile, every check file, every
result file, and the tree path. Ask for exactly this:

- items a list does not have (a query, a migration operation, a joint, a flag
  or a surface that the check file says to enumerate),
- items in the wrong class,
- gaps that a check did not declare.

Each difference: check name, `where`, what, proposed class, one-line reason.
At most 15, most important first. No other comments. A difference must be
inside what the check file says to enumerate; the "Limits" of a check file
are not differences.

Then verify each difference yourself by reading the code at `where`:

- Correct: add or change the item in the result (mark it
  `"source": "second-opinion"`), then recompute counts, findings and line.
  Write the finding of a new or changed item yourself, by the "Findings"
  part of the check file.
- Wrong, a duplicate of an item in the list, or outside the limits of the
  check: drop it.
- Cannot settle it: add the item as `unknown`.

Write every difference and what you did with it, one line each, to
`.work/pr-gate/<slug>/second-opinion.md`.

If the agent is unavailable or fails, the last verdict line is
`Second opinion: not available (<reason>).` Never skip the line.

## 5. Verdict

The verdict answers one question first: can this PR merge? A finding is
**open** when its `old` is false. One state for the whole run:

- **NOT READY** — at least one open `fix` finding.
- **YOUR DECISION** — no open `fix` finding, at least one open `decide`
  finding.
- **GOOD TO GO** — no open finding.

Old findings, profile facts and accepted items never change the state.

Print one fenced code block, exactly this shape:

```
PR #482 "Export reports as CSV"
NOT READY: 1 to fix, 2 for your decision

FIX
1. Tenancy  report_shares is read by id alone, without organization_id.
            Do: Add organization_id from ctx to the filter.
            src/reports/share.ts:41

YOUR DECISION (say "accept 2" if it is the intent)
2. No flag  Route /reports/export goes live for all customers on deploy.
3. One-way  Share links: stored report JSON gets the field exportFormat.
            The field stays after a revert.

PASSED
Feature flags  1 change to existing surfaces open on deploy.
Migrations     1 file, executed. Adds nullable column reports.export_format.
               No rewrite, short lock, no data change, old code works.
Tenancy        7 queries scoped by organization_id, 1 exempt (plans)

Blast radius MEDIUM: 3 places
Test: Report page, Share links, MCP get_report_data

Not counted: 1 old problem ("show old"), 2 profile facts ("update profile"), 1 accepted item.
Second opinion agrees.
```

- Line 1: `PR #<N> "<title>"`, or `Branch "<branch name>"` for a branch run.
  Line 2: the state, in one of these forms:
  - `NOT READY: <f> to fix, <d> for your decision` (leave out a zero part),
  - `YOUR DECISION: <d> items`,
  - `GOOD TO GO: no open items in <n> checks`.
  Add `Uncommitted changes are not covered.` as a third line when that is true.
- `FIX`, then `YOUR DECISION`: the open findings of all checks. Leave out a
  section that has no finding. One number sequence through both sections.
  Order in a section: check file-name order, then the order in the result
  file. Print every open finding; there is no maximum.
- A finding: `<n>. <tag>  <problem>`, wrapped at about 80 columns. Pad the
  number and the tag so that every problem text in the block starts in the
  same column. A `FIX` finding adds `Do: <action>` and the `where`, with
  ` and <k> more` when the finding has more than one item. Never wrap a
  `where`. A `YOUR DECISION` finding has no `where` line.
- The `YOUR DECISION` heading names the first number of its section.
- `PASSED`: one row per gate check, in file-name order: the check name (the
  title of the check file) padded to the longest name, then its `line`.
  Leave out a check whose `line` is empty.
- Each measure check gets its own block: `<Name> <LABEL>: <line>`, then its
  `list`.
- `Not counted:` with the parts that are not zero: `<o> old problems ("show
  old")`, `<p> profile facts ("update profile")`, `<a> accepted items`.
  `<o>` counts the findings with `old: true`, `<p>` the `profile` entries
  of all results, `<a>` the items with `accepted: true`. Leave out the line
  when all parts are zero.
- Last line: `Second opinion agrees.` when you added and changed nothing,
  or `Second opinion added <a> items, changed <c>.` (the items you added,
  and the items of which you changed a field).
- No text outside the block.

After the print, write the numbered findings to
`.work/pr-gate/<slug>/verdict.json`: `n`, `check` and the finding object
with its `items`.

## 6. Follow-up requests

Only when the user asks, after the verdict:

- "accept <n>", with or without a reason: the user confirms finding `<n>`
  of `verdict.json`. Any open finding can be accepted, also a `FIX`. For each
  item of the finding, add `{ "key", "check", "problem", "reason", "head" }`
  to `.work/pr-gate/<slug>/accepted.json` (`head` = the head commit of the
  run). Set `accepted` on the items, remove the finding from the result
  file, and print the verdict again from the result files. No new run.
- "show accepted": print the entries of `accepted.json`. Remove an entry
  only when the user asks.
- "show old": print the findings with `old: true` in the shape of `FIX`
  findings.
- "why <n>": show the evidence of each item of finding `<n>` and the code at
  its `where`.
- "show all", "details <check>": print the full inventory of that check from
  its result file as a table (`where`, `what`, `class`, `evidence`).
- "map it": read `skill://work-codemap` and open a code map built from the
  blast radius result — one concept node per affected existing feature, one
  symbol node per joint (`change: modified`, bucket `one-way` or
  `side-effect`), `calls` edges from the feature's callers. Only the joints;
  no new isolated code.
- "update profile": show the `profile` entries of all results as a proposed
  change to the profile file. Apply it only after the user confirms.

## Adding a check

Add `<skill>/checks/<name>.md`. No change to this file. The file has:

- a first line `Kind: gate` or `Kind: measure`,
- **Enumerate** — what the items are and how to find all of them,
- **Judge** — the classes for one item and the `verdict` of each class:
  `pass`, `decide` (can be the intent; the user confirms) or `fix` (a defect),
- **Findings** — the tag, which items to merge, and the form of `problem`,
  `action` and `key`,
- **Line** — the exact `line` that says what passed (and, for a measure, the
  label rule and the `list` line).

If a check needs a project fact, add a section to `profiles/_template.md` and
to each existing profile.

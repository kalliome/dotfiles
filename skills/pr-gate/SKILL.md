---
name: pr-gate
description: Gate a PR with fixed checks and a very short verdict - tenancy (every query has the tenant key), migrations (valid, what they do, risk), blast radius (the joints with existing features), feature flags (what is hidden, what customers get). Each check lists every item first and judges each one; subagents do the checks and a second model examines every run. Use for "gate this PR", "pr-gate", "is this PR safe", "check tenancy/migrations/flags/blast radius of this PR". Not a code review - no style or quality comments.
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
- **OK needs a complete list.** An item nobody could prove is UNKNOWN, never
  OK. "Probably fine" does not exist.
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
  or incomplete (a new table, a new way to read flags), the check reports it
  as a failure or a gap. Never edit the profile during a run.

## 3. Run every check, in parallel

List `<skill>/checks/*.md`. Start **one subagent per file, all in one batch**.
Do not name or special-case checks here; a new file is a new check.

Give each subagent:

- the check file path (it must read it and follow it exactly),
- the profile path, and the paths of `diff.patch`, `files.txt`, `meta.md`,
- the tree path to read code in,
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
  - Final message: the output path only. The result file is the answer.

### Result contract

```json
{
  "check": "tenancy",
  "kind": "gate",
  "items": [
    { "id": "q1", "where": "src/reports/query.ts:42", "what": "SELECT reports JOIN cards",
      "class": "scoped", "evidence": "WHERE r.organization_id = $1, value from ctx.organizationId (auth.ts:18)",
      "summary": "reports  read  scoped by organization_id", "introduced": true }
  ],
  "counts": { "scoped": 8, "exempt": 1, "not-scoped": 0, "unknown": 0 },
  "failures": ["<item id>", "..."],
  "gaps": ["src/reports/legacy.ts:210 raw SQL built in a loop, not resolved"],
  "profile": ["Trusted sources: add ctx.organizationId, set in auth.ts:18"],
  "label": "MEDIUM",
  "line": "9 queries: 8 scoped by organization_id, 1 exempt (plans)"
}
```

- `items` is the full inventory. Every item has a `where` the reader can open.
- `class` is one of the classes the check file defines. `unknown` is always
  allowed.
- `failures` lists the ids whose class the check file calls a failure.
- `gaps` is empty only when the inventory is complete (see the gap rule
  above).
- `label` is for `kind: measure` checks only.
- `line` follows the "Line" part of the check file. One line, at most 160
  characters: counts and names, no explanations.
- `summary` is the item in one line, at most 100 characters, in the form the
  check file gives. The verdict prints it for failures, unknown items and
  measure lists.
- `introduced` is `true` when the diff adds or changes the item, `false`
  when the item is the same on the base commit and is in the inventory only
  because changed code reaches it.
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
  `"source": "second-opinion"`), then recompute counts, failures and line.
- Wrong, a duplicate of an item in the list, or outside the limits of the
  check: drop it.
- Cannot settle it: add the item as `unknown`.

Write every difference and what you did with it, one line each, to
`.work/pr-gate/<slug>/second-opinion.md`.

If the agent is unavailable or fails, the last verdict line is
`Second opinion: not available (<reason>).` Never skip the line.

## 5. Verdict

One rule for every `kind: gate` check:

- **CHECK** — at least one failure. The line also shows the unknown count.
- **UNKNOWN** — no failure, but at least one `unknown` item or one gap.
- **OK** — complete inventory, no failure.

A `kind: measure` check always shows its `label`. Its unknown items and gaps
show as lines under its list, and its count line ends with `, <u> unknown`.

Print one fenced code block, exactly this shape:

```
PR #482 "Export reports as CSV"
1 OK · 2 CHECK · 0 UNKNOWN · blast radius MEDIUM

CHECK    Feature flags  On deploy: 1 new route open. No flags.
         src/routes/reports.ts:88  route /reports/export  no gate; all customers get it on deploy
OK       Migrations     1 file, executed. Adds nullable column reports.export_format.
                        No rewrite, short lock, no data change, old code works.
CHECK    Tenancy        9 queries: 1 not scoped (before this PR), 7 scoped by organization_id, 1 exempt (plans)
         src/reports/share.ts:41  report_shares  read  by id only [before this PR]

Blast radius: MEDIUM, 3 joints
1. Report page          buildReportQuery()  now also returns archived cards
2. Share links          buildReportQuery()  same change
3. MCP get_report_data  reportToDTO()       new field exportFormat (additive)

Second opinion: agrees. 0 items added, 0 changed.
```

- Header: title line, then the counts of gate checks and each measure label.
  Add `Uncommitted changes are not covered.` as a third line when that is true.
- One row per gate check, in file-name order, wrapped at about 80 columns.
  Pad the status to 9 characters and the check name to the longest name.
- Under a CHECK or UNKNOWN row: one line per failure, unknown item or gap:
  `<where>  <summary>`. Add `[before this PR]` when `introduced` is false.
  When every line of a check has the same file, print the path once and then
  `:<line>  <summary>`. Maximum five per check, failures first, items that
  the PR introduced before the others, then `and <n> more`.
- An OK row has no detail lines.
- Each measure check gets its own block: `<Name>: <LABEL>, <line>` and the
  numbered `summary` of its items in the order the check file gives,
  maximum five, then `and <n> more`.
- Last line: `Second opinion: agrees. 0 items added, 0 changed.` or
  `Second opinion: <a> items added, <c> changed (<check names>).`
- If any result has `profile` entries, add one line after the second
  opinion line: `Profile: <n> facts to add or correct. Say "update profile".`
- No text outside the block.

## 6. Follow-up requests

Only when the user asks, after the verdict:

- "show all", "details <check>": print the full inventory of that check from
  its result file as a table (`where`, `what`, `class`, `evidence`).
- "map it": read `skill://work-codemap` and open a code map built from the
  blast radius result — one concept node per affected existing feature, one
  symbol node per joint (`change: modified`, bucket `one-way` or
  `side-effect`), `calls` edges from the feature's callers. Only the joints;
  no new isolated code.
- "why <item>": show the evidence of that item and the code at its `where`.
- "update profile": show the `profile` entries of all results as a proposed
  change to the profile file. Apply it only after the user confirms.

## Adding a check

Add `<skill>/checks/<name>.md`. No change to this file. The file has:

- a first line `Kind: gate` or `Kind: measure`,
- **Enumerate** — what the items are and how to find all of them,
- **Judge** — the classes for one item, and which classes are failures,
- **Line** — the exact one-line output (and, for a measure, the label rule and
  the list line).

If a check needs a project fact, add a section to `profiles/_template.md` and
to each existing profile.

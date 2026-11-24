---
name: improve-codebase-architecture
description: Scan a codebase for deepening opportunities, present them as a Work App plan deck, then grill through whichever one you pick.
disable-model-invocation: true
---

# Improve Codebase Architecture

Surface architectural friction and propose **deepening opportunities**:
refactors that turn shallow modules into deep ones. The aim is testability and
AI-navigability.

The review is shown in the Work App with the `plan` host tool, the pick of what
to explore comes back as a ballot answer, and the follow-up runs as a grilling
session with `ask`. Read `skill://work-plan` before writing the deck.

## Vocabulary

Use these terms exactly, in the deck and in every question. Never drift into
"component", "service", "unit" (for module), "API", "signature" (for
interface), "boundary" (for seam), or "layer"/"wrapper" (for module).

| Term | Meaning |
| --- | --- |
| **module** | Anything with an interface and an implementation: function, file, package. |
| **interface** | Everything a caller must know to use the module: types, invariants, ordering, errors. |
| **implementation** | What the module hides behind its interface. |
| **depth** | Implementation hidden per unit of interface. **Deep** = small interface, lots hidden. **Shallow** = interface nearly as complex as the implementation. |
| **seam** | A place where behaviour can be swapped without editing the caller. |
| **adapter** | A concrete implementation plugged into a seam. |
| **leverage** | Call sites served per unit of interface. |
| **locality** | Whether a change, bug or test concentrates in one module or smears across many. |

Principles:

- **Deletion test.** Imagine deleting the module. If its complexity
  concentrates in callers, it was earning its keep; if it just moves, it was
  shallow.
- **The interface is the test surface.** Tests should hit the deep module's
  interface, not its internals.
- **One adapter = hypothetical seam; two adapters = real seam.** Don't
  propose a seam without two adapters (e.g. HTTP in prod, in-memory in tests).

The domain language in `CONTEXT.md` names good seams; ADRs in `docs/adr/`
record decisions this skill must not re-litigate. See
`skill://grill-with-docs` for both files' layout and rules.

## Process

### 1. Explore

**Scope before you scan: YAGNI.** Deepening pays off by making future changes
easier, so weight recently changed areas. Decide *where* to look first:

- If the user named a direction (a module, a subsystem, a pain point), take it
  and skip the inference below.
- Otherwise walk back a good stretch of `git log --oneline --stat` to find hot
  spots — files and areas that keep coming up — and let them pull attention
  first. If changes are scattered with no clear hot spot, widen the net.

Read `CONTEXT.md` (or `CONTEXT-MAP.md`) and ADRs in that area.

Then spawn a `scout` subagent with a fresh context to walk the scoped area. Give
it the vocabulary table above, the hot-spot paths, and these prompts; ask it to
return candidates with file paths and evidence, not opinions:

- Where does understanding one concept require bouncing between many small
  modules?
- Where are modules **shallow**, with an interface nearly as complex as the
  implementation?
- Where were pure functions extracted just for testability while the real bugs
  hide in how they're called (no **locality**)?
- Where do tightly-coupled modules leak across their seams?
- Which parts are untested, or hard to test through their current interface?

Apply the **deletion test** to every suspected shallow module. "Concentrates"
is the signal you want. Verify the scout's strongest claims yourself before they
go in the deck.

### 2. Present the review as a plan deck

Pick a slug `arch-review-<area>` (kebab-case; suffix `-2`, `-3` if
`.work/plans/` already has it). Write `.work/plans/<slug>/index.html` as a
slide deck following [HTML-REPORT.md](HTML-REPORT.md): one slide per
candidate with a before/after diagram, a top-recommendation slide, and a `pick`
ballot naming which candidate to explore. Then call:

```
plan { "slug": "<slug>", "title": "Architecture review: <area>" }
```

For each candidate the slide carries:

- **Files**: the modules involved.
- **Problem**: why the current architecture causes friction.
- **Solution**: plain English description of what would change.
- **Wins**: in terms of locality and leverage, and how tests improve.
- **Before / after diagram**.
- **Recommendation strength**: `Strong`, `Worth exploring` or `Speculative`.

Use `CONTEXT.md` vocabulary for the domain and the table above for the
architecture: "the Order intake module", not "the FooBarHandler" and not "the
Order service".

**ADR conflicts**: surface a candidate that contradicts an ADR only when the
friction is real enough to reopen it, and say so on the slide ("contradicts
ADR-0007, but worth reopening because…"). Don't list every theoretical refactor
an ADR forbids.

Do NOT propose interfaces yet.

### 3. Handle the review result

- **`answers[]`** contains the `explore` pick: that is the chosen candidate.
  Apply the work-plan rules for resolved questions (rewrite the ballot slide as
  "Exploring: <candidate>") and keep the deck as the durable record.
- **`comments[]`** on a candidate slide: correct the slide (facts, files,
  strength) and call `plan` again before grilling, unless the comment only
  matters for a candidate the user did not pick.
- **Unanswered pick** (feedback without a choice): ask it once with `ask`
  (`id: "explore"`, one option per candidate, top recommendation as
  `recommended`).
- **Dismissal**: stop.

### 4. Grilling loop

Read `skill://grilling` and `skill://grill-with-docs`, then run a grilling
session on the chosen candidate. Name it `arch-<candidate-slug>` (its own
`.work/grilling/` and `.work/plans/` folders, so the grilling plan never
overwrites the review deck) and record the review deck path and the candidate
slide id as evidence in `state.md`. Walk the decision tree with `ask` rounds:
constraints, dependencies, the shape of the deepened module, what sits behind
the seam, which tests survive.

Domain side effects happen inline, per `grill-with-docs`:

- **Naming a deepened module after a concept missing from `CONTEXT.md`?** Add
  the term (create the file lazily).
- **Sharpening a fuzzy term?** Update `CONTEXT.md` right there.
- **User rejects the candidate with a load-bearing reason?** Offer an ADR in
  the next `ask` round (`id: "adr-<slug>"`, draft in the question, options
  **Record it** / **Skip**), framed as "record this so future architecture
  reviews don't re-suggest it". Offer only when a future reviewer would need
  the reason; skip ephemeral ("not worth it right now") and self-evident ones.

**Alternative interfaces (design it twice).** When the shape of the deepened
module is the open question, spawn 2–3 `task` subagents in one batch, each
designing a different interface for the same module (e.g. minimal surface,
caller-shaped, seam-first). Each returns the interface as real code plus a
call-site example and the tests it enables. Write them as one deck at
`.work/plans/<grill-name>/interfaces.html` and call `plan` with
`"entry": "interfaces.html"`: one slide per design with the code in a
drill-down, and a `pick` ballot (`id: "interface-shape"`) with your
recommendation tagged. The answer is a grilling decision; record it in
`state.md` like any `ask` answer.

The session ends the grilling way: an approved
`.work/plans/<grill-name>/plan.md` and the `/implement-plan` handoff. Do not
refactor product code in this skill.

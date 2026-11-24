---
name: grill-with-docs
description: Grilling session that challenges your plan against the existing domain model, sharpens terminology, and updates documentation (CONTEXT.md, ADRs) inline as decisions crystallise. Use when user wants to stress-test a plan against their project's language and documented decisions.
---

# Grill with docs

Read `skill://grilling` and run its process unchanged: durable state in
`.work/grilling/<name>/state.md`, one frontier per `ask` round, every question
with a recommendation, the final plan shown with `plan`, the `/implement-plan`
handoff. This skill layers **domain awareness** on top: the questions are
checked against the project's language and recorded decisions, and the docs are
updated inline as answers land.

Other skills (`improve-codebase-architecture`, `wayfinder`) use the
[Domain rules](#domain-rules) below on their own; they apply wherever this
skill is referenced for domain modeling.

## Domain rules

### Find the docs first

Before the first `ask` round, read the domain docs in the area under discussion
and record their paths as evidence in `state.md`.

Most repos have a single context:

```
/
├── CONTEXT.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

If a `CONTEXT-MAP.md` exists at the root, the repo has multiple contexts. The
map points to where each one lives:

```
/
├── CONTEXT-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── CONTEXT.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── CONTEXT.md
│       └── docs/adr/
```

Create files lazily — only when you have something to write. No `CONTEXT.md`?
Create one when the first term is resolved. No `docs/adr/`? Create it with the
first ADR.

ADRs are settled decisions. Do not re-litigate them; ask only when the plan
genuinely conflicts with one, and say which ADR in the question.

### Language questions are frontier questions

Terminology fights belong in the same `ask` rounds as design questions, with
the same stable ids (`term-<word>`), options and recommendations — never a wall
of chat questions:

- **Glossary conflict.** The user uses a term that conflicts with `CONTEXT.md`:
  `question`: "CONTEXT.md defines **cancellation** as X, but the plan uses it
  for Y. Which is it?" Options: keep the glossary meaning (rename the new
  concept), redefine the term, or introduce a new term.
- **Fuzzy language.** A vague or overloaded term: propose the precise canonical
  term as the recommended option ("**account**: Customer or User? They are
  different things.").
- **Code contradiction.** The user states how something works and the code
  disagrees: put the evidence (path, behaviour) in the question ("The code
  cancels whole Orders (`orders/cancel.go`), but the plan allows partial
  cancellation. Which is right?").

### Stress-test with scenarios

When domain relationships are in play, invent concrete edge-case scenarios that
force the boundaries between concepts. Put the scenario in the question text and
the candidate outcomes in the options.

### Update CONTEXT.md inline

When an answer resolves a term, update `CONTEXT.md` right then — before the
next round, not batched at the end — and note the edit in `state.md`. Use
[CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md).

`CONTEXT.md` is a glossary and nothing else: no implementation details, no spec,
no scratch notes. Implementation decisions go to `state.md` and the plan.

### Offer ADRs sparingly

Offer an ADR only when all three are true:

1. **Hard to reverse** — changing your mind later is costly.
2. **Surprising without context** — a future reader will wonder why.
3. **The result of a real trade-off** — genuine alternatives existed.

Offer it in the next `ask` round, not in chat: a question with id
`adr-<slug>`, the one-paragraph ADR draft in `question`, options **Record it**
(recommended), **Skip**. Write it on **Record it**, using
[ADR-FORMAT.md](./ADR-FORMAT.md).

### In the plan

The plan's **Decisions** section links every `CONTEXT.md` term and ADR the
session created or changed, so `/implement-plan` slices use the same words.

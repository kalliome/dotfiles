---
name: grilling
description: Grill the user through a dependency-ordered design tree, present the resolved plan for approval, then write it as a sectioned implementation plan ready for the implement-plan skill. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

# Grilling

Interview the user until every relevant branch of the decision tree is resolved. The result is an approved implementation plan, split into sections that the `implement-plan` skill can execute, not product-code changes or tickets.

## Invariants

- **Facts are the agent's job.** Resolve anything available from the repository, tools, documentation, or external research. Never ask the user for a fact you can find.
- **Decisions are the user's job.** Ask rather than silently choosing a load-bearing product, scope, or trade-off decision.
- **Dependencies determine order.** A question is ready only when every answer it depends on is settled.
- **Every question carries a recommendation.** The user should be approving or redirecting an informed choice, never choosing from a blank slate.

## Host tools

This skill runs in two hosts. Detect which tools exist and use the matching row; never call a tool that is not available.

| Purpose | Work App | Claude Code |
| --- | --- | --- |
| Ask a frontier of questions | `ask` | `AskUserQuestion` |
| Present the plan for review | `plan` | Chat summary + `AskUserQuestion` approval |

Below, "the question tool" means `ask` or `AskUserQuestion`, whichever is available. Fall back to numbered chat questions only when neither exists.

## Durable session state

Every grill MUST keep recoverable state in the current project at `.work/grilling/<grill-name>/`. Derive a short, filesystem-safe semantic name from the subject. Reuse that name when resuming the same grill.

Before creating a session, inspect `.work/grilling/`. If the intended name already exists, read its `state.md` and resume it only when its objective matches; otherwise choose a distinct name. If the session name is missing from conversational context, inspect the existing checkpoints and recover the one whose objective matches instead of creating a duplicate.

`state.md` is the authoritative checkpoint, not conversational memory. At the start of every grilling turn, read it before processing the user's latest input. If it already exists, resume from it; never rebuild or overwrite settled state from memory. Create it before the first question with these sections:

- status and exact next action;
- problem and desired outcome;
- current-state evidence with repository paths or external sources;
- settled decisions, their stable question IDs, exact answers, and rationale;
- constraints and non-goals;
- the complete decision tree, including dependencies and each node's status;
- the current frontier;
- plan feedback and its disposition.

Keep `state.md` concise and self-contained; do not copy the conversation into it. Put only bulky evidence extracts in an optional `research/` directory beside it, and link them from `state.md`.

Checkpoint in this order:

1. Persist new research, the design tree, and the current frontier before calling the question tool or presenting fallback questions.
2. When answers return, persist the exact selected option or custom answer and the resulting settled decision before doing further research or recomputing the tree.
3. Update the checkpoint after every later fact-finding result and every round of plan feedback.
4. Re-read and reconcile the checkpoint immediately before drafting the final plan and before the handoff.

Use the same stable semantic ID for a decision-tree node, its `ask.id` (or `AskUserQuestion` header), and its entry in `state.md`. If an answer changes, retain the prior answer as superseded, record the replacement, and reopen or invalidate every dependent node. Never silently delete decision history.

If the user cancels a question round, record the session as paused before stopping. If the plan is dismissed, record it as dismissed. After plan approval, record it as planned and include the final plan path.

## 1. Map the design tree

Map decisions as a tree: every answer may expose decisions that hang from it. The **frontier** is the complete set of unresolved decisions whose prerequisites are already settled. Give every node a stable semantic ID and record the initial tree in `state.md`.

Research factual prerequisites before computing the frontier. If research for one branch is still running, leave that branch blocked and continue with any independent ready branches. Delegate independent fact-finding only when useful; do not make the user do it.

## 2. Ask one frontier per round

Before asking, checkpoint the complete current frontier and its recommendations in `state.md`. When a question tool is available, MUST use it instead of printing a wall of questions in chat.

### Work App: `ask`

Make one `ask` call containing every question on the current frontier. The Work App presents a multi-question call as a step-by-step wizard with a review screen.

For every question:

- Use a stable semantic `id` and a short `header`.
- State the decision and the relevant constraint or trade-off in `question`.
- Offer 2–5 concrete options. Put concise consequences in each option's `description`.
- Set `recommended` to the zero-based index of the recommended option.
- Set `multi: true` only when more than one option can validly apply.
- Do not add a redundant “Other” option; the tool already permits a custom answer.

### Claude Code: `AskUserQuestion`

`AskUserQuestion` accepts at most 4 questions per call and 2–4 options per question. Ask the frontier in as few calls as possible: up to 4 questions per call, and when the frontier is larger, issue consecutive calls until it is exhausted before recomputing the tree.

For every question:

- Use a `header` of at most 12 characters that maps unambiguously to the node's stable ID in `state.md`.
- State the decision and the relevant constraint or trade-off in `question`, ending with a question mark.
- Offer 2–4 concrete options with concise consequences in each `description`. If a decision genuinely has more options, keep the strongest four; the user can still type a custom answer.
- Put the recommended option first and append ` (Recommended)` to its `label`.
- Set `multiSelect: true` only when more than one option can validly apply.
- Do not add an “Other” option; the tool already provides one.

### Both hosts

A question whose answer depends on another open question does not belong in the same round. If the user cancels the tool, mark the checkpoint paused and stop without guessing or advancing the tree.

Only when no question tool is available, fall back to numbered chat questions. Include the choices and a clearly labelled recommended answer for each question, then wait for all answers in that frontier.

## 3. Recompute the frontier

Apply the answers to `state.md` first, then reshape the tree, research any newly exposed factual prerequisites, and ask the next frontier. Repeat until the frontier is empty: every relevant branch has been visited and nothing remains silently assumed.

Do not ask for a separate “shared understanding” confirmation. The final plan is the confirmation and approval gate.

## 4. Present the resolved plan

Before drafting the plan, MUST re-read `state.md` and use it as the source of truth for the resolved design. Explore the code the plan touches so file paths, contracts, and verify commands are real, not guessed.

The plan is the input for the `implement-plan` skill, which splits it into slices, delegates each slice to a subagent that sees only that slice's text, then reviews and fixes. Write it so that handoff needs no re-planning. It must be self-contained and include:

- **Context:** the problem, desired outcome, and relevant current-state evidence with repository paths.
- **Decisions:** every settled decision and constraint, with its rationale.
- **Scope:** what is in, non-goals, and risks.
- **Shared contracts:** the types, APIs, schemas, props, events, and naming that more than one section depends on, written out concretely. These are built first.
- **Implementation sections:** numbered, each one a vertical slice that can be implemented and verified on its own. For every section give:
  - a title and a one-sentence goal;
  - `Depends on:` the section numbers that must land first, or `none`;
  - `Files:` the files it owns (create or modify). No two sections that can run in parallel may own the same file;
  - the complete behavior to deliver, including UI states (loading, empty, error) and flows where relevant;
  - acceptance criteria phrased as checks someone can perform;
  - the narrow verification for that section (specific tests, commands, or browser steps).
- **Integration and verification:** the full verify commands (test, typecheck, lint, build) and the end-to-end flow to walk once all sections are done.

Prefer a few substantial sections over many tiny ones; split only where file ownership or dependencies make parallel work possible. Each section must make sense to someone who has read only the shared context and that section.

There must be no unresolved decision in the plan. If synthesis exposes one, return to the question tool, resolve it, and regenerate the plan.

Write the plan as Markdown to `.work/plans/<slug>/plan.md`, using the grill name as the slug.

**Second opinion.** Once `plan.md` is written, and before writing the HTML rendering and calling `plan` (or presenting the plan in chat), spawn the `second-opinion` agent (task tool, `agent: "second-opinion"`) with the plan path and the goal. Apply findings you agree with; add a `## Second opinion` section to `plan.md` listing each finding as accepted (what changed) or rejected (one-line reason), and mirror that section in the HTML rendering. If a finding would change a settled user decision, return to step 2 and ask it with the question tool instead of deciding. If the agent is unavailable or fails, write "Second opinion: unavailable (<reason>)" in the plan and continue.

When the `plan` tool is available, MUST also write the required self-contained HTML rendering of the same plan under `.work/plans/<slug>/` and call `plan`. Handle its result as follows:

- **Feedback or reply:** record the feedback and its disposition in `state.md`, incorporate it, reopen the design tree if it introduces a decision, update `plan.md`, and present the revised plan again.
- **Dismissal:** mark `state.md` dismissed and stop.
- **Approval:** continue to the handoff below.

Only when `plan` is unavailable (e.g. in Claude Code), present the plan in chat: give the path to `plan.md`, then a concise outline of the decisions and the sections (title, goal, dependencies). Obtain explicit approval with the question tool, offering **Approve**, **Revise** (the user describes changes as the custom answer or in a follow-up message), and **Dismiss**. Handle the result exactly as the `plan` results above.

## 5. Hand off the approved plan

Re-read and reconcile `state.md` with `plan.md`, so the file on disk matches exactly what was approved. Mark the grilling session `planned` and record the plan path.

If the plan tool's generic approval result says “Implement it now,” this workflow overrides that wording: do not edit product code and do not create tickets. End with a short summary of the sections and this handoff for the user to run:

```
/implement-plan .work/plans/<slug>/plan.md
```

Stop after the handoff.

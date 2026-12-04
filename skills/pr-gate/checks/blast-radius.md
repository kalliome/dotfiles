# Blast radius

Kind: measure

Question: where does this PR touch things that existing features already
use, and how does their behaviour change?

A **joint** is one place where the PR changes how an existing feature
behaves or can behave. New, isolated code is not a joint. The list of joints
is the answer; the size is only its summary.

## Enumerate

Work from the base commit's point of view: "what existed before, and is now
different?" Tests, docs, generated files and lockfiles are out.

1. **Changed existing symbols** — every function, method, class, component,
   type, constant, query or template that exists on the base commit and whose
   body, signature or value the diff changes or removes. For each, find all
   users with the language server (references), not only the ones in the
   diff. Group the users by the feature they belong to. One joint per
   (feature, symbol). A symbol that nothing uses is not a joint; generated
   type declarations are not users.
2. **Wiring without a caller** — new or changed handlers, listeners,
   subscribers, hooks, middleware, interceptors, scheduled jobs, queue
   consumers, route tables, dependency-injection bindings, and
   runtime-relevant config or environment defaults. A new handler on an
   existing event is a joint with every feature that emits that event.
3. **Contracts** — changed public or stored shapes: API and webhook request
   or response fields, MCP or CLI tools, route paths, database columns that
   existing code reads, stored JSON formats, cache keys, queue message
   formats, emails and notifications, permissions and roles.
4. **Dependencies** — a version change of a library or a base image is one
   joint with the features that use that library.

Name a feature the way a user of the product would ("Report page", "Survey
email sending"), not by directory. If one symbol serves many features, list
each feature that a user could see change, up to the ones that matter, and
put the total in `evidence`.

For each joint record `before → after` in plain words from reading both
sides of the diff. If the behaviour is the same for that feature (a pure
refactor, an added optional parameter with the old default), say
`no behaviour change` — it still is a joint, because the code is shared.

If the users of a symbol cannot be resolved (dynamic dispatch, reflection,
string-keyed lookup), record one `unknown` item for it and add a gap.

Limits (not gaps): users outside the repository. Record an `unknown` item
for an outside user only when the repository itself names one (a published
API or webhook, a documented consumer, a rule in the repository's documents
such as "check parked jobs before a drop"). Do not record a general "other
tools can read the database".

## Judge

| class | meaning |
| --- | --- |
| `joint` | Existing feature, behaviour changes or can change. |
| `joint-same` | Existing feature uses the changed code; behaviour is the same. |
| `one-way` | A joint that a revert and redeploy does not undo: stored data format, sent emails, published API, webhook, route or CLI contract, deletes, payments, infrastructure. |
| `shared` | A joint on code that three or more features use. Record the feature count. |
| `unknown` | Users cannot be resolved. |

A joint can be both `one-way` and `shared`: use `one-way` and note the count
in `evidence`. This check has no failures; `failures` stays empty.

Label (size), from the count of items that are not `joint-same`:

- `SMALL` — 0 to 2, none `one-way` or `shared`.
- `MEDIUM` — 3 to 6, none `one-way` or `shared`.
- `LARGE` — 7 or more, or at least one `one-way`, or at least one `shared`.
- `NONE` — no items at all (the PR adds only new, isolated code).

## Line

- Count line: `<n> joints` plus, when not zero, `, <k> one-way`,
  `, <s> shared`, `, <m> without behaviour change`.
- Item `summary` (the list line): `<feature>  <symbol or contract>  <before
  → after>`, one line, at most 100 characters, plain words, no file path.
  Mark with `[one-way]` or `[shared by <n>]` at the end when it applies.
- Order: `one-way` first, then `shared` by feature count, then `joint` by
  number of users, then `joint-same`. The main agent prints the first five.

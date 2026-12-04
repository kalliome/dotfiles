# Feature flags

Kind: gate

Question: what do all customers get when this PR deploys, what is hidden
behind a flag, and what must be turned on before customers can use it?

Read the "Feature flags" section of the profile first: how the code reads a
flag, where flags and their defaults are defined, and what other gates the
product has (plan, role, permission, beta list).

## Enumerate

Two kinds of items.

**Flags** — every flag that the diff reads, adds, removes or whose default or
targeting rule it changes. Search for every read form in the profile, in
backend, frontend, config and templates. One item per flag.

**Surfaces** — every new or changed thing a customer can see or call:
routes and pages, navigation entries, buttons and forms that start a new
action, API and webhook endpoints, MCP or CLI tools, emails and
notifications, scheduled jobs that act on customer data, changed behaviour
of an existing screen or endpoint. One item per surface. Do not list
internal refactors that no customer can observe.

For each surface, follow the path from its entry point (route registration,
menu definition, job schedule) to the code the diff changes, and find the
gate that applies on that path. The gate can be in unchanged code: a
middleware on the router, a wrapper component, a config switch, a check in
the caller. Record the gate and where it is.

If you cannot follow a surface to its entry point, or a flag is read through
a name built at run time, record an `unknown` item.

## Judge

Flags:

| class | meaning | verdict |
| --- | --- | --- |
| `flag-added` | New flag. Record its default from the code or config. | pass |
| `flag-read` | Existing flag, now read in a new place. | pass |
| `flag-removed` | The flag or one of its checks is removed: what it hid is now open, or what it enabled is gone. | decide |
| `flag-default-changed` | Default or targeting rule changes in the diff. | decide |

Surfaces:

| class | meaning | verdict |
| --- | --- | --- |
| `flagged` | Behind a flag. Record flag name, default, and whether the gate is on the server side or only hides UI. | pass |
| `other-gate` | Behind a plan, role, permission or setting, not a flag. Record which. | pass |
| `open-change` | Changed behaviour of an existing surface, no flag: all customers who use it get the change on deploy. | pass |
| `open-new` | A new surface without any gate: all customers get it on deploy. | decide |
| `ui-only-gate` | The flag hides the UI but the endpoint or job behind it is open. | fix |
| `unknown` | Gate cannot be resolved. | decide |

- The check reads defaults in the code. It cannot read which customers have a
  flag on in production. Say `default off in code` or `default on in code`,
  never "off for customers".
- A new surface that is only reachable from a `flagged` surface is `flagged`
  by that flag, if the server side also checks it.

## Findings

- Tag: `No flag` for `open-new`, `Flag` for the other classes.
- `open-new`: merge all surfaces of one feature into one finding. A
  feature is what the PR adds, named as a user of the product names it
  (`Send drafts`). `problem` says who gets it and counts the surfaces by
  kind: `Send drafts go live for all customers on deploy: 11 APIs, 3 UI
  places, 1 hourly job.` When a gate limits who gets it (a plan, a setting,
  a flag that must be off), name that group in place of `all customers`.
- `ui-only-gate`: `problem` names the flag and the open endpoint or job;
  `action` is the server-side check to add.
- `flag-removed`, `flag-default-changed`: one finding per flag. `problem`
  says what customers get or lose on deploy.
- `key`: `<class>:<flag name>` for a flag. `<class>:<surface>` for a
  surface, where `<surface>` is the route method and path, the job name,
  the tool name, or for UI the file name of its `where`.

## Line

The line says what passed. Count only surfaces with the verdict `pass`;
flags show only in the `To enable` part.

- No items: `No flags, no customer-visible change.`
- Otherwise these parts, in this order, without the zero parts:
  `<c> changes to existing surfaces open on deploy`, `<g> behind <other
  gate>`, `<f> behind <flag> (default off in code)`.
- When a surface is `flagged`, end with `To enable: turn on <flag>`, plus
  the other gate when there is one (`and plan Business`).
- Empty when no item passes.

Examples:

- `No flags, no customer-visible change.`
- `2 behind reports_export (default off in code). To enable: turn on reports_export.`
- `1 change to existing surfaces open on deploy, 3 behind emailVerified.`

Item `summary`: `<surface or flag>  <reason>`.

Limits (not gaps): which customers have a flag on in production.

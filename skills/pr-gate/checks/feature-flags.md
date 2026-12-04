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

| class | meaning | failure |
| --- | --- | --- |
| `flag-added` | New flag. Record its default from the code or config. | no |
| `flag-read` | Existing flag, now read in a new place. | no |
| `flag-removed` | The flag or one of its checks is removed: what it hid is now open, or what it enabled is gone. | yes |
| `flag-default-changed` | Default or targeting rule changes in the diff. | yes |

Surfaces:

| class | meaning | failure |
| --- | --- | --- |
| `flagged` | Behind a flag. Record flag name, default, and whether the gate is on the server side or only hides UI. | no |
| `other-gate` | Behind a plan, role, permission or setting, not a flag. Record which. | no |
| `open-change` | Changed behaviour of an existing surface, no flag: all customers who use it get the change on deploy. | no |
| `open-new` | A new surface without any gate: all customers get it on deploy. | yes |
| `ui-only-gate` | The flag hides the UI but the endpoint or job behind it is open. | yes |
| `unknown` | Gate cannot be resolved. | unknown |

- The check reads defaults in the code. It cannot read which customers have a
  flag on in production. Say `default off in code` or `default on in code`,
  never "off for customers".
- A new surface that is only reachable from a `flagged` surface is `flagged`
  by that flag, if the server side also checks it.

## Line

Answer two things, in this order, in one line:

- **On deploy:** what all customers get. `On deploy: nothing visible` when
  every surface is `flagged` with default off or there are no surfaces.
  Otherwise count and name: `On deploy: 2 changes to existing screens,
  1 new route open`.
- **To enable:** `To enable: turn on <flag> (default off in code)`, plus the
  other gate when there is one (`and plan Business`). Leave out when nothing
  is flagged.

Examples:

- `No flags, no customer-visible change.`
- `On deploy: nothing visible. To enable: turn on reports_export (default off in code).`
- `On deploy: 1 new route open, 1 change to Report page. No flags.`

Item `summary`: `<surface or flag>  <reason>`.

Limits (not gaps): which customers have a flag on in production.

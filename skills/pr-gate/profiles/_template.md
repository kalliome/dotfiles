# Profile: <repository>

Facts about this repository that the pr-gate checks must not guess. Every
value has a `path:line` as proof. Write `unknown` when the code does not say.
The user confirms this file; a PR cannot change it.

## Tenancy

- Tenant key: <column or field name, every spelling: `organization_id`, `organizationId`>
- Trusted sources of the key value: <for example `req.user.organizationId` set in auth middleware `path:line`>
- Untrusted sources: request body, query string, route parameters, headers — unless listed above
- How the code reads and writes data: <ORM, query builder, raw SQL; where the queries live>
- Automatic scoping: <row-level security, a base repository or ORM scope that adds the key; or `none`>
- Exempt tables (no tenant key by design): <list>
- Tables scoped through a parent: <`answers` through `surveys.organization_id`, ...>
- Cross-tenant code paths by design: <cron jobs, admin tools, migrations; paths>

## Migrations

- Directory: <path>
- Tool: <name, how a migration is named and ordered>
- Engine and version: <for example PostgreSQL 15>
- Large tables (a scan or rewrite is a risk): <list, or `unknown`>
- Test run (uses `$PR_GATE_DB` as the database name; local host only):
  - Test run allowed: <`no` until the user confirms the commands; then `yes`>
  - Side effects outside the throwaway database: <`none`, or a list: server-wide roles, grants on other databases>
  - create: <command, or `none`>
  - migrate: <command>
  - rollback: <command, or `none`>
  - drop: <command>

## Feature flags

- How the code reads a flag: <every form: backend, frontend, templates>
- Where flags and defaults are defined: <path>
- Where the production state lives: <service or table; not readable by the gate>
- Other gates: <plans, roles, permissions, settings>

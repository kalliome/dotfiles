# Tenancy

Kind: gate

Question: does every query that the changed code reaches filter on the tenant
key, with a key value from a trusted source?

Read the "Tenancy" section of the profile first: the tenant key, the trusted
sources of its value, the exempt tables, the tables scoped through a parent,
and the cross-tenant code paths that exist by design.

## Enumerate

Build the list of changed functions first: for every hunk in `diff.patch`
outside tests, docs and the migrations directory, the function, method or
handler that contains it. New functions count.

Then list every database read and write that falls in one of these groups.
One item per query; a query that is in more than one group is one item.

1. **Changed queries** — a query whose text, builder chain, ORM call or
   filter object the diff adds or changes.
2. **Queries in a changed function** — every query in the body of a changed
   function, also the ones the diff did not touch (the diff can change the
   value that reaches them).
3. **Queries reached through a changed call** — the diff adds a call, or
   changes the arguments of a call, to a helper, repository, ORM scope or
   service. Follow the call to the real query, through as many layers as it
   takes. The item is the terminal query; `evidence` names the path.
4. **New or changed tables** — every table, collection or model that a
   migration or schema file in the diff creates, or whose tenant column it
   changes. One item per table.

A query is any of: a SQL string, a query-builder chain, an ORM or ODM call
(find, update, delete, aggregate, count, upsert, bulk operations), a stored
procedure call, a search-index or cache read that is keyed per tenant, and a
lock, queue or cache key that the code builds from the id of a tenant-owned
row (it is `not-scoped` when it is taken before the tenant check and does
not include the tenant key).

For each item record the tables it touches (joins and subqueries included)
and the operation (read, write, delete).

If a path ends in dynamic SQL, in a query built from parts you cannot
resolve, or in code you cannot find, record one `unknown` item at the last
point you reached. If you had to stop following calls anywhere, add a gap.

## Judge

Every tenant table in the query needs its own scope. A join does not scope a
table unless the join condition ties it to a row that is scoped.

| class | meaning | failure |
| --- | --- | --- |
| `scoped` | Filters the tenant key directly, with a value from a trusted source. | no |
| `scoped-via-parent` | Filters through a join or a prior load of a parent row that is scoped in the same code path; the parent relation is in the profile or is proven in `evidence`. | no |
| `scoped-after-load` | Loads by id, then compares the row's tenant key with the trusted value before any use or write, in the same function. | no |
| `exempt` | Every table it touches is in the exempt list, or the code path is in the cross-tenant list of the profile. | no |
| `not-scoped` | A tenant table is read or written without a tenant filter. Includes lookup, update or delete by id alone. | yes |
| `untrusted-key` | Filters the tenant key, but the value comes from the request body, query string, route parameter, header or another source that is not in the trusted list and is not checked against it. | yes |
| `new-table-no-key` | Group 4 only: the table has no tenant key and is not in the exempt or via-parent list of the profile. | yes |
| `unknown` | Cannot be resolved. | unknown |

- A group 4 table that has the key is `scoped`.
- `evidence` for a scoped class: the filter expression, and where the value
  comes from (`path:line`).
- Do not accept "the caller already checked" unless you name the caller line
  and every caller of the function does it. One caller that does not makes
  the query `not-scoped`.
- Do not mark a table exempt because it looks global. Only the profile lists
  exempt tables.
- A failure that is the same on the base commit (`introduced: false`) is
  still a failure: changed code reaches it. Say so in `summary`.
- A trusted source that you proved from the code but that the profile does
  not list: judge by your proof and add a `profile` entry.

Limits (not gaps): the check starts from changed code, so a query that no
changed code reaches is not in the list. Callers of a changed function that
the diff does not touch are followed only to prove a "caller already
checked" claim.

## Line

- No items: `No queries in changed code.`
- No failure: `<n> queries: <a> scoped by <key>, <b> exempt (<tables>)`.
  Count the three scoped classes together; leave out a zero part.
- Failure or unknown: `<n> queries: <f> not scoped, <k> untrusted key,
  <u> unknown, <a> scoped`; leave out zero parts. When all failures have
  `introduced: false`, add `(before this PR)` after the failure counts.
- Item `summary`: `<table>  <operation>  <reason>`.

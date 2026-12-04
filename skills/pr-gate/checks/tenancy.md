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
and the operation (read, write, delete, lock).

If a path ends in dynamic SQL, in a query built from parts you cannot
resolve, or in code you cannot find, record one `unknown` item at the last
point you reached. If you had to stop following calls anywhere, add a gap.

## Judge

Every tenant table in the query needs its own scope. A join does not scope a
table unless the join condition ties it to a row that is scoped.

| class | meaning | verdict |
| --- | --- | --- |
| `scoped` | Filters the tenant key directly, with a value from a trusted source. | pass |
| `scoped-via-parent` | Filters through a join or a prior load of a parent row that is scoped in the same code path; the parent relation is in the profile or is proven in `evidence`. | pass |
| `scoped-after-load` | Loads by id, then compares the row's tenant key with the trusted value before any use or write, in the same function. | pass |
| `exempt` | Every table it touches is in the exempt list, or the code path is in the cross-tenant list of the profile. | pass |
| `not-scoped` | A tenant table is read or written without a tenant filter. Includes lookup, update or delete by id alone. | fix |
| `untrusted-key` | Filters the tenant key, but the value comes from the request body, query string, route parameter, header or another source that is not in the trusted list and is not checked against it. | fix |
| `new-table-no-key` | Group 4 only: the table has no tenant key, is not in the exempt or via-parent list of the profile, and the rule below does not apply. | fix |
| `unknown` | Cannot be resolved. | decide |

- A group 4 table that has the key is `scoped`.
- A group 4 table without the key is `scoped-via-parent` when it has a
  NOT NULL foreign key to a table that has the key, and every query on it in
  the inventory is `scoped-via-parent`. Put the foreign key in `evidence`
  and add a `profile` entry when the profile does not list the relation.
- `evidence` for a scoped class: the filter expression, and where the value
  comes from (`path:line`).
- Do not accept "the caller already checked" unless you name the caller line
  and every caller of the function does it. One caller that does not makes
  the query `not-scoped`.
- Do not mark a table exempt because it looks global. Only the profile lists
  exempt tables.
- An item that is the same on the base commit (`introduced: false`) keeps
  its class: changed code reaches it. The verdict lists it as an old
  problem, unless its class is `unknown`.
- A trusted source that you proved from the code but that the profile does
  not list: judge by your proof and add a `profile` entry.

Limits (not gaps): the check starts from changed code, so a query that no
changed code reaches is not in the list. Callers of a changed function that
the diff does not touch are followed only to prove a "caller already
checked" claim.

## Findings

- Tag: `Tenancy`.
- Merge items that have the same class and are in the same function.
- `problem`: `<table> is <read|written|deleted|locked> <how>, without
  <tenant key>.` For `untrusted-key`: where the key value comes from. For
  `new-table-no-key`: the table, and that no parent with the key scopes it.
- `action`: the filter to add and the trusted source of its value, or the
  tenant check to move before the query or the lock. For
  `new-table-no-key`: add the key, or scope every query through the parent.
- `key`: `<class>:<tables>:<operation>:<function>`. `<tables>`: sorted,
  joined with `+`. `<operation>`: `read`, `write`, `delete` or `lock`.
  `<function>`: the function that contains the query, or for `unknown` the
  function at the last point reached. For a group 4 table: `<class>:<table>`.

## Line

The line says what passed. Count only items with the verdict `pass`.

- No items: `No queries in changed code.`
- Otherwise: `<a> queries scoped by <key>, <b> exempt (<names>)`. Count the
  three scoped classes together; leave out a zero part. `<names>`: the
  exempt tables or code paths when there are three or fewer; leave out the
  brackets when there are more. Empty when no item passes.
- Item `summary`: `<table>  <operation>  <reason>`.

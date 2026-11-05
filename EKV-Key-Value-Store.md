# EKV: Key-Value Store

EKV stores tables of JSON items. Each item is identified by a partition key and, optionally, ordered within its
partition by a sort key. You read an item by its key, or read a range of one partition in sort-key order.

Use it for data that has no business being an object in a bucket: a record read one at a time by name and updated in
place, rather than a file written once and found again by listing a prefix. Supplier records, per-tenant settings, the
last state of something.

**Familiar as:** DynamoDB. **Binary:** `euclid-ekv`.

## Concepts

### Tables and keys

- A **table** belongs to the account you are logged in to and the namespace your session is scoped to. Two namespaces
  can each have a `suppliers` table.
- A table declares its **partition key** and optional **sort key** when it is created, each typed `string`, `number`
  or `binary` (default `string`). The key cannot be changed later, and a sort key cannot be added afterwards.
- Every item must carry the key attributes with the declared types. An item that does not is refused.
- **The type decides the order.** A `number` sort key orders 2, 9, 10, 100. The same values as `string` order 10
  before 9.
- Without a sort key, items are read one at a time (`get-item`) or enumerated (`scan`). With one, `query` reads any
  range of a partition. That is the only reason to declare one.
- `get-table` shows a table's key, its ERN, when it was created and how many items it holds. The count is computed
  when you ask.

### Items

- An item is an ordinary JSON object, nested up to 32 levels deep. There are no type annotations.
- Types survive the round trip: a number comes back a number, `3` does not become `3.0`, an empty object stays empty,
  and lists keep their order.
- Attribute names may not be empty, start with `$` or contain `.`. These are refused, not escaped.
- Every item read carries `_created` (set on first write) and `_modified` (moved on every write), from the server's
  clock. An attribute with either name is shadowed.

### Writes replace

`put-item` writes the whole item. It does not merge. Writing `{"supplierId":"4711","name":"x"}` over a record of twenty
attributes leaves a record of two. There is no partial update yet: change one field by reading, editing and writing
back. Two such edits racing will lose one.

### Values on the command line

Keys and bounds are given as JSON, so a string is quoted and a number is not:

```bash
--partition-key '"4711"'     # a string key
--partition-key 4711         # a number key
```

The single quotes protect the JSON quotes from the shell. Use `--item-file` and `--key-file` for anything you would not
want to quote twice.

## Common tasks

### Create a table and write an item

```bash
euclid-cli ekv create-table --name suppliers --partition-key supplierId
euclid-cli ekv put-item --table suppliers --item-file supplier.json
euclid-cli ekv get-item --table suppliers --key '{"supplierId":"4711"}'
```

The key given to `get-item` must be exactly the table's key attributes; extra attributes are refused. A missing item
is an error, not an empty answer.

### Store a time series per partition

```bash
euclid-cli ekv create-table --name deliveries \
    --partition-key supplierId --sort-key deliveredAt

euclid-cli ekv query --table deliveries --partition-key '"4711"' \
    --operator begins-with --value '"2026-09"'

euclid-cli ekv query --table deliveries --partition-key '"4711"' --descending --page-size 10
```

Operators are `eq`, `lt`, `le`, `gt`, `ge`, `between` (with `--upper`) and `begins-with` (strings only).

### Use a numeric sort key and a range

```bash
euclid-cli ekv create-table --name readings \
    --partition-key sensorId --sort-key seq --sort-key-type number

euclid-cli ekv query --table readings --partition-key '"s-01"' \
    --operator between --value 100 --upper 200
```

### Check for a table in a script

```bash
if euclid-cli ekv exists-table --name suppliers; then
    echo "already there"
fi
```

Exit status 0 means yes, 1 means no, 2 means it could not tell (expired session, unreachable gateway, missing
permission). Only `true` or `false` is printed.

### Export, then delete a table

```bash
euclid-cli ekv scan --table suppliers > suppliers.json
euclid-cli ekv delete-item --table suppliers --key '{"supplierId":"4711"}'
euclid-cli ekv delete-table --name suppliers
```

`delete-item` reports `deleted: true` or `false` and is safe to run twice. `delete-table` has no undo and no prompt.

## Command reference

| Command | Purpose |
|---|---|
| `create-table` | Create a table and fix its partition key and optional sort key. |
| `get-table` | Show a table's key, ERN, creation time and item count. |
| `exists-table` | Answer whether a table exists, as an exit code (0 yes, 1 no, 2 could not tell). |
| `list-tables` | List the account's tables, with paging, sorting and `--prefix`. |
| `delete-table` | Delete a table and every item in it. |
| `put-item` | Write an item, replacing whatever was under its key. |
| `get-item` | Read one item by its key. |
| `delete-item` | Remove one item by its key. |
| `query` | Read one partition's items in sort-key order, optionally narrowed by an operator. |
| `scan` | Read a table's items in key order, a page at a time. |

## Configuration

Keys under `euclid.modules.ekv`, with the values shipped in `dist/linux/etc/euclid.json`:

| Key | Default | Purpose |
|---|---|---|
| `active` | true | Whether the manager runs the module. |
| `minInstances` / `maxInstances` | 1 / 4 | EKV's process pool. |
| `threads` | 8 | Worker threads per process. |
| `socketPath` | `/var/run/euclid/euclid-ekv.sock` | The module's Unix socket. |

EKV has no module-specific settings. The shipped configuration lists `emd` as its dependency. Items are stored in the
configured database backend (`euclid.database.backend`).

## Notes and limitations

- Not there yet, in the likely order of arrival: partial updates and conditional writes, batch reads and writes,
  secondary indexes, a time-to-live attribute, and item changes published on the event bus.
- Paging is by page size and index, not by cursor. A page taken while the table is being written to can repeat or
  miss an item.
- `scan` without `--page-size` returns the whole table. Use `query` to serve requests: a scan's cost grows with the
  table, a query's with the answer.
- `list-tables` counts each table's items, so listing many tables costs one query per table. Ask for a page.
- `exists-table` needs `ekv:get-table` and costs a count on a large table. A caller without the permission gets exit 2.
- There is no delete-by-query or delete-by-prefix. Delete a partition by querying it and deleting its items.
- `delete-table` removes items before the table record. An interrupted delete leaves items without a table; deleting
  again clears them.
- A value of the wrong type in `query` is refused, because it would otherwise match nothing.
- An application reaches a table through its manifest with `read` (get, query, scan) or `write` (put, delete) access.
  See [EAP: Applications](EAP-Applications).

## See also

- [Home](Home)
- [ESM: Storage](ESM-Storage), [EAM: Identity](EAM-Identity), [EAP: Applications](EAP-Applications)
- [README: The key/value store](https://github.com/jensvogt/euclid#the-keyvalue-store)
- [Application manifest](https://github.com/jensvogt/euclid/blob/main/docs/application-manifest.md)
- [euclid-cli-ekv(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-ekv.1)

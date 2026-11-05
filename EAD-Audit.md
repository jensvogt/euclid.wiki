# EAD: Audit

EAD reads the audit trail: what was run, by whom, in which account and namespace, with which parameters, and the HTTP
status it was answered with. Use it to answer "who deleted that bucket", "what did this user do yesterday" or "who was
refused, and for what".

EAD does not write the trail. Every module records its own commands as it answers them, so the trail keeps growing
even while EAD is stopped. Stopping EAD stops people reading the trail, not the trail itself.

**Familiar as:** CloudTrail. **Binary:** `euclid-ead`.

## Concepts

- An **audit entry** has these fields:

| Field | Meaning |
|---|---|
| `accountId` | The account the command was run in. |
| `namespace` | The namespace it was run in; empty for a command that names none. |
| `userId` | Who ran it, taken from the identity the gateway verified, never from the request body. |
| `module` | The module the command was addressed to, for example `esm`. |
| `command` | The command, for example `delete-bucket`. |
| `parameters` | What it was called with, with sensitive values replaced by `***`. |
| `status` | The HTTP status of the answer. `403` is a refusal. |
| `created` | When it happened. |

- **What is recorded:** everything that changed something, and everything that was refused or failed, whatever its kind.
  Refusals are the point: a delete that was refused with 403 and not recorded looks exactly like one nobody tried.
- **What is left out:**
  - successful reads, unless you set `audit-reads`;
  - everything addressed to `emo` (every module pushes metrics on a timer) and to `emd` (the document store under every
    read and write), even when refused.
- **Redaction.** Passwords, secrets, tokens and private keys are replaced with `***` before the entry is written, on
  the writing side. The field name stays, so the trail still shows that a password was set, by whom and on which user.
  Matching is on substrings of field names, ignoring case, and it descends into nested objects and arrays. A body that
  is not JSON is recorded as its size only.
- **Scope.** Every read is confined to your own account, whatever the filter asks for.
- **Retention.** Each entry is written with an expiry taken from `retention` (days), and the database removes it when
  it comes. `0` keeps entries for ever.

## Common tasks

### See what happened recently

Entries come newest first. The default page size is 10.

```bash
euclid-cli ead list-events
euclid-cli ead list-events --page-size 50 --page-index 1
```

### See what one person did

```bash
euclid-cli ead list-events --user jvo --page-size 50
```

### Find every use of one command

Filters combine.

```bash
euclid-cli ead list-events --module esm --command delete-bucket
euclid-cli ead list-events --user jvo --module eam --command grant-role
```

### Count entries without listing them

Useful to see how far back the trail goes, whether a retention change took effect, or how busy a module has been.

```bash
euclid-cli ead count-events --module eqs
euclid-cli ead count-events --user jvo
```

### Remove old entries now

Normally retention does this for you. `purge-events` is for an installation that shortened its retention after years
of entries had built up. The age is required and must be positive. The purge is itself recorded.

```bash
euclid-cli ead purge-events --older-than-days 90
```

## Command reference

| Command | Purpose |
|---|---|
| `list-events` | One page of the trail, newest first, filtered by user, module and command. |
| `count-events` | How many entries a filter matches, without listing them. |
| `purge-events` | Remove entries older than a given number of days. |

## Configuration

Keys under `euclid.modules.ead`:

| Key | Shipped value | Purpose |
|---|---|---|
| `active` | `true` | Whether the manager starts the module. The trail is written whether or not EAD runs. |
| `dependencies` | `["emd"]` | Modules that must be up first. `emd` only matters when it is the database backend. |
| `socketPath` | `/var/run/euclid/euclid-ead.sock` | Unix socket the module listens on. |
| `executable` | `/usr/local/euclid/bin/euclid-ead` | Binary the manager starts. |
| `minInstances` / `maxInstances` | `1` / `2` | Size of the process pool. |
| `threads` | `4` (Linux), `8` (Docker) | Worker threads per instance. |
| `retention` | `365` | Days an entry is kept. `0` keeps entries for ever. |
| `audit-reads` | `false` | Also record successful reads. |
| `queue-limit` | `10000` | How many entries each process may hold waiting to be written. When full, the oldest waiting entry is dropped. Values below 100 are raised to 100. |

`retention`, `audit-reads` and `queue-limit` are read by every module, because every module writes the trail. Change
them in the shared configuration, not only for EAD.

## Notes and limitations

- **Permissions.** Reading the trail needs `ead:list-events` and `ead:count-events`, which the built-in `reader` and
  `operator` roles hold. Purging needs `ead:purge-events`, which only `account-administrator` holds.
- **Turning on retention later does not touch old entries.** With `retention` at `0` no expiry is written. If you set
  a retention afterwards, only entries written from then on expire. Use `purge-events` for the rest.
- **Expiry is a database feature.** On the in-memory `emd` backend there is no TTL expiry, but nothing survives a
  restart there anyway. See [EMD: Memory Database](EMD-Memory-Database).
- **The trail can have gaps under load.** Each process queues entries and writes them in batches. If the queue reaches
  `queue-limit`, the oldest waiting entries are dropped and the process logs a warning saying
  `Audit queue full, entries dropped`.
- `audit-reads` can make the trail very large. One parse run can be millions of `esm:get-object` calls.
- Filters are by user, module and command only. There is no filter by time range or by status, and no filter by
  account (you only ever see your own).
- `userId` and the history are never rewritten. After `eam change-userid`, old entries keep the old user ID.

## See also

- [Home](Home)
- [EAM: Identity](EAM-Identity) (roles), [EMO: Monitoring](EMO-Monitoring), [EMD: Memory Database](EMD-Memory-Database)
- Man page: https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-ead.1

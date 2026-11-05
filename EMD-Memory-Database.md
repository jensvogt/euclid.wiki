# EMD: Memory Database

EMD is an in-memory document store that every module shares. It lets a whole installation run with no MongoDB beside
it. Nothing is written to disk and nothing survives a restart. That is the point: use it for a test run, a demo, or a
container that should leave nothing behind.

EMD is not a service you call. It has no CLI commands and no place in the UI. It is where the other modules keep their
data when there is no database. The Docker image uses it by default.

**Familiar as:** -. **Binary:** `euclid-emd`.

## Concepts

### Three storage backends

`euclid.database.backend` selects where every module keeps its data:

| Backend | Where the data lives | Use it for |
|---|---|---|
| `mongodb` (default) | MongoDB, configured under `euclid.mongodb` | Anything you want to keep. |
| `emd` | One in-memory store in the `euclid-emd` process, shared by all modules over a Unix socket | Tests, demos, throwaway containers. |
| `memory` | An in-memory store inside each process, private to it | A test that exercises one module. A login issued by EAM is invisible to the other modules. |

### How it works

- The repositories are the same ones written for MongoDB. There is one implementation, running against whichever
  backend is configured, so a module behaves the same either way.
- Modules send store operations over the socket as BSON: `find-one`, `find`, `insert-one`, `update-one`,
  `update-many`, `replace-one`, `find-one-and-update`, `find-one-and-delete`, `delete`, `count`, `group-count` and
  `create-index`. An error, such as a duplicate key or an operator the store does not implement, comes back in the reply
  so the caller raises the same exception it would for an in-process store.
- **Fixed socket.** Every other module listens on a socket the manager hands it. EMD listens on the path in
  `euclid.modules.emd.socketPath`, because the other modules have to know where to find it before it starts.
- **Readiness by liveness.** Because of that fixed socket, the manager judges EMD ready by the process staying alive,
  not by a socket appearing. The manager insists on this for `emd`.
- **One instance.** EMD holds the only copy of the data, so the shipped configs run exactly one instance.

## Common tasks

### Run an installation with no database

Set the backend, activate EMD, and let the other modules depend on it. The shipped configs already list `emd` in every
module's `dependencies`.

```json
"database": {
  "backend": "emd"
},
"modules": {
  "emd": {
    "active": true,
    "readiness": "liveness",
    "socketPath": "/var/run/euclid/euclid-emd.sock"
  },
  "eam": {
    "active": true,
    "dependencies": ["emd"]
  }
}
```

### Try euclid in Docker

The image runs on EMD out of the box. Removing the container removes everything.

```bash
docker run --name euclid -p 5566:5566 -p 2121:2121 -p 8080:8080 jensvogt/euclid:latest
docker rm -f euclid
```

### Move to a persistent store

Set `euclid.database.backend` to `mongodb`, fill in the `euclid.mongodb` block, and set `euclid.modules.emd.active` to
`false`. Data held in EMD is not migrated; it is gone when EMD stops.

## Command reference

EMD has no `euclid-cli` commands and no man page. Its operations are internal, and no role can grant them (see Notes).

## Configuration

Keys under `euclid.modules.emd`:

| Key | Shipped value | Purpose |
|---|---|---|
| `active` | `false` (Linux), `true` (Docker) | Whether the manager starts the module. |
| `socketPath` | `/var/run/euclid/euclid-emd.sock` | The fixed socket EMD listens on and every module dials. |
| `executable` | `/usr/local/euclid/bin/euclid-emd` | Binary the manager starts. |
| `readiness` | `liveness` | How the manager decides EMD has started. Must be `liveness` for `emd`. |
| `minInstances` / `maxInstances` | `1` / `1` | Keep it at one: there is one store. |
| `threads` | `32` (Linux), `8` (Docker) | Worker threads. Default 8 when unset. |
| `connect-timeout-ms` | `1000` (not shipped) | How long a module retries reaching the store before a query fails. Raise it on a slow machine. |

The related top-level key is `euclid.database.backend` (`mongodb`, `emd` or `memory`; default `mongodb`). The Docker
config sets it to `emd`. The Linux config leaves it unset, so it uses MongoDB.

## Notes and limitations

- **Everything is lost on restart.** Users, grants, keys, secrets, queues and object metadata: all of it. On the next
  start EAM bootstraps the `admin` user with password `admin` again.
- **No authentication on the socket.** Whoever can open the socket can read and write everything. Keep it in a
  directory only euclid can enter.
- **Not grantable.** `emd` has no permissions in the vocabulary, so no role, not even `*:*`, can reach it.
  `eam check-permission` reports an `emd` action as "not a permission any role can hold".
- **Not audited.** EMD's operations sit under every read and write, so recording them would flood the trail. See
  [EAD: Audit](EAD-Audit).
- Three things do not carry over from MongoDB, because they are features of that database:
  - **EMO's derived tiers.** Sample-weighted averages and hourly and daily rollups are aggregation pipelines. Samples
    are still collected and listed. See [EMO: Monitoring](EMO-Monitoring).
  - **Event change streams.** The event bus falls back to its poll. Delivery is unchanged; latency is the poll interval.
  - **TTL expiry.** Nothing expires on its own, including audit retention.

## See also

- [Home](Home)
- [EMM: Module Management](EMM-Module-Management), [EAD: Audit](EAD-Audit), [EMO: Monitoring](EMO-Monitoring),
  [EES: Events](EES-Events)
- [README: Running without a database](https://github.com/jensvogt/euclid#running-without-a-database)

# EMM: Module Management

EMM is how you operate the euclid installation itself. It shows every module the manager runs with its live pool of
instances, and lets you stop, start and restart modules, change their instance and thread limits, and turn their
logging down. It also exports and imports module data, and writes a nightly backup.

Use it when you need to know what is running and where, size a module for its load, take a module out of service, or
back the installation up before an upgrade.

**Familiar as:** -. **Binary:** `euclid-emm`.

## Concepts

- **Module.** Each euclid service (`eam`, `eqs`, `esm`, ...) is a module: a named pool of processes the manager starts,
  supervises and restarts. Applications run by [EAP](EAP-Applications) and transfer servers run by
  [ETS](ETS-Transfer) are modules to the manager too.
- **Instance.** One process in a module's pool. `list-modules` shows each with `instanceId`, `pid`, `state`,
  `socketPath`, `httpPort`, `restartCount` and the load it reports (`utilisation`, `backlog`, `loadReportedAt`,
  `backgroundTasks`). States are `STOPPED`, `STARTING`, `RUNNING`, `STOPPING`, `CRASHED`, `PENDING_RESTART`,
  `RESTARTING` and `UNKNOWN`.
- **`utilisation` of -1** means the instance never reported load. A pool of these is never scaled on load.
- **`backgroundTasks`** is work no request is waiting on, such as an async purge. Scale-down skips an instance that
  reports any.
- **Settings are desired state.** `set-instances`, `set-threads`, `set-log-level` and `stop-module` are stored in the
  module repository and survive a manager restart. They take precedence over `euclid.json`.
- **`restart-module` is an event**, not a setting. Asking twice restarts twice. It is not repeated at the next manager
  start.
- **Changes apply on the next reconcile tick**, within a few seconds, not when the command returns.
- **Instances vs threads.** Instances are how many processes a module runs. Threads are how many requests one process
  can be in the middle of. Long-polling actions (`eqs receive-messages`, `ees receive-events`) hold a thread while they
  wait, so these modules need enough threads.

### Backups

- A nightly backup runs on `euclid.modules.emm.backup.schedule`, a cron expression read in **UTC**.
- By default it takes only configuration: queues, topics, subscriptions, buckets, users, roles, applications, servers,
  secrets, alert rules and dashboards. `full` adds bulk data (queue and topic messages, object records).
- With a passphrase, the backup is encrypted and includes [EKM](EKM-Key-Management) key material. Without one, `ekm` is
  left out. An encrypted backup is always configuration-only.
- Metric rows and alert history are never backed up.
- Only one backup runs at a time.

### Export and import

`export` writes one or more modules' collections to a local JSON file (MongoDB relaxed Extended JSON). `import`
upserts every document by `_id`, replacing existing ones whole. Both can seal or open the file with a passphrase
(AES-256-GCM, key derived with PBKDF2-HMAC-SHA256 at 600,000 iterations).

## Common tasks

### See what is running

```bash
euclid-cli emm list-modules
```

### Size a module's pool

```bash
euclid-cli emm set-instances --module esm --min 4 --max 32
euclid-cli emm set-threads --module eqs --threads 16
```

Raising `--min` starts instances right away. Lowering `--max` stops nothing; the pool shrinks through ordinary idle
scale-down. `set-threads` restarts the module's instances one per tick.

### Take a module down and bring it back

```bash
euclid-cli emm stop-module --module ftp
euclid-cli emm start-module --module ftp
```

The module stays down through crashes, scale events and manager restarts until you start it again.

### Restart a module after replacing its binary

```bash
euclid-cli emm restart-module --module esm
```

Instances restart one per reconcile tick (about every five seconds), so the rest of the pool keeps serving.

### Quiet a noisy module

```bash
euclid-cli emm set-log-level --module esm --level warning
euclid-cli emm set-log-level --module esm --level default
```

### Back up and restore

```bash
euclid-cli emm create-backup --config-only
euclid-cli emm list-backups

euclid-cli emm export --module eqs,esm --file eqs-esm.json --passphrase
euclid-cli emm import --file eqs-esm.json --module eqs --passphrase
```

`--passphrase` with no value prompts twice without echo, which keeps it out of shell history and `ps`.

## Command reference

| Command | Purpose |
|---|---|
| `list-modules` | List every module the manager knows, with its live instance pool. |
| `set-instances` | Set a module's minimum and maximum instance count (`--min`, `--max`). |
| `set-threads` | Set worker threads per process (1 to 256); applied by rolling restart. |
| `set-log-level` | Set the level of a module's `module.<name>` log channel, or `off`, without restarting. |
| `stop-module` | Stop a module and keep it stopped. |
| `start-module` | Let a module stopped with `stop-module` run again. |
| `restart-module` | Restart a module's instances one at a time, changing nothing. |
| `create-backup` | Start a backup now (`--full` or `--config-only`), written like the nightly one. |
| `list-backups` | List backups in the backup directory, newest first, including unfinished ones. |
| `export` | Export one or more modules (`--module` list or `--all`) to a local JSON file. |
| `import` | Import a file written by `export` back into the database. |

## Configuration

Keys under `euclid.modules.emm`, with the values shipped in `dist/linux/etc/euclid.json`:

| Key | Default | Purpose |
|---|---|---|
| `backup.enabled` | true | Whether the nightly backup runs. |
| `backup.schedule` | `0 1 * * *` | Cron expression, in UTC. On a host in Central Europe this fires at 02:00 or 03:00 local time. |
| `backup.directory` | `/usr/local/euclid/data/backup` | Where backups are written, on the host EMM runs on. |
| `backup.keep` | 7 | How many archives retention keeps. |
| `backup.full` | false | Also back up bulk data. Ignored when a passphrase is set. |
| `backup.passphrase` | `""` | Encrypts backups and includes `ekm`. Empty leaves `ekm` out, and EMM logs a warning. |
| `minInstances` / `maxInstances` / `threads` | 1 / 1 / 8 | EMM's own process pool. |

Per-module settings that `set-instances` and `set-threads` override are `euclid.modules.<module>.minInstances`,
`maxInstances` and `threads`. The shipped configuration lists `emd` as EMM's dependency.

## Notes and limitations

- Every `emm` command is administrator-only. The CLI checks the `isAdmin` flag saved at login for a fast, clear error;
  the server re-checks every request and answers 403. If your session predates that flag, log in again.
- An unknown module name is rejected with 404 rather than recorded.
- `stop-module` refuses `emm` itself, and refuses applications and transfer servers. Use `eap stop-application` or
  `ets stop-server` for those. `restart-module` does accept them.
- Stopping a module others depend on keeps those dependants from starting at the next manager start. Requests to a
  stopped module fail; nothing queues them.
- `restart-module` refuses a stopped module. `start-module` only clears the stopped state; it does not revive a module
  that is inactive in `euclid.json` or over its restart limit.
- A module with one instance is briefly unavailable during `restart-module` or `set-threads`. Raise `--min` first if
  that matters.
- `set-log-level` controls what the manager passes on, not what the module emits. Raising it past `info` shows nothing
  new. To change what a module produces, edit `euclid.logging.*` and send `SIGUSR1` (`sudo pkill -USR1 '^euclid-'`).
- An export holds access-key secrets, and for `ekm` the key material itself. Exporting `ekm` requires a passphrase.
  There is no passphrase recovery.
- A wrong passphrase and a tampered file fail the same way on import, and nothing is written.
- Unfinished backups (`complete: false`) are never deleted by retention. Remove them by hand once no backup is running.
- `export`/`import` are lightweight tools, not a `mongodump` replacement: no resume, no incremental export.

## See also

- [Home](Home)
- [EAP: Applications](EAP-Applications), [EMO: Monitoring](EMO-Monitoring), [EKM: Key Management](EKM-Key-Management),
  [EMD: Memory Database](EMD-Memory-Database)
- [euclid-cli-emm(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-emm.1)
- [README: Logging channels](https://github.com/jensvogt/euclid#logging-channels)

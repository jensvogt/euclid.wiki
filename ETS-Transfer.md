# ETS: Transfer

ETS runs FTP and SFTP servers in front of ESM buckets. Clients log in with their euclid (EAM) credentials, and whatever
they upload is stored as an object in the server's bucket. Use ETS when partners or devices can only deliver files over
FTP or SFTP, and you want those files in a bucket where applications can pick them up.

**Familiar as:** Transfer Family. **Binary:** `euclid-ets` (definitions), with `euclid-ftp` and `euclid-sftp` serving
the actual connections.

## Concepts

### Definitions, not processes

- ETS stores transfer server definitions. It never speaks FTP or SFTP itself.
- `start-server` and `stop-server` only record the state a server should be in (`desiredState`). The manager
  (`euclid-mgr`) notices within a few seconds and spawns or stops one `euclid-ftp` or `euclid-sftp` process per server.
- Because the state is stored, a manager restart brings back every server marked running.
- `list-servers` shows both `desiredState` and the observed `state`. They differ for a few seconds while a server comes
  up or goes down. If `desiredState` stays `RUNNING` and `state` stays `STOPPED`, the server is failing to start.
- Each server runs as exactly one process, since two processes cannot share a listening port.

### The bucket is what clients see

- A directory listing is a listing of keys, an upload becomes an object, and a download reads one back.
- Two servers on the same bucket show the same files, as does anything put there through ESM or an SDK.
- Local spool files exist only while a transfer is in flight.
- Uploaded objects get the attributes `transferServer` and `transferUser`.

### Home directories

- `--home-dir` is the key prefix each session is rooted at. `{user}` stands for the login name. The default is
  `{user}`, so each client sees only its own files and every upload's key starts with the user name.
- `--home-dir ""` roots everyone at the bucket root: one shared key space where every client sees and can overwrite
  every other's files.
- `--directories` lists folders every session should find under its home. Missing ones are created at login.

### Who may log in, and what they may do

Logging in and permission are separate:

1. **Admission**: a client may log in if the server lists it in `--users` or it belongs to one of `--groups`.
2. **Authorization**: each command is checked against the roles granted to the user. It is deny-by-default, so a newly
   listed user can log in and do nothing until a role reaches them.

| Permission | FTP | SFTP |
|---|---|---|
| `ets:list-directory` | LIST, NLST, CWD, CDUP, SIZE, MDTM | OPENDIR, STAT, LSTAT |
| `ets:get-file` | RETR | OPEN for reading |
| `ets:put-file` | STOR | OPEN for writing, SETSTAT, FSETSTAT |
| `ets:rename-file` | (none: no RNFR/RNTO) | RENAME |
| `ets:delete-file` | DELE | REMOVE |
| `ets:create-directory` | MKD, XMKD | MKDIR |
| `ets:delete-directory` | RMD, XRMD | RMDIR |

The server calls ESM with the client's own token, so the client also needs the matching ESM permissions. The built-in
`transfer` role holds all seven `ets:` permissions plus `esm:list-objects`, `esm:get-object`, `esm:put-object` and
`esm:delete-object`. The built-in `reader` role covers listing and downloading, and `operator` covers everything except
the deletes.

A refused command gets a bare "permission denied" (FTP `550`, SFTP `SSH_FX_PERMISSION_DENIED`). The reason goes to the
server process's log.

## Common tasks

### Create and start an SFTP server

The bucket must exist. The server is created stopped.

```bash
euclid-cli esm create-bucket --name dropbox
euclid-cli ets create-server --server-id incoming --protocol SFTP --port 2222 \
    --bucket dropbox --groups suppliers \
    --directories incoming,feedback
euclid-cli ets start-server --server-id incoming
euclid-cli ets list-servers
```

### Create an FTP server

`--pasv-min` and `--pasv-max` set the passive data port range (6000 to 6100 by default).

```bash
euclid-cli ets create-server --server-id ftp1 --protocol FTP --port 2121 \
    --bucket dropbox --users alice,bob --pasv-min 6000 --pasv-max 6100
euclid-cli ets start-server --server-id ftp1
```

### Grant clients access

Grant the role to the same group the server admits, so onboarding a client is one step.

```bash
euclid-cli eam grant-role --role transfer \
    --principal ern:eam:eu-central-1:000000000000:userGroup:suppliers \
    --namespace production
```

To limit a grant to one server and its bucket, name both ERNs. `get-server` prints the server's ERN and the `bucketErn`
it fronts.

```bash
euclid-cli eam grant-role --role transfer \
    --principal ern:eam:eu-central-1:000000000000:user:acme \
    --namespace production \
    --resource <transfer server ERN> \
    --resource ern:esm:eu-central-1:000000000000:production:bucket:dropbox
```

### Change a running server

Only the options you give change. A running server is restarted to pick them up, which disconnects its clients.
`--users` and `--groups` replace the current list.

```bash
euclid-cli ets update-server --server-id incoming --users alice,bob,carol
euclid-cli ets update-server --server-id incoming --home-dir "suppliers/{user}"
```

### Find out why a server will not start

Run the process in the foreground with the server's ID.

```bash
euclid-cli ets get-server --server-id incoming
euclid-sftp --transfer-server incoming --loglevel debug
```

## Command reference

| Command | Purpose |
|---|---|
| `create-server` | Define a new FTP or SFTP server for a bucket; created stopped |
| `update-server` | Change a server's settings; restarts it if running |
| `list-servers` | List servers with desired and observed state |
| `get-server` | Show one server's full definition |
| `delete-server` | Delete a definition, stopping the server if it runs |
| `start-server` | Mark a server as one that should run |
| `stop-server` | Mark a server as one that should not run, keeping its definition |

The server processes have their own pages: `euclid-ftp(8)` and `euclid-sftp(8)`.

## Configuration

Keys under `euclid.modules.ets` in `euclid.json`. Defaults are the values in the shipped configuration. Everything
that distinguishes one server from another (address, port, bucket, users, host key, passive ports) lives in its
definition, not here.

| Key | Default | Purpose |
|---|---|---|
| `active` | `true` | Whether the manager starts the module |
| `dependencies` | `["emd"]` | Modules started before this one |
| `socketPath` | `/var/run/euclid/euclid-ets.sock` | Unix socket the gateway reaches the module on |
| `executable` | `/usr/local/euclid/bin/euclid-ets` | Module binary |
| `minInstances` / `maxInstances` | `1` / `1` | Instance range |
| `threads` | `2` | Request threads per instance |
| `ftp-executable` | `/usr/local/euclid/bin/euclid-ftp` | Binary spawned for FTP servers |
| `sftp-executable` | `/usr/local/euclid/bin/euclid-sftp` | Binary spawned for SFTP servers |
| `socket-dir` | `/var/run/euclid` | Directory for each server process's control socket |
| `data-dir` | `/usr/local/euclid/data/ets` | Spool directory for files in flight |
| `host-key` | `/usr/local/euclid/etc/ssh_host_key` | SFTP host key used when a definition names none |
| `inline-max` | `67108864` | Objects up to this size (64 MiB) go to ESM in one request; larger ones in parts |
| `part-size` | `8388608` | Bytes per part for larger objects (8 MiB) |

The FTP server also reads `euclid.modules.ets.advertised-address`: the address given to clients in the PASV response,
for a host behind NAT. Empty means the address the control connection arrived on.

ETS needs [ESM](ESM-Storage) for storage and [EAM](EAM-Identity) for logins and grants.

## Notes and limitations

- All `ets` commands require administrator privileges.
- The protocol cannot be changed after creation. Delete the server and create it again.
- A port already used by another transfer server is refused at creation.
- Deleting or stopping a server never touches the bucket. Deleting it cannot be undone.
- An SFTP host key is generated as ed25519 on first start if the file does not exist, and never overwritten. Keep the
  file across reinstalls, or clients that pinned the old key will refuse to connect.
- Changing `--home-dir` or `--bucket` moves no objects. Use `esm move-object` if the old contents should follow.
- Any client holding `transfer` can also reach those four ESM actions through an SDK, not only through FTP. Scope the
  grant to bound it.
- There is no path-based permission. `--home-dir` is the only path boundary.
- FTP has no rename command on these servers.

## See also

- [Home](Home)
- [ESM: Storage](ESM-Storage): the bucket behind every server
- [EAM: Identity](EAM-Identity): users, groups and role grants
- [EES: Events](EES-Events): react to uploaded files (`esm.object.created`)
- Man pages: [euclid-cli-ets(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-ets.1),
  [euclid-ftp(8)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-ftp.8),
  [euclid-sftp(8)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-sftp.8)

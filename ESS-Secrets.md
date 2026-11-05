# ESS: Secrets

ESS stores the passwords, connection strings and tokens that the things euclid runs need in order to reach anything
else. Without it those end up in a configuration file, an environment variable or a deployment script, where everyone
who can read the host can read them and rotating one means a release. In ESS a secret is written once, read by name,
and rotated in place while the things using it keep running.

Use it for any credential an application or a script needs at run time.

**Familiar as:** Secrets Manager. **Binary:** `euclid-ess`.

## Concepts

- A **secret** has a name, a value, an optional description, tags, a version and dates. The name is unique within your
  account and namespace. Its ERN is `ern:ess:<region>:<account>:<namespace>:secret:<name>`.
- **Only the value is secret.** The name, description, tags and dates are readable by anyone who may list secrets.
  Never put any part of a value in a description.
- **Encryption.** Every value is encrypted under an [EKM](EKM-Key-Management) key before it is stored, and decrypted
  only by `get-secret`. A database dump or a backup alone is worth nothing without the key.
- **The namespace key.** Without `--key`, a secret is encrypted under the namespace's own secrets key. ESS creates it
  the first time it needs one: `ess` for an unscoped namespace, `ess-<namespace>` otherwise. It is an ordinary EKM key
  and appears in `ekm list-keys`. It is the thing to guard.
- **Each secret records its key.** Re-keying one secret leaves all others alone, and an old value is always read back
  with the key it was written under.
- **Rotation.** Setting a new value moves the version on. The previous value is gone; there is no history.
- **Who can read what.** An application deployed with particular secrets reaches exactly those and no others, and a
  listing shows it only those. See [EAP: Applications](EAP-Applications) and the
  [application manifest](https://github.com/jensvogt/euclid/blob/main/docs/application-manifest.md) (`uses.secrets`).
- **Events.** A create publishes `ess.secret.created`, a rotation `ess.secret.rotated`, and a delete
  `ess.secret.deleted`. They carry the name and version, never the value. An application subscribed through
  [EES](EES-Events) can reload a password when it changes.

## Common tasks

### Store a secret without it reaching the shell history

`--value` is visible in the process list and stays in your shell history. Prefer `--value-stdin` or `--value-file`. One
trailing newline is removed from a file or standard input.

```bash
openssl rand -base64 24 | euclid-cli ess create-secret --name db-password --value-stdin \
    --description "production postgres"

euclid-cli ess create-secret --name api-token --value-file ./token.txt
```

### Read a secret in a script

`--raw` prints the value alone, with no JSON and no trailing newline. Without it you also get the metadata: the version,
when it was last rotated, and the `encryptionKeyErn`.

```bash
export PGPASSWORD=$(euclid-cli ess get-secret -n db-password --raw)

euclid-cli ess get-secret --name db-password
```

### Rotate a secret

Only what you name changes, so a rotation does not touch the description.

```bash
openssl rand -base64 24 | euclid-cli ess update-secret --name db-password --value-stdin
```

Decide the order yourself. Updating euclid before the database leaves a window where the stored password does not work
yet. Updating it after leaves a window where the old one no longer works.

### Move a secret to another key

Naming `--key` re-encrypts the secret without changing its value or version. Use it to move secrets off a key you are
retiring, then revoke that key.

```bash
euclid-cli ess update-secret --name db-password \
    --key ern:ekm:eu-central-1:000000000000:key:9a0e...

euclid-cli ekm revoke-key --key ern:ekm:eu-central-1:000000000000:key:3f1c2b7a-...
```

### Find stale secrets, and check for one in a script

Sorting by `rotated` puts the secrets nobody has changed for longest first. `exists-secret` answers with its exit status:
0 yes, 1 no, 2 could not tell.

```bash
euclid-cli ess list-secrets --sort-column rotated --page-size 50

euclid-cli ess exists-secret --name db-password > /dev/null || \
    openssl rand -base64 24 | euclid-cli ess create-secret --name db-password --value-stdin
```

## Command reference

| Command | Purpose |
|---|---|
| `create-secret` | Store a new secret, encrypted. Refused if the name exists. |
| `get-secret` | Read a secret's value. The only action that decrypts one. |
| `exists-secret` | Answer whether a secret exists as an exit code: 0 yes, 1 no, 2 could not tell. |
| `list-secrets` | List secrets with descriptions, versions, keys and ages, never values. |
| `update-secret` | Rotate a secret, change its description, or move it to another key. |
| `delete-secret` | Delete a secret and its value, immediately. |

## Configuration

ESS has no module-specific settings. Keys under `euclid.modules.ess`, the same in the Linux and Docker configs:

| Key | Shipped value | Purpose |
|---|---|---|
| `active` | `true` | Whether the manager starts the module. |
| `dependencies` | `["emd"]` | Modules that must be up first. `emd` only matters when it is the database backend. |
| `socketPath` | `/var/run/euclid/euclid-ess.sock` | Unix socket the module listens on. |
| `executable` | `/usr/local/euclid/bin/euclid-ess` | Binary the manager starts. |
| `minInstances` / `maxInstances` | `1` / `4` | Size of the process pool. |
| `threads` | `8` | Worker threads per instance. |

ESS uses EKM's keys. It reads them from the shared key store rather than through the `ekm` process.

## Notes and limitations

- **`create-secret` never overwrites.** A name that exists is refused. Use `update-secret` to replace a value.
- **`delete-secret` has no grace period.** Whatever uses the secret fails on its next read. Compare `ekm delete-key`,
  which waits.
- **No value history.** A rotation discards the previous value.
- No response carries a value except `get-secret`. `list-secrets` and the answers to create and rotate never include
  one.
- **Every read is logged by the server**: who read what, and when. The value is never part of a log line.
- `exists-secret` needs `ess:list-secrets`, not `ess:get-secret`, so it never decrypts anything. An application principal
  that holds only `ess:get-secret` for its own secrets cannot use it.
- The built-in `application` role holds `ess:get-secret` but not `ess:list-secrets`, `create-secret`, `update-secret` or
  `delete-secret`. An application can read its credentials but not rotate them.
- An application deployed without a `uses.secrets` list in its manifest can read every secret in its namespace.
  Declare the secrets it needs.
- If the namespace key is revoked or scheduled for deletion, storing a value without `--key` is refused. Name another
  key with `--key`.

## See also

- [Home](Home)
- [EKM: Key Management](EKM-Key-Management), [EAP: Applications](EAP-Applications), [EES: Events](EES-Events),
  [EAM: Identity](EAM-Identity)
- Man page: https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-ess.1

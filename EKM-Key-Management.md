# EKM: Key Management

EKM holds cryptographic keys and uses them for you. You create a key, then encrypt and decrypt data with it; the key
material itself never leaves the module. ESS encrypts every secret under an EKM key, and an encrypted bucket or secret
records the ERN of the key it was written with.

EKM also stores the X.509 certificates euclid terminates TLS with. An API gateway listener configured with
`"protocol": "https"` serves an EKM certificate by name.

**Familiar as:** KMS. **Binary:** `euclid-ekm`.

## Concepts

### Keys

- A key has an algorithm (`aes` or `aes-gcm`), a length (128 or 256 bits, default 128), a status, a description and
  tags.
- A key is identified by a **generated ID**. It is returned in the `name` field of `create-key`. Its ERN has the form
  `ern:ekm:<region>:<account>:key:<id>`. `list-keys` prints both.
- The ID says nothing about what the key protects, so give each key a `--description`. That is what tells you later
  whether a key can go.
- Status values:

| Status | Encrypt | Decrypt | How it gets there |
|---|---|---|---|
| `AVAILABLE` | yes | yes | `create-key` |
| `REVOKED` | no (HTTP 403) | yes | `revoke-key`. Permanent; there is no unrevoke. |
| `PENDING_DELETION` | no (HTTP 403) | yes, until the deletion date | `delete-key`. A background sweep removes the key after the grace period. |

- `get-key`, `list-keys` and `exists-key` report a key's description. No action returns key material.

### Certificates

- A certificate is stored under a name, in your account and namespace, together with its private key.
- You either import one somebody issued (`import-certificate`), or generate a self-signed one (`create-certificate`).
- An HTTPS listener whose certificate does not exist yet generates a self-signed one under that name by itself.
  `list-certificates` marks those as generated.
- `get-certificate` returns the PEM, because it is public. The private key is never returned.

### Raw byte actions

`encrypt` and `decrypt` send and receive raw bytes rather than JSON. The key ID travels in a header. Input comes from a
file or standard input, and output goes to a file or standard output, both in binary mode.

## Common tasks

### Create a key and look at it

```bash
euclid-cli ekm create-key --algorithm aes-gcm --length 256 \
    --description "Order archive in bucket orders-2026"

euclid-cli ekm list-keys
euclid-cli ekm get-key --key <name-or-ern>
```

### Encrypt and decrypt a file

Use the ID from the `name` field of `create-key`. Decryption needs the same key.

```bash
euclid-cli ekm encrypt --key-id 3f1c2b7a-... --input plain.txt --output plain.enc
euclid-cli ekm decrypt --key-id 3f1c2b7a-... --input plain.enc --output plain.txt

# Or through a pipe
tar cz ./reports | euclid-cli ekm encrypt --key-id 3f1c2b7a-... > reports.tgz.enc
```

### Check for a key in a script

`exists-key` answers with its exit status: 0 yes, 1 no, 2 could not tell (for example an expired session or a refused
permission).

```bash
if euclid-cli ekm exists-key --key 3f1c2b7a-... > /dev/null; then
    echo "key is there"
fi
```

### Retire a key

Revoke it first to block new encryption, move what depends on it, then schedule the deletion. Record why in the
description. `revoke-key` and `set-key-description` take the key's ERN.

```bash
euclid-cli ekm set-key-description \
    --key ern:ekm:eu-central-1:000000000000:key:3f1c2b7a-... \
    --description "Retired 2026-11: secrets moved to key 9a0e..."

euclid-cli ekm revoke-key --key ern:ekm:eu-central-1:000000000000:key:3f1c2b7a-...

euclid-cli ekm delete-key --key-id 3f1c2b7a-... --pending-window-days 30
```

### Serve HTTPS with a real certificate

Import under the name the listener's `certificate` setting uses. The private key file must be unencrypted PEM. The
certificate file may hold a chain, leaf first. The listener picks up the new certificate when it next starts.

```bash
euclid-cli ekm import-certificate --name api-prod \
    --certificate fullchain.pem --key privkey.pem \
    --description "api.example.com, renewed 2026-11"

euclid-cli ekm list-certificates --sort-column notAfter
```

### Generate a self-signed certificate

Give every host name and address callers will dial. A value that parses as an IP address is stored as one.

```bash
euclid-cli ekm create-certificate --name api-dev \
    --common-name api.dev.local --alt-name 127.0.0.1 --alt-name api \
    --valid-days 365 --key-bits 2048

euclid-cli ekm get-certificate --name api-dev     # includes the PEM for a client's trust store
```

## Command reference

| Command | Purpose |
|---|---|
| `create-key` | Create a key with an algorithm, a length and an optional description. |
| `list-keys` | List keys, paged and sorted. |
| `get-key` | Show one key's description, status and tags by name or ERN. Never the material. |
| `exists-key` | Answer whether a key exists as an exit code: 0 yes, 1 no, 2 could not tell. |
| `delete-key` | Schedule a key for deletion after a grace period (default 7 days). |
| `revoke-key` | Block a key from encrypting, permanently. Decryption keeps working. |
| `set-key-description` | Replace a key's description. |
| `encrypt` | Encrypt a file or standard input with a key. |
| `decrypt` | Decrypt a file or standard input with a key. |
| `import-certificate` | Store a certificate (or chain) and its private key under a name. |
| `create-certificate` | Generate and store a self-signed certificate. |
| `list-certificates` | List certificates with subject, fingerprint and expiry. |
| `get-certificate` | Show one certificate, including its PEM, never its private key. |
| `delete-certificate` | Delete a certificate and its private key, immediately. |

## Configuration

EKM has no module-specific settings. Keys under `euclid.modules.ekm`, the same in the Linux and Docker configs:

| Key | Shipped value | Purpose |
|---|---|---|
| `active` | `true` | Whether the manager starts the module. |
| `dependencies` | `["emd"]` | Modules that must be up first. `emd` only matters when it is the database backend. |
| `socketPath` | `/var/run/euclid/euclid-ekm.sock` | Unix socket the module listens on. |
| `executable` | `/usr/local/euclid/bin/euclid-ekm` | Binary the manager starts. |
| `minInstances` / `maxInstances` | `1` / `4` | Size of the process pool. |
| `threads` | `8` | Worker threads per instance. |

Related settings elsewhere: `euclid.modules.eag.certificate` and `euclid.modules.eag.listeners` name the EKM
certificate an HTTPS listener serves.

## Notes and limitations

- **Deletion cannot be undone.** Once the grace period of `delete-key` ends, an hourly sweep removes the key and its
  material. Anything still encrypted under it is lost. Calling `delete-key` again on the same key replaces the deletion
  date.
- `revoke-key` is refused on a key that is already `PENDING_DELETION`, so the status keeps showing the scheduled
  deletion.
- **Options name keys three different ways.** `encrypt`, `decrypt` and `delete-key` take `--key-id` (the generated
  ID). `revoke-key` and `set-key-description` take `--key` with an ERN. `get-key` takes `--key` with a name or an ERN,
  and `exists-key` takes `--key` with a name.
- A bare name resolves in your session's account and namespace. Use the full ERN to reach a key in another namespace,
  for example the `encryptionKeyErn` that `ess get-secret` prints.
- `exists-key` needs `ekm:get-key`. A caller without it gets exit status 2, not a wrong answer. It does not tell a
  revoked key from an available one.
- `delete-certificate` acts at once, with no grace period. A listener already serving the certificate keeps its loaded
  copy until restart, then generates a new self-signed one.
- `import-certificate` checks that the private key matches the certificate before storing either. Encrypted private
  keys are not accepted.
- ESS creates its own per-namespace keys (`ess` and `ess-<namespace>`). They show up in `list-keys`; see
  [ESS: Secrets](ESS-Secrets).

## See also

- [Home](Home)
- [ESS: Secrets](ESS-Secrets), [ESM: Storage](ESM-Storage), [EAG: API Gateway](EAG-API-Gateway),
  [EAM: Identity](EAM-Identity)
- Man page: https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-ekm.1

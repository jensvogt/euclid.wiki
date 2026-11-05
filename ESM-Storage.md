# ESM: Storage

ESM stores files as objects in buckets. You upload a file under a key, list keys by prefix, download it again, and
attach your own attributes to it. Large files go up and down in parts automatically. Buckets can encrypt what they
store, archive objects nobody uses, and notify queues, topics or event subscribers when objects change.

Other euclid modules build on ESM. EAP deploys applications from a bucket, and ETS transfer servers store every FTP and
SFTP upload as an object.

**Familiar as:** S3. **Binary:** `euclid-esm`.

## Concepts

### Buckets, objects and names

- A bucket belongs to an account and a namespace. Its ERN has the form
  `ern:esm:<region>:<account>:<namespace>:bucket:<name>`.
- An object is a key in a bucket. Its ERN names both the bucket and the key, so moving or renaming an object gives it a
  new ERN.
- Wherever a command takes `--bucket`, you can give the bare name or the full ERN. A bare name resolves in your current
  session's account and namespace. Commands that take an object `--ern` need the full object ERN.

### Keys and directories

- A key is a path only by convention. Listings treat the part up to a slash as a directory.
- A directory is a zero-byte object whose key ends in a slash, which lets an empty directory exist. Counts and listings
  leave these markers out by default.

### How objects are stored

- Each object's bytes live in a file named after a generated UUID, fanned out over two directory levels
  (`<data-dir>/objects/96/71/96719be3-...`). The database records which key the file belongs to.
- Because of that, a move or rename only changes a database row and costs the same at any size. A copy reads and writes
  the bytes.
- With `euclid.modules.esm.storage-dirs` set, new objects are spread round-robin over those directories, typically one
  per filesystem. A filesystem with less than `storage-min-free-mb` free after the write is skipped.
- ESM forces each file to disk before it records the object. `verify-objects` finds objects left broken by crashes
  before that was the case.

### Uploads and downloads

- `upload-file` sends a file below `--part-size` in one request, and a larger one as a multipart upload with
  `--concurrency` parts in parallel. `download-file` works the same way in reverse.
- Part size and concurrency default to 5 MiB and 4. The CLI reads `euclid.modules.esm.part-size` and
  `euclid.modules.esm.concurrency` from its `--config` file if they are set.
- A re-upload to an existing key leaves the previous version readable until the new one completes.

### Attributes and system attributes

- **Attributes** belong to you. They are typed (`int`, `long`, `double`, `float`, `bool`, `string`, `binary`) and mean
  nothing to euclid. Transfer servers set `transferServer` and `transferUser` on what they upload.
- **System attributes** are euclid's envelope, set on upload with an `x-euclid-system-attributes` header. They are not
  listed with your attributes. The one euclid acts on is `priority`, which is passed on to the queue message a bucket
  notification becomes. They survive copy, move and multipart upload.

### Notifications

There are two separate mechanisms:

- **Bucket subscriptions** (`subscribe`) deliver an object-created notification into an EQS queue (type `SQS`) or an
  ENS topic (type `SNS`). The message body is JSON with `eventType`, `bucketErn`, `key`, `ern`, `size`, `contentType`
  and `md5Sum`.
- **EES events**: every change publishes `esm.object.created`, `esm.object.updated` or `esm.object.deleted`, which you
  consume through [EES](EES-Events).

The priority of a notification message is decided in this order, most specific last: the queue's default, the bucket's
priority (`set-bucket-priority`), the object's `priority` system attribute, and a priority the message already carries
from a topic hop.

`stop-bucket` holds a bucket's events in EES. They are still made, but not delivered and not expired until
`start-bucket` releases them, oldest first. The objects themselves work as normal.

### Encryption at rest

`enable-encryption` encrypts objects written from then on with an EKM key, either one you name or a new AES-256 key
created for the bucket. Clients see no difference. Each object records the key it was written under, so objects already
stored stay as they were and stay readable. Running it again with another key rotates the bucket.

### Lifecycle and archive

- An object is `STANDARD` (online) or `ARCHIVED` (offline). An archived object is still listed, sized and deletable,
  but reading, downloading, copying or moving it is refused with 409 until it is restored.
- Lifecycle rules archive objects under a prefix that have not been used (read, written, copied or moved) for a number
  of days. The longest matching prefix wins.
- Archives are ordinary Zip64 files, one per bucket and month, under `archive-dir`:
  `<archive-dir>/<account>/<namespace>/archive-<bucket>-MMYYYY.zip`. Any zip tool opens them.
- A restore keeps the object online for a grace period. If nobody reads it in that time, the sweep archives it again.

### Internal buckets

An internal bucket works like any other but is left out of `list-buckets` and the bucket count. The bucket EAP deploys
applications from is one. Internal means hidden, not protected: access is still decided by EAM grants.

## Common tasks

### Create a bucket and upload files

```bash
euclid-cli esm create-bucket --name reports
euclid-cli esm upload-file --bucket reports --key 2026/q3.csv --file ./q3.csv
euclid-cli esm upload-directory --bucket reports --dir ./archive --prefix archive/ --recursive
euclid-cli esm list-objects --bucket reports --prefix 2026/
```

### Download objects

```bash
euclid-cli esm download-file --bucket reports --key 2026/q3.csv --file ./q3.csv
euclid-cli esm download-bucket --bucket reports --dir ./out --prefix archive/ --recursive --zip ./archive.zip
```

### Notify a queue about new objects

```bash
euclid-cli eqs create-queue --name report-intake
euclid-cli esm subscribe \
    --source-ern ern:esm:eu-central-1:000000000000:development:bucket:reports \
    --target-ern ern:eqs:eu-central-1:000000000000:development:queue:report-intake
euclid-cli esm set-bucket-priority --bucket reports --priority HIGH
euclid-cli esm list-subscriptions --bucket reports
```

To re-announce objects that are already there (for example after a lost notification), use `touch-object`. Every
subscriber hears about every selected object again, so narrow the prefix.

```bash
euclid-cli esm touch-object --bucket reports --prefix 2026/
```

### Encrypt a bucket

```bash
euclid-cli esm enable-encryption --bucket reports            # creates a key for the bucket
euclid-cli esm enable-encryption --bucket reports --key <ekm-key-id>
```

### Archive objects nobody reads

```bash
euclid-cli esm set-bucket-lifecycle --bucket reports \
    --rule id=cold,after=90,restore=7 \
    --rule id=logs,prefix=logs/,after=14,restore=2
euclid-cli esm get-bucket-lifecycle --bucket reports

euclid-cli esm archive-object --bucket reports --key 2024/old.csv
euclid-cli esm restore-object --bucket reports --key 2024/old.csv --days 3
```

### Delete many objects or empty a bucket

`--async` answers at once with HTTP 202 and a `jobId`, and does the work in the background. Use it for anything large.

```bash
euclid-cli esm delete-objects --bucket reports --keys a.csv,b.csv
euclid-cli esm delete-objects --bucket reports --prefix tmp/ --async
euclid-cli esm purge-bucket --bucket reports --prefix test/ --async --no-notify
euclid-cli esm delete-bucket --bucket reports --async
```

### Check for broken objects

```bash
euclid-cli esm verify-objects --bucket reports
euclid-cli esm verify-objects --all-buckets
```

## Command reference

| Command | Purpose |
|---|---|
| `create-bucket` | Create a bucket, optionally internal or with a notification priority |
| `list-buckets` | List buckets by prefix, paged and sorted; `--include-internal` for administrators |
| `get-bucket` | Show one bucket's definition |
| `get-bucket-ern` | Resolve a bucket name to its ERN |
| `exists-bucket` | Exit 0/1/2 for exists / does not exist / could not tell |
| `get-bucket-size` | Show a bucket's total size in bytes |
| `get-object-count` | Show the stored object count (cheap, whole bucket, as of the last recount) |
| `count-objects` | Count objects exactly, optionally under a prefix |
| `delete-bucket` | Delete a bucket and every object in it |
| `rename-bucket` | Rename a bucket, rewriting its ERN, objects and subscriptions |
| `purge-bucket` | Remove all objects, or all under a prefix, keeping the bucket |
| `set-bucket-internal` | Hide a bucket from listings, or show it again |
| `set-bucket-priority` | Set the priority of the bucket's notification messages |
| `enable-encryption` | Encrypt new objects under an EKM key |
| `disable-encryption` | Stop encrypting new objects; stored objects stay encrypted |
| `stop-bucket` | Hold the bucket's events in EES |
| `start-bucket` | Release held events and stop holding new ones |
| `set-bucket-lifecycle` | Replace the bucket's archive rules |
| `get-bucket-lifecycle` | Show the bucket's archive rules |
| `delete-bucket-lifecycle` | Remove the rules; archived objects stay archived |
| `add-bucket-tag` | Add a tag, overwriting an existing key |
| `set-bucket-tag` | Change an existing tag; 404 if the key is missing |
| `delete-bucket-tag` | Remove a tag; 404 if the key is missing |
| `upload-file` | Upload a local file, multipart when large |
| `upload-directory` | Upload every file in a local directory |
| `download-file` | Download an object to a local file, multipart when large |
| `download-bucket` | Download a bucket's objects to a local directory, optionally zipped |
| `abort-upload` | Discard an unfinished multipart upload |
| `list-objects` | List a bucket's objects by prefix, paged and sorted |
| `get-object-size` | Show an object's size without downloading it |
| `copy-object` | Copy an object to another key or bucket, bytes and all |
| `move-object` | Move an object to another key or bucket without copying bytes |
| `rename-object` | Rename an object within its bucket |
| `delete-object` | Delete one object by ERN |
| `delete-objects` | Delete several objects by key list or prefix |
| `touch-object` | Re-send notifications for existing objects without changing them |
| `archive-object` | Archive one object now |
| `restore-object` | Bring an archived object back online for a grace period |
| `verify-objects` | Find objects whose file on disk does not match their record |
| `add-object-attribute` | Add a new attribute; refuses an existing name |
| `set-object-attribute` | Change an existing attribute; refuses a missing name |
| `list-object-attributes` | List an object's attributes and their types |
| `delete-object-attribute` | Remove one attribute |
| `subscribe` | Send object-created notifications to an EQS queue or ENS topic |
| `unsubscribe` | Delete a bucket subscription |
| `list-subscriptions` | List a bucket's subscriptions |

## Configuration

Keys under `euclid.modules.esm` in `euclid.json`. Defaults are the values in the shipped configuration.

| Key | Default | Purpose |
|---|---|---|
| `active` | `true` | Whether the manager starts the module |
| `dependencies` | `["emd"]` | Modules started before this one |
| `socketPath` | `/var/run/euclid/euclid-esm.sock` | Unix socket the gateway reaches the module on |
| `executable` | `/usr/local/euclid/bin/euclid-esm` | Module binary |
| `minInstances` / `maxInstances` | `1` / `10` | Range the autoscaler keeps the instance count in |
| `threads` | `64` | Request threads per instance |
| `data-dir` | `/usr/local/euclid/data/esm` | Where object files are stored when `storage-dirs` is empty |
| `storage-dirs` | `[]` | Directories new objects are spread over, typically one per filesystem |
| `storage-min-free-mb` | `1024` | Free space a storage directory must keep after a write, or it is skipped |
| `archive-dir` | `/usr/local/euclid/data/esm-archive` | Where archive zips are written; may be a cheaper disk |
| `restore-days` | `7` | Grace period for a restore when neither `--days` nor a rule says otherwise |
| `last-access-granularity` | `3600` | Seconds between two recorded accesses of one object (`lastAccessed`) |
| `lifecycle-sweep-period` | `3600` | Seconds between starts of a lifecycle pass |
| `lifecycle-sweep-budget` | `240` | Seconds one lifecycle run may work before pausing |
| `lifecycle-page-size` | `1000` | Objects the lifecycle sweep reads per page |

Also read by the module, but not in the shipped file:

| Key | Default | Purpose |
|---|---|---|
| `purge-page-size` | `1000` | Objects a background delete or purge removes per page |
| `purge-sweep-period` | `30` | Seconds between checks for an abandoned background removal |
| `purge-claim-stale-seconds` | `60` | How long a removal job may go without finishing a page before another instance takes it |
| `part-size` / `concurrency` | 5 MiB / `4` | Read by `euclid-cli` only, as defaults for uploads and downloads |

ESM uses [EKM](EKM-Key-Management) for bucket encryption keys, [EQS](EQS-Queues) and [ENS](ENS-Notifications) as
subscription targets, and [EES](EES-Events) for its object events.

## Notes and limitations

- `delete-bucket` and `purge-bucket` cannot be undone. Without `--async`, a large bucket outlasts the gateway timeout:
  the call fails while the removal carries on unseen.
- Background removals are durable jobs. If the instance doing one stops, another ESM instance picks it up.
- `purge-bucket` publishes one `esm.object.deleted` per object. `--no-notify` skips that; do not use it where a
  subscriber keeps an index of the bucket.
- `delete-objects` refuses `--keys` together with `--prefix`. With neither, it deletes every object in the bucket.
- `touch-object` is a replay. Every subscriber hears about every selected object again, so consumers must be
  idempotent.
- `disable-encryption` does not decrypt anything and does not touch the key. Deleting the EKM key with
  `ekm delete-key` makes every object written under it unrecoverable once the pending window expires.
- `rename-bucket` is refused while an ETS transfer server serves the bucket.
- Internal buckets cannot have lifecycle rules.
- `verify-objects` judges by size only. A file of the right length with wrong bytes is not detected. There is nothing
  to repair from: delete the object and have it sent again.
- `get-object-count` is a running total corrected by a periodic recount. Use `count-objects` when the number must be
  exact.

## See also

- [Home](Home)
- [EES: Events](EES-Events): consume object events per subscriber
- [EQS: Queues](EQS-Queues) and [ENS: Notifications](ENS-Notifications): targets of bucket subscriptions
- [EKM: Key Management](EKM-Key-Management): encryption keys
- [ETS: Transfer](ETS-Transfer): FTP and SFTP access to a bucket
- [EAP: Applications](EAP-Applications): deploys from the internal `apps` bucket
- Man page: [euclid-cli-esm(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-esm.1)

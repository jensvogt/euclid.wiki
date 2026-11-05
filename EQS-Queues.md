# EQS: Queues

EQS gives you message queues. A producer sends a message to a queue, and a consumer receives it, works on it and
deletes it. A message that is received but never deleted comes back after its visibility timeout, so a consumer that
crashes does not lose work. Use EQS when you want to hand work from one process to another and have it survive
restarts on either side.

Queues support delayed delivery, dead letter queues, three message priorities and long polling. ENS topics and ESM
buckets can deliver into a queue through a subscription.

**Familiar as:** SQS. **Binary:** `euclid-eqs`.

## Concepts

### Queues and names

- A queue belongs to an account and a namespace. Its ERN has the form
  `ern:eqs:<region>:<account>:<namespace>:queue:<name>`, for example
  `ern:eqs:eu-central-1:000000000000:development:queue:orders`.
- Wherever a command takes a queue, you can give its bare name or its full ERN. A bare name resolves in the account and
  namespace of your current session. Use the full ERN to reach a queue in another namespace.
- A queue has a visibility timeout (default 30 seconds), a retry limit (default 3), a maximum message size (default
  1 MiB), a delivery delay (default 0) and an optional dead letter queue.

### Messages

- A message has a body, optional typed attributes (`int`, `long`, `double`, `float`, `bool`, `string`, `binary`) and a
  priority: `LOW`, `MEDIUM` (the default) or `HIGH`.
- A message is identified by its message id. Each delivery also gets a receipt handle, which is valid only for that
  delivery.
- Messages are kept for `euclid.modules.eqs.retention-period` seconds (4 days in the shipped configuration).

### Receiving is a lease

- When you receive a message, it becomes invisible to other consumers for the visibility timeout. Delete it before the
  timeout runs out to acknowledge it. If you do not, it becomes available again and someone else receives it.
- When the timeout expires, the receipt handle is cleared. Deleting by an expired handle removes nothing and still
  succeeds, and the message is redelivered.
- A message received more often than the queue's retry limit moves to the dead letter queue, if the queue has one. If it
  has none, the message is dropped.

### Priority-weighted receive

A receive splits its `--maxCount` slots across the three priorities in proportion to
`euclid.modules.eqs.priority-weights` (HIGH:MEDIUM:LOW = 4:2:1 by default). Most of a batch is HIGH, fewer are MEDIUM and
fewest are LOW. Within a priority, older messages come first.

### Stopped queues

A stopped queue still accepts sends, but every receive is refused with HTTP 409. Messages pile up until you start the
queue again. Messages that were in flight when you stopped the queue can still be deleted.

## Common tasks

### Create a queue with a dead letter queue

Create the dead letter queue first, then name it on the main queue.

```bash
euclid-cli eqs create-queue --name orders-dlq
euclid-cli eqs create-queue --name orders --visibility 60 --max-retries 5 --dlq-name orders-dlq
euclid-cli eqs get-queue --queue orders
```

### Send and receive messages

`--body` and `--attributes` also accept `file://path` to read the value from a file. `--waitTime` long-polls for up to
that many seconds when the queue is empty.

```bash
euclid-cli eqs send-message --queue orders --body '{"orderId": 42}' --priority HIGH \
    --attributes '{"source": {"type": "string", "value": "web"}}'

euclid-cli eqs receive-messages --queue orders --maxCount 10 --waitTime 20

# Acknowledge with the receipt handle from the receive answer
euclid-cli eqs delete-message --receipt-handle <handle>
```

### Send a batch

A batch is written in one insert. A rejected message does not stop the others; the answer lists each rejection by its
position. The limit is `euclid.modules.eqs.max-batch-size` messages per call (100 by default).

```bash
euclid-cli eqs send-message-batch --queue orders --messages '[
  {"body": "first"},
  {"body": "second", "priority": "HIGH"}
]'
euclid-cli eqs send-message-batch --queue orders --messages file://batch.json
```

### Inspect a queue without consuming it

`list-messages` does not change status or visibility.

```bash
euclid-cli eqs get-message-count --queue orders
euclid-cli eqs list-messages --queue orders --page-size 20 --page-index 0
euclid-cli eqs get-message --message-id <id>
```

### Pause consumers for maintenance

```bash
euclid-cli eqs stop-queue --queue orders     # receives now fail with 409, sends still work
euclid-cli eqs get-message-count --queue orders
euclid-cli eqs start-queue --queue orders
```

### Redrive a dead letter queue

Fix the consumer first. Redriven messages start over with a receive count of zero.

```bash
euclid-cli eqs redrive-dlq --queue orders-dlq
# Several queues share the DLQ, or messages have no recorded origin:
euclid-cli eqs redrive-dlq --queue shared-dlq --target-queue orders
```

### Use a queue in a script

`exists-queue` answers with its exit code: 0 yes, 1 no, 2 could not tell (for example an expired session).

```bash
if euclid-cli eqs exists-queue --queue orders; then
    echo "queue is there"
fi
```

## Command reference

| Command | Purpose |
|---|---|
| `create-queue` | Create a queue, optionally with a dead letter queue, visibility timeout, retry limit, size limit and delay |
| `list-queues` | List queues, optionally by name prefix, paged and sorted |
| `get-queue` | Show one queue's definition and counters |
| `get-queue-ern` | Resolve a queue name to its ERN |
| `exists-queue` | Exit 0/1/2 for exists / does not exist / could not tell |
| `get-queue-metadata` | Show region, account, namespace, size and message counts |
| `delete-queue` | Delete a queue and all its messages |
| `purge-queue` | Delete all messages from one queue |
| `purge-all-queues` | Delete all messages from every queue in a region and account, optionally one namespace |
| `send-message` | Send one message with optional attributes and priority |
| `send-message-batch` | Send several messages to one queue in a single call |
| `receive-messages` | Receive up to N messages, weighted by priority, optionally long-polling |
| `delete-message` | Delete a message by receipt handle or by message id |
| `list-messages` | List a queue's messages without receiving them |
| `get-message` | Show one message by id |
| `get-message-metadata` | Show a message's status, priority, size, receive count and timestamps |
| `get-message-count` | Show a queue's counters (total, invisible, delayed) |
| `get-message-attribute` | Read one message attribute |
| `set-message-attribute` | Create or replace one message attribute |
| `set-message-visibility` | Change the visibility timeout of one received message (old name: `set-visibility`) |
| `set-queue-visibility` | Change a queue's default visibility timeout (0 to 43200 seconds) |
| `stop-queue` | Refuse receives while still accepting sends |
| `start-queue` | Allow receives on a stopped queue again |
| `redrive-dlq` | Move messages from a dead letter queue back to their source queue |
| `add-queue-tag` | Add a tag, overwriting an existing key |
| `set-queue-tag` | Change the value of an existing tag |
| `delete-queue-tag` | Remove a tag |

## Configuration

Keys under `euclid.modules.eqs` in `euclid.json`. Defaults are the values in the shipped configuration.

| Key | Default | Purpose |
|---|---|---|
| `active` | `true` | Whether the manager starts the module |
| `dependencies` | `["emd"]` | Modules started before this one |
| `socketPath` | `/var/run/euclid/euclid-eqs.sock` | Unix socket the gateway reaches the module on |
| `executable` | `/usr/local/euclid/bin/euclid-eqs` | Module binary |
| `minInstances` / `maxInstances` | `1` / `4` | Range the autoscaler keeps the instance count in |
| `threads` | `64` | Request threads per instance |
| `retention-period` | `345600` | Seconds a message is kept (4 days) |
| `max-batch-size` | `100` | Most messages accepted by one `send-message-batch` |
| `priority-weights` | `{"high": 4, "medium": 2, "low": 1}` | HIGH:MEDIUM:LOW share of each receive |

EQS stores its data through the configured database backend (`euclid.database.backend`). ENS topics and ESM buckets
deliver into EQS queues through their subscriptions.

## Notes and limitations

- A long-polling receive holds one of the module's request threads for its wait. When nearly all threads are already
  waiting, further receives return at once instead of waiting.
- A stopped queue refuses receives with an error on purpose. Expect consumer logs to show errors while it is stopped.
- `set-queue-visibility` changes the default for future receives only. Messages already in flight keep their timeout.
- `delete-message` exits 0 even when nothing matched. Use `get-message` to find out whether a message exists.
- `delete-message --message-id` removes a message even if it was never received. It is meant for operators removing a
  poison message, not for consumers.
- `redrive-dlq` refuses a queue that no other queue names as its dead letter queue.
- If the server answers 401, the stored credentials are kept. Run `euclid-cli eam login` again.

## See also

- [Home](Home)
- [ENS: Notifications](ENS-Notifications): topics that fan out into queues
- [ESM: Storage](ESM-Storage): bucket notifications into queues
- [EES: Events](EES-Events): per-subscriber event delivery without a queue
- [EAM: Identity](EAM-Identity): login, namespaces and grants
- Man page: [euclid-cli-eqs(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-eqs.1)

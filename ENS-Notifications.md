# ENS: Notifications

ENS gives you publish/subscribe topics. You publish a message to a topic once, and ENS delivers a copy to every EQS queue
subscribed to it. Use ENS when several consumers each need their own copy of the same message, or when the publisher
should not know who is listening.

A topic is not consumed like a queue. Publishing fans the message out at once, and the topic keeps a record of what was
published for its retention period. You can replay that record to subscribers later.

**Familiar as:** SNS. **Binary:** `euclid-ens`.

## Concepts

### Topics and names

- A topic belongs to an account and a namespace. Its ERN has the form
  `ern:ens:<region>:<account>:<namespace>:topic:<name>`, for example
  `ern:ens:eu-central-1:000000000000:development:topic:order-events`.
- Wherever a command takes `--topic`, you can give the bare name or the full ERN. A bare name resolves in your current
  session's account and namespace.
- A topic has a maximum message size. `create-topic` sets it to 1 MiB unless you say otherwise. A larger publish is
  refused with HTTP 400. Only the body is measured, not the attributes.

### Subscriptions

- A subscription connects a topic to a target. Only type `SQS` is supported: the target is an EQS queue.
- Each published message becomes a new message on every subscribed queue, with the same body and attributes. Delivery
  is asynchronous, through the internal event bus.
- Subscribing the same topic, type and target again returns the existing subscription.
- A subscription has its own ERN, which you need to unsubscribe.

### Retention

- A published message is kept for `euclid.modules.ens.retention-period` seconds (14 days in the shipped configuration).
- A topic can have its own period. `0` means "follow the installation setting". `-1` (or `forever`) keeps every message
  with no expiry, and the topic grows without limit.
- A changed period applies to messages published afterwards. Messages already stored keep their expiry.
- With delete-after-delivery on, a topic deletes each message as soon as every subscription has it. That message can
  then no longer be resent.

### Holding delivery

A stopped topic still accepts and stores publishes but does not hand them to subscribers. Starting it delivers what it
held, oldest first. A topic's status is `RUNNING` or `STOPPED`. Held messages still expire on the normal schedule, so a
topic left stopped longer than its retention period loses what it held.

## Common tasks

### Create a topic and fan out to queues

`subscribe` takes ERNs. Resolve them with `get-topic-ern` and `eqs get-queue-ern`.

```bash
euclid-cli ens create-topic --name order-events --max-length 65536
euclid-cli eqs create-queue --name billing
euclid-cli eqs create-queue --name shipping

euclid-cli ens get-topic-ern --name order-events
euclid-cli eqs get-queue-ern --name billing

euclid-cli ens subscribe \
    --source-ern ern:ens:eu-central-1:000000000000:development:topic:order-events \
    --target-ern ern:eqs:eu-central-1:000000000000:development:queue:billing
euclid-cli ens list-subscriptions --topic order-events
```

### Publish a message

`--body` and `--attributes` accept `file://path`.

```bash
euclid-cli ens publish-message --topic order-events \
    --body '{"orderId": "42", "status": "shipped"}' \
    --attributes '{"source": {"type": "string", "value": "shop"}}'
```

### Hold delivery while a subscriber is redeployed

Stopping the topic keeps what arrives. Unsubscribing would lose it.

```bash
euclid-cli ens stop-topic --topic order-events
euclid-cli ens get-topic-metadata --topic order-events    # shows status and held
euclid-cli ens start-topic --topic order-events
```

### Replay messages to subscribers

A resend goes to every subscriber, not only the one that missed something. Subscribers must be idempotent.

```bash
euclid-cli ens list-messages --topic order-events --page-size 20
euclid-cli ens resend-messages --topic order-events --message-id <id>
euclid-cli ens resend-messages --topic order-events --async     # large topics
```

### Tune retention and size

Durations take `s`, `m`, `h` or `d`. Sizes take binary units `b`, `k`, `m` or `g`.

```bash
euclid-cli ens set-topic-retention --topic order-events --retention-period 36h
euclid-cli ens set-topic-max-message-length --topic order-events --max-length 2M
euclid-cli ens set-topic-delete-after-delivery --topic order-events --enabled true
```

## Command reference

| Command | Purpose |
|---|---|
| `create-topic` | Create a topic with a name and maximum message length |
| `list-topics` | List topics, optionally by name prefix, paged and sorted |
| `get-topic` | Show one topic's definition and counters |
| `get-topic-ern` | Resolve a topic name to its ERN |
| `exists-topic` | Exit 0/1/2 for exists / does not exist / could not tell |
| `get-topic-metadata` | Show region, account, owner, namespace, size, counts, status and held messages |
| `publish-message` | Publish a message with optional attributes |
| `list-messages` | List a topic's messages without changing them |
| `get-message` | Show one message by id |
| `resend-messages` | Deliver stored messages to every subscriber again |
| `get-message-count` | Show a topic's counters (available, send, resend) |
| `get-message-attribute` | Read one message attribute |
| `set-message-attribute` | Create or replace one message attribute |
| `subscribe` | Subscribe an EQS queue to a topic |
| `unsubscribe` | Delete a subscription by its ERN |
| `list-subscriptions` | List a topic's subscriptions |
| `stop-topic` | Hold delivery; publishes are still accepted |
| `start-topic` | Resume delivery and hand over held messages |
| `set-topic-retention` | Set how long a topic keeps published messages |
| `set-topic-max-message-length` | Set the largest message a topic accepts |
| `set-topic-delete-after-delivery` | Delete each message once every subscription has it |
| `add-topic-tag` | Add a tag to a topic |
| `set-topic-tag` | Change the value of an existing tag |
| `delete-topic-tag` | Remove a tag |
| `purge-topic` | Delete all messages from one topic |
| `purge-all-topic` | Delete all messages from every topic in a region and account, optionally one namespace |
| `delete-topic` | Delete a topic |

## Configuration

Keys under `euclid.modules.ens` in `euclid.json`. Defaults are the values in the shipped configuration.

| Key | Default | Purpose |
|---|---|---|
| `active` | `true` | Whether the manager starts the module |
| `dependencies` | `["emd"]` | Modules started before this one |
| `socketPath` | `/var/run/euclid/euclid-ens.sock` | Unix socket the gateway reaches the module on |
| `executable` | `/usr/local/euclid/bin/euclid-ens` | Module binary |
| `minInstances` / `maxInstances` | `1` / `4` | Range the autoscaler keeps the instance count in |
| `threads` | `64` | Request threads per instance |
| `retention-period` | `1209600` | Seconds a published message is kept (14 days); `-1` keeps messages forever |

ENS needs [EQS](EQS-Queues) for delivery, since every subscription targets a queue. ESM buckets can publish their object
notifications into a topic (subscription type `SNS`).

## Notes and limitations

- Any authenticated user may create, publish to, tag, purge and delete topics. No administrator role is required by the
  module itself.
- Only EQS queues can be subscription targets.
- `resend-messages` skips held messages and refuses a stopped topic. Use `start-topic` to release held messages.
- `--async` cannot be combined with `--message-id` on `resend-messages`.
- Lowering the maximum message length or the retention period does not touch messages already stored. Use
  `purge-topic` to empty a topic.
- Messages published before retention existed have no expiry and are not removed automatically.
- The man pages for the three tag commands still say they are not wired to a server handler. The module source does
  handle `add-topic-tag`, `set-topic-tag` and `delete-topic-tag`.

## See also

- [Home](Home)
- [EQS: Queues](EQS-Queues): the targets of every subscription
- [ESM: Storage](ESM-Storage): bucket notifications published to a topic
- [EES: Events](EES-Events): per-subscriber event delivery
- Man page: [euclid-cli-ens(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-ens.1)

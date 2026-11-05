# EES: Events

EES lets something outside euclid receive the events that euclid's modules publish. An application, an SDK or a shell
script can then react to a change, such as a new object in a bucket, instead of polling for it.

You subscribe under a name. Events for that name are stored until you claim and acknowledge them, so a consumer that is
down does not miss anything. You do not need to create a queue for each consumer.

**Familiar as:** EventBridge. **Binary:** `euclid-ees`.

## Concepts

### Events

Events are named `producer.object.change`. The ones documented today come from ESM:

| Event | When |
|---|---|
| `esm.object.created` | An object appears at a key that held none |
| `esm.object.updated` | A key is re-uploaded, or an attribute changes |
| `esm.object.deleted` | An object is removed |

Every path that changes an object publishes one: upload, multipart completion, copy, move, rename, attribute change,
delete and purge (one event per removed object). A move is a `created` followed by a `deleted`.

ESM object events carry `bucketName`, `key`, `prefix` and `directory` so you can filter on them. `prefix` is the key up
to and including its last slash. `directory` is `true` for the zero-byte markers an FTP `MKD` leaves behind.

### Subscriptions

- A subscription is a name, one or more event types and an optional filter.
- The name is the identity of the consumer, not of a process:
  - Two consumers with different names each get their own copy of every event.
  - Two instances sharing a name share the work. A claim is atomic, so exactly one of them gets each event.
- A filter is a JSON object of payload fields that must match exactly. It is applied when the event is published, so a
  subscriber's backlog only holds what it asked for.
- Subscriptions are scoped to the caller's account. An event whose payload names another account is never stored for
  you.

### Delivery modes

- **durable** (default): every matching event is stored until it is acknowledged.
- **live**: nothing is stored. Events are pushed to connected websocket sessions and are then gone. A live subscriber
  with no session connected receives nothing.

### Claims

- `receive-events` takes a lease, it does not delete. Claimed events are invisible to other claimers until the
  visibility timeout runs out (300 seconds by default), then they come back.
- `ack-events` deletes claimed events. Acknowledge after the work is done.
- An event that is never claimed expires after seven days.

### Websocket push

A client holding a websocket to the gateway can attach to a subscription and be told as soon as something happens. A
`subscribe` frame takes the same names, filters and modes as the CLI:

```json
{"type":"subscribe","id":"1","name":"invoice-import","topic":"esm.object.created","filter":{"bucketName":"inbox"}}
{"type":"subscribe","id":"2","name":"invoice-import"}
{"type":"subscribe","id":"3","topic":"esm.object.created"}
```

The first creates the subscription and attaches. The second attaches to an existing subscription without changing it.
The third creates a live subscription for this connection only, and removes it when the connection ends.

A live session receives the event itself. A durable session receives only a notice that something is waiting, and then
claims it with `receive-events`. If a connection falls behind, pushed events are dropped and the client later gets
`{"type":"lag","dropped":N}`. For a durable subscription, call `receive-events` to catch up.

## Common tasks

### Subscribe to new objects in one bucket

```bash
euclid-cli ees subscribe-events --name invoice-import \
    --event-types esm.object.created \
    --filter '{"bucketName": "inbox", "directory": false}'
```

### Claim, process and acknowledge

`--wait-time` long-polls for up to that many seconds (the server caps it at 20).

```bash
euclid-cli ees receive-events --name invoice-import --max-events 10 --wait-time 20
# ... process the events ...
euclid-cli ees ack-events --name invoice-import --event-ids <id1>,<id2>
```

### Look at a backlog without consuming it

Use your own subscriber name. Claiming under an application's name takes the events away from it.

```bash
euclid-cli ees subscribe-events --name jens-debug --event-types esm.object.created,esm.object.deleted
euclid-cli ees receive-events --name jens-debug --max-events 50 --acknowledge
```

### Check for a stuck consumer

`waiting` is the number of events held for the name. `lastSeen` is when it last claimed anything.

```bash
euclid-cli ees list-subscriptions --name invoice-import
```

### Remove a subscription

Without `--event-type` the whole subscriber goes, with every event still waiting for it.

```bash
euclid-cli ees unsubscribe-events --name invoice-import --event-type esm.object.deleted
euclid-cli ees unsubscribe-events --name invoice-import
```

## Command reference

| Command | Purpose |
|---|---|
| `subscribe-events` | Register a subscription for a name, or change an existing one's filter or mode |
| `unsubscribe-events` | Remove a subscription and the events still waiting for it |
| `list-subscriptions` | Show a subscriber's event types, filters, waiting count and last claim |
| `receive-events` | Claim waiting events, optionally long-polling |
| `ack-events` | Acknowledge claimed events, which deletes them |

## Configuration

Keys under `euclid.modules.ees` in `euclid.json`. Defaults are the values in the shipped configuration.

| Key | Default | Purpose |
|---|---|---|
| `active` | `true` | Whether the manager starts the module |
| `dependencies` | `["emd"]` | Modules started before this one |
| `socketPath` | `/var/run/euclid/euclid-ees.sock` | Unix socket the gateway reaches the module on |
| `executable` | `/usr/local/euclid/bin/euclid-ees` | Module binary |
| `minInstances` / `maxInstances` | `1` / `2` | Range the autoscaler keeps the instance count in |
| `threads` | `8` | Request threads per instance |

Related settings outside the module:

| Key | Default | Purpose |
|---|---|---|
| `euclid.eventbus.notify-interval-ms` | `100` | Minimum gap between two "something is waiting" notices to one durable subscriber |
| `euclid.gateway.websocket.max-outbox-frames` | `256` | Frames a websocket connection may have queued before pushed events are dropped |
| `euclid.gateway.websocket.max-outbox-bytes` | `8388608` | Bytes a websocket connection may have queued before pushed events are dropped |

## Notes and limitations

- Subscribing again with the same name and event type replaces that subscription's filter and mode. It does not add a
  second one.
- Unsubscribing is not a pause. Events published while no subscription exists are not stored. To pause, stop receiving;
  the events wait.
- `ack-events` reports how many events it actually deleted. Acknowledging an event that is already gone is not an error.
- A burst of events becomes a few notices, not one per event. The first notice is always sent at once.
- When an ESM bucket is stopped with `esm stop-bucket`, its new events are still stored in EES but held, and released
  by `esm start-bucket`. See [ESM: Storage](ESM-Storage).
- The documented event types today are ESM object events only.

## See also

- [Home](Home)
- [ESM: Storage](ESM-Storage): the source of the object events
- [EQS: Queues](EQS-Queues) and [ENS: Notifications](ENS-Notifications): the queue-based alternative through bucket
  subscriptions
- Man page: [euclid-cli-ees(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-ees.1)

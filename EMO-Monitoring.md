# EMO: Monitoring

EMO keeps euclid's metrics: what every module, every application and every host reports about itself. It averages the
samples into one row per series every period (five minutes as shipped), rolls the rows up into hourly and daily tiers,
and expires each tier on its own schedule. On top of the rows it judges threshold alert rules and publishes each change
of state on the event bus.

Use it to find out which metrics exist, and to be told when one crosses a line: CPU on a host, a queue's backlog, free
disk.

**Familiar as:** CloudWatch. **Binary:** `euclid-emo`.

## Concepts

### Metrics, series and rows

- A **metric** is a name, such as `system-cpu-usage`, `module-backlog` or `disk-available`.
- A **series** is one metric with one set of labels, for example the CPU of one host or the backlog of one module.
- A metric is a `GAUGE` (averaged over a period) or a `RATE` (summed over it).
- Each **row** has three figures: `value` (the period's mean for a gauge, its sum for a rate), `min` and `max`.
- There is no list of metrics anywhere else. A metric exists because something pushed it, and its rows are the only
  record. `list-metrics` looks back 24 hours by default.
- Rows are kept in three tiers: raw five-minute rows for 7 days, hourly for 90 days, daily for 5 years.

EMO also collects some figures itself: host CPU and memory, database size, volume free space, per-module disk usage,
and the state of each module pool.

### Alert rules

An **alert rule** names a metric, optionally narrows it to series with matching labels, and sets a warning line, a
critical line, or both. Without labels, the rule judges every series of the metric separately, including series that
appear later.

Every period, as rows are written, each series a rule matches is in one of four states:

| State | Meaning |
|---|---|
| `OK` | Inside the lines. |
| `WARNING` | Past the warning line, not the critical one. |
| `CRITICAL` | Past the critical line. |
| `NO_DATA` | The series stopped arriving. Only for rules with `--no-data-after-periods`. |

- A state is entered only after `--for-periods` periods past its line, and left only after `--clear-periods` periods
  back inside. One spike is not an alert.
- "Past" is strict: a value equal to the line is inside.
- `--comparison above` (default) suits queue depth and latency; `below` suits free disk and heartbeat rates.
- `--statistic value` (default) judges the period as a whole. `max` catches short bursts. `min` suits rules that alert
  below.
- Each **change** of state is recorded in the history and published on the event bus as `emo.alert.raised` or
  `emo.alert.cleared`. A hundred periods of CRITICAL are one event. `name` and `severity` are top-level fields, so an
  [EES](EES-Events) subscription can filter on them. Who is woken, and how, is up to the subscriber.
- Rules are evaluated only on the five-minute tier.

## Common tasks

### Find out which metrics exist

```bash
euclid-cli emo list-metrics --names-only
euclid-cli emo list-metrics --prefix system- --hours 48
```

The JSON form shows each metric's type, series count and label names. The label names are what `--label` selects on.

### Alert on CPU per host

```bash
euclid-cli emo create-alert-rule --rule-id system-cpu-per-host \
    --metric system-cpu-usage --warning 80 --critical 90 --clear-periods 2 \
    --description "Host CPU"
```

### Alert when a series goes quiet or low

```bash
euclid-cli emo create-alert-rule --rule-id disk-low \
    --metric disk-available --comparison below --statistic min \
    --warning 21474836480 --critical 10737418240 --no-data-after-periods 3
```

`disk-available` is in bytes and labelled by `path`, so this warns below 20 GiB and goes critical below 10 GiB on any
volume. Lines are always in the units the metric reports.

### See what is wrong now, and what happened

```bash
euclid-cli emo list-alerts --active
euclid-cli emo list-alert-history --rule-id system-cpu-per-host --from 2026-10-31T00:00:00Z --limit 50
```

### Change, pause or remove a rule

```bash
euclid-cli emo update-alert-rule --rule-id system-cpu-per-host --critical 95
euclid-cli emo update-alert-rule --rule-id system-cpu-per-host --disable
euclid-cli emo update-alert-rule --rule-id system-cpu-per-host --enable
euclid-cli emo delete-alert-rule --rule-id system-cpu-per-host
```

## Command reference

| Command | Purpose |
|---|---|
| `list-metrics` | List every metric with a five-minute row in the last N hours, with type, series and labels. |
| `create-alert-rule` | Create a threshold rule on one metric. |
| `update-alert-rule` | Change a rule; only the options given change. Also `--enable` / `--disable`. |
| `delete-alert-rule` | Delete a rule and clear every series it raised. History is kept. |
| `list-alert-rules` | List the account's rules with everything they were created with. |
| `list-alerts` | Show where every judged series stands now (`--active`, `--state`, `--rule-id`). |
| `list-alert-history` | List every change of state, newest first. |

## Configuration

Keys under `euclid.modules.emo`, with the values shipped in `dist/linux/etc/euclid.json` (periods in seconds):

| Key | Default | Purpose |
|---|---|---|
| `average-period` | 300 | Seconds per row, and so per alert evaluation. |
| `rollup-hour-period` | 600 | How often raw rows are rolled into the hourly tier. |
| `rollup-day-period` | 3600 | How often hourly rows are rolled into the daily tier. |
| `retention.raw` | 7 | Days raw rows are kept. |
| `retention.hour` | 90 | Days hourly rows are kept. |
| `retention.day` | 1825 | Days daily rows are kept. |
| `cpu-usage-period` | 60 | How often host CPU and memory are sampled (Linux and Windows). |
| `module-instance-period` | 15 | How often module pool state is sampled. |
| `database-size-period` | 300 | How often database size and volume free space are sampled. |
| `disk-usage-period` | 3600 | How often module data directories are walked. 0 turns the walk off. |
| `queue-count-period` | 300 | Interval of EQS's own counter recount. Read by EQS. |
| `bucket-count-period` | 3600 | Interval of ESM's own counter recount. Read by ESM. |
| `topic-count-period` | 3600 | Interval of ENS's own counter recount. Read by ENS. |
| `alert.max-series-per-rule` | 200 | Most series one rule may judge. A rule matching more is refused. |
| `alert.history-retention` | 90 | Days a recorded change of state is kept. |
| `minInstances` / `maxInstances` / `threads` | 1 / 1 / 16 | EMO's own process pool. |

The shipped configuration lists `emd` as EMO's dependency. Alert events are delivered through the event bus;
subscribe with [EES](EES-Events).

## Notes and limitations

- Every `emo` command needs an administrator: the metrics describe the whole installation. Rule changes are audited
  (see [EAD](EAD-Audit)).
- A rule with no label on a metric labelled per instance or per queue keeps one state per instance or queue. Narrow it
  with `--label`. Series that appear beyond `max-series-per-rule` later are not judged, and EMO logs a warning.
- A new rule first judges at the next period's flush. `list-alerts` shows a series only once it has been judged.
- Changing a rule's metric or labels, disabling it, or deleting it clears every non-OK series first and publishes
  `emo.alert.cleared` with reason `rule-changed`, `rule-disabled` or `rule-deleted`.
- `update-alert-rule --label` replaces the whole selector. A rule's ID cannot be changed.
- On the `emd` backend, the averages and hourly/daily rollups are not computed (they are aggregation pipelines). Samples
  are still collected and listed.
- Backups take alert rules and dashboards, never metric rows or alert history. `emm export --module emo` does include
  rows and history.
- EMO no longer drives application scaling. Load reports go to the instance record directly, so a five-minute
  averaging period does not delay scale-up.

## See also

- [Home](Home)
- [EES: Events](EES-Events), [EMM: Module Management](EMM-Module-Management), [EAP: Applications](EAP-Applications),
  [EAD: Audit](EAD-Audit)
- [README: Running without a database](https://github.com/jensvogt/euclid#running-without-a-database)
- [euclid-cli-emo(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-emo.1)

# EAP: Applications

EAP runs your own programs. You upload an artifact (a jar, a Python or Node.js script, a native executable) to an ESM
bucket and define an application from it. euclid then starts it on a worker node, restarts it if it dies, scales it
between a minimum and maximum instance count, and gives it its own credentials. The program needs no euclid library
and no euclid header. A process that just consumes a queue or watches a bucket is a valid application.

Use EAP when you want euclid to run the services that use its queues, buckets and secrets, instead of running them
yourself under systemd or a container orchestrator.

**Familiar as:** ECS / App Runner. **Binary:** `euclid-eap`.

## Concepts

### Applications are stored definitions

- EAP owns the application definitions and nothing else. It never runs a process itself.
- `start-application` and `stop-application` only record the **desired state**. The manager (`euclid-mgr`) notices
  within a few seconds and starts or stops the processes. Every command returns immediately.
- `list-applications` shows both `desiredState` and the observed `state`, plus the number of running instances. An
  application with `desiredState` RUNNING and zero instances is one to look for in the euclid log.
- Because the definitions are stored, a manager restart brings back every application marked running.
- **Changing a definition restarts the application.** The artifact, command, environment and credentials are all
  decided when a process starts. Scaling, limits and log levels have their own commands that do not restart.
- The application ID is unique across the installation. It is also the manager's module name for the pool, the
  `x-euclid-target` value requests use, and the log channel name. Two environments on one euclid need two IDs, for
  example `parser-dev` and `parser-int`.

### Artifacts and builds

- The artifact is an object in an ESM bucket, not a path on a host. EAP creates a bucket for this, `apps` by default,
  in each configured account and namespace.
- The artifact is copied to the host when an instance starts, compared against the object's checksum. A fresh host
  can bring an application up from the database and the object store alone.
- The artifact is a single object. There is no install step: dependencies (for example euclid-pdk for a Python
  script) must already be available to the interpreter, or shipped some other way.
- Every application records a **version** (given, or read from the artifact name: `orders-1.4.0.jar` is 1.4.0) and the
  artifact's **MD5**. The version reaches the process as `EUCLID_APPLICATION_VERSION`.

### Runtimes

| Runtime | Started with |
|---|---|
| `JAVA` | `java -jar`, whatever `java` is on the host's PATH |
| `JAVA21`, `JAVA25` | the executable configured under `euclid.modules.eap.runtimes` |
| `PYTHON` | `python3` |
| `NODEJS` | `node` |
| `BINARY` | the artifact itself, made executable |
| `RUST` | a compiled Rust executable, started like `BINARY` |

`--command` replaces the default. The artifact path is passed to it as its first argument.

### Processes and jobs

- A `PROCESS` (the default) stays up and is restarted if it exits.
- A `JOB` runs once and finishes. A job that exits `0` is not restarted and is not autoscaled. Each
  `start-application` is one run. A job can carry a cron `--schedule`, read in **UTC**. A scheduled run that comes due
  while the previous one is still running is skipped, not queued.

### Identity

- Unless you pass `--user`, each application runs as a technical principal created for it alone, `app-<application-id>`.
  It has no password, cannot log in, and is deleted with the application.
- `--buckets` and `--queues`, or a `--manifest` folder, narrow that principal to exactly the named resources.
- The process never sees an access key. It gets a short-lived bearer token in the file named by
  `EUCLID_CREDENTIALS_FILE`, rewritten once less than half its lifetime remains. Read the file when you need it; do not
  cache the first token. It also gets `EUCLID_ENDPOINT`, `EUCLID_ACCOUNT_ID`, `EUCLID_REGION` and `EUCLID_USER_ID`.
- An application deployed with `--user` gets that user's key in `EUCLID_ACCESS_KEY_ID` and `EUCLID_SECRET_ACCESS_KEY`
  instead.

### HTTP ports

An application with a web interface gets one TCP port per instance, passed as `EUCLID_HTTP_PORT`. Bind that port, not
one from your own configuration. Otherwise the first instance takes the port and every other one fails in a way the
autoscaler cannot see. For Spring Boot:

```yaml
server:
  port: ${EUCLID_HTTP_PORT:8080}
```

The ports are reported under `endpoints` by `list-applications` and `get-application`. This is how
[EAG](EAG-API-Gateway) finds its backends.

### Scaling

- An application is scaled on what it reports about itself through `eap:report-load` (how busy it is, how much work is
  waiting). There is no CLI command for this; the SDKs send it.
- The manager grows the pool while every instance is busy or the backlog is deep, and shrinks it after
  `euclid.scaling.scale-down-idle-seconds` (60) of quiet.
- An instance that has not reported within `euclid.scaling.load-freshness-seconds` (45) counts as unknown, not idle.
- An application that never reports is never scaled on load. It still keeps its floor and ceiling.
- There is no scale-to-zero: the minimum instance count is at least 1.

### Worker nodes and placement

- Instances run on worker nodes (`euclid-wrk`). On Linux the manager's own host is also a worker, the **local node**,
  registered as `local` with the label `local=true`. The manager sets it up itself.
- An assignment is a lease the worker renews. A worker that cannot renew stops its own instances before the lease
  expires. Only then does the manager place them elsewhere.
- Placement picks the live node with the fewest instances of that application **per core**. `--node-labels` narrows
  the candidates. Every node carries `os` and `arch` labels it reports itself.
- An installation with no live worker places nothing.

### Output and logging

Whatever an application writes to stdout (info) or stderr (error) is logged verbatim on the channel
`app.<application-id>`. You can set levels for the `app` channel or one application in `euclid.logging.channels`, or
at run time with `set-log-level`.

### Egress permits

An application can ask EAP for a permit before each call to an outside site (for example with the euclid-jdk
`EuclidEgressLimiter`). The limit counts all instances on all nodes together, which a limit inside the application
cannot. euclid does not intercept outgoing traffic: only applications that ask are held to it.

## Common tasks

### Deploy and start an application

```bash
euclid-cli esm upload-file --bucket apps --key inbox-1.0.0.jar --file target/inbox-1.0.0.jar

euclid-cli eap create-application \
    --application-id inbox --runtime JAVA25 \
    --bucket apps --artifact inbox-1.0.0.jar \
    --min-instances 1 --max-instances 4

euclid-cli eap start-application --application-id inbox
euclid-cli eap list-applications
```

The application is created stopped. `create-application` resolves the bucket, artifact and user immediately, so a typo
fails here and not at start-up.

### Declare what the application needs with a manifest

Put `*.json` files in the application's `euclid/` folder, preview the change, apply it, then deploy with `--manifest` so
the principal is granted exactly those objects:

```bash
euclid-cli eap apply --application-id parsing --directory ./euclid --dry-run
euclid-cli eap apply --application-id parsing --directory ./euclid

euclid-cli eap create-application --application-id parsing --runtime JAVA25 \
    --bucket apps --artifact parsing-1.115.0.jar --manifest ./euclid
```

Objects that belong to no application (for example the bucket an FTP server writes into) go in a platform folder:
`euclid-cli eap apply --platform --directory ./euclid`. See the
[application manifest](https://github.com/jensvogt/euclid/blob/main/docs/application-manifest.md) for the format.

### Deploy a new build

```bash
euclid-cli eap redeploy-application --application-id inbox --file target/inbox-1.1.0.jar
```

This uploads the file to the application's bucket and restarts the pool onto it. It is refused if the file has the
same MD5 as the build already deployed; `--force` deploys it anyway. Use `update-application --artifact` to repoint an
application without that check, for example to roll back.

### Scale and limit an application

```bash
euclid-cli eap scale-application --application-id inbox --min-instances 2 --max-instances 8
euclid-cli eap scale-application --application-id inbox --instances 3      # pin the pool size
euclid-cli eap set-application-limits --application-id inbox --memory-limit 2G --cpu-limit 1.5
```

Neither command restarts running instances. New limits apply to instances started from now on; use
`restart-application` to move every instance onto them.

### Run a nightly job

```bash
euclid-cli eap create-application --application-id nightly-report --runtime PYTHON \
    --bucket apps --artifact report.py --version 1.0.0 --type JOB
euclid-cli eap update-application --application-id nightly-report --schedule "0 2 * * *"
```

An empty `--schedule ""` makes the job on-demand only again.

### Inspect worker nodes and spread instances

```bash
euclid-cli eap list-nodes
euclid-cli eap rebalance-application --application-id file-pickup
```

### Limit calls to an outside site

```bash
euclid-cli eap set-egress-limit --application-id downloader \
    --site downloads.example.com --requests-per-second 0.5 --burst 1 --concurrent 1
euclid-cli eap set-egress-limit --application-id downloader --site '*' --concurrent 2
euclid-cli eap list-egress-sites --application-id downloader
```

## Command reference

| Command | Purpose |
|---|---|
| `create-application` | Define a new application from an artifact in a bucket. Created stopped. |
| `update-application` | Change a definition; only the options given change. Restarts a running application. |
| `copy-application` | Define the same application again in another namespace (`--to-namespace`), created stopped. |
| `delete-application` | Delete a definition and its technical principal. The artifact is left in the bucket. |
| `get-application` | Show one application's full definition and running instances. |
| `list-applications` | List applications with desired state, observed state and instance count. |
| `start-application` | Mark an application as one that should be running. |
| `stop-application` | Mark an application as stopped, keeping its definition. Instances get SIGTERM. |
| `restart-application` | Stop and start the whole pool from the current definition. Refused for a stopped application. |
| `scale-application` | Change the instance range without restarting. |
| `set-application-limits` | Set per-instance memory and CPU limits without restarting. |
| `redeploy-application` | Upload a new build from a local file and restart onto it; refuses an identical build. |
| `rebuild-application` | Upload a new build from a local file and restart onto it (older page; see notes). |
| `apply` | Make the installation match an application's or platform's `euclid/` folder. |
| `deploy-infrastructure` | The older name of `apply`. |
| `get-platform` | Show a platform declaration: what it owns and what was last applied. |
| `list-platforms` | List the platform declarations of the namespace. |
| `rebalance-application` | Move instances to where placement would put them now, one move at a time. |
| `set-log-level` | Set an application's own log level, or `off`, while it runs. |
| `list-nodes` | List registered worker nodes, what they reported, and whether they are live. |
| `get-node` | Show one worker node's registration. |
| `delete-node` | Remove a node's registration and free its name. Does not stop the node. |
| `list-egress-sites` | List each application's outside sites, limits and current state. |
| `set-egress-limit` | Set how fast one application may call an outside site. |
| `delete-egress-limit` | Remove an application's egress limit for a site. |

## Configuration

Keys under `euclid.modules.eap`, with the values shipped in `dist/linux/etc/euclid.json`:

| Key | Default | Purpose |
|---|---|---|
| `bucket` | `apps` | Bucket applications are deployed from. Created in each configured account and namespace when EAP starts. Empty creates none. |
| `credentials-ttl-seconds` | 3600 | Lifetime of the bearer token handed to each application process. |
| `http-port-min` / `http-port-max` | 9000 / 9999 | Port range for application instances. |
| `runtimes.java`, `.java21`, `.java25`, `.python`, `.nodejs` | `java`, JDK paths, `python3`, `node` | Executables for each runtime. `JAVA21` and `JAVA25` fail to start if the path is not configured. |
| `egress.default` | 2 req/s, burst 2, 4 concurrent | Egress limit for a site with no limit of its own. |
| `local-node.enabled` | true | Run the manager's host as a worker node (Linux only). |
| `local-node.name` | `local` | Name the local node registers as. |
| `local-node.dir` | `/usr/local/euclid/data/local-node` | Where the local worker's credentials and configuration are written. |
| `local-node.group` | `euclid-wrk` | Group the local worker's files are readable by. |
| `local-node.http-port-min` / `-max` | 10000 / 10999 | The local node's own port range. |
| `local-node.memory-reserve-mb` | (not shipped) | Memory the local node keeps back from applications. Half the host when unset. |
| `memory-overcommit-ratio` | 1.0 (not shipped) | Lets memory limits add up to more than the nodes offer. |
| `rebalance` | true (not shipped) | `false` turns off automatic rebalancing. `rebalance-application` still works. |
| `minInstances` / `maxInstances` / `threads` | 1 / 32 / 64 | EAP's own process pool. |

Related keys outside the module: `euclid.scaling.scale-down-idle-seconds` (60), `euclid.scaling.load-freshness-seconds`
(45) and `euclid.scaling.scale-up-saturated-ticks` (3).

Dependencies: EAP needs [ESM](ESM-Storage) for artifacts, [EAM](EAM-Identity) for application principals, and is
listed as depending on `emd` in the shipped configuration. [EAG](EAG-API-Gateway) publishes application ports, and
[EMO](EMO-Monitoring) keeps the load history.

## Notes and limitations

- Every `eap` command is administrator-only. The CLI checks first for a clearer message; the server checks every
  request.
- `create-application` without `--buckets`, `--queues` or `--manifest` leaves the principal with access to every
  resource in its namespace. Name what it needs.
- `update-application --user` deletes the technical principal EAP issued, with its grants. A user you named yourself is
  never deleted.
- `update-application` cannot change the bucket. `--arguments` and `--environment` replace the whole list.
- `--environment` cannot override the `EUCLID_*` variables the manager injects.
- Memory limits are enforced through cgroups only on nodes whose `euclid-wrk.service` has `Delegate=memory cpu pids`
  (the shipped unit does). Elsewhere (hand-started workers, cgroup v1, Windows, macOS) the instance runs unlimited and
  the worker logs a warning.
- An instance over its memory limit is killed and shown as `OOM_KILLED`, not `CRASHED`. After three in a row the
  worker stops restarting it until the limit or the application changes. Over the CPU limit an instance is throttled,
  never killed.
- A Java instance under an enforced limit is started with `-XX:MaxRAMPercentage=75`, unless its environment already
  sizes the heap. JVM options in `--arguments` follow the jar and never reach the JVM.
- A memory limit is refused (HTTP 409) if the nodes cannot hold `min-instances` of it on top of what other running
  applications have committed.
- `--ready-timeout` is still accepted and stored, but no longer decides anything. An instance counts as started once it
  is still running shortly after spawn.
- A stopped application should exit on SIGTERM.
- `rebalance-application` refuses a `JOB`, since moving it would run it again.
- `delete-node` does not stop a worker. Stop its `euclid-wrk` first, then delete the registration.
- `rebuild-application` has a man page but is not in the current CLI's action list. Use `redeploy-application`.
- The local node is not set up on macOS, Windows or in the Docker image yet.

## See also

- [Home](Home)
- [EAG: API Gateway](EAG-API-Gateway), [ESM: Storage](ESM-Storage), [EAM: Identity](EAM-Identity),
  [EMM: Module Management](EMM-Module-Management), [EMO: Monitoring](EMO-Monitoring)
- [Worker nodes](https://github.com/jensvogt/euclid/blob/main/docs/worker-nodes.md)
- [Application manifest](https://github.com/jensvogt/euclid/blob/main/docs/application-manifest.md)
- [Resource limits](https://github.com/jensvogt/euclid/blob/main/docs/resource-limits.md)
- [Example applications](https://github.com/jensvogt/euclid/tree/main/examples/applications)
- [euclid-cli-eap(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-eap.1)

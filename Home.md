
# Euclid

**The services an application usually needs a cloud for, on one machine, as one supervised process tree.**

You get queues, topics, object storage, a key/value store, secrets, identity, an API gateway and an application
runtime. They are written in modern C++, and no database is required.

| | |
|---|---|
| **Current version** | 2.1.3 ([releases](https://github.com/jensvogt/euclid/releases)) |
| **License** | [MPL-2.0](https://github.com/jensvogt/euclid/blob/main/LICENSE) |
| **Platforms** | Linux (amd64, arm64), macOS, Windows, Docker |
| **Source** | [jensvogt/euclid](https://github.com/jensvogt/euclid) |

---

## What it is

Most applications need the same few things:

- somewhere to put a file
- a queue to hand work to
- a place to keep a password
- something to check who is calling
- something to publish an HTTP endpoint

Building that yourself means running MinIO, RabbitMQ, Vault, Keycloak and nginx, each with its own concepts,
credentials and configuration. euclid puts all of it in one product.

A single gateway checks who sent each request and passes it over a Unix socket to the module that owns the service.
Each module is a separate process that the gateway starts, supervises and restarts. euclid runs **your** applications
the same way. It supports Java, Python, Node.js, Rust and C++: it scales your applications, gives them their
credentials and publishes them through its own API gateway.

It is small enough for a laptop, a build agent or an industrial PC. It is also self-contained enough to run with no
internet connection at all.

> **euclid is not an AWS emulator.** The AWS SDKs will not talk to it. euclid has its own API, its own CLI and its own
> client libraries. It borrows only the *shape* of the familiar cloud services and their resource naming. If you want
> to point an existing AWS SDK at a local service, use LocalStack.

---

## Modules

| Module  | Service                                                                                  | Familiar as      |
|---------|------------------------------------------------------------------------------------------|------------------|
| [**eam**](EAM-Identity) | Identity: users, groups, accounts, namespaces, roles, JWT sessions, access keys, OIDC/SAML login | IAM              |
| [**eqs**](EQS-Queues) | Queues: delayed and dead-letter delivery, priority-weighted receive, long polling        | SQS              |
| [**ens**](ENS-Notifications) | Notifications: publish/subscribe topics that fan out to queues                           | SNS              |
| [**esm**](ESM-Storage) | Storage: buckets and objects, multipart transfer, encryption at rest, lifecycle/archiving | S3               |
| [**ekv**](EKV-Key-Value-Store) | Key/value store: tables of JSON items, looked up by key and queried by sort-key range    | DynamoDB         |
| [**ess**](ESS-Secrets) | Secrets: passwords and connection details, encrypted under an EKM key                    | Secrets Manager  |
| [**ekm**](EKM-Key-Management) | Key management: cryptographic keys, encrypt/decrypt, TLS certificates                    | KMS              |
| [**eap**](EAP-Applications) | Applications: runs, scales and supervises Java, Python, Node.js, Rust and C++ processes on worker nodes | ECS / App Runner |
| [**eag**](EAG-API-Gateway) | API gateway: publishes paths to the outside world and proxies them to EAP instances      | API Gateway      |
| [**ets**](ETS-Transfer) | Transfer: FTP and SFTP endpoints onto ESM buckets                                        | Transfer Family  |
| [**ees**](EES-Events) | Events: subscribe to what the other modules publish                                      | EventBridge      |
| [**emo**](EMO-Monitoring) | Monitoring: metrics, rollups, retention, threshold alerting                              | CloudWatch       |
| [**ead**](EAD-Audit) | Audit: reads the audit trail that every module writes                                    | CloudTrail       |
| [**emm**](EMM-Module-Management) | Module management: start, stop, restart, instance and thread limits, export/import, backup | -                |
| [**emd**](EMD-Memory-Database) | In-memory database that all modules share, used when no MongoDB is configured            | -                |

---

## Architecture at a glance

```
                       HTTPS :5566                              HTTP(S) :8080
   euclid-cli / UI / SDKs ───────►  euclid-mgr (gateway)          outside callers ──► euclid-eag
                                    │  authenticates, routes by                       │ routes by path
                                    │  x-euclid-target                                ▼
                                    ▼  Unix domain sockets                  application instances
             ┌───────┬───────┬──────┴┬───────┬───────┬───────┐                (run by EAP on
             eam     eqs     ens     esm     ekv     ess   ...                 worker nodes)
                                    │
                                    ▼
                         MongoDB  |  emd (in memory)  |  memory
```

- **Gateway (`euclid-mgr`)**: the single HTTP(S) entry point. It authenticates the caller and forwards the request
  asynchronously to one instance of the target module. Long-polling callers wait on the gateway's I/O context, so they
  do not hold a worker thread.
- **Modules (`euclid-eam`, `euclid-eqs`, …)**: independent processes, each owning one service and its own socket.
- **API gateway (`euclid-eag`)**: plain HTTP routing by path to EAP application instances. Each route sets its own
  authentication: none, a euclid credential, or HTTP Basic. HTTPS listeners terminate TLS with certificates held in EKM.
- **Worker nodes (`euclid-wrk`)**: run the applications that EAP places on them. On Linux, the manager's host is also a
  worker (the *local node*), and the manager sets it up automatically.
- **Storage backend**: set with `euclid.database.backend`:
  - `mongodb`: persistent
  - `emd`: in memory, shared by all modules, wiped on restart
  - `memory`: in memory, private to one process
- **Names**: you can refer to a resource by its bare name instead of its full ERN. A bare name always resolves in the
  caller's own account and namespace.

### Authentication

| Scheme           | Header(s)                                        | Used by                                         |
|------------------|--------------------------------------------------|-------------------------------------------------|
| **Bearer token** | `Authorization: Bearer <jwt>`                    | `eam login` sessions, the UI                    |
| **RFC 9421**     | `Signature`, `Signature-Input`, `Content-Digest` | `euclid-cli` (default) and euclid applications  |
| **SigV4**        | `Authorization: AWS4-HMAC-SHA256 …`              | clients that need it (`--signature sigv4`)      |

People can also sign in through an OpenID Connect or SAML 2.0 identity provider, such as OneLogin, Okta, Entra ID or
Keycloak.

---

## Quick start

The Docker image needs no database and leaves nothing behind when the container is removed:

```bash
docker run --name euclid -p 5566:5566 -p 2121:2121 -p 8080:8080 jensvogt/euclid:latest

alias ec='docker exec -i euclid euclid-cli --ca-cert /usr/local/euclid/etc/euclid_cert.crt'

ec eam login --user admin --password admin        # change this outside a throwaway
ec eqs create-queue --name my-queue
ec eqs send-message --queue my-queue --body "hello" --priority HIGH
ec eqs receive-messages --queue my-queue --maxCount 10
```

The README covers native packages for Debian/Ubuntu (including a signed APT repository), RHEL/Fedora, macOS and
Windows. It also covers the standalone `euclid-cli` and `euclid-wrk` packages and building from source:
[Installation](https://github.com/jensvogt/euclid#installation).

---

## Ways to use it

- **`euclid-cli`**: one binary with a set of subcommands for each module (`euclid-cli eqs …`, `euclid-cli esm …`). It
  includes man pages.
- **Web UI**: [euclid-web](https://github.com/jensvogt/euclid-web) is served by the gateway itself.
- **Desktop UI**: [euclid-rui](https://github.com/jensvogt/euclid-rui) (Qt/QML).
- **Client libraries**:

| Language     | Project                                                    |
|--------------|------------------------------------------------------------|
| Java         | [euclid-jdk](https://github.com/jensvogt/euclid-jdk)       |
| Spring Boot  | [euclid-spring](https://github.com/jensvogt/euclid-spring) |
| Python       | [euclid-pdk](https://github.com/jensvogt/euclid-pdk)       |
| Node.js      | [euclid-ndk](https://github.com/jensvogt/euclid-ndk)       |
| C++          | [euclid-cdk](https://github.com/jensvogt/euclid-cdk)       |
| Rust         | [euclid-rdk](https://github.com/jensvogt/euclid-rdk)       |

---

## Further reading

| Document | Topic |
|---|---|
| [README](https://github.com/jensvogt/euclid#readme) | Installation, configuration reference, identity providers, logging channels |
| [Role concept](https://github.com/jensvogt/euclid/blob/main/docs/role-concept.md) | Authorization: roles, grants, scopes |
| [Worker nodes](https://github.com/jensvogt/euclid/blob/main/docs/worker-nodes.md) | Running applications on other machines |
| [Application manifest](https://github.com/jensvogt/euclid/blob/main/docs/application-manifest.md) | The `euclid/` folder an application uses to declare what it needs |
| [Resource limits](https://github.com/jensvogt/euclid/blob/main/docs/resource-limits.md) | cgroups, CPU and memory limits, admission control |
| [Hardening](https://github.com/jensvogt/euclid/blob/main/docs/hardening.md) | Compiler hardening, sanitizers, fuzzing |
| [Example applications](https://github.com/jensvogt/euclid/tree/main/examples/applications) | Java, Python and C++ samples |
| [CHANGELOG](https://github.com/jensvogt/euclid/blob/main/CHANGELOG.md) | Release history |

---

## Repository layout

| Directory   | Contents                                                       |
|-------------|----------------------------------------------------------------|
| `main/`     | `euclid-mgr`: the gateway and supervisor                       |
| `modules/`  | One directory per service module (`eam`, `eqs`, `esm`, …)      |
| `core/`     | Shared runtime: config, logging, HTTP, signing, crypto         |
| `database/` | Repositories and the database backends                         |
| `dto/`      | Request/response types shared by the server and the CLI        |
| `cli/`      | `euclid-cli` and its man pages                                 |
| `worker/`   | `euclid-wrk`: the worker node agent                            |
| `dist/`     | Packaging and shipped configurations for each platform         |
| `docker/`   | Container image build                                          |
| `tests/`, `fuzz/` | Test suites and fuzz targets                             |
| `examples/` | Sample applications and CLI scripts                            |

Building requires a C++23 compiler (GCC 14+ or Clang), CMake 3.28+ and vcpkg.

---

## Contributing

Contributions are welcome, especially new service modules, broader API coverage, and bug reports with steps to
reproduce. Please [open an issue](https://github.com/jensvogt/euclid/issues) or a pull request.
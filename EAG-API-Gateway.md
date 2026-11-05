# EAG: API Gateway

EAG publishes paths to the outside world and proxies each request to a running instance of an
[EAP](EAP-Applications) application. An autoscaled application has no fixed address: its instances come and go, and
their ports change. EAG is the fixed address in front of them.

It is a separate listener from euclid's own gateway on port 5566. That one speaks euclid's protocol and routes by
`x-euclid-target`. EAG speaks plain HTTP(S) and routes by path, because what sits behind it is an ordinary web
application that knows nothing about euclid.

**Familiar as:** API Gateway. **Binary:** `euclid-eag`.

## Concepts

### Routes

- A **route** is a path prefix plus the application it sends to. It has a `route-id`, unique within the installation,
  that never appears in a URL.
- The path is **forwarded unchanged**. A route on `/resource` sends `GET /resource/searchById?id=123` to the
  application exactly as written.
- **Longest prefix wins.** A later `/resource/export` takes its own subtree from `/resource`.
- A prefix matches on **segment boundaries** only. `/resource` never claims `/resource-intern`.
- A route may name its HTTP **methods**. No methods means all of them. Two routes can share a path only if their methods
  do not overlap, which lets reads go to one application and writes to another. An overlap is refused with 409.
- A route can be **inactive**: still configured and listed, but answering 404.
- A route can name a **euclid module and one action** instead of an application, for example `eam login`. That is how
  a browser application gets credentials from the same origin it talks to.

### Authentication per route

| Mode | What the gateway does |
|---|---|
| `none` (default) | Forwards as it arrives. The application enforces whatever it needs. |
| `euclid` | Requires a euclid credential (bearer token, RFC 9421 signature or SigV4) before a backend is chosen. |
| `basic` | HTTP Basic against euclid user passwords. Unauthenticated callers get `WWW-Authenticate`, so a browser prompts. |

Technical principals (application identities with `loginEnabled` false) are refused under `basic`.

The gateway fills in `x-euclid-region` and `x-euclid-namespace` from the route when the caller sends neither. A caller
that names them keeps its own values and is refused if not permitted.

### Backends

You do not configure backends. EAP gives every application instance its own port and records it. EAG reads those
records and sends requests to the instances in turn. An application that scales from one to eight instances is spread
across eight backends within a few seconds. An instance with no port is left out of the rotation.

### Listeners and namespaces

One gateway can answer on several ports, each bound to a namespace. A request is then in the namespace of the port it
arrived on, and that listener carries only that namespace's routes (plus routes that name no namespace). Development
and integration can both publish `/api/products` on different ports without ambiguity.

Each listener speaks `http` or `https`. An HTTPS listener terminates TLS with a certificate held in
[EKM](EKM-Key-Management), named rather than given as files. If the named certificate does not exist, a self-signed one
is generated at start-up under that name and a warning is logged. Requests that arrive over HTTPS are forwarded with
`X-Forwarded-Proto: https`. The hop from the gateway to the application is plain HTTP.

### Gateway answers

| Status | Meaning |
|---|---|
| 404 | No route claims the path, or the route is deleted or inactive. |
| 405 | A route claims the path but none accepts this method. `Allow` lists what would work. |
| 401 | The route requires a euclid credential and the request had none, or it did not verify. |
| 503 | The application has no running instance: still starting, or given no port. |
| 502 | The chosen instance refused the connection or failed. |
| 504 | The backend ran out of the route's timeout. |

## Common tasks

### Publish an application's REST interface

```bash
euclid-cli eag create-route \
    --route-id resource \
    --path /resource \
    --application onix-parser

curl http://localhost:8080/resource/searchById?id=123
```

The application must already exist. A route to an unknown application is refused with 404.

### Require a credential on a subtree

```bash
euclid-cli eag create-route \
    --route-id resource-admin \
    --path /resource/admin \
    --application onix-parser \
    --authentication euclid
```

### Split reads and writes between two applications

```bash
euclid-cli eag create-route -r products-read  -p /api/products -a parser     --methods GET,HEAD
euclid-cli eag create-route -r products-write -p /api/products -a pim-writer --methods POST,PUT,DELETE
```

### Publish euclid's login on the gateway port

```bash
euclid-cli eag create-route -r login -p /auth/login \
    --module eam --action login --methods POST --authentication none

curl -X POST http://localhost:8080/auth/login \
     -H 'Content-Type: application/json' \
     -d '{"userId":"jvo","password":"secret"}'
```

`--methods POST` keeps credentials out of query strings: a GET is answered with 405.

### Take a path out of service and back

```bash
euclid-cli eag update-route --route-id resource --active false
euclid-cli eag update-route --route-id resource --active true
```

### Give a slow route more time

```bash
euclid-cli eag update-route --route-id export --timeout 600
euclid-cli eag list-listeners
```

`--timeout` takes 1 to 3600 seconds. `0` returns the route to `euclid.gateway.http.backend-timeout` (60 seconds unless
changed). `list-listeners` shows what each port actually bound to and which certificate it serves.

## Command reference

| Command | Purpose |
|---|---|
| `create-route` | Publish a path prefix and point it at an application or a module action. |
| `update-route` | Change a route's path, target, methods, authentication, timeout or active state. |
| `delete-route` | Remove a route. Its path answers 404 within a few seconds. |
| `get-route` | Show one route's definition. |
| `list-routes` | List configured routes, including inactive ones. `--prefix` filters by path. |
| `list-listeners` | List the ports the gateway answers on, their protocol, and certificate details. Read-only. |

## Configuration

Keys under `euclid.modules.eag`, with the values shipped in `dist/linux/etc/euclid.json`:

| Key | Default | Purpose |
|---|---|---|
| `port` | 8080 | Port of the single listener. Ignored when `listeners` is set. |
| `protocol` | `http` | What the single listener speaks: `http` or `https`. |
| `certificate` | `eag-<namespace>`, or `eag` | EKM certificate an HTTPS listener serves. Generated self-signed if missing. |
| `listeners` | development 8080, integration 8081, production 8082 (all `http`) | One listener per namespace. Each takes `port`, and optionally `protocol` and `certificate`. |
| `proxy-threads` | 8 | Threads serving proxied requests. |
| `refresh-seconds` | 5 | How often routes and backends are re-read from the database. |
| `basic-auth-cache-seconds` | 60 | How long a verified Basic credential stays verified. 0 checks every request. |
| `maxInstances` | 1 | Must be 1. Two instances cannot bind the same port. |

Related: `euclid.gateway.http.backend-timeout` is the default route timeout. Module routes are forwarded through
euclid's own gateway, which also applies `euclid.gateway.http.backend-timeout-seconds`; raise that too if a module
action needs longer.

Dependencies: [EAP](EAP-Applications) for applications and their ports, [EKM](EKM-Key-Management) for HTTPS
certificates, [EAM](EAM-Identity) for `euclid` and `basic` authentication. The shipped configuration lists `emd` as a
dependency.

## Notes and limitations

- Every `eag` command is administrator-only: a route decides what the installation exposes.
- Listeners speak plain HTTP by default. Use `"protocol": "https"`, or terminate TLS in front, for any port reachable
  beyond the host, especially for `basic` routes and login routes.
- euclid runs as an unprivileged user, so ports 80 and 443 fail to bind. Grant `CAP_NET_BIND_SERVICE` through
  `AmbientCapabilities` in `euclid.service`. All listeners bind at start-up, and one that fails takes the others down
  with it.
- Listeners are configuration, read once at start-up. You cannot move a port or switch it to HTTPS through the API.
- A password change or deleted user takes up to `basic-auth-cache-seconds` to affect `basic` routes.
- Passwords are PBKDF2 at 100,000 iterations, so each uncached Basic check costs tens of milliseconds of CPU. Wrong
  passwords are never cached. A route open to the internet needs a rate limit in front; euclid does not provide one.
- HTTPS listeners speak TLS 1.2 with OpenSSL's default ciphers. No client certificates, no cipher selection.
- Bodies are buffered whole, not streamed. One request per connection, no keep-alive, no backend connection pooling.
- A refused backend connection gives 502; it is not retried against another instance.
- If the database is unreadable, the gateway keeps its previous routes.
- The CLI also accepts `--type upload` routes that write request bodies into a bucket (`--bucket`, `--key-prefix`,
  `--max-bytes`, `--part-size`, `--content-types`). These are not yet in the man pages; see
  `euclid-cli eag create-route --help`.

## See also

- [Home](Home)
- [EAP: Applications](EAP-Applications), [EKM: Key Management](EKM-Key-Management), [EAM: Identity](EAM-Identity)
- [euclid-cli-eag(1)](https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-eag.1)
- [README: Architecture](https://github.com/jensvogt/euclid#architecture)

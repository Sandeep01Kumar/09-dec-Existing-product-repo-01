# Technical Specification

# 1. Introduction

## 1.1 Executive Summary

**Overview.** This repository is a deliberately minimal HTTP server written in plain Node.js. Its entire implementation is the 177-line CommonJS file `server.js`, which imports exactly one module — Node's built-in `http` — and exposes one route (`GET /hello` → `200` `Hello world`), a catch-all `404 Not Found`, one console log line per handled request, a validated `PORT` environment variable, and a clean SIGINT shutdown. `package.json` declares seven metadata fields and no dependency block, so there is no install step, no build step, no framework, no router and no `node_modules` directory. `README.md:16` states the intent directly: "It is a tutorial, not a production template: it has no database, no authentication and no external services."

The repository carries two concurrent identities that the specification keeps distinct throughout: a teaching artefact authored as `nodejs-tutorial-hello-world` (`package.json:2`) and an integration-verification target whose README opens with "test project for backprop integration. Do not touch!" (`README.md:1-2`).

| Attribute | Value | Evidence |
|---|---|---|
| Repository identity | `hao-backprop-test` — "test project for backprop integration. Do not touch!" | `README.md:1-2` |
| Published identity | `nodejs-tutorial-hello-world` v1.0.0, "Minimal Node.js HTTP server tutorial demonstrating single endpoint implementation" | `package.json:2-4` |
| Implementation footprint | One file, 177 lines, thirteen functions, one frozen route table | `server.js:1-177` |
| Runtime floor | Node.js `>=18.0.0`; exercised on v22.23.5 in this environment | `package.json:9-11`, `README.md:20-26` |
| External dependencies | None — a single `require('http')` is the only import in the repository | `server.js:1` |
| Contracted responses | `200 text/plain` 11-byte `Hello world`; `404 text/plain` 9-byte `Not Found` | `server.js:58-64` |

**Core business problem.** Learning (or teaching) how HTTP request handling actually works in Node.js is usually mediated by a framework, a generator and a dependency tree, so the reader cannot see the request-to-response path end to end, and a CI or integration pipeline cannot tell whether a failure came from the application or from its toolchain. This project removes both obstacles: the complete request lifecycle — bind, log, parse, match, respond, shut down — is visible in one readable file, and because the dependency set is empty, the same file doubles as a deterministic target for integration verification. The one log line printed per request before routing (`server.js:45-47,71`) is the observable that ties an external test harness to internal behaviour.

**Key stakeholders and users.**

| Stakeholder | Primary interest in the system |
|---|---|
| Developers learning Node's core `http` module | A complete request/response path they can read top to bottom in minutes, with no framework concepts to unlearn first |
| Instructors and technical writers | A runnable, copy-pasteable artefact whose documented commands and outputs are all real |
| Integration and QA engineers | A zero-dependency loopback target that isolates the HTTP contract from toolchain noise, with exit codes and stderr lines that assert lifecycle failures |
| Local operators running the tutorial | One command to start (`node server.js` or `npm start`), one variable to configure (`PORT`), one keystroke to stop (CTRL+C) |
| Maintainers extending the route table | A frozen `ROUTES` array plus a pure `matchRoute` function, so a new endpoint is a table entry rather than a control-flow change (`server.js:9-11,66-68`) |

**Expected business impact and value proposition.** The value is concentrated in auditability, verifiability and zero cost of adoption rather than in feature breadth:

- **Zero installation and build surface.** `README.md:30` states "Nothing needs to be installed"; `package.json` has no dependency block, so setup is copying files.
- **Auditable in totality.** A single 177-line file (`server.js`) plus a 231-line `README.md` constitute the full deliverable, so a reviewer can verify every behaviour by reading rather than instrumenting.
- **Deterministic, byte-exact contract.** Both responses carry an explicit `Content-Length` derived from `Buffer.byteLength` (`server.js:54`), so a client sees identical bytes on every run; the verified header set separates what the application owns (status, `Content-Type`, `Content-Length`) from what Node.js adds (`Date`, `Connection`, `Keep-Alive`).
- **Operational predictability.** Port validation fails fast with one stderr line and exit status 1 before any listener exists (`server.js:158-165`); a taken port reports `EADDRINUSE` once and exits 1 (`server.js:107-115`); CTRL+C prints one line, drains in-flight requests, bounds the shutdown at one second, and exits 0 without clearing an earlier failure status (`server.js:117-156`).
- **Failure containment.** A handler exception yields a detail-free `500` to the client, one stack-free line on stderr, and a process that keeps serving (`server.js:85-100`).

The project guide at `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` records the delivered state as **88% complete** (56.0 of 63.5 planned hours) with **117 of 117 acceptance checks passing**, and lists five open items — a memory acceptance value that needs a warmed-process protocol, a comment-count variance, an unverified Node 18.0.x engine floor, a stale tracked lockfile, and the absence of an independent clean-machine README walkthrough. None of the five blocks a reader from running the server today.


## 1.2 System Overview

### 1.2.1 Project Context

**Business context and market positioning.** The project occupies a narrow, deliberate position: it is not a commercial service, a platform component or a product template. `README.md:1-2` identifies it as "test project for backprop integration. Do not touch!", and `README.md:16` states "It is a tutorial, not a production template." The `package.json` keyword set — `nodejs`, `tutorial`, `http`, `server`, `beginner` — and the declared `description` ("Minimal Node.js HTTP server tutorial demonstrating single endpoint implementation") confirm the teaching purpose in the manifest itself.

Within that position the value is comparative. Framework scaffolds and `create-*` generators place a router, middleware chain and dependency tree between the reader and the socket; this repository places `http.createServer(handleRequest)` two function calls from `server.listen()` (`server.js:168-174`). The competitive claim is therefore not feature parity but transparency plus reproducibility: any engineer can read the whole implementation, and any harness can exercise it without installing anything.

**Current system limitations.** The delivered form is deliberately constrained, and those constraints are part of its specification rather than defects to be corrected silently:

| Limitation | Consequence | Evidence |
|---|---|---|
| Fixed loopback bind | Reachable only from the same host; no network-facing deployment | `HOST = '127.0.0.1'` at `server.js:6`, passed to `listen` at `server.js:174` |
| Single route, exact match | Only `GET /hello` succeeds; other methods, paths, case variants and trailing slashes are `404` | `server.js:9-11,66-68` |
| No persistence, auth, TLS, rate limiting or clustering | Not deployable as-is; one process, plaintext HTTP, in-memory only | `README.md:16`; absent from `server.js` (one `require`, one listener) |
| No test suite, linter, formatter or bundler | Verification is a documented command set over a live process, not an automated suite | `package.json` declares only a `start` script; `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` ch. 3 |
| Single-variable configuration | No config files, flags or additional environment variables | `server.js:159` is the only `process.env` read in the repository |

Three known defects are recorded and are carried forward into this specification rather than hidden:

| Defect | Impact | Evidence |
|---|---|---|
| Tracked lockfile declares package name `hello_world`, contradicting `package.json`'s `nodejs-tutorial-hello-world`, and locks zero packages | `npm ci` cannot succeed; `node server.js` and `npm start` are unaffected | `package-lock.json:2,8` vs `package.json:2` |
| Declared engine floor `>=18.0.0`, but `closeIdleConnections`/`closeAllConnections` are absent before Node 18.2.0 and are only `typeof`-guarded | On 18.0.x/18.1.x a shutdown against a client that never completes a request head waits on Node's own timeout instead of the one-second bound | `package.json:9-11`; `server.js:129,147,146` (comment acknowledges the floor gap) |
| The two begun-response failure branches are unreachable from any contracted request, because both handlers are synchronous and total | Untested through HTTP; only exercised with injected throws | `server.js:50-52,94-97`; guide ch. 4 |

**Integration with the existing enterprise landscape.** The system integrates with its environment through exactly two boundaries, and it initiates neither outbound connections nor data-store access. Static inspection confirms the entire surface: one `require('http')` (`server.js:1`), one environment read (`server.js:159`), one server listener (`server.js:174`) and one signal listener (`server.js:173`).

| Boundary | Direction | Contract |
|---|---|---|
| HTTP/1.1 over loopback on `127.0.0.1:<PORT>` | Inbound | `GET /hello` → status, `Content-Type: text/plain`, `Content-Length: 11`, body `Hello world`; every other request → `Content-Length: 9`, body `Not Found` (`server.js:49-64`) |
| Line-oriented console output | Outbound | Three `console.log` sites (startup, per request, shutdown) and three `console.error` sites (invalid `PORT`, bind failure, handler exception) — the complete operator surface (`server.js:46,104,141,86,113,162`) |
| Process signal and exit status | Inbound / outbound | `SIGINT` handled (`server.js:173`); exit status 1 on invalid `PORT` or bind failure, 0 on a clean shutdown unless a failure was already recorded (`server.js:114,121,163`) |

No credential, account, key, database or remote endpoint participates in any code path; the project guide's chapter 4 states this explicitly ("External integrations: none exist"), and the static scan of the repository's code files corroborates it.

### 1.2.2 High-Level Description

**Primary system capabilities.**

| Capability | Contracted behaviour |
|---|---|
| Route dispatch | `GET /hello` → `200`, `Content-Type: text/plain`, `Content-Length: 11`, body `Hello world`. Matching compares the HTTP method and the *parsed* pathname for exact equality, so `/hello?x=1` is `200` while `/hello/` and `/Hello` are `404` (`server.js:66-84`) |
| Catch-all handling | Any request that matches no route — other methods (`POST`, `PUT`, `DELETE`, `OPTIONS`), unknown paths, case variants, trailing slashes — → `404` with a 9-byte `Not Found` (`server.js:62-64,84`) |
| Request logging | One stdout line per request the handler receives, emitted before routing: ISO-8601 UTC timestamp with milliseconds, method, and the target exactly as sent, query string included (`server.js:45-47,71`) |
| Port resolution | `PORT` unset → 3000; value trimmed, required to be digits-only, then range-checked to 1024–65535 inclusive; empty and non-numeric values rejected rather than defaulted (`server.js:17-43`) |
| Startup reporting | `Server listening on port <PORT>` written once, from the `listen` callback, so it appears only after a successful bind (`server.js:103-105,174`) |
| Bind-failure reporting | `EADDRINUSE` gets a dedicated one-line message naming the port; any other bind error falls back to the exception message; both set exit status 1 (`server.js:107-115`) |
| Graceful shutdown | `SIGINT` prints one `Server shutting down` line, latches so a repeat signal is absorbed, closes the listener, releases idle keep-alive sockets, and bounds the whole exit with an unref'd 1000 ms grace timer after which remaining connections are destroyed (`server.js:125-156`) |
| Failure containment | A thrown exception during handling logs one stderr line, answers a detail-free `500 Internal Server Error`, and leaves the process serving; a response already begun is torn down rather than left open (`server.js:85-100`) |

**Major system components.** All eight components live in `server.js`; the file is the system.

| Component | Location | Responsibility |
|---|---|---|
| Configuration constants and route table | `server.js:3-11` | `DEFAULT_PORT` 3000, `MIN_PORT` 1024, `MAX_PORT` 65535, `HOST` `127.0.0.1`, `SHUTDOWN_GRACE_MS` 1000; a frozen `ROUTES` array whose single entry binds `GET` `/hello` to `handleHello` |
| Port resolver | `server.js:17-43` | Defaults, escapes control characters for safe reporting, rejects non-digit and out-of-range values, returns `{ port }` or `{ error }` |
| Router and dispatch | `server.js:66-101` | `handleRequest` logs, parses the target with `new URL(req.url, 'http://127.0.0.1')`, matches on `url.pathname`, delegates to the handler or the 404 path, and contains the failure path |
| Response funnel | `server.js:49-56` | The single `writeHead`/`end` site for every response; guards against a response already ended or already begun; sets `Content-Length` from `Buffer.byteLength` |
| Endpoint handlers | `server.js:58-64` | `handleHello` (200) and `handleNotFound` (404) — both synchronous, total, and free of I/O |
| Request logger | `server.js:45-47` | The single stdout sink for per-request observability |
| Lifecycle supervisor | `server.js:103-123` | `onListening` startup line, `onServerError` bind-failure branch, `onShutdownComplete` exit-status preservation (`exitCode = 0` only when nothing already set another status) |
| Bootstrap | `server.js:158-177` | `start()` resolves the port, creates the server, attaches the `error` listener *before* `listen()` and the `SIGINT` listener, then binds; `start()` is invoked at module load, so requiring the file starts listening as a side effect |

**Core technical approach.**

- **Framework-free, dependency-free.** Node's built-in `http` module is the sole import (`server.js:1`); there is no framework, router, logger or test runner. `package.json` carries no dependency block of any kind.
- **One response funnel.** Every response — 200, 404 and 500 — passes through `sendText`, so status/header/body discipline is enforced in one place and a duplicate write is structurally prevented (`server.js:49-56`).
- **Match on the parsed pathname, not the raw target.** `new URL(req.url, 'http://127.0.0.1')` normalises absolute-form request targets and query strings out of the comparison, while leaving case and trailing slashes significant (`server.js:74-77`).
- **Data-driven routing.** Adding an endpoint means appending an entry to the frozen `ROUTES` table, not editing dispatch logic (`server.js:9-11,66-68`).
- **Exit-code ownership.** The process never calls `process.exit()`. It sets `process.exitCode` and lets the event loop drain, so buffered stdout is never truncated; a completed shutdown preserves an earlier failure code instead of overwriting it with 0 (`server.js:114-123,163`).
- **Version-tolerant shutdown.** Socket-release calls are guarded with `typeof … === 'function'` because they postdate the declared engine floor, and the grace timer is `unref()`'d so it cannot itself hold the process open (`server.js:125-156`).
- **No per-request state.** No request value is retained at module scope; module state is limited to the server handle, the resolved port and the shutdown latch (`server.js:13-15`).

```mermaid
flowchart TD
    Env["PORT environment variable"] --> Resolve["resolvePort()"]
    Resolve -->|"invalid"| Reject["stderr: Invalid PORT value + exit code 1"]
    Resolve -->|"valid or unset"| Create["http.createServer(handleRequest)"]
    Create --> Bind["server.listen(port, 127.0.0.1)"]
    Bind -->|"bound"| Ready["stdout: Server listening on port N"]
    Bind -->|"failure"| BindErr["onServerError: EADDRINUSE line + exit code 1"]
    Client["HTTP client on loopback"] --> Handle["handleRequest()"]
    Handle --> Log["logRequest(): ISO timestamp, method, raw URL"]
    Log --> Parse["new URL(req.url, base)"]
    Parse --> Match{"matchRoute(method, pathname)"}
    Match -->|"GET /hello"| Hello["handleHello: 200 Hello world"]
    Match -->|"no match"| NotFound["handleNotFound: 404 Not Found"]
    Parse -->|"throws"| Fail["500 Internal Server Error + stderr line"]
    Hello --> Funnel["sendText(): writeHead + end"]
    NotFound --> Funnel
    Fail --> Funnel
    Sigint["SIGINT from CTRL+C"] --> Shutdown["onSigint(): Server shutting down"]
    Shutdown --> Close["server.close + closeIdleConnections"]
    Close --> Grace["unref'd 1000 ms grace timer"]
    Grace --> Done["onShutdownComplete: exit code 0"]
    Grace -->|"expired"| Force["onShutdownGraceExpired: closeAllConnections"]
```

### 1.2.3 Success Criteria

**Measurable objectives.** Each objective below is stated against an observable the repository can produce, and each measurement is taken from the project guide's recorded execution on Node.js v22.23.5 (`blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md`, chapters 3–4) or from direct observation in this environment.

| Objective | Measure | Recorded result |
|---|---|---|
| Both contracted responses are byte-exact | Status, `Content-Type` and `Content-Length` 11/9, with 11-byte and 9-byte bodies | Confirmed by direct request: `200`/11 bytes for `/hello`, `404`/9 bytes for `/invalid`, `POST /hello`, `/hello/`, `/Hello`; `200`/11 bytes for `/hello?x=1` |
| Every handled request is observable exactly once | One stdout line per handled request, emitted before routing | Confirmed: six issued requests produced six timestamped lines, the query string preserved verbatim, and no line for parser-rejected requests |
| Configuration errors fail fast and loudly | One stderr line, empty stdout, exit status 1, no listener created | Confirmed for `abc`, `3000.0`, `3e3`, `0x1F90`, `+3000`, empty, `80` and `65536`; `" 3000 "` accepted as 3000 |
| Bind failures are reported once with a nonzero status | `Failed to start server: port <PORT> is already in use (EADDRINUSE).` and exit 1 | Confirmed by starting a second instance against a held port |
| Shutdown is clean, bounded and successful | One shutdown line, exit 0, port released, in-flight requests finish, no unbounded wait | Confirmed: `Server shutting down` as the last stdout line with exit 0; guide records 6–8 ms with idle sockets and ~1,030 ms with a half-sent request head |
| Latency stays well inside the acceptance bar | Median request latency against a 0.010 s bar | Guide records median 0.000472 s (about 21× under the bar) |
| Concurrency is handled without error responses | 100 parallel requests all returning `200` | Guide records 100 of 100 `200` |
| No per-request memory retention | Warmed-process RSS delta against a 10,240 KB bar | Guide records 1,860 KB delta with a flat plateau to 8,000 requests; a cold-start reading of 11,916 KB overshoots the bar and is tracked as open item N3 |
| Dependency set stays empty | Zero entries in any dependency block; a single built-in import | Confirmed by static scan: one `require('http')` (`server.js:1`); `package.json` has no dependency block |
| Acceptance suite transmits green | Passed / total checks | Guide records 117 of 117 passed, 0 failed, over ~104 s including 1,500 load requests |

**Critical success factors.**

- **The contract stays fixed.** Both responses, their status codes and their exact byte lengths are the interface the README, the tutorial narrative and any external harness depend on; a change to a body string or status silently breaks all three.
- **One response funnel.** Keeping `sendText` (`server.js:49-56`) as the only write site is what preserves header/body discipline and prevents double-writes; a second write path would remove that guarantee.
- **Exit statuses remain meaningful.** A CI step or shell script reads exit 1 for invalid `PORT` and for bind failure, and 0 for a clean shutdown; `process.exitCode` — never `process.exit()` — is what keeps stdout intact while those statuses are honoured.
- **Shutdown stays bounded.** The unref'd one-second grace window is the mechanism that stops a client which never completes a request head from holding CTRL+C open indefinitely.
- **Zero-dependency discipline holds.** Every capability is delivered by the standard library; introducing a package would invalidate both the tutorial premise and the "nothing to install" installation section.
- **Documentation remains executable.** Every command and every printed line in `README.md` corresponds to real behaviour, which is why the README can serve as the acceptance script.

**Key performance indicators.**

| KPI | Target | Source of the measurement |
|---|---|---|
| Contract conformance | 100% of contracted responses match status, headers and byte length | Live request sweep; guide's 26 HTTP contract checks, all passing |
| Request-log fidelity | Exactly one line per handled request, zero for parser-rejected requests | Live stdout capture; guide's 12 logging/failure-path checks |
| Configuration correctness | Every rejected `PORT` value produces one stderr line and exit 1; no accepted value outside 1024–65535 | Live matrix of nine values; guide's 39 port/configuration checks |
| Lifecycle correctness | Exit 1 on failure, exit 0 on clean shutdown, port released, shutdown line last | Live signal test; guide's 9 lifecycle checks |
| Residual risk | Two partially open requirements (N3 memory value, N5 comment inventory) and three path-to-production activities | Guide ch. 1 §1.4 and ch. 2 §2.2, totalling 7.5 remaining hours |


## 1.3 Scope

### 1.3.1 In-Scope

#### Core Features and Functionalities

**Must-have capabilities.** These are the behaviours the delivered system is required to provide; each is implemented in `server.js` and verified against a live process.

| Capability | Requirement it satisfies |
|---|---|
| A single HTTP route, `GET /hello`, returning `200` with `Content-Type: text/plain` and an 11-byte `Hello world` body | The one endpoint the tutorial exists to demonstrate (`server.js:9-11,58-60`) |
| A catch-all `404 Not Found` (9 bytes) for every request that matches no route, including other methods, paths, case variants and trailing slashes | Total, well-defined behaviour for unmatched traffic (`server.js:62-64,84`) |
| Exact-match routing on method **and** parsed pathname, with query strings ignored during matching | A deterministic, documented matching rule (`server.js:66-77`; `README.md:85-91`) |
| One stdout line per handled request, emitted before routing, carrying an ISO-8601 UTC timestamp, the method and the target verbatim | The observability contract an integration harness relies on (`server.js:45-47,71`) |
| `PORT` resolution with default 3000, trimming, digits-only validation, and an inclusive 1024–65535 range | Correct, fail-fast configuration with a single variable (`server.js:17-43`; `README.md:200-222`) |
| One startup line, emitted only after a successful bind | Readiness signalling without polling the socket (`server.js:103-105`) |
| `EADDRINUSE` reported once with exit status 1, distinct from other bind failures | Actionable diagnosis of the most common local failure (`server.js:107-115`) |
| Graceful `SIGINT` shutdown: one line, listener closed, idle connections released, a bounded one-second grace window, exit status 0 unless a failure was already recorded | Bounded, predictable process lifecycle (`server.js:117-156`; `README.md:173-198`) |
| A detail-free `500` on a handler exception, with the cause on stderr only and the process continuing to serve | Fault containment without leaking internals (`server.js:85-100`) |
| Zero external dependencies and no build step | The tutorial's central premise (`package.json` has no dependency block; `README.md:30`) |

**Primary user workflows.**

| Workflow | Steps the user performs |
|---|---|
| Start the server | `node server.js`, or `npm start` because `scripts.start` maps to `node server.js`; or `node .` because `main` names `server.js` — all three were confirmed to bind and print `Server listening on port <PORT>` |
| Verify the contract | `curl -i http://localhost:3000/hello` expects `200` and `Hello world`; `/invalid` and `POST /hello` expect `404`; `/hello?x=1` is `200`; `/hello/` and `/Hello` are `404` (`README.md:57-91`) |
| Reconfigure the port | `PORT=4000 node server.js`; the startup line reflects the override and the same contract answers there (`README.md:93-99`) |
| Observe behaviour | Read the single stdout line per request, in `<ISO-8601 timestamp> <METHOD> <target>` form, with the query string preserved (`README.md:121-131`) |
| Stop the server | CTRL+C, or `kill -INT "$SERVER_PID"` for a backgrounded instance, or `pgrep -f "node server.js"` to recover a lost id; expect the shutdown line last and exit status 0 (`README.md:173-198`) |
| Diagnose a startup failure | A rejected `PORT` or a taken port each produce exactly one stderr line and exit status 1, with no listener created (`README.md:200-230`) |

**Essential integrations.** The system has exactly two runtime boundaries and two toolchain touchpoints.

| Integration | Nature |
|---|---|
| HTTP/1.1 client on loopback | Inbound TCP on `127.0.0.1:<PORT>`; plaintext HTTP/1.1 only (`server.js:6,174`) |
| Console streams | Outbound line-oriented stdout and stderr — the complete operator surface (`server.js:46,104,141` and `86,113,162`) |
| Process signals and exit status | Inbound `SIGINT`; outbound exit status 0 or 1 consumed by the shell or a CI step (`server.js:173,114,121,163`) |
| Node.js and npm CLIs | `node server.js`, `node .` (via `main`) and `npm start` (via `scripts.start`) — the only supported entry points (`package.json:5-8`) |

No outbound network call, data store, identity provider, message broker or third-party service participates in any code path. A case-insensitive scan of `server.js` finds zero occurrences of `https`, `tls`, `auth`, `database`, `sql`, `fs.`, `child_process`, `cluster`, `cors`, `gzip`, `fetch`, `dns`, `net.`, `dotenv` or `process.argv`, and exactly one `require` — the built-in `http` module.

**Key technical requirements.**

- **Runtime.** Node.js 18.0.0 or newer, as declared by `engines.node` (`package.json:9-11`) and documented as a prerequisite (`README.md:18-26`). Verified in this environment on v22.23.5.
- **Standard library only.** One import, `require('http')` (`server.js:1`); no dependency block in `package.json`; no `node_modules` directory in the repository.
- **No build, transpile or bundle step.** The CommonJS source is executed directly.
- **Single environment variable.** `PORT` is the only configuration input (`server.js:159`); no flags, config files or additional variables exist.
- **Plain-text response bodies.** Both contracted bodies are ASCII (`Hello world`, `Not Found`) with `Content-Length` derived from `Buffer.byteLength` (`server.js:54`).
- **Host-bound listener.** The bind address is fixed at `127.0.0.1` (`server.js:6`); the port is the only configurable network parameter.
- **Verification tooling is external and optional.** `curl` is used by the documented verification steps but is not required to run the server (`README.md:59`).

**Implemented but not reachable through the contracted requests.** Three code paths exist and are documented, but no request the README contracts can reach them: the generic non-`EADDRINUSE` bind message (`server.js:111`), the `writableEnded` early return in the response funnel (`server.js:50-52`), and the begun-response teardown in the catch block (`server.js:94-97`). They are in scope as delivered behaviour and are exercised only with injected throws.

#### Implementation Boundaries

**System boundaries.**

| Boundary | Definition |
|---|---|
| Process | Exactly one OS process per running instance; no worker threads, no clustering, no child processes |
| Network | One TCP listener on `127.0.0.1:<PORT>`, plaintext HTTP/1.1; unreachable from other hosts |
| Request surface | One routed endpoint plus a catch-all; request bodies are never read or parsed |
| State | Module scope holds only the server handle, the resolved port and a shutdown latch (`server.js:13-15`); no request value is retained |

**User groups covered.** All users of the system are local operators with shell access to the host: developers learning the `http` module, instructors and technical writers running the documented commands, integration and QA engineers treating the server as a verification target, and maintainers extending the route table. There are no end-user accounts, roles, permissions or identity concepts anywhere in the code.

**Geographic and market coverage.** Coverage is host-local and locale-neutral: the server is not localized, has no currency, date-format or time-zone configuration beyond UTC ISO-8601 logging, and serves two fixed English-language ASCII bodies. There is no regional, regulatory or jurisdictional dimension to the system.

**Data domains included.** The system persists nothing. The only data it handles is transient: the `PORT` string supplied at startup (`server.js:159`), the request line metadata it writes to stdout (timestamp, method, raw target — `server.js:46`), and the resolved port used for the startup and bind-failure messages. No database, file, cache, session or user record exists.

### 1.3.2 Out-of-Scope

**Explicitly excluded features.** Each exclusion below is an absence confirmed by inspection, not an omission by assumption.

| Excluded capability | Evidence of absence |
|---|---|
| Persistence of any kind — database, file I/O, cache, session store | No `fs`, `database`, `sql` or storage import in `server.js`; one `require` in the repository |
| Authentication, authorization, identity, API keys | Zero occurrences of `auth`; no credential, header check or user concept in any code path |
| TLS/HTTPS, certificate handling | Zero occurrences of `https`/`tls`; the listener is plain HTTP on loopback |
| Additional routes, request-body parsing, form or JSON handling | `ROUTES` holds exactly one entry (`server.js:9-11`); no request `data`/`end` listener is registered |
| Static file serving, templating, compression, CORS, redirects | No `fs`, `gzip` or `cors` reference; the single funnel always writes `text/plain` |
| Rate limiting, quotas, throttling, connection accounting | Zero matches for `rate`; no counter or timer per connection |
| Clustering, worker threads, multi-process scaling | No `cluster` or `child_process`; one `listen` call at module scope |
| `SIGTERM` and other signal handling | Only `SIGINT` is registered (`server.js:173`); a `SIGTERM` was observed to terminate the process with exit status 143, bypassing the shutdown line |
| Configuration beyond `PORT` — flags, config files, dotfiles | No `process.argv` or `dotenv` use; `server.js:159` is the sole environment read |
| Automated test suite, linter, formatter, bundler, CI pipeline | `package.json` declares only a `start` script; no test runner, config file or workflow directory exists in the repository |

**Future phase considerations.** The project guide enumerates the remaining work as 7.5 hours across five items, none of which is a new capability: verify the declared Node 18.0.0 engine floor on 18.0.x, reconcile or remove the stale `package-lock.json` so `npm ci` succeeds, record a warmed-process protocol for the memory acceptance measurement, obtain an independent clean-machine walkthrough of `README.md`, and decide the comment-inventory question. The guide's own conclusion is that any move toward a network-facing service "is a new design exercise, not a configuration change" — so multi-route expansion, TLS, authentication, persistence and clustering are future *projects*, not future phases of this one.

**Integration points not covered.** Outbound HTTP clients and service-to-service calls; any database or message broker; identity providers and SSO; observability backends, log shippers, metrics or tracing exporters; health, readiness or status endpoints; reverse proxies, load balancers and API gateways; container images, orchestration manifests and cloud infrastructure definitions. None of these exists in the repository, and no code path would exercise them.

**Unsupported use cases.**

| Use case | Why it is unsupported |
|---|---|
| Internet-facing or multi-host deployment | The listener is fixed to loopback (`server.js:6`) and speaks plaintext HTTP |
| Multi-tenant or authenticated applications | No identity, session or authorization concept exists |
| High availability, horizontal scaling, zero-downtime deploys | Single process, single listener, no cluster or health surface |
| Sustained load or long-lived/streaming responses | Synchronous, total handlers with a one-second shutdown grace window that would cut a longer exchange (`server.js:7,154-155`) |
| Serving binary, large or user-supplied payloads | No request body is read; both responses are fixed ASCII strings |
| Running under Node.js below 18.0.0 | Refused by the declared engine floor; the socket-release calls are also absent before 18.2.0 |
| Installing dependencies or running `npm ci` in a pipeline | The stale lockfile names `hello_world` (`package-lock.json:2,8`) and locks zero packages, so the manifest and lockfile disagree |
| Windows-native process management for background runs | The documented `pgrep`/`kill -INT` recipes are Linux and macOS oriented (`README.md:183-198`) |

**Repository contents outside the system.** Five files in the repository root have no relationship to the server and are excluded from the system's scope: `industry.csv` (a 44-line single-column list of industry labels, referenced by nothing), `LoginTest.java` (a `com.blitzyTest` stub whose `main` body contains a bare, undefined token and cannot compile), `test.py.txt` and `test.txt.txt` (both zero bytes), and the binary assets `sample.doc`, `demo.jpg` and `100Pages.pdf`. The only code files in the repository are `server.js`, `package.json` and `package-lock.json`.


## 1.4 References

**Repository files.**

- `server.js` — the entire implementation (177 lines): configuration constants and the frozen `ROUTES` table (3-11), module state (13-15), `resolvePort` (17-43), `logRequest` (45-47), `sendText` (49-56), `handleHello` (58-60), `handleNotFound` (62-64), `matchRoute` (66-68), `handleRequest` (70-101), `onListening` (103-105), `onServerError` (107-115), `onShutdownComplete` (117-123), `onShutdownGraceExpired` (125-132), `onSigint` (134-156), `start` (158-175) and the module-load invocation (177)
- `README.md` — the user contract: repository identity and "tutorial, not a production template" (1-16), prerequisites (18-26), the no-install section (28-30), execution (32-55), the verification command set and matching rules (57-111), expected output and the complete catalogue of printable lines (113-171), shutdown (173-198), and `PORT` rules (200-230)
- `package.json` — the seven-field manifest: name, version, description, `main`, `scripts.start`, `engines.node`, keywords; no dependency block
- `package-lock.json` — lockfileVersion 3 declaring the contradicting package name `hello_world` (2, 8) and locking zero packages
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — reported delivery state: 88% completion over 63.5 planned hours (ch. 1-2), 117 of 117 acceptance checks (ch. 3), the runtime-validation record with its two warnings (ch. 4), the compliance and divergence record (ch. 5), risks (ch. 6) and the development guide (ch. 9)
- `industry.csv` — 44-line single-column industry label list; cited as a repository file outside the system's scope
- `LoginTest.java` — non-compiling `com.blitzyTest` stub; cited as a repository file outside the system's scope
- `test.py.txt`, `test.txt.txt` — zero-byte files; cited as repository contents outside the system's scope
- `sample.doc`, `demo.jpg`, `100Pages.pdf` — binary assets unrelated to the server; cited as repository contents outside the system's scope

**Repository folders.**

- `` (repository root) — the flat nine-child layout holding the three application files, the documentation folder and the unrelated placeholders and assets
- `blitzy/` — container for the generated documentation; holds one child folder and no code
- `blitzy/documentation/` — holds the single project guide that supplies the acceptance, performance and risk figures quoted in 1.1 and 1.2.3

**Web sources.** None. Every statement in this section rests on the repository files, the project guide, and direct execution of the server in this environment.


# 2. Product Requirements

## 2.1 Feature Catalog

The catalog below is derived exclusively from the delivered code and its observed behaviour: the whole product is `server.js` (177 lines), `package.json` (seven metadata fields) and the operator contract in `README.md`. Sixteen features are identified, each implemented, reachable and verified on Node.js v22.23.5 in this environment; every feature traces to concrete line ranges, and the non-functional characteristics behind them (latency, concurrency, memory, readability) are documented in 2.4 and 2.5 rather than duplicated here.

Two repository-wide facts constrain every entry: the only import in the repository is Node's built-in `http` module (`server.js:1`), and the only runtime configuration is the single `PORT` environment variable (`server.js:159`). Nothing in the repository provides persistence, authentication, TLS, request-body handling, static files, rate limiting, clustering or additional signals, so no feature is catalogued for them.

### 2.1.1 Feature Inventory

| Feature ID | Feature | Category | Priority · Status |
|---|---|---|---|
| F-001 | Single-route dispatch — `GET /hello` → `200` `Hello world` | Request routing and dispatch | Critical · Completed |
| F-002 | Catch-all `404 Not Found` for unmatched requests | Request routing and dispatch | Critical · Completed |
| F-003 | Exact method-and-path matching rule | Request routing and dispatch | Critical · Completed |
| F-004 | Byte-exact response framing through one funnel | Response integrity | Critical · Completed |
| F-005 | Handler-exception containment — detail-free `500` | Response integrity / resilience | High · Completed |
| F-006 | `PORT` resolution with default 3000 | Configuration | Critical · Completed |
| F-007 | `PORT` validation and fail-fast rejection | Configuration | Critical · Completed |
| F-008 | Loopback-only binding on `127.0.0.1` | Configuration / network safety | High · Completed |
| F-009 | Startup readiness reporting | Process lifecycle | High · Completed |
| F-010 | Bind-failure reporting (`EADDRINUSE` and generic) | Process lifecycle | High · Completed |
| F-011 | Graceful `SIGINT` shutdown with bounded grace window | Process lifecycle | Critical · Completed |
| F-012 | Exit-status ownership without `process.exit()` | Process lifecycle | High · Completed |
| F-013 | Per-request access logging | Observability | High · Completed |
| F-014 | Zero-dependency manifest and declared runtime floor | Packaging | High · Completed |
| F-015 | Supported entry points — `node server.js`, `npm start`, `node .` | Packaging / usability | Medium · Completed |
| F-016 | Operator documentation as an executable contract | Documentation | High · Completed |

Status is `Completed` for all sixteen because each is implemented in the tracked sources and reproduced against a live process; the two narrow verification gaps that remain (the declared Node 18.0.0 floor, and the two begun-response branches of F-005) are recorded as gaps G-1 to G-4 in 2.6.2 rather than downgrading the delivered feature.

### 2.1.2 Request Routing and Dispatch Features

**F-001 — Single-Route Dispatch (`GET /hello`)**

| Attribute | Value |
|---|---|
| Feature ID | F-001 |
| Category | Request routing and dispatch |
| Priority | Critical |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | The server resolves one declared route and answers it with status `200`, `Content-Type: text/plain` and the 11-byte body `Hello world`. The route is data in a frozen `ROUTES` array (`server.js:9-11`); `matchRoute` performs the lookup (`server.js:66-68`) and `handleHello` delegates to the shared response funnel (`server.js:58-60`). |
| Business value | The one endpoint is the tutorial's entire teaching payload: it shows the shortest complete request-to-response path in Node's built-in `http` module, with no router, framework or dependency to read first. It also gives an integration harness a deterministic, byte-exact target. |
| User benefits | A reader runs one `curl` command and sees the whole exchange; a QA harness asserts status, headers and byte length without fixtures, databases or credentials. |
| Technical context | Dispatch is `ROUTES.find((route) => route.method === method && route.path === pathname)` against the parsed pathname; the body length is derived from `Buffer.byteLength`, so `Content-Length` is correct by construction (`server.js:54`). Observed live: `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Content-Length: 11`, body `Hello world`, with `Date`, `Connection` and `Keep-Alive` added by Node. |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-003 (matching rule) and F-004 (response framing) — dispatch cannot produce its contracted response without them. |
| System dependencies | Node.js built-in `http` module (`server.js:1`); Node.js `>=18.0.0` per `package.json:9-11`. |
| External dependencies | None. No package, service, credential or data store participates. |
| Integration requirements | Inbound HTTP/1.1 on `127.0.0.1:<PORT>`; reachable only once F-006 resolves a port and F-008 binds the loopback interface. |

**F-002 — Catch-All `404 Not Found`**

| Attribute | Value |
|---|---|
| Feature ID | F-002 |
| Category | Request routing and dispatch |
| Priority | Critical |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | Every request that matches no route is answered `404` with the 9-byte body `Not Found` through the same funnel (`server.js:62-64,84`). |
| Business value | Totality: no request is left unanswered, so a client never sees a hang or an ambiguous empty response, and success is distinguishable from mismatch by status alone. |
| User benefits | A mistyped path is self-evident from the status code, and the README can teach routing and error handling with two curl commands (`README.md:69-91`). |
| Technical context | The catch-all runs after the table lookup misses, so it covers every method, path, case variant and trailing slash without any per-route error handling. Observed live: `/invalid`, `/hello/`, `/Hello`, `POST`/`PUT`/`OPTIONS` `/hello` and `OPTIONS *` all returned `404` with 9 bytes; `HEAD /hello` returned the `404` headers with no body. |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-001 (a route table to miss) and F-004 (the funnel that writes the 404). |
| System dependencies | `http` module; the single `ServerResponse` write path in `sendText` (`server.js:49-56`). |
| External dependencies | None. |
| Integration requirements | Clients and harnesses treat any non-`200` status as "unmatched"; the documented assertion is `404` with `Content-Length: 9`. |

**F-003 — Exact Method-and-Path Matching Rule**

| Attribute | Value |
|---|---|
| Feature ID | F-003 |
| Category | Request routing and dispatch |
| Priority | Critical |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | A request matches a route only when the method string and the parsed pathname equal the route entry. The query string is parsed away and never compared; trailing slash and letter case stay significant (`server.js:66-77`). |
| Business value | The rule is deterministic and fully documented (`README.md:85-91`), so callers predict behaviour without reading the code and cannot depend on URL normalisation the server does not perform. |
| User benefits | No surprise rewriting: a test that expects `404` for `/hello/` receives `404`, verbatim. |
| Technical context | `new URL(req.url, 'http://127.0.0.1')` normalises absolute-form request targets and strips the query before comparison; comparison is strict `===`. Observed live: `/hello?x=1` → `200`; `/hello/` → `404`; `/Hello` → `404`; absolute-form target `http://127.0.0.1:8142/hello` → `200`; `OPTIONS *` → `404` and logged as `OPTIONS *`. |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-001 (the route entries being compared). |
| System dependencies | WHATWG `URL` global and the `http` module's raw `req.url`. |
| External dependencies | None. |
| Integration requirements | Clients must reproduce the exact method, path, case and lack of trailing slash; harnesses may send absolute-form targets or query strings without changing the outcome. |

### 2.1.3 Response Integrity Features

**F-004 — Byte-Exact Response Framing**

| Attribute | Value |
|---|---|
| Feature ID | F-004 |
| Category | Response integrity |
| Priority | Critical |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | Every response — `200`, `404` and `500` — is written by one function, `sendText`, which sets `Content-Type: text/plain`, a `Content-Length` derived from `Buffer.byteLength`, and ends the response; it returns early if the response already ended or its headers were already sent (`server.js:49-56`). |
| Business value | Header and body agree by construction, responses are never chunk-framed, and the application-owned header set is stable enough for clients, documentation and acceptance checks to assert exact bytes. |
| User benefits | `curl -i` output is identical on every run and matches the blocks transcribed in `README.md:133-157`, so the documentation can be used as a test oracle. |
| Technical context | This is the only `writeHead`/`end` site in the file. `Date`, `Connection` and `Keep-Alive` are added by Node, and the README states that separation explicitly (`README.md:161`). Observed bodies and lengths: 11 (`Hello world`), 9 (`Not Found`), 21 (`Internal Server Error`). |

| Dependency | Detail |
|---|---|
| Prerequisite features | None. |
| System dependencies | `http.ServerResponse`; the `Buffer` global. |
| External dependencies | None. |
| Integration requirements | Clients may rely on status, `Content-Type` and `Content-Length` only; Node-owned headers are not part of the contract. |

**F-005 — Handler-Exception Containment**

| Attribute | Value |
|---|---|
| Feature ID | F-005 |
| Category | Response integrity / resilience |
| Priority | High |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | A synchronous throw inside dispatch is caught in `handleRequest`: one stderr line names the cause, a detail-free 21-byte `500` is returned when nothing has been sent, a response whose headers were already sent is torn down instead of left open, and the process keeps serving (`server.js:85-100`). |
| Business value | A single malformed request cannot stop the tutorial server, and internals never reach the client — the failure is disclosed to the operator, not the caller. |
| User benefits | The operator sees the precise cause on stderr; the client sees a stable, generic status that leaks nothing. |
| Technical context | The catch distinguishes three states in order: `res.writableEnded` → return; `res.headersSent` → `res.destroy()`; otherwise `sendText(res, 500, 'Internal Server Error')`. Observed live: `curl --request-target 'http://['` returned `500` with `Content-Length: 21`, produced exactly one stderr line `Request handling failed: Invalid URL` with no stack frame, and the next request was served normally. |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-004 (the funnel used for the `500`). |
| System dependencies | `http`; the WHATWG `URL` parser, which is what throws on an unparsable target. |
| External dependencies | None. |
| Integration requirements | Operators or log shippers can key on the `Request handling failed: ` prefix; clients receive no diagnostic detail. |

### 2.1.4 Configuration and Binding Features

**F-006 — `PORT` Resolution with Default 3000**

| Attribute | Value |
|---|---|
| Feature ID | F-006 |
| Category | Configuration |
| Priority | Critical |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | The listen port is read once at startup from `process.env.PORT`; when the variable is unset the server uses `DEFAULT_PORT` 3000 (`server.js:3,17-20,159`). |
| Business value | A single environment variable governs the only environment-sensitive behaviour of the product — there is no configuration file, CLI flag or secret store to manage. |
| User benefits | `node server.js` works with no setup at all; `PORT=4000 node server.js` moves the server when 3000 is taken. |
| Technical context | `server.js:159` is the only `process.env` read in the repository. The resolved port is reused verbatim in the startup line and the bind-failure line. Observed live: `PORT=" 8137 "` bound 8137 (trimmed) and `PORT=08138` bound 8138 (leading zeros accepted). The 3000 default is code-declared; a live default run was not performed here because port 3000 was occupied, which the project guide also records as unexercised (guide ch. 3, "Not Covered"). |

| Dependency | Detail |
|---|---|
| Prerequisite features | None; F-007 validates the resolved value. |
| System dependencies | `process.env`; the operating system's port space. |
| External dependencies | The operator's shell environment or process supervisor — the only outside input the product accepts. |
| Integration requirements | A launcher, container or CI job overrides the port by exporting `PORT`; no other variable is read. |

**F-007 — `PORT` Validation and Fail-Fast Rejection**

| Attribute | Value |
|---|---|
| Feature ID | F-007 |
| Category | Configuration |
| Priority | Critical |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | A set `PORT` must trim to digits only, convert to an integer within 1024–65535 inclusive, or the process prints one stderr line and sets exit status 1 before any server object exists (`server.js:17-43,159-165`). |
| Business value | Misconfiguration fails loudly and early instead of binding an unintended port, silently defaulting, or surfacing later as a confusing runtime symptom. |
| User benefits | The message quotes the offending value and the acceptable range, so the fix is obvious from the line alone (`README.md:216-222`). |
| Technical context | The digits-only regex runs before `Number()` because `Number('')` is 0 and `Number('3e3')` is 3000; control characters are escaped as `\uXXXX` so a rejected value still prints exactly one line. Observed live: `abc`, `80`, `1023`, `65536`, `""` (set-but-empty), `3000.0`, `3e3`, `0x1F90` and `+3000` each exited 1 with 0 bytes on stdout and exactly one stderr line; `PORT=$'30\n00'` produced `Invalid PORT value "30\u000a00". …`. |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-006 (the resolved value being validated). |
| System dependencies | `Number`, `RegExp`; no external validator. |
| External dependencies | None. |
| Integration requirements | Shell scripts, CI steps and supervisors assert on exit status 1 and the `Invalid PORT value ` message prefix. |

**F-008 — Loopback-Only Binding**

| Attribute | Value |
|---|---|
| Feature ID | F-008 |
| Category | Configuration / network safety |
| Priority | High |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | The single listener binds `HOST` `127.0.0.1` (`server.js:6,174`), so the reachable surface is confined to the host that runs the process. |
| Business value | The teaching artefact cannot be reached from another machine and carries no exposure to manage, which is what lets it be published as a plain tutorial. |
| User benefits | Safe to run on a shared or corporate laptop; no firewall, certificate or network configuration is involved. |
| Technical context | `HOST` is a module constant, not configurable. The repository contains one `listen` call, one `require`, and no outbound client, `dns`, `net` or `fs` use. `README.md` troubleshooting notes that clients should target `127.0.0.1`, because `localhost` may resolve to `::1` first (`README.md:456` in the guide's troubleshooting table; `README.md` §Shutdown). |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-006 (the port bound on that interface). |
| System dependencies | Node's `net` stack via `http.listen`. |
| External dependencies | None. |
| Integration requirements | Clients connect to `127.0.0.1:<PORT>`; nothing outside the host can reach the listener. |

### 2.1.5 Process Lifecycle Features

**F-009 — Startup Readiness Reporting**

| Attribute | Value |
|---|---|
| Feature ID | F-009 |
| Category | Process lifecycle |
| Priority | High |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | Exactly one stdout line, `Server listening on port <PORT>`, is printed from the `listen` callback, so it appears only after the port has actually been bound (`server.js:103-105,174`). |
| Business value | Readiness is observable from the log stream, so a supervisor, script or reader needs no socket probe to know when to send requests. |
| User benefits | The message names the port in effect, which confirms whether an override or the default applied. |
| Technical context | `onListening` is passed as the third argument to `listen`; a failed bind never prints it. Observed live: exactly one startup line for each successful start, with 0 bytes on stderr for a healthy start. |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-006 (the port to report) and the successful-bind path governed by F-010. |
| System dependencies | `http.Server` `'listening'` event; `console`/stdout. |
| External dependencies | None. |
| Integration requirements | Readiness polling greps stdout for `Server listening on port`; the line is also the first entry of the documented console catalogue (`README.md:165`). |

**F-010 — Bind-Failure Reporting**

| Attribute | Value |
|---|---|
| Feature ID | F-010 |
| Category | Process lifecycle |
| Priority | High |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | Bind failures arrive asynchronously as an `'error'` event, so the listener is attached before `listen()`; `EADDRINUSE` produces a dedicated line naming the port, any other bind error a generic `Failed to start server: <message>` line, and both set exit status 1 (`server.js:107-115,172`). |
| Business value | The most common local failure — a port already held — is diagnosed in one actionable line, distinct from an invalid configuration, and never appears as an uncaught exception. |
| User benefits | The reader knows immediately whether to stop the other process or choose another port (`README.md:224-230`). |
| Technical context | Observed live: a second instance on a held port printed `Failed to start server: port 8123 is already in use (EADDRINUSE).` on stderr once and exited 1, with no startup line. The generic branch (`server.js:111`) is unreachable by any configuration, because the host is fixed to loopback and every port below 1024 is rejected before a bind is attempted. |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-006 and F-007 (a resolved, valid port must exist before a bind is attempted). |
| System dependencies | Operating-system socket errors surfaced by Node's `net` layer. |
| External dependencies | The OS port table — whatever else holds the port on the host. |
| Integration requirements | Automation keys on exit status 1 together with the `Failed to start server: ` prefix, and expects stdout to be empty. |

**F-011 — Graceful `SIGINT` Shutdown with Bounded Grace Window**

| Attribute | Value |
|---|---|
| Feature ID | F-011 |
| Category | Process lifecycle |
| Priority | Critical |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | `SIGINT` prints one `Server shutting down` line, latches so a repeat signal is absorbed, closes the listener, releases idle connections, and closes anything still open when an unref'd 1000 ms grace timer expires; the process then exits 0 (`server.js:117-156`). |
| Business value | CTRL+C becomes a safe, bounded stop: in-flight answers finish, a client that never completes a request cannot hang the process, and the port is released for an immediate restart. |
| User benefits | No zombie process to hunt down and no "port in use" surprise on the next start. |
| Technical context | `shuttingDown` absorbs repeats; `closeIdleConnections` and `closeAllConnections` are called only when present, because both postdate the declared engine floor (`server.js:146-149,129-131`); the grace timer is `unref()`'d so it cannot itself hold the loop open. Observed live: two `SIGINT` signals produced exactly one shutdown line and exit status 0; the port was rebound on the next start immediately. The guide records 6–8 ms to exit with idle keep-alive sockets and about 1,030 ms with a half-sent request head (guide ch. 5, D4). |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-012 (exit-status ownership) and F-009 (a bound listener to close). |
| System dependencies | Node's `process` signal handling and `http.Server.close`; Node `>=18.2.0` for the two guarded socket-release calls. |
| External dependencies | The terminal's CTRL+C, or `kill -INT` from a shell or supervisor. |
| Integration requirements | Supervisors should signal with `SIGINT`; `SIGTERM` is deliberately not trapped and terminates the process with status 143. |

**F-012 — Exit-Status Ownership without `process.exit()`**

| Attribute | Value |
|---|---|
| Feature ID | F-012 |
| Category | Process lifecycle |
| Priority | High |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | The process never calls `process.exit()`; it assigns `process.exitCode` and lets the event loop drain, and a completed shutdown writes 0 only when no failure status was recorded earlier (`server.js:114,117-123,163`). |
| Business value | Exit statuses stay machine-readable for shells and CI while buffered console output is never truncated, which matters because the console contract is the product's only operator surface. |
| User benefits | Redirected or piped logs arrive complete, and a script can branch on `$?` with confidence. |
| Technical context | Observed live statuses: 0 after a clean `SIGINT` shutdown (including a repeated signal), 1 for an invalid `PORT` and for `EADDRINUSE`, and 143 for an untrapped `SIGTERM`. The project guide records that a `process.exit(0)` implementation delivered 65,536 of 300,001 bytes through a pipe before leaving (guide ch. 5, D3), which is the reason this design was chosen. |

| Dependency | Detail |
|---|---|
| Feature ID | F-012 |
| Prerequisite features | None. |
| System dependencies | Node's `process.exitCode` semantics and default event-loop drain. |
| External dependencies | The shell, script or CI step that reads the exit status. |

| Integration requirements | Automation treats 0 and 1 as the contract, and any other status (143 on `SIGTERM`) as an externally caused termination. |
|---|---|

### 2.1.6 Observability Feature

**F-013 — Per-Request Access Logging**

| Attribute | Value |
|---|---|
| Feature ID | F-013 |
| Category | Observability |
| Priority | High |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | One stdout line is written per handled request, before routing, in the form `<ISO-8601 UTC timestamp with milliseconds> <METHOD> <target verbatim>` (`server.js:45-47,71`). |
| Business value | The log is the product's only runtime observable and the hook an external harness uses to confirm a request reached the application and how it was routed. |
| User benefits | The reader sees routing decisions live in the terminal and can correlate a curl command with the line it produced (`README.md:121-131`). |
| Technical context | `new Date().toISOString()`, `req.method` and the raw `req.url` are concatenated, so the query string and absolute-form targets appear exactly as sent. Observed live: `2026-11-24T12:42:14.762Z GET /hello`, one line per handled request including all 404s, `GET /hello?x=1` preserved verbatim, `OPTIONS *` logged as `OPTIONS *`, and no line for a request line Node's parser rejected with `400`. |

| Dependency | Detail |
|---|---|
| Prerequisite features | None; the log is emitted before routing, so it holds even when no route matches. |
| System dependencies | `console.log` and stdout. |
| External dependencies | None. |
| Integration requirements | Consumers parse whitespace-separated fields; the target field is the remainder of the line because it may contain spaces or absolute URLs. |

### 2.1.7 Packaging, Entry-Point and Documentation Features

**F-014 — Zero-Dependency Manifest and Declared Runtime Floor**

| Attribute | Value |
|---|---|
| Feature ID | F-014 |
| Category | Packaging |
| Priority | High |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | `package.json` carries exactly seven metadata fields — `name`, `version`, `description`, `main`, `scripts.start`, `engines.node` and `keywords` — with no dependency block of any kind, and the repository's only import is Node's built-in `http` (`package.json:1-13`; `server.js:1`). |
| Business value | There is no install step, no build step, no lockfile resolution to get wrong and no supply-chain surface; the tutorial premise that nothing needs installing holds literally (`README.md:30`). |
| User benefits | Copying the files into a directory is the whole setup, and the server runs on any conforming Node.js runtime. |
| Technical context | `engines.node` is `>=18.0.0`, `main` is `server.js`, `scripts.start` is `node server.js`; no `type` field, so the file is CommonJS executed directly. The tracked `package-lock.json` still declares the pre-existing name `hello_world` and locks zero packages (`package-lock.json:2,8`), so `npm ci` cannot succeed even though nothing is installed — recorded as gap G-1 in 2.6.2. |

| Dependency | Detail |
|---|---|
| Prerequisite features | None. |
| System dependencies | A Node.js runtime `>=18.0.0`; npm only for the `npm start` entry point. |
| External dependencies | None; no registry lookup occurs at run time. |
| Integration requirements | Pipelines must not run `npm ci` until the lockfile is reconciled; `node server.js` and `npm start` need no install. |

**F-015 — Supported Entry Points**

| Attribute | Value |
|---|---|
| Feature ID | F-015 |
| Category | Packaging / usability |
| Priority | Medium |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | The same process starts three documented ways: `node server.js`, `npm start` (through `scripts.start`) and `node .` (through `main`) — `package.json:5-8`, `README.md:32-55`. |
| Business value | The artefact matches how readers and tooling actually launch Node projects, so neither an npm-centric nor a node-centric workflow has to adapt. |
| User benefits | One command to remember, whichever habit the reader has. |
| Technical context | Observed live: `npm start` echoed its banner and then `Server listening on port 8140`; `node .` printed `Server listening on port 8141` with no banner; `node server.js` printed the line directly. All three bind identically and serve the same contract. |

| Dependency | Detail |
|---|---|
| Prerequisite features | F-014 (the `main` and `scripts.start` fields). |
| System dependencies | npm, bundled with Node.js, for `npm start` only. |
| External dependencies | None. |
| Integration requirements | Harnesses may launch any of the three; the readiness line and the exit statuses are identical. |

**F-016 — Operator Documentation as an Executable Contract**

| Attribute | Value |
|---|---|
| Feature ID | F-016 |
| Category | Documentation |
| Priority | High |
| Status | Completed |

| Aspect | Detail |
|---|---|
| Overview | `README.md` is the complete operator contract: the repository's two original identity lines, then eight sections — Purpose, Prerequisites, Installation, Execution, Testing, Expected Output, Shutdown and PORT Configuration — including the exhaustive catalogue of every line the server can print (`README.md:1-231`, catalogue at `README.md:165-171`). |
| Business value | The documentation doubles as the acceptance script: the same commands a reader runs are the ones the project guide executed, so documentation drift becomes a test failure rather than a slow decay. |
| User benefits | One page answers every "what should I see" question, with response blocks transcribed from real output. |
| Technical context | Eight level-two sections in order; twelve fenced command blocks; verified 200, 404 and 500 blocks; explicit separation of application-owned headers from Node's (`README.md:161`). The project guide records that every fenced block parses and that the documented outputs reproduce (guide ch. 3, entry-points category). |

| Dependency | Detail |
|---|---|
| Prerequisite features | Every behavioural feature it documents — principally F-001 to F-013. |
| System dependencies | None at run time; `curl` is used by the verification steps but is not required to run the server. |
| External dependencies | None. |
| Integration requirements | Documentation only; no runtime dependency on it. |


## 2.2 Functional Requirements Table

Every requirement below is expressed so that a single command or code inspection decides pass or fail, and every acceptance criterion quoted as "observed" was executed against the server on Node.js v22.23.5 in this environment. Requirement IDs follow `F-XXX-RQ-YYY`; priority uses Must-Have / Should-Have / Could-Have and complexity High / Medium / Low. Performance figures are those recorded and measured; no target is stated that the repository does not exhibit.

### 2.2.1 F-001 Single-Route Dispatch Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-001-RQ-001 | Answer `GET /hello` with `200`, `Content-Type: text/plain` and the 11-byte body `Hello world`. | `curl -i http://127.0.0.1:<PORT>/hello` returns `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Content-Length: 11` and a body of exactly 11 bytes reading `Hello world`. | Must-Have / Low |
| F-001-RQ-002 | Resolve the handler from the frozen `ROUTES` table rather than from per-path control flow, so a new endpoint is a table entry. | `server.js:9-11` applies `Object.freeze` to both the array and its entry; the file contains exactly one `listen(` and dispatch performs a lookup (`ROUTES.find`, `server.js:67`). | Should-Have / Low |
| F-001-RQ-003 | Produce byte-identical responses across repeated and concurrent requests, with no chunked framing. | Repeated and 100-parallel `GET /hello` requests all return `200` with `Content-Length: 11` and no `Transfer-Encoding` header (guide ch. 3 records 100 of 100 `200`). | Must-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-001-RQ-001 | HTTP method `GET`; request pathname `/hello`; request body never read. | Status `200`; headers `Content-Type: text/plain`, `Content-Length: 11`, plus Node's `Date`, `Connection`, `Keep-Alive`; body `Hello world`. | Synchronous handler with no I/O; guide records median latency 0.000472 s against a 0.010 s bar (about 21× margin). No data stored; the body is a string literal. |
| F-001-RQ-002 | The frozen route entry `{ method, path, handler }`. | A handler function reference, or no match. | Table lookup over one entry is constant-time; adding a route adds one array element and no branch. |
| F-001-RQ-003 | Identical repeated requests. | Identical status, headers and body bytes each time. | Framing is fixed-length, not chunked, so a client can size the body from the header alone. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-001-RQ-001 | Only `GET` on the exact path `/hello` reaches this handler (see F-003). | No request content is validated because none is read. | Body is a fixed ASCII literal and no request data is reflected; nothing is logged beyond method and target (F-013). |
| F-001-RQ-002 | The route table is immutable at run time, so routes cannot be added or replaced by request handling. | Not applicable. | No dynamic code evaluation, no `eval`, no plugin loading. |
| F-001-RQ-003 | Response length is derived from the body itself (`Buffer.byteLength`), so header and body cannot disagree. | Not applicable. | No compression, caching or content negotiation is advertised. |

### 2.2.2 F-002 Catch-All 404 Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-002-RQ-001 | Answer every request whose pathname matches no route with `404`, `Content-Type: text/plain` and the 9-byte body `Not Found`. | `/invalid`, `/hello/` and `/Hello` each return `404` with `Content-Length: 9` and a 9-byte body; observed live. | Must-Have / Low |
| F-002-RQ-002 | Apply the catch-all to every non-matching method and to unusual request targets. | `POST`, `PUT`, `OPTIONS` and `DELETE` on `/hello` return `404`; `HEAD /hello` returns `404` headers with no body; `OPTIONS *` returns `404`; observed live. | Must-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-002-RQ-001 | Any method and pathname that no `ROUTES` entry matches. | Status `404`; `Content-Type: text/plain`; `Content-Length: 9`; body `Not Found`. | Same synchronous path as a hit; no additional work beyond the failed lookup. No data retained. |
| F-002-RQ-002 | Any HTTP method token Node's parser accepts, including `OPTIONS *` and `HEAD`. | `404` in every case; `HEAD` carries headers and no body per HTTP semantics. | Constant work per request; unmatched traffic cannot accumulate state. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-002-RQ-001 | Unmatched requests are answered, never dropped, so no client waits on a silent connection. | Not applicable. | The 404 body is a fixed literal; nothing about the requested path is echoed back. |
| F-002-RQ-002 | Method matching is exact, so a method change alone makes a known path unknown. | Method and path are compared as strings, with no normalisation. | Requests Node's parser rejects (`400`, `431`) never reach the application and are not logged. |

### 2.2.3 F-003 Exact Method-and-Path Matching Rule Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-003-RQ-001 | Ignore the query string when matching. | `GET /hello?x=1` returns `200` with `Hello world`; observed live. | Must-Have / Low |
| F-003-RQ-002 | Treat a trailing slash as significant. | `GET /hello/` returns `404` with `Not Found`; observed live. | Must-Have / Low |
| F-003-RQ-003 | Match the path case-sensitively. | `GET /Hello` returns `404` with `Not Found`; observed live. | Must-Have / Low |
| F-003-RQ-004 | Match on the parsed pathname, so an absolute-form request target resolves like an origin-form one. | `curl --request-target 'http://127.0.0.1:<PORT>/hello'` returns `200`; observed live. | Should-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-003-RQ-001 | Raw target `/hello?x=1`. | The parsed `URL` object's `pathname` is `/hello`, which matches. | One `URL` construction per request; no parsing of the query values. |
| F-003-RQ-002 | Raw target `/hello/`. | `pathname` `/hello/` matches no route path. | No normalisation pass is performed. |
| F-003-RQ-003 | Raw target `/Hello`. | Strict equality fails against `/hello`. | No case folding is performed. |
| F-003-RQ-004 | Absolute-form target such as `http://127.0.0.1:8142/hello`. | `pathname` is `/hello`; the request is routed and the raw target is still logged verbatim. | Parsing cost is per request and independent of the target form. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-003-RQ-001 | The query string never influences routing. | Not validated; discarded before comparison. | Query contents are never parsed, stored or acted on, so no injection surface exists there. |
| F-003-RQ-002 | Documented explicitly in `README.md:88-91` so callers do not assume normalisation. | Comparison is exact string equality. | None beyond the fixed response. |
| F-003-RQ-003 | Documented explicitly in `README.md:88-91`. | Comparison is exact string equality. | None beyond the fixed response. |
| F-003-RQ-004 | The parsed pathname, not the raw target, is authoritative for routing. | An unparsable target throws and is handled by F-005-RQ-001. | The raw target is written to stdout (F-013); it is never reflected to the client. |

### 2.2.4 F-004 Byte-Exact Response Framing Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-004-RQ-001 | Write every response through one funnel that sets `Content-Type: text/plain` and a `Content-Length` derived from the body's byte length. | `server.js` contains exactly one `writeHead`/`end` site (`server.js:54-55`); the three responses carry `Content-Length` 11, 9 and 21 respectively; observed live. | Must-Have / Low |
| F-004-RQ-002 | Refuse a second write when the response has already ended or its headers were already sent. | `sendText` returns before writing when `res.writableEnded` or `res.headersSent` is true (`server.js:50-52`). | Could-Have / Medium |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-004-RQ-001 | Status code and body string supplied by the calling handler. | `writeHead(status, { 'Content-Type': 'text/plain', 'Content-Length': <bytes> })` followed by `end(body)`. | No streaming or chunking; the body is a literal of at most 21 bytes. |
| F-004-RQ-002 | The current `ServerResponse` state. | No write, no throw; the existing response is left as it is. | Constant-time state checks before every write. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-004-RQ-001 | The application owns only status, `Content-Type` and `Content-Length`; `Date`, `Connection` and `Keep-Alive` are Node's (`README.md:161`). | Byte length is computed from the body, so header and body cannot diverge. | No `Server` banner, no version disclosure, no charset surprises beyond the fixed `text/plain`. |
| F-004-RQ-002 | Guarded writes protect against a handler that writes before throwing; unreachable from the contracted requests because both handlers are synchronous and total. | Not applicable. | Prevents a half-written response from being completed with a contradictory status. |

### 2.2.5 F-005 Handler-Exception Containment Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-005-RQ-001 | Answer a request whose target the URL parser rejects with `500` and the constant 21-byte body `Internal Server Error`, containing no diagnostic detail. | `curl --request-target 'http://['` returns `500`, `Content-Length: 21` and the constant body; observed live. | Must-Have / Low |
| F-005-RQ-002 | Report the cause once on stderr, without a stack trace, prefixed `Request handling failed: `. | Exactly one stderr line `Request handling failed: Invalid URL` for the failing request; observed live. | Must-Have / Low |
| F-005-RQ-003 | Keep serving after a handled failure. | The request immediately after the failing one returns `200` with `Hello world`; observed live. | Must-Have / Low |
| F-005-RQ-004 | Tear down a response whose headers were already sent rather than leave the exchange open, and write nothing when the response has already ended. | `server.js:88-97` destroys the socket when `res.headersSent` and returns when `res.writableEnded`; exercised only with injected throws (guide ch. 4). | Could-Have / Medium |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-005-RQ-001 | A request target that makes `new URL(req.url, 'http://127.0.0.1')` throw. | Status `500`; `Content-Type: text/plain`; `Content-Length: 21`; body `Internal Server Error`. | Failure path adds one caught exception per bad request; no state retained. |
| F-005-RQ-002 | The thrown `Error`. | One stderr line containing `error.message` only. | Constant work; no stack serialisation. |
| F-005-RQ-003 | Any subsequent request. | Normal routing outcome. | The process holds no failure state, so recovery is automatic. |
| F-005-RQ-004 | A throw raised after headers were sent or after the response ended. | Socket destroyed, or nothing written. | Bounded: the connection is released rather than held open. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-005-RQ-001 | Internal detail is disclosed only to the operator, never in the HTTP response. | The body is a constant, so no exception text can leak. | Prevents information disclosure through error bodies; no stack frames in output. |
| F-005-RQ-002 | The `Request handling failed: ` prefix is the stable operator marker. | Only the message field is printed, not the stack. | Keeps filesystem paths and internal frames out of logs. |
| F-005-RQ-003 | One bad request must not stop the server. | Not applicable. | Availability of the single-process server is preserved. |
| F-005-RQ-004 | No half-open exchange is left behind. | Not applicable. | Prevents resource retention from an unfinished response. |

### 2.2.6 F-006 `PORT` Resolution Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-006-RQ-001 | Default to port 3000 when `PORT` is not set. | `DEFAULT_PORT = 3000` (`server.js:3`) is returned when the variable is `undefined` (`server.js:18-20`); on a host with port 3000 free, `node server.js` prints `Server listening on port 3000`. | Must-Have / Low |
| F-006-RQ-002 | Use the supplied value after trimming, accepting leading zeros. | `PORT=" 8137 "` binds 8137 and `PORT=08138` binds 8138; observed live in the startup line. | Must-Have / Low |
| F-006-RQ-003 | Read configuration from `PORT` alone. | `server.js` contains exactly one `process.env` read (`server.js:159`) and no `process.argv`, config file or additional variable use. | Must-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-006-RQ-001 | `process.env.PORT === undefined`. | `{ port: 3000 }`. | Resolved once at startup; no per-request cost. |
| F-006-RQ-002 | A string such as `" 8137 "` or `"08138"`. | `{ port: 8137 }`, `{ port: 8138 }`; the resolved number appears in the startup and bind-failure lines. | Resolved once at startup. |
| F-006-RQ-003 | The process environment. | One resolved port number. | Constant work; no file or network access. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-006-RQ-001 | The default applies only when the variable is absent; a set-but-empty value is a mistake and is rejected (F-007-RQ-002). | Absence is distinguished from emptiness. | No credential, secret or environment value other than `PORT` is read. |
| F-006-RQ-002 | Surrounding whitespace is not significant; leading zeros are not significant. | Trimmed before validation. | The resolved integer, not the raw string, is used for binding. |
| F-006-RQ-003 | One variable is the entire configuration surface. | Not applicable. | No secrets handling, no configuration file permissions to manage. |

### 2.2.7 F-007 `PORT` Validation Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-007-RQ-001 | Reject any value that is not digits-only or not an integer in 1024–65535 with one stderr line and exit status 1, before a listener exists. | `PORT=abc`, `3000.0`, `3e3`, `0x1F90`, `+3000`, `1023` and `65536` each exit 1 with 0 bytes on stdout and exactly one stderr line; observed live. | Must-Have / Low |
| F-007-RQ-002 | Reject a set-but-empty value instead of defaulting. | `PORT=` exits 1 with `Invalid PORT value "". PORT must be an integer between 1024 and 65535.`; observed live. | Must-Have / Low |
| F-007-RQ-003 | Render control characters in the rejected value as `\uXXXX` so the rejection is still exactly one line. | `PORT=$'30\n00'` prints `Invalid PORT value "30\u000a00". …` as a single line; observed live. | Should-Have / Low |
| F-007-RQ-004 | Refuse privileged ports before any bind attempt. | `PORT=80` exits 1 with the invalid-value line; no socket is opened, even with elevated privileges. | Must-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-007-RQ-001 | Raw `PORT` string. | `{ error: "Invalid PORT value \"<value>\". PORT must be an integer between 1024 and 65535." }`, one stderr line, `process.exitCode = 1`, no server created. | Rejection happens before `http.createServer`, so start-up cost is a few string operations. |
| F-007-RQ-002 | `""`. | Same rejection shape, quoting the empty value. | As above. |
| F-007-RQ-003 | A value containing `\u0000`–`\u001f`, `\u007f`–`\u009f`, `\u2028` or `\u2029`. | Escaped rendering inside the quoted value. | One escape pass over the value; cost independent of server state. |
| F-007-RQ-004 | A numeric value below 1024. | Rejection line and exit status 1. | No bind syscall is attempted. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-007-RQ-001 | The digits-only test must run before numeric conversion, because `Number('')` is 0 and `Number('3e3')` is 3000 (`server.js:31-35`). | `/^\d+$/` on the trimmed value, then `Number.isInteger` and range check. | No privileged port can be requested by configuration. |
| F-007-RQ-002 | An empty value is an operator error, not an absence. | Emptiness is rejected by the digits-only test. | Prevents a silent fallback to a well-known port. |
| F-007-RQ-003 | The rejection must stay one line so a log consumer sees exactly one record. | Control characters are escaped, never emitted raw. | Prevents log-line forgery through the environment value (CWE-117). |
| F-007-RQ-004 | Privileged ports are out of scope for the product. | Range check starts at 1024. | No elevation, capability or privileged bind is required or possible. |

### 2.2.8 F-008 Loopback-Only Binding Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-008-RQ-001 | Bind only `127.0.0.1`. | `HOST` is the constant `'127.0.0.1'` (`server.js:6`) and is passed to the only `listen` call (`server.js:174`); the port is not reachable from another host. | Must-Have / Low |
| F-008-RQ-002 | Make no outbound connection and open no other socket. | The repository contains one `require('http')`, one `listen` call, and no `http.request`, `net`, `dns` or `fetch` use. | Must-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-008-RQ-001 | Resolved port number. | A TCP listener on `127.0.0.1:<PORT>`. | Bind cost is one syscall at startup; no per-request network work beyond the loopback exchange. |
| F-008-RQ-002 | None. | No outbound traffic under any code path. | Zero network egress; no timeouts or retries to manage. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-008-RQ-001 | The bind address is not configurable, so the product cannot be exposed by configuration alone. | Not applicable. | Removes remote attack surface; appropriate for a local teaching artefact. |
| F-008-RQ-002 | No upstream, broker or third-party API participates. | Not applicable. | No credential, API key or secret exists in the repository. |

### 2.2.9 F-009 Startup Readiness Reporting Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-009-RQ-001 | Print exactly one `Server listening on port <PORT>` line on stdout, only after a successful bind. | One line appears per successful start; a failed start prints none; observed live. | Must-Have / Low |
| F-009-RQ-002 | Write nothing to stderr during a healthy start. | stderr is 0 bytes for a successful start; observed live. | Must-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-009-RQ-001 | The `'listening'` event delivered to the `listen` callback. | `stdout: Server listening on port <resolved port>`. | Emitted once per process; the listener is ready for requests when it appears. |
| F-009-RQ-002 | None. | Empty stderr. | No warnings, deprecation notices or diagnostics on the success path. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-009-RQ-001 | Readiness is signalled positively, so a supervisor needs no socket probe. | The line reports the resolved port, which confirms the effective configuration. | Discloses only the loopback port, no host detail beyond it. |
| F-009-RQ-002 | stderr is reserved for failures, so any stderr byte on start-up is a defect signal. | Not applicable. | None beyond the above. |

### 2.2.10 F-010 Bind-Failure Reporting Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-010-RQ-001 | Report `EADDRINUSE` once, naming the port, and exit with status 1. | A second instance on a held port prints `Failed to start server: port 8123 is already in use (EADDRINUSE).` on stderr and exits 1 with no startup line; observed live. | Must-Have / Low |
| F-010-RQ-002 | Report any other bind error once as `Failed to start server: <message>` and exit with status 1. | `server.js:111` supplies the generic branch; unreachable by any configuration because the host is fixed to loopback and privileged ports are pre-rejected. | Could-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-010-RQ-001 | An `'error'` event whose `code` is `EADDRINUSE`. | One stderr line naming the resolved port; `process.exitCode = 1`; empty stdout. | Reported asynchronously as soon as the bind fails, with no retry loop. |
| F-010-RQ-002 | Any other `'error'` event. | One stderr line carrying the exception message; `process.exitCode = 1`. | As above. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-010-RQ-001 | The `'error'` listener must be attached before `listen()`; otherwise the failure surfaces as an uncaught exception (`server.js:170-172`). | The resolved port is quoted so the operator knows which port to free. | Reveals only the local port, no path or process identity. |
| F-010-RQ-002 | The generic branch exists as a safety net, not a supported scenario. | Not applicable. | The message is the exception text, which Node produces without credentials. |

### 2.2.11 F-011 Graceful `SIGINT` Shutdown Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-011-RQ-001 | On `SIGINT`, print one `Server shutting down` line, close the listener, and exit with status 0. | Observed live: the shutdown line is printed and `$?` is 0 after `kill -INT`. | Must-Have / Medium |
| F-011-RQ-002 | Absorb repeated signals so shutdown happens once and prints once. | Two consecutive `SIGINT` signals produced exactly one shutdown line and one exit; observed live. | Should-Have / Low |
| F-011-RQ-003 | Release idle keep-alive connections immediately. | `server.closeIdleConnections` is called when available (`server.js:147-149`); guide records 6–8 ms to exit with idle sockets open. | Should-Have / Low |
| F-011-RQ-004 | Bound the shutdown: in-flight work may finish within a 1000 ms grace window, after which remaining connections are closed. | `SHUTDOWN_GRACE_MS = 1000` with an unref'd timer (`server.js:7,154-155`); guide records about 1,030 ms to exit against a half-sent request head. | Must-Have / Medium |
| F-011-RQ-005 | Release the port so the next start can rebind immediately. | After `SIGINT`, a new instance bound the same port successfully; observed live on port 8146. | Must-Have / Low |
| F-011-RQ-006 | Leave other signals untrapped. | `SIGTERM` terminates the process with status 143 and prints no shutdown line; observed live. | Could-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-011-RQ-001 | `SIGINT` delivered to the process. | `stdout: Server shutting down`; listener closed; exit status 0. | Guide records 6–8 ms with idle keep-alive sockets open. |
| F-011-RQ-002 | A second `SIGINT` while `shuttingDown` is true. | No output, no second `close`. | Constant-time guard. |
| F-011-RQ-003 | Idle keep-alive sockets. | Sockets ended at once. | Removes the `keepAliveTimeout` wait from the exit path. |
| F-011-RQ-004 | A connection that never completes a request head. | Connections closed when the timer fires; exit follows. | Shutdown bounded at about one second for every client state. |
| F-011-RQ-005 | The closed server. | The port is free for rebinding. | No lingering listener after exit. |
| F-011-RQ-006 | `SIGTERM`. | Default termination, exit status 143. | Out of the product's control by design. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-011-RQ-001 | In-flight requests are allowed to finish; new connections are not accepted once shutdown begins. | Not applicable. | No forced kill of the process or of active responses on the normal path. |
| F-011-RQ-002 | A user pressing CTRL+C twice must not produce two shutdown records. | The `shuttingDown` latch is the single guard (`server.js:137-142`). | Prevents duplicate control actions on a shared resource. |
| F-011-RQ-003 | Idle sockets must not delay the exit. | Only called when the method exists (`typeof … === 'function'`). | Not applicable. |
| F-011-RQ-004 | Bounded shutdown is what stops a client from holding the terminal; a handler needing longer than the window would be cut (guide ch. 6). | The timer is `unref()`'d so it cannot itself keep the process alive. | Not applicable. |
| F-011-RQ-005 | A clean stop must not leave the port occupied. | Verified by an immediate rebind. | Not applicable. |
| F-011-RQ-006 | `SIGTERM` handling is explicitly out of scope, so supervisors should send `SIGINT`. | Only `SIGINT` is registered (`server.js:173`). | Unhandled termination cannot truncate in-flight responses gracefully — a documented limitation. |

### 2.2.12 F-012 Exit-Status Ownership Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-012-RQ-001 | Never call `process.exit()`; set `process.exitCode` and let the event loop drain, so all buffered console output survives. | `grep -n "process.exit(" server.js` finds no call; only assignments at `server.js:114,121,163`; redirected output arrives complete. | Must-Have / Low |
| F-012-RQ-002 | Do not overwrite an earlier failure status when a shutdown completes. | `onShutdownComplete` assigns 0 only when `process.exitCode === undefined` (`server.js:117-123`). | Should-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-012-RQ-001 | Any terminal state: clean shutdown, invalid `PORT`, bind failure. | Exit status 0 or 1 as appropriate; stdout and stderr fully flushed. | Exit occurs when the event loop empties, not on a forced call. |
| F-012-RQ-002 | A failure recorded before shutdown completes. | The earlier non-zero status is preserved. | No additional work; one comparison. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-012-RQ-001 | Status codes are the machine-readable half of the operator contract. | Observed statuses: 0 (clean shutdown), 1 (invalid `PORT`, `EADDRINUSE`), 143 (`SIGTERM`). | No diagnostic content is lost when output is piped or redirected. |
| F-012-RQ-002 | A completed shutdown never masks a failure that already happened. | `undefined` check rather than an unconditional assignment. | Not applicable. |

### 2.2.13 F-013 Per-Request Access Logging Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-013-RQ-001 | Write exactly one stdout line per handled request, before routing, as `<ISO-8601 UTC ms> <METHOD> <target>`. | Observed live: `2026-11-24T12:42:14.762Z GET /hello`, one line per request, in arrival order. | Must-Have / Low |
| F-013-RQ-002 | Log unmatched requests as well as matched ones. | `GET /invalid`, `POST /hello` and `OPTIONS *` each produced a line; observed live. | Must-Have / Low |
| F-013-RQ-003 | Preserve the request target verbatim — query string, absolute form and all — and log nothing for requests Node's parser rejects. | `/hello?x=1` logged as `GET /hello?x=1`; absolute-form target logged in full; a malformed request line answered `400` by Node produced no line; observed live. | Must-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-013-RQ-001 | `req.method`, `req.url`, current time. | One stdout line: ISO-8601 timestamp, method, raw target. | One `toISOString()` and one write per request; the guide's 1,500-request load produced complete logs. |
| F-013-RQ-002 | A request that matches no route. | The same line format as a hit. | Identical cost; the log call precedes routing. |
| F-013-RQ-003 | A request line Node's HTTP parser rejects. | No line at all, because the handler is never invoked. | No application cost for parser-level rejects. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-013-RQ-001 | The log is written before routing, so a logged request is one the handler received. | Timestamps are UTC with milliseconds and a trailing `Z` (`README.md:131`). | No headers, bodies, client addresses or credentials are logged — only method and target. |
| F-013-RQ-002 | 404s are routine traffic and must still be observable. | Not applicable. | Log volume is bounded by handled requests only. |
| F-013-RQ-003 | The target is logged as sent, not normalised. | No escaping is applied to the logged target; the rejected-`PORT` escaper is not reused here. | A target carrying userinfo or control characters would appear verbatim in the operator console; the listener is loopback-only, and the guide records this as an accepted, low-severity risk (guide ch. 6). |

### 2.2.14 F-014 Zero-Dependency Manifest Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-014-RQ-001 | Declare no runtime or development dependency, and import only Node built-ins. | `node -e "const p=require('./package.json');console.log(!p.dependencies&&!p.devDependencies)"` prints `true`; `grep -n "require(" server.js` returns exactly one line, `require('http')`. | Must-Have / Low |
| F-014-RQ-002 | Carry the seven metadata fields that let the project be started and identified. | `package.json` holds `name`, `version`, `description`, `main`, `scripts.start`, `engines.node`, `keywords` and nothing else. | Should-Have / Low |
| F-014-RQ-003 | Require no build, transpile or bundle step. | No `type` field, so the file is CommonJS; `node --check server.js` exits 0; the source is executed directly by `node`. | Must-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-014-RQ-001 | `package.json`. | No dependency block; no `node_modules` directory exists. | Install time is zero; no resolution or audit step runs. |
| F-014-RQ-002 | `package.json`. | `main` `server.js`, `scripts.start` `node server.js`, `engines.node` `>=18.0.0`. | npm reads the manifest once per start. |
| F-014-RQ-003 | `server.js`. | Executable source, no artifacts. | No build latency; the deployed artefact is the source file. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-014-RQ-001 | The tutorial premise rests on an empty dependency set; adding a package invalidates the installation section. | The manifest is the source of truth and is checked mechanically. | No third-party code, no supply-chain exposure, no licence obligations from packages. |
| F-014-RQ-002 | The manifest fields are the minimum needed to start and describe the project. | Not applicable. | No author, repository, licence or private flag is declared. |
| F-014-RQ-003 | CommonJS, no transpiler, no bundler, no linter or test runner by design. | Not applicable. | Nothing in the toolchain can execute or modify the source at build time. |

### 2.2.15 F-015 Supported Entry Point Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-015-RQ-001 | Start with `node server.js`. | The process binds and prints `Server listening on port <PORT>`; observed live. | Must-Have / Low |
| F-015-RQ-002 | Start with `npm start`. | npm echoes the script then the startup line; observed live (`Server listening on port 8140`). | Should-Have / Low |
| F-015-RQ-003 | Start with `node .` through the manifest `main`. | The startup line is printed without an npm banner; observed live (`Server listening on port 8141`). | Should-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-015-RQ-001 | The file path `server.js`. | A bound listener and the startup line. | Starts in well under a second; no module resolution beyond one built-in. |
| F-015-RQ-002 | The `start` script. | npm banner plus the startup line. | One extra process (npm) in the chain. |
| F-015-RQ-003 | The `main` field and the directory path. | The startup line only. | Equivalent to `node server.js`. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-015-RQ-001 | This is the canonical documented command (`README.md:37`). | Not applicable. | No environment file, wrapper script or loader is required. |
| F-015-RQ-002 | The npm path must not require an install step. | `npm start` runs without a dependency install. | npm does not fetch anything for a manifest with no dependencies. |
| F-015-RQ-003 | The directory form must resolve to the same file. | `main` is `server.js`. | Not applicable. |

### 2.2.16 F-016 Operator Documentation Requirements

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-016-RQ-001 | Document purpose, prerequisites, installation, execution, testing, expected output, shutdown and `PORT` configuration, preserving the repository's two identity lines. | `README.md` contains the eight sections in that order from line 4 to line 200, and lines 1–2 are the original title and notice. | Must-Have / Low |
| F-016-RQ-002 | Keep every documented command and printed line true to observed behaviour. | The 200, 404 and 500 response blocks match live responses; the seven-line console catalogue (`README.md:165-171`) accounts for every line the server can print. | Must-Have / Medium |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance Criteria / Data Requirements |
|---|---|---|---|
| F-016-RQ-001 | The repository's documentation file. | A single Markdown page covering operation end to end. | Read time of a few minutes; no external documentation site. |
| F-016-RQ-002 | The server's actual output. | Documented blocks reproduced verbatim. | Twelve fenced command blocks, all parseable as shell. |

**Validation rules.**

| Requirement ID | Business Rules | Data Validation | Security / Compliance Requirements |
|---|---|---|---|
| F-016-RQ-001 | The two identity lines are preserved verbatim; documentation is additive. | Not applicable. | No credential, host name or private path appears in the documentation. |
| F-016-RQ-002 | Documentation drift is treated as a defect, because the README doubles as the acceptance script. | Commands are executable as written; `curl` is the only external tool. | Documented examples use loopback addresses only. |


## 2.3 Feature Relationships

Relationships below are those the sources state literally: an edge exists where one feature's contracted behaviour cannot be produced without another's. No inferred or aspirational dependency is included. The request-and-lifecycle flow these features participate in is drawn as a flowchart in 1.2.2; the diagram here shows only the prerequisite structure among the sixteen features.

```mermaid
flowchart TD
    subgraph Routing["Routing and response integrity"]
        F001["F-001 Single-route dispatch"]
        F002["F-002 Catch-all 404"]
        F003["F-003 Exact matching rule"]
        F004["F-004 Byte-exact framing"]
        F005["F-005 Exception containment"]
    end
    subgraph Config["Configuration and binding"]
        F006["F-006 PORT resolution"]
        F007["F-007 PORT validation"]
        F008["F-008 Loopback binding"]
    end
    subgraph Lifecycle["Process lifecycle"]
        F009["F-009 Startup readiness"]
        F010["F-010 Bind-failure reporting"]
        F011["F-011 SIGINT shutdown"]
        F012["F-012 Exit-status ownership"]
    end
    subgraph Observability["Observability"]
        F013["F-013 Access logging"]
    end
    subgraph Packaging["Packaging and documentation"]
        F014["F-014 Zero-dependency manifest"]
        F015["F-015 Entry points"]
        F016["F-016 Operator documentation"]
    end
    F006 --> F007
    F007 --> F008
    F007 --> F010
    F008 --> F009
    F010 --> F009
    F009 --> F011
    F012 --> F011
    F012 --> F010
    F003 --> F001
    F004 --> F001
    F003 --> F002
    F004 --> F002
    F004 --> F005
    F014 --> F015
    F015 --> F006
    F001 --> F016
    F002 --> F016
    F011 --> F016
    F013 --> F016
```

Each arrow reads "is a prerequisite of". The two roots are F-003/F-004 on the request path and F-006/F-012/F-014 on the process path; the single sink is F-016, which documents every behavioural feature it depends on.

### 2.3.1 Feature Dependency Map

| Feature | Requires (prerequisites) | Required by (dependents) |
|---|---|---|
| F-001 Single-route dispatch | F-003 (matching), F-004 (framing) | F-016 (documentation) |
| F-002 Catch-all 404 | F-003 (a table to miss), F-004 (framing) | F-016 (documentation) |
| F-003 Exact matching rule | F-001 (the route entries compared) | F-001, F-002 |
| F-004 Byte-exact framing | None | F-001, F-002, F-005 |
| F-005 Exception containment | F-004 (the funnel used for the 500) | None |
| F-006 `PORT` resolution | None | F-007 (validation of the resolved value), F-015 (start path) |
| F-007 `PORT` validation | F-006 | F-008, F-010 |
| F-008 Loopback binding | F-006, F-007 | F-009 (a bound listener to report) |
| F-009 Startup readiness | F-008 (successful bind), F-010 (failure path) | F-011 (a listener to close) |
| F-010 Bind-failure reporting | F-006, F-007 | F-009, F-012 (exit status) |
| F-011 Graceful `SIGINT` shutdown | F-009 (bound listener), F-012 (exit status) | F-016 (documentation) |
| F-012 Exit-status ownership | None | F-010, F-011 |
| F-013 Per-request access logging | None | F-016 (documentation) |
| F-014 Zero-dependency manifest | None | F-015 |
| F-015 Supported entry points | F-014 (`main`, `scripts.start`) | F-006 (the process that resolves the port) |
| F-016 Operator documentation | F-001, F-002, F-011, F-013 and the remaining behavioural features | None |

Two dependencies are one-directional and worth noting for change impact: F-003 depends on F-001 only because the route entries it compares are declared there, so removing the route would leave F-003 with nothing to match; and F-010 depends on F-006/F-007 only because a resolved, valid port must exist before a bind is attempted.

### 2.3.2 Integration Points

The product has exactly four boundaries. Each is exercised by the features named, and none involves an upstream service.

| Integration point | Direction · Features | Contract |
|---|---|---|
| HTTP/1.1 over TCP on `127.0.0.1:<PORT>` | Inbound · F-001, F-002, F-003, F-004, F-005, F-008 | `GET /hello` → `200` `text/plain` 11 bytes `Hello world`; every other request → `404` `text/plain` 9 bytes `Not Found`; an unparsable target → `500` `text/plain` 21 bytes `Internal Server Error`. Matching is exact on method and parsed pathname (`server.js:49-84`). |
| stdout | Outbound · F-009, F-011, F-013 | Three lines only: `Server listening on port <PORT>` once per start, one `<ISO-8601> <METHOD> <target>` line per handled request, and `Server shutting down` once per clean stop (`server.js:46,104,141`; `README.md:165-167`). |
| stderr | Outbound · F-005, F-007, F-010 | Three failure lines only: `Invalid PORT value "…"`, `Failed to start server: …`, `Request handling failed: …` (`server.js:86,113,162`; `README.md:168-171`). |
| Process signals and exit status | Inbound `SIGINT` (F-011); outbound status 0/1/143 (F-012) | `SIGINT` triggers the bounded shutdown; status 1 accompanies an invalid `PORT` or a bind failure; 0 accompanies a completed shutdown unless a failure was already recorded; `SIGTERM` is untrapped and yields 143 (`server.js:114,121,163,173`). |

### 2.3.3 Shared Components

Five components are shared by more than one feature; they are the reason a change in one place affects several features.

| Shared component | Location | Shared by | Consequence |
|---|---|---|---|
| Response funnel `sendText` | `server.js:49-56` | F-001, F-002, F-004, F-005 | The only `writeHead`/`end` site; status, `Content-Type` and `Content-Length` discipline is enforced once for all three response kinds. A second write path would remove that guarantee. |
| Frozen route table `ROUTES` | `server.js:9-11` | F-001, F-002, F-003 | Single source of routable method/path pairs; dispatch and matching both read it. |
| Request logger `logRequest` | `server.js:45-47` | F-013, and indirectly F-001/F-002 (it runs before either outcome) | One stdout sink, called as the first statement of `handleRequest` (`server.js:71`), so matched and unmatched requests are observable identically. |
| Configuration constants | `server.js:3-7` | F-006 (`DEFAULT_PORT`), F-007 (`MIN_PORT`, `MAX_PORT`), F-008 (`HOST`), F-011 (`SHUTDOWN_GRACE_MS`) | All environment-sensitive values are module-level literals; there is no second place a port range or bind address could be changed. |
| Module state `server` / `port` / `shuttingDown` | `server.js:13-15` | F-009, F-010, F-011, F-012 | The resolved port is reused by the startup and bind-failure lines; the shutdown latch makes `SIGINT` idempotent. No request data is ever held here. |

### 2.3.4 Common Services

The product uses no network service, platform service, message broker or third-party API; the project guide states the same conclusion for the runtime ("External integrations: none exist"). The only shared facilities are Node.js runtime primitives, and each is used by a closed set of features.

| Common facility | Provided by | Used by | Notes |
|---|---|---|---|
| HTTP server and request/response objects | Node built-in `http` (`server.js:1,168`) | F-001 to F-005, F-008, F-009, F-010 | The single `http.createServer(handleRequest)` instance serves every request in the process. |
| WHATWG `URL` parser | Node global | F-003, F-005 | Normalises absolute-form targets and query strings; it is also the only throw site reachable from a request. |
| `console` streams | Node global | F-009, F-011, F-013 (stdout); F-005, F-007, F-010 (stderr) | Six call sites in total — three `console.log`, three `console.error` — which constitute the whole operator surface. |
| `process` signal and exit-status facilities | Node global | F-011 (`process.on('SIGINT')`), F-012 (`process.exitCode`), F-006 (`process.env.PORT`) | No other `process` facility is used; `process.argv`, `process.pid` and `process.kill` appear nowhere. |
| `Buffer.byteLength` | Node global | F-004 | The single measurement used to guarantee header/body agreement. |


## 2.4 Implementation Considerations

The considerations below are grouped by concern and cover all sixteen features; where two features share one constraint, they share a row. Measured values are those recorded in `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` chapters 3–6 or observed directly on Node.js v22.23.5 in this environment.

### 2.4.1 Technical Constraints

| Features | Binding constraint | Evidence |
|---|---|---|
| F-001, F-002 | The delivered product has exactly one routable endpoint. Adding another means appending an entry to the frozen `ROUTES` array in the source; there is no runtime registration path, because `Object.freeze` applies to both the array and its entries. | `server.js:9-11` |
| F-003 | Matching inherits the WHATWG `URL` parser's behaviour: a target the parser rejects becomes a `500` (F-005) rather than a `404`, and no normalisation of case or trailing slash is applied. | `server.js:74-77` |
| F-004 | Only status, `Content-Type` and `Content-Length` belong to the application. `Date`, `Connection` and `Keep-Alive` are emitted by Node and cannot be contracted or removed. | `server.js:54`; `README.md:161` |
| F-005 | Both handlers are synchronous and total, so two of the catch block's four branches — `res.writableEnded` and `res.headersSent` — are unreachable from any contracted request and were exercised only with injected throws. | `server.js:88-97`; guide ch. 4 |
| F-006 | `PORT` is read once, at startup. A port change requires a restart; no runtime reconfiguration, reload or signal-driven change exists. | `server.js:159` |
| F-007 | Ports below 1024 are refused, so the server can never bind a privileged port even when run as a privileged user; ports above 65535 are refused as invalid. | `server.js:4-5,38-40` |
| F-008 | The bind address is a module constant. The product cannot be exposed on another interface without a source change, and it speaks plaintext HTTP only. | `server.js:6,174` |
| F-009, F-010 | Readiness and bind failure are reported only as console lines; there is no health, readiness or status endpoint, and the `'error'` listener must be registered before `listen()` or a bind failure surfaces as an uncaught exception. | `server.js:103-115,170-174` |
| F-011 | The 1000 ms grace window bounds every shutdown, so a future handler that needs longer is truncated. `closeIdleConnections` and `closeAllConnections` are guarded by a `typeof` test because they postdate the declared engine floor, which `package.json` still states as `>=18.0.0`. | `server.js:7,125-156`; guide ch. 1 §1.4, gap G-2 |
| F-012 | The observable status set is small and fixed: 0 (clean shutdown), 1 (invalid `PORT` or bind failure) and 143 (untrapped `SIGTERM`). No other status is produced by any code path. | `server.js:114,121,163`; observed live |
| F-013 | The log line carries three fields only — timestamp, method, raw target. There is no status code, duration, client address or correlation id, and the target is written unescaped. | `server.js:45-47`; `README.md:131` |
| F-014 | CommonJS with no `type` field and no build step; the declared runtime floor is `>=18.0.0`. The tracked lockfile declares `hello_world` with zero packages, so `npm ci` cannot succeed although nothing needs installing. | `package.json:1-13`; `package-lock.json:2,8`; gap G-1 |
| F-015 | All three entry points run the process in the foreground of the calling shell; there is no daemon mode, wrapper script, service unit or container definition. | `package.json:5-8`; `README.md:183-198` |
| F-016 | `README.md` is hand-maintained and is the only documentation. There is no generated API reference, changelog or versioned doc set, so the console catalogue and response blocks must be updated by hand with any behaviour change. | `README.md:1-231` |

### 2.4.2 Performance Requirements

| Features | Performance requirement | Measured / recorded |
|---|---|---|
| F-001, F-002, F-003, F-004 | Every response completes synchronously with no I/O, no allocation beyond the per-request `URL` object and timestamp, and a constant-time lookup over a one-entry table. | Median request latency 0.000472 s against a 0.010 s acceptance bar, roughly 21× margin (guide ch. 3). |
| F-001, F-002 | Serve parallel requests without error responses or queueing. | 100 concurrent requests all returned `200` (guide ch. 3). |
| F-005 | The failure path must not accumulate state: one caught exception per bad request, no retained reference. | Failure answered `500` and the next request served normally; observed live. |
| F-006, F-007 | Port resolution and validation complete before any listener is created, in constant time, with no I/O. | Rejections return immediately with exit status 1; observed live for nine values. |
| F-009, F-010 | The startup line appears only after a successful bind, so a readiness poll costs one line of output rather than a socket probe. | One line per successful start, none on failure; observed live. |
| F-011 | A clean stop releases the process in milliseconds, and a stop against a stalled client is bounded at about one second. | Guide records 6–8 ms with idle keep-alive sockets and about 1,030 ms with a half-sent request head (ch. 5, D4). |
| F-012 | Buffered output must not be truncated by the exit. | The guide's controlled comparison delivered 65,536 of 300,001 bytes through a pipe with `process.exit()`; the delivered implementation drains instead (ch. 5, D3). |
| F-013 | One timestamp and one write per handled request; the log must not grow per connection. | 1,500 load requests during the acceptance run produced complete logs (guide ch. 3). |
| F-004, F-013 (memory) | No per-request value may be retained at module scope. | Warmed-process RSS delta 1,860 KB against a 10,240 KB bar, with a flat plateau to 8,000 requests; a cold-start reading of 11,916 KB overshoots the same bar and is tracked as gap G-3 (guide ch. 5, D7). |

### 2.4.3 Scalability Considerations

| Features | Consideration |
|---|---|
| F-001 to F-005, F-013 | Capacity is one process served by Node's single event loop. Because both handlers are synchronous and total, no request can block the loop, so concurrency scales to the loopback stack and the client rather than to the application. There is no queuing, pooling or back-pressure logic. |
| F-006, F-008 | The only scaling lever is the port: a second instance needs a different `PORT`, and each instance binds loopback only. There is no clustering, worker-thread fan-out, socket sharing or load balancing, and the fixed `HOST` means an instance cannot be reached from another host. |
| F-009, F-010 | Readiness is per process and signalled by one console line; nothing coordinates several instances. |
| F-011 | The fixed one-second grace window is appropriate to handlers that complete in microseconds; it would not accommodate a handler performing network I/O, which is outside the product's scope. |
| F-012, F-014 | The zero-dependency, single-file, no-build shape keeps start-up cost and footprint constant regardless of load; it also means scaling out is a deployment exercise (more processes on more ports) rather than a configuration change. |
| F-016 | Log volume scales linearly with handled requests, one line each, with no rotation, sampling or aggregation — adequate for a teaching session, not for sustained traffic. |

### 2.4.4 Security Implications

| Features | Security implication | Treatment |
|---|---|---|
| F-001, F-002, F-003 | Every response body is a fixed ASCII literal; the requested path, headers and any request body are never reflected, so reflected-input classes of attack have no surface. | Accepted by construction. |
| F-004 | No `Server` banner, no version header and no content negotiation; the application advertises nothing about its runtime. | Accepted. |
| F-005 | Internal detail is disclosed to the operator only. The client receives a constant 21-byte body, and stderr carries the message without a stack trace. | Deliberate information-disclosure control. |
| F-006, F-007 | The `PORT` rejection quotes the offending value, which is attacker-influenced only if the environment is. Control characters are escaped as `\uXXXX` so a value containing a newline cannot forge a second log line (CWE-117). | Mitigated; verified live with `PORT=$'30\n00'`. |
| F-007 | Refusing ports below 1024 means the product never needs elevation and never competes for a privileged port. | Accepted. |
| F-008 | Loopback-only binding removes remote attack surface; the listener speaks plaintext HTTP with no TLS, authentication, authorization or rate limiting. | Accepted for a local teaching artefact and documented as such; the guide records "treat any network-facing use as a new project". |
| F-011, F-012 | Shutdown cannot be wedged by a client that never completes a request head, and exit statuses stay meaningful, so a failure cannot be mistaken for success by a supervisor. | Mitigated by the grace window and `process.exitCode` ownership. |
| F-013 | The access log writes the request target verbatim, so an absolute-form target carrying userinfo would appear in the operator's console. | Accepted risk, recorded in guide ch. 6: output is confined to the local terminal, and the escaper already used for `PORT` would close it if the format were ever relaxed. |
| F-014 | No third-party package participates, so there is no dependency supply-chain surface, no install-time script and no licence obligation. | Accepted; the empty dependency set is the control. |
| F-015, F-016 | The documented examples bind and call loopback addresses only and contain no credential, host name or private path. | Accepted. |

Three absences are deliberate rather than oversights and are recorded here so they are not treated as defects: no TLS, no authentication and no rate limiting. The system is a single-process loopback teaching reference (`README.md:16`), and the guide's risk register classifies these as low severity for that stated purpose.

### 2.4.5 Maintenance Requirements

| Features | Maintenance requirement |
|---|---|
| F-001, F-002, F-003 | Adding an endpoint means appending one frozen table entry with a handler that delegates to `sendText`, then extending `README.md`'s testing section and the expected-output blocks. Any change to a body string or status breaks the README, the guide's compliance matrix and any external harness simultaneously, because the byte lengths 11 and 9 are asserted in all three. |
| F-004, F-005 | Keep `sendText` the only write path. A handler that writes its own headers would bypass the duplicate-write guard and the byte-length guarantee, and would enter the two currently unreachable failure branches. |
| F-006, F-007 | The default port, the accepted range and the rejection message are quoted in `README.md:200-230` and in the guide's port reference; changing any of them requires updating both. The digits-only-before-`Number()` ordering is load-bearing and must not be simplified. |
| F-008 | `HOST` is published in the troubleshooting guidance; changing it changes the product's exposure and is out of scope for a tutorial. |
| F-009, F-010, F-011, F-012 | The console lines and exit statuses form a seven-line, three-status contract (`README.md:165-171`). Any new line, status or signal must be added to that catalogue in the same change. The engine floor in `package.json` should be raised, or the degraded shutdown on 18.0.x/18.1.x documented further, once the floor is verified (gap G-2). |
| F-013 | The log format is documented in `README.md:121-131`; a consumer parsing whitespace-separated fields depends on the target being last and unquoted. |
| F-014 | Reconcile or delete the tracked `package-lock.json` before any pipeline runs `npm ci` (gap G-1); keep the dependency blocks absent, which the project guide's one-line check verifies mechanically. |
| F-015, F-016 | `main` and `scripts.start` are the only entry-point declarations, and the README's twelve command blocks are the manual regression suite because the product ships no test runner, linter, formatter or bundler by design. Two guide items remain decisions rather than work: the comment inventory (ten inline blocks where five were enumerated, guide N5/D6) and an independent clean-machine README walkthrough. |


## 2.5 Traceability Matrix

Each row links a feature to its requirements, the lines that implement it, and the check that verified it. "Observed live" means the command was executed against the server on Node.js v22.23.5 in this environment; "guide" means the recorded result in `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md`; "static" means code or file inspection.

### 2.5.1 Feature → Requirement → Evidence Matrix

| Feature | Requirements | Implementation evidence | Verification evidence |
|---|---|---|---|
| F-001 Single-route dispatch | F-001-RQ-001, -002, -003 | `server.js:9-11,58-60,66-68,76-84` | Observed live: `200`, `Content-Length: 11`, `Hello world`; static: `Object.freeze`, one `listen`; guide ch. 3: 100 of 100 concurrent `200` |
| F-002 Catch-all 404 | F-002-RQ-001, -002 | `server.js:62-64,84` | Observed live: `/invalid`, `/hello/`, `/Hello`, `POST`/`PUT`/`OPTIONS` `/hello`, `OPTIONS *`, `HEAD /hello` all `404` with 9 bytes |
| F-003 Exact matching rule | F-003-RQ-001 to -004 | `server.js:66-68,74-77` | Observed live: `/hello?x=1` → `200`; `/hello/` and `/Hello` → `404`; absolute-form target → `200` |
| F-004 Byte-exact framing | F-004-RQ-001, -002 | `server.js:49-56` | Observed live: `Content-Length` 11 / 9 / 21 with no `Transfer-Encoding`; static: single `writeHead`/`end` site |
| F-005 Exception containment | F-005-RQ-001 to -004 | `server.js:85-100` | Observed live: `--request-target 'http://['` → `500`, 21 bytes, one stderr line, service continued; guide ch. 4: injected-throw exercise of the two begun-response branches |
| F-006 `PORT` resolution | F-006-RQ-001 to -003 | `server.js:3,17-20,159` | Observed live: `PORT=" 8137 "` → 8137, `PORT=08138` → 8138; static: one `process.env` read; default 3000 by inspection only |
| F-007 `PORT` validation | F-007-RQ-001 to -004 | `server.js:17-43,159-165` | Observed live: nine rejected values each exit 1, 0 bytes stdout, one stderr line; `\u000a` escaping confirmed |
| F-008 Loopback binding | F-008-RQ-001, -002 | `server.js:6,174` | Static: `HOST` constant passed to the only `listen`; no outbound client anywhere in the repository |
| F-009 Startup readiness | F-009-RQ-001, -002 | `server.js:103-105,174` | Observed live: exactly one startup line per successful start, 0 bytes on stderr |
| F-010 Bind-failure reporting | F-010-RQ-001, -002 | `server.js:107-115,170-174` | Observed live: second instance on a held port printed the `EADDRINUSE` line once and exited 1 with empty stdout |
| F-011 Graceful shutdown | F-011-RQ-001 to -006 | `server.js:7,117-156,173` | Observed live: two `SIGINT`s → one shutdown line, exit 0, port rebound immediately; `SIGTERM` → 143; guide ch. 5 D4: 6–8 ms / ~1,030 ms |
| F-012 Exit-status ownership | F-012-RQ-001, -002 | `server.js:114,117-123,163` | Observed live: statuses 0, 1 and 143; static: no `process.exit(` call; guide ch. 5 D3: pipe-delivery comparison |
| F-013 Access logging | F-013-RQ-001 to -003 | `server.js:45-47,71` | Observed live: one timestamped line per handled request, query preserved, `OPTIONS *` logged verbatim, no line for a parser-rejected request |
| F-014 Zero-dependency manifest | F-014-RQ-001 to -003 | `package.json:1-13`; `server.js:1` | Static: seven fields, no dependency block, one `require`; `node --check server.js` clean per guide ch. 9 |
| F-015 Entry points | F-015-RQ-001 to -003 | `package.json:5-8` | Observed live: `node server.js`, `npm start` (banner then port 8140) and `node .` (port 8141) all bound |
| F-016 Operator documentation | F-016-RQ-001, -002 | `README.md:1-231` | Static: eight sections in order, lines 1–2 preserved, seven-line console catalogue; guide ch. 3: all twelve fenced blocks parse and documented outputs reproduce |

### 2.5.2 Feature → Project-Guide Requirement Groups

The project guide tracks the same work under its own identifiers (F1–F11 and N1–N6) and groups them in its chapter 7. The mapping below keeps this specification reconcilable with that record; the guide's own grouping rows are the source of the pairing.

| This section's feature | Project-guide requirement group | Non-functional requirements carried in this section |
|---|---|---|
| F-001, F-002, F-003, F-004 | HTTP contract and routing (F1, F2) | Latency and concurrency (N1, N2) in 2.4.2 |
| F-005 | Lifecycle, signals and failure handling (F9) | Failure-path memory behaviour in 2.4.2 |
| F-006, F-007, F-008 | Configuration and validation (F3, F6) | Port-space and exposure constraints in 2.4.1, 2.4.4 |
| F-009, F-010, F-011, F-012 | Lifecycle, signals and failure handling (F4, F5, F7, F8); lifecycle cleanliness (N4) | Shutdown bounds in 2.4.2 |
| F-013 | Lifecycle, signals and failure handling (F5) | Log volume in 2.4.3 |
| F-014, F-015 | Metadata and documentation (F10); dependency footprint (N6) | Footprint and supply chain in 2.4.1, 2.4.4 |
| F-016 | Metadata and documentation (F11) | Readability and documentation upkeep (N5) in 2.4.5 |
| Cross-cutting | Memory stability (N3, partially open) | Warmed and cold-start RSS figures in 2.4.2, gap G-3 |

### 2.5.3 Requirement Versions

| Version | Basis | Scope of record |
|---|---|---|
| 1.0 | Reverse-documented from the delivered sources at repository commit `1b53a21` ("Merge pull request #5"): `server.js` (177 lines), `package.json`, `README.md`, plus live execution on Node.js v22.23.5 | All sixteen features and forty-seven requirements as first recorded. Later changes to a body string, status, console line, exit status, port rule or dependency footprint require a new version of the affected requirement, because each of those is asserted in this section, in `README.md` and in the project guide at once. |

### 2.5.4 Related Specifications and Flowcharts

| Reference | What it supplies to this section |
|---|---|
| 1.1 Executive Summary | Product identity, stakeholders and the value proposition each feature serves; the 88% delivery figure quoted in 2.1.1's status rationale |
| 1.2 System Overview | The request-and-lifecycle flowchart in 1.2.2, which shows the flow the sixteen features implement, and the component table naming the functions this section cites by line |
| 1.3 Scope | The in-scope capability list that F-001 to F-016 expand into testable requirements, and the exclusion list that explains the absent persistence, authentication, TLS and test-runner features |
| 1.4 References | The repository and folder inventory used to confirm that no code file beyond `server.js` participates in any feature |
| 2.3 Feature Relationships | The prerequisite flowchart and the shared-component table that explain why several requirements must change together |
| 2.6.2 Constraints and Known Gaps | Gaps G-1 to G-4, the only places where a delivered feature falls short of a stated requirement |


## 2.6 Assumptions and Constraints

### 2.6.1 Assumptions

| Assumption | Basis |
|---|---|
| The reader or operator has a Node.js runtime of 18.0.0 or newer and shell access to the host running the server. | `README.md:18-26` states the prerequisite and the verified version (v22.23.5); `package.json:9-11` declares the floor. |
| Port 3000 is free whenever the default applies. | `DEFAULT_PORT = 3000` (`server.js:3`) is applied only when `PORT` is unset; a live default-port start was not performed in this environment because the port was occupied, which the project guide records as unexercised (ch. 3). |
| The product is a teaching artefact and integration target, not a production template. | `README.md:16` states it directly, and the guide's production-readiness narrative draws the same boundary. |
| Clients speak plaintext HTTP/1.1 over loopback and accept Node's framing headers. | The only listener is `127.0.0.1:<PORT>` (`server.js:6,174`); `README.md:161` separates the application-owned headers from Node's. |
| `curl` is available to whoever runs the verification steps, and is not needed to run the server. | `README.md:59` describes `curl` as needed by the testing section only. |
| Files in the repository that are not `server.js`, `package.json`, `package-lock.json` or `README.md` take no part in any feature. | `industry.csv` (44-line industry list), `LoginTest.java` (a stub whose `main` body contains an undefined token and cannot compile), `test.py.txt` and `test.txt.txt` (both zero bytes) and the binary assets `sample.doc`, `demo.jpg` and `100Pages.pdf` are tracked but referenced by nothing in the implementation. |
| Recorded figures from the project guide (latency median, concurrency, RSS deltas, shutdown timings, the 117-check acceptance run) stand as the measurement of record for values not re-measured while writing this section. | Guide chapters 3–5 report them with their method; the contract, configuration, lifecycle and entry-point behaviours were independently re-executed here and agreed. |
| No user-specified rules exist for this project, so every requirement here traces to the delivered code, the README contract or the project guide. | Guide ch. 5 §5.2 records that the plan notes none were provided. |

### 2.6.2 Constraints and Known Gaps

Four gaps are recorded rather than hidden. None changes a contracted response, and three are release hygiene rather than behaviour.

| ID | Gap | Affected features · evidence | Status |
|---|---|---|---|
| G-1 | The tracked lockfile disagrees with the manifest: `package-lock.json` declares the name `hello_world`, a licence field the manifest does not carry, and zero packages, so `npm ci` cannot succeed even though nothing needs installing. | F-014, F-015 · `package-lock.json:2,8` vs `package.json:2`; guide ch. 5 D9 (1 h to regenerate or delete) | Open · no effect on `node server.js` or `npm start` |
| G-2 | The declared engine floor `>=18.0.0` is unverified on Node 18.0.x/18.1.x, where `closeIdleConnections` and `closeAllConnections` do not exist, so a shutdown against a client that never completes a request head waits on Node's own timeout instead of the one-second bound. | F-011, F-014 · `package.json:9-11`; `server.js:146-149,129-131`; guide ch. 1 §1.4, ch. 6 (3 h to verify, then raise the floor or document the wait) | Open · contract responses unaffected |
| G-3 | The memory acceptance value is stated against a cold start: the recorded cold-start reading is 11,916 KB against a 10,240 KB bar, while the warmed-process delta is 1,860 KB with a flat plateau to 8,000 requests. Nothing is retained per request, so an acceptance run can report a failure that is not present. | Performance criteria of F-001 to F-004 and F-013 · guide ch. 5 D7 (1 h to record the warmed-process protocol) | Open · measurement protocol only |
| G-4 | Two branches of the exception path — the `writableEnded` early return and the `headersSent` teardown — cannot be reached by any contracted request, because both handlers are synchronous and total. They were exercised only with injected throws. | F-005 (`F-005-RQ-004`) · `server.js:88-97`; guide ch. 3 "Not Covered", ch. 6 | Monitoring · a future handler that performs I/O or writes before throwing would enter code no HTTP-level check has exercised |

Standing constraints, listed once because they bound every feature: a single OS process with a single listener; loopback-only plaintext HTTP/1.1; one route plus a catch-all; no persistence, authentication, TLS, session, static-file, compression, rate-limiting or clustering capability; CommonJS with no build, transpile, bundle, lint or test-runner step; and `PORT` as the only configuration input. Any change to those is a new design exercise rather than a configuration change, as the project guide concludes in its chapter 8.


## 2.7 References

**Repository files.**

- `server.js` — the entire implementation and the source of every behavioural feature: constants and the frozen `ROUTES` table (3-11), module state (13-15), `resolvePort` (17-43), `logRequest` (45-47), `sendText` (49-56), `handleHello` (58-60), `handleNotFound` (62-64), `matchRoute` (66-68), `handleRequest` and its three-way failure path (70-101), `onListening` (103-105), `onServerError` (107-115), `onShutdownComplete` (117-123), `onShutdownGraceExpired` (125-132), `onSigint` (134-156), `start` (158-175) and the module-load invocation (177)
- `package.json` — the seven metadata fields with no dependency block, `main`, `scripts.start` and `engines.node` (1-13), establishing F-014 and F-015
- `package-lock.json` — lockfileVersion 3 declaring the contradicting name `hello_world` (2, 8) with zero packages; the evidence for gap G-1
- `README.md` — the operator contract: identity lines (1-2), the "tutorial, not a production template" statement (16), prerequisites (18-26), installation (28-30), execution (32-55), testing and matching rules (57-111), expected output with the seven-line console catalogue (113-171), shutdown (173-198) and `PORT` rules (200-230); establishes F-016 and supplies the acceptance criteria of F-001 to F-013
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — the recorded delivery state: requirement groups F1–F11 and N1–N6 with their status (ch. 7), the 117-of-117 acceptance run, latency, concurrency and memory figures (ch. 3), runtime validation and its "Not Covered" list (ch. 4), the compliance and divergence record D1–D9 (ch. 5), the risk register (ch. 6) and the development guide (ch. 9)
- `industry.csv` — 44-line single-column industry label list; cited only to establish that it takes no part in any feature
- `LoginTest.java` — a `com.blitzyTest` stub whose `main` body contains an undefined token and cannot compile; cited only as non-participating repository content
- `test.py.txt`, `test.txt.txt` — zero-byte files; cited only as non-participating repository content
- `sample.doc`, `demo.jpg`, `100Pages.pdf` — tracked binary assets unrelated to the server; cited only as non-participating repository content

**Repository folders.**

- `` (repository root) — the flat layout holding the three application files, `README.md`, the documentation folder and the unrelated placeholders and assets
- `blitzy/` — container with one child folder and no code
- `blitzy/documentation/` — holds the single project guide that supplies the acceptance, performance, risk and requirement-group figures used throughout 2.1, 2.4 and 2.5

**Web sources.** None. Every statement in this section rests on the repository files, the project guide, and direct execution of the server on Node.js v22.23.5 in this environment.


# 3. Technology Stack

## 3.1 Programming Languages

One language executes in this system: JavaScript on the Node.js runtime. Every other language artefact in the repository is documentation, data or an inert stub that no toolchain builds.

### 3.1.1 Languages by Platform and Component

| Platform / component | Language and dialect | How it is executed | Evidence |
|---|---|---|---|
| Application server — the entire product | JavaScript, ECMAScript 2015+ subset written in CommonJS module form (there is no `type` field, so `.js` resolves to CommonJS and `require()` is the loader) | Directly by the Node.js runtime; the committed file is the executed file, with no transpile step | `server.js:1-177`; `package.json:1-13` |
| Runtime platform | Node.js (V8), declared `>=18.0.0` and verified on v22.23.5 | `node` CLI, foreground OS process | `package.json:9-11`; `README.md:18-26` |
| Verification client (developer machine, not shipped) | Plaintext HTTP/1.1 issued from a shell; `curl` used throughout the documentation | External tool; `curl` 8.5.0 in this environment | `README.md:57-111` |
| Operator interface | POSIX shell fragments documented, not shipped: `PORT=… node server.js`, `kill -INT "$SERVER_PID"`, `pgrep -f "node server.js"` | The reader's shell | `README.md:93-99,183-198` |
| Documentation | Markdown | Renderer only; nothing consumes it at runtime | `README.md:1-231`; `blitzy/documentation/Project Guide – 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` |
| Wire format | ASCII text bodies (`Hello world`, `Not Found`, `Internal Server Error`), HTTP/1.1 headers, ISO-8601 UTC timestamps in the log line | Node's `http` module framing | `server.js:46,54,59,63,99` |

Artefacts in other languages take no part in the build or the runtime:

| Artefact | Language / format | Status |
|---|---|---|
| `LoginTest.java` | Java, 12 lines, declared package `com.blitzyTest` | Cannot compile: the `main` body is the bare, undefined token `Web`. No JDK or JRE is installed in the build environment (`java` and `javac` are both absent), and no build file references it. |
| `industry.csv` | CSV, 44 lines (header `Industry` plus 43 sector labels) | Data fixture; no code reads it. |
| `test.py.txt`, `test.txt.txt` | Zero-byte files | Neither is a Python module or a Node module — the `.txt` suffix makes them text, and both are empty. |
| `100Pages.pdf`, `demo.jpg`, `sample.doc` | PDF 1.7 (9.4 MB), JPEG with EXIF (2.1 MB), OLE2 compound document (96 KB) | Binary cargo, referenced by nothing. |

The only JavaScript in the repository is `server.js`; `package.json` and `package-lock.json` are JSON manifests. There is no TypeScript, JSX, transpiled output or generated source anywhere in the tree, which is consistent with the standing constraint recorded in 2.6.2: CommonJS with no build, transpile or bundle step.

### 3.1.2 Selection Criteria and Justification

| Criterion | How the language choice satisfies it | Evidence |
|---|---|---|
| Read the whole application in one sitting | 177 lines of JavaScript with no framework vocabulary to learn; the reader reaches `http.createServer(handleRequest)` two calls from `listen()` | `server.js:168-174`; `package.json:4` (description: "…tutorial demonstrating single endpoint implementation") |
| Standard library only, nothing to install | `http` is the single import; the language's own globals (`URL`, `Buffer`) cover parsing and byte counting | `server.js:1,54,76`; `README.md:6,30` |
| No build, lint or test toolchain in the loop | The committed source is executed verbatim by the runtime, so a change is observable with `node server.js` alone | `package.json:5-8` (only a `start` script) |
| Deterministic, byte-exact HTTP contract | Plain ASCII literals with `Content-Length` computed by `Buffer.byteLength`, so body length cannot drift with encoding | `server.js:54,59,63` |
| Runtime already present on any developer or QA host | Node is the only prerequisite; `curl` is optional and described as needed by the testing section alone | `README.md:18-30,59` |
| Cross-platform process control | `SIGINT` handling and `process.exitCode` are portable runtime APIs rather than OS-specific calls | `server.js:114-123,173` |

JavaScript on Node is therefore not a preference among equals but the only choice that satisfies the tutorial premise stated plainly in `README.md:6` ("uses only the `http` module that ships with Node.js: no framework, no router, no packages") and `README.md:16` ("a tutorial, not a production template"). A typed dialect, a compiled language or a framework would each reintroduce the build or dependency layer the project exists to remove; the two `2.6.2` constraints — standard library only, and CommonJS with no build step — rule them out by construction rather than by comparison.

### 3.1.3 Language Constraints and Dependencies

| Constraint | Evidence | Consequence and required action |
|---|---|---|
| Declared runtime floor `>=18.0.0`; `engines` is advisory only (npm warns, it does not refuse) | `package.json:9-11` | A host on any Node 18-or-newer build starts the server, whether or not shutdown behaves identically |
| Node.js 18 reached end of life on 30 April 2025 and receives no security patches; Node 22 and 24 are in Maintenance LTS and Node 26 is the Active LTS line as of 24 November 2026 | Node.js release schedule (see 3.7) | The floor as written sanctions an unpatched runtime. Raising it is a manifest-only change; 2.6.2 gap G-2 tracks the verification that must precede the raise |
| `server.closeIdleConnections()` and `server.closeAllConnections()` arrived in Node v18.2.0, so 18.0.x and 18.1.x lack them | Added in v18.2.0 per Node's `http` API history; used under `typeof` guards at `server.js:129-131,146-149` | On those two releases a shutdown against a client that never completes a request head waits on Node's own timeout instead of the one-second grace window. The code degrades rather than throws |
| The `npm start` path couples the runtime to an npm major that itself demands a newer Node: npm 11.21.3 declares `engines.node` `^20.17.0 \|\| >=22.9.0` | Verified locally with `npm --version` and npm's own manifest | `npm start`, `npm ci` and `npm install` need Node ≥20.17 in practice even though `node server.js` and `node .` run on 18.0.0 |
| No static type checking, linter or formatter; parse validation is the only automated source check | `package.json:1-13` has no `devDependencies` and no `test` or `lint` script | Type errors surface at runtime. `node --check server.js` plus the README command set are the substitute, per the project guide's Developer Tools appendix |
| Two runtime-provided globals are used without import — the WHATWG `URL` constructor and `Buffer` | `server.js:76` (`new URL`), `server.js:54` (`Buffer.byteLength`) | Available on every supported release, but a reader porting the file to a browser-like environment would have to import both |
| Bodies and headers are ASCII; nothing in the code sets a charset or negotiates one | `server.js:49-64` | `Content-Type: text/plain` is sent verbatim without `; charset=`. A future non-ASCII body would need the header widened as well as the byte length recalculated |

Security consequences of the language layer are narrow and follow from the same facts: no third-party code is linked or installed, so there is no dependency supply-chain or install-script surface at all; the principal residual exposure is runtime currency, because the declared floor admits an end-of-life Node major. Data-handling controls live in the application itself — the request target is logged verbatim (`server.js:46`) and a rejected `PORT` value is echoed with control characters escaped as `\uXXXX` (`server.js:22-26`), the treatment recorded for CWE-117 in 2.4.4.


## 3.2 Frameworks &amp; Libraries

### 3.2.1 Core Framework and Runtime

There is no application framework and no installed library: the HTTP layer is Node's built-in `http` module, which ships with the runtime and is the file's single import (`const http = require('http')`, `server.js:1`). Its "version" is the Node major, so the runtime matrix in 3.1.3 and 3.6.1 is also the framework matrix. `http.createServer(handleRequest)` at `server.js:168` followed by `server.listen(port, HOST, onListening)` at `server.js:174` is the complete server construction.

The responsibilities a framework would normally own are implemented in-file, which is why the absence of one does not leave a gap:

| Framework responsibility | In-file implementation | Evidence |
|---|---|---|
| Route table and dispatch | Frozen `ROUTES` array with one entry, matched by exact method and parsed pathname | `server.js:9-11,66-68,77-84` |
| Request-entry middleware (logging) | `logRequest(req)` called first in `handleRequest` | `server.js:45-47,71` |
| Response serialisation helper | `sendText(res, status, body)` — the only `writeHead`/`end` site | `server.js:49-56` |
| Error-handling middleware | `try/catch` around parse, match and dispatch with a `500` fallback | `server.js:73-100` |
| Lifecycle hooks | `onListening`, `onServerError`, `onSigint`, `onShutdownComplete` | `server.js:103-156,172-173` |
| Configuration loader | `resolvePort(process.env.PORT)` | `server.js:17-43,159` |

The protocol surface is plaintext HTTP/1.1 over loopback. The application owns exactly three response fields — status, `Content-Type` and `Content-Length` — while `Date`, `Connection` and `Keep-Alive` are emitted by Node and are outside any contract the project can make (`server.js:54`; `README.md:161`).

### 3.2.2 Supporting Libraries and Platform APIs

| Platform API | Use | Site |
|---|---|---|
| `http.createServer` / `server.listen` / `server.close` | Listener lifecycle | `server.js:168,174,143` |
| `server.closeIdleConnections` / `server.closeAllConnections` | Release keep-alive and stalled sockets at shutdown, both `typeof`-guarded for the engine floor | `server.js:129-131,146-149` |
| WHATWG `URL` (global, not imported) | Parse the request target and route on `url.pathname`, so query strings and absolute-form targets are ignored in matching | `server.js:74-77` |
| `Buffer.byteLength` | Byte-exact `Content-Length` for an ASCII body | `server.js:54` |
| `ServerResponse.writeHead` / `end` / `writableEnded` / `headersSent` / `destroy` | Single response funnel plus duplicate-write and begun-response guards | `server.js:49-56,94-97` |
| `process.env`, `process.exitCode`, `process.on('SIGINT')` | Sole configuration input, exit-status ownership without `process.exit()`, signal trap | `server.js:159,114,121,163,173` |
| `setTimeout` + `timer.unref()` | Unref'd 1000 ms shutdown grace timer | `server.js:7,154-155` |
| `console.log` / `console.error` | The complete operator surface: three stdout and three stderr sites | `server.js:46,104,141,86,113,162` |
| Language built-ins — `Object.freeze`, `Number.isInteger`, `String.prototype.replace`/`padStart`, `Date.prototype.toISOString` | Immutable route table, integer validation, control-character escaping, ISO-8601 log timestamp | `server.js:9-10,38,23-26,46` |

No supporting npm library is present in any category that such projects usually delegate: no router, no logger, no validation or schema library, no test framework, no assertion library, no formatter or linter, no bundler. `package.json` has no dependency block of any kind, and `npm ls --depth=0` reports an empty tree.

### 3.2.3 Compatibility Requirements

| Requirement | Declared | Verified in this environment | Evidence |
|---|---|---|---|
| Node.js runtime | `>=18.0.0` (`engines.node`) | v22.23.5 | `package.json:9-11`; `README.md:18-26` |
| Module system | CommonJS; no `type` field, so `.js` is CJS and `require()` loads | Yields the server under CommonJS | `package.json:1-13`; `server.js:1` |
| `http` server APIs | Present at 18.0.0 except the two socket-release methods, added in v18.2.0 and guarded | `closeIdleConnections` present at 22.23.5, so the guarded branch is taken | `server.js:129,147` |
| `URL` and `Buffer` globals | Available on every supported release | Used without import | `server.js:54,76` |
| npm (only for the `npm start` entry point) | npm 11 requires `node ^20.17.0 \|\| >=22.9.0` | npm 11.21.3 present | `npm --version`; npm's own `engines` |
| HTTP client | Any client that accepts Node's framing headers | `curl` 8.5.0: `200`, `Content-Length: 11` for `/hello`; `404`, `Content-Length: 9` for `/invalid` | `README.md:57-111` |
| Shell for documented commands | POSIX shell; the background-shutdown recipes are Linux/macOS oriented (`kill -INT`, `pgrep`) | bash 5.x in this environment | `README.md:183-198` |

No compatibility requirement exists toward a browser, a mobile platform, a transpiler target or a native addon: nothing is compiled, and the only network peer is a loopback HTTP client.

### 3.2.4 Framework Choice and Alternatives Considered

The framework decision is documented in the code and in the contract rather than inferred: `README.md:6` states the implementation "uses only the `http` module that ships with Node.js: no framework, no router, no packages", `README.md:16` calls the project "a tutorial, not a production template", and 2.6.2 records "CommonJS with no build, transpile, bundle, lint or test-runner step" as a standing constraint. Choosing a framework would break all three at once — it would add an install step to a README section that says "Nothing needs to be installed" (`README.md:30`), a `node_modules` tree to a repository that has none, and a transitive dependency surface to a project whose security posture in 2.4.4 rests on that surface being empty.

An Express-based variant does exist in the repository's history and was deliberately not adopted on the delivered line. `main` contains no framework reference in `server.js`, `package.json` or `package-lock.json`, while the unmerged remote branches carry commits such as `1f9a9d1` ("Add Express.js 5.2.1 dependency": `express: ^5.2.1` in the manifest plus an 806-line lockfile listing 65 packages), `a231af8` ("Migrate server.js from Node http to Express with two GET endpoints") and `913ef22` ("Add Express.js framework and new /evening endpoint"). `1f9a9d1` is not an ancestor of `main`; the framework line was superseded by `e2401fb` and `c2b3791`, which restored the framework-free manifest and server.

What a framework would buy is precisely what the scope excludes: a second route, request-body parsing, static file serving, templating and compression (1.3.2 lists each as out of scope). What it would cost is an install step, a transitive dependency tree and supply-chain exposure on a single-file teaching artefact that answers two fixed ASCII bodies. Within the system as scoped, the built-in `http` module is sufficient and demonstrably complete: every contracted behaviour is produced by it.


## 3.3 Open Source Dependencies

The system's open-source dependency count is zero — not "few", but a declared and mechanically checkable empty set.

### 3.3.1 Dependency Inventory

| Scope | Declared in the repository | Observed at runtime/build | Evidence |
|---|---|---|---|
| Runtime dependencies (`dependencies`) | Absent — the key does not exist | None loaded; `require()` resolves only the built-in `http` | `package.json:1-13`; `server.js:1` |
| Development dependencies (`devDependencies`) | Absent — the key does not exist | No linter, formatter, test runner, bundler or type checker is installed or invoked | `package.json:1-13`; guide appendix F |
| Transitive packages | Zero entries under `packages` beyond the root | `npm ls --depth=0` reports an empty tree | `package-lock.json:6-11` |
| Peer, optional, bundled dependencies | Absent | Not applicable | `package.json:1-13` |
| Native addons / compiled binaries | None | Nothing is compiled; `node --check server.js` passes with no build output | `server.js:1-177` |
| Vendored third-party source | None | The only JavaScript in the tree is the 177-line `server.js` | repository tree |
| Project package identity | `nodejs-tutorial-hello-world` v1.0.0; seven fields only — `name`, `version`, `description`, `main`, `scripts.start`, `engines.node`, `keywords` | `npm start` prints `> nodejs-tutorial-hello-world@1.0.0 start` | `package.json:1-13` |

The manifest carries no `license`, `author`, `repository`, `private`, `type`, `config` or `workspaces` field, and its only script is `start` (`package.json:5-8`). There is therefore no package boundary at which a peer, optional or workspace dependency could hide.

### 3.3.2 Package Registry and Lockfile State

| Aspect | State | Evidence |
|---|---|---|
| Registry configured | The npm public registry, `https://registry.npmjs.org/`, which is npm's default | `npm config get registry`; no `.npmrc` exists in the tree, so no custom registry, scope mapping, proxy or `_authToken` is configured |
| When the registry is contacted | Never in the documented workflow: no install step, and `node server.js` / `npm start` touch local files only | `README.md:30`; guide §9.3 |
| Lockfile format | `lockfileVersion` 3 (the npm 7+ format), `requires: true` | `package-lock.json:4-5` |
| Lockfile content | A single `packages[""]` root entry carrying `name: "hello_world"`, `version: "1.0.0"`, `license: "MIT"`; no packages and no integrity hashes | `package-lock.json:6-12` |
| Manifest/lockfile agreement | Root name disagrees: `hello_world` in the lockfile versus `nodejs-tutorial-hello-world` in the manifest; the lockfile also carries a `license` field the manifest omits | `package-lock.json:2,8` vs `package.json:2` |
| Provenance | The 13-line lockfile arrived with the repository's base commit (`83cf6ab`, 2025-12-09) alongside the original `hello_world` manifest; the manifest was rewritten to its seven-field tutorial form in `e2401fb` without regenerating the lockfile | `git show 83cf6ab`, `git show e2401fb^:package-lock.json` |
| `.gitignore` | Absent from the current tree; history shows one was once added as `node_modules/` | `git ls-files`; `git show 7e078ca:.gitignore` |

**Recorded discrepancy on this defect.** The project guide states that `npm ci` cannot succeed against this lockfile (ch. 5 note D9; §9.3; carried into 1.2.1 and 2.6.2 as gap G-1). That was not reproduced here on npm 11.21.3: `npm ci` exited 0 reporting "up to date, audited 1 package in 198 ms · found 0 vulnerabilities", `npm install --dry-run` also exited 0, and `git status --porcelain` stayed empty, so the tracked lockfile was left byte-identical. Both observations are reported because they differ. Their practical effect is the same, which is why the gap's severity is unchanged: no package is installed either way, the documented run paths (`node server.js`, `node .`, `npm start`) are unaffected, and the mismatch becomes load-bearing only if a dependency is ever declared — at which point the lockfile must be regenerated from the manifest rather than trusted.

### 3.3.3 Dependency Governance

| Control | Implementation | Evidence |
|---|---|---|
| Mechanical proof the tree stays dependency-free | `node -e "const p=require('./package.json');console.log(!p.dependencies&&!p.devDependencies)"` prints `true` | guide §9.3 |
| No install-time code execution | With no dependencies, npm runs no `preinstall`/`postinstall`/`prepare` script and downloads nothing; the only project script is `start` | `package.json:6-8` |
| No supply-chain verification surface | The lockfile holds no packages and no integrity hashes, so `npm audit` has nothing to examine; the acceptance run reported "found 0 vulnerabilities" from an empty tree | `package-lock.json:6-12` |
| No version pinning beyond the runtime | The repository pins only its own `version` (`1.0.0`) and a runtime range (`engines.node >=18.0.0`); no package range exists to pin | `package.json:2-3,9-11` |
| Version control discipline | The tracked lockfile must be regenerated or deleted before any pipeline runs `npm ci` (gap G-1); `npm install` is explicitly discouraged because it rewrites that tracked file | guide §9.3; `README.md:30` |
| Licence position | No third-party code means no inbound licence obligation, but the project itself states no licence: there is no `LICENSE` file and no `license` field in the manifest; `MIT` appears only inside the stale lockfile's root entry | `git ls-files`; `package.json:1-13`; `package-lock.json:10` |

The governance consequence is that the usual open-source risk register — outdated transitive packages, abandoned maintainers, typosquatting, transitive licence conflicts, registry compromise — has no entries for this system, and the residual dependency risk is concentrated entirely in the runtime itself: an end-of-life Node 18 floor (3.1.3) and a lockfile that no longer describes the manifest.


## 3.4 Third-Party Services

The system integrates with no external service of any kind. It neither calls out nor authenticates to anything, and the only network endpoint it knows is its own loopback listener.

### 3.4.1 External Service Inventory

| Service category | Services used | Evidence of absence |
|---|---|---|
| Outbound HTTP / SaaS APIs | None | `server.js` contains no client: the single `http` usage is `http.createServer` (`server.js:168`), and there is no `https`, `fetch`, `http.request`, `dns` or `net` reference anywhere in the file |
| Identity and authentication providers | None — no login, token, JWT, OAuth, API-key or session concept exists | Zero matches for `auth`, `jwt`, `oauth`, `token` or `session` in `server.js`, `package.json`, `package-lock.json`, `README.md` |
| Monitoring, APM, analytics, log shipping | None — the six console sites are the only telemetry | `server.js:46,104,141` (stdout) and `86,113,162` (stderr); no exporter, agent or endpoint |
| Cloud platform services | None — no cloud SDK, no IAM, no region or credential configuration | No cloud import or environment read beyond `PORT` (`server.js:159`); the listener is a literal loopback address (`server.js:6`) |
| Messaging, queues, brokers | None | No client library and no dependency block |
| Secret store or key management | None | No credential is read, stored or transmitted; `PORT` is the only environment read in the repository |
| DNS | Not used at runtime — the bind address is the literal `127.0.0.1`, and target parsing uses a constant base URL | `server.js:6,76`; the README's own troubleshooting note advises connecting to `127.0.0.1` rather than a `localhost` that may resolve to `::1` (guide §9.10) |
| Content delivery, email, SMS, payment, maps, search | None | No client, no configuration, no dependency |

A case-insensitive sweep of every tracked text file for vendor and product names — `aws`, `azure`, `gcp`, `auth0`, `mongodb`, `postgres`, `mysql`, `redis`, `sqlite`, `langchain`, `flask`, `django`, `react`, `typescript`, `tailwind`, `electron`, `swift`, `kotlin`, `objective-c`, `jenkins`, `github actions`, `webhook`, `sendgrid`, `stripe` — returns zero matches outside the generated project guide. Section 2.6.2 and 1.3.2 reach the same conclusion from the other direction: no credential, account, key, database or remote endpoint participates in any code path.

### 3.4.2 Authentication, Monitoring and Cloud Posture

**Authentication.** There is none, by design and by scope: `README.md:16` states the project "has no database, no authentication and no external services", and no request header is inspected anywhere in `server.js`. The compensating control is exposure, not credential: the listener binds `127.0.0.1` (`server.js:6,174`), so the reachable population is anyone with shell access to the host. Anyone who can run `curl` locally is fully authorized, which is acceptable for a teaching artefact and is recorded as such in 2.4.4.

**Monitoring.** Observability is limited to stdout and stderr and must be captured by whoever launched the process. The complete set is seven possible lines: `Server listening on port <PORT>`, one `<ISO-8601> <METHOD> <target>` line per handled request, `Server shutting down`, and the four stderr messages for an invalid `PORT`, an `EADDRINUSE` bind failure, a generic bind failure and a handler exception (`README.md:163-171`). There is no health, readiness, metrics or status endpoint, so a supervisor's only machine-readable signal is the exit status — 0 for a clean shutdown, 1 for an invalid `PORT` or bind failure, 143 for an untrapped `SIGTERM` (2.4.1, F-012).

**Cloud posture.** The process makes no cloud assumption beyond a host that has a loopback interface and a shell. There is no managed database, queue, identity service, object store or observability backend to provision, no IAM role or service account to grant, and no regional or availability-zone configuration — which is also why 1.3.2 places container images, orchestration manifests and cloud infrastructure definitions out of scope.

### 3.4.3 Integration Requirements Toward External Systems

| Integration | Direction | Requirement on the counterpart | Evidence |
|---|---|---|---|
| HTTP client | Inbound, TCP on `127.0.0.1:<PORT>` | Speak plaintext HTTP/1.1; accept Node-generated `Date`, `Connection` and `Keep-Alive` headers; expect no TLS, no authentication and no redirects | `server.js:6,174`; `README.md:161` |
| Process supervisor or shell | Inbound signal, outbound status | Deliver `SIGINT` (not `SIGTERM`) for a graceful stop, and interpret exit status 0, 1 or 143 | `server.js:173,114,121,163` |
| Log consumer | Outbound | Capture line-oriented stdout and stderr; the request line carries timestamp, method and target only — no status code, duration or client address | `server.js:45-47`; `README.md:121-131` |
| Environment | Inbound configuration | Provide `PORT` as a digits-only integer in 1024–65535, or leave it unset for 3000; an empty value is an error, not a default | `server.js:17-43,159` |
| Reverse proxy, load balancer or API gateway | Not supported | Cannot be placed in front of the process without changing the hard-coded `HOST`, which 2.4.1 (F-008) treats as a source change rather than configuration | `server.js:6` |

No outbound egress rule, DNS resolution, proxy configuration, certificate trust store or IP allowlist is required to operate the system, because it initiates no connection to anything outside its own process.

### 3.4.4 Reconciliation with the Reference Default Stack

The default stack supplied as reference material for this specification is a catalogue of candidates, not a description of this repository. Each item is recorded once here so the delta is explicit; a component listed as absent is absent by the scope decisions in 1.3.2 and 2.6.2, not by omission.

| Default-stack item | Present | Finding |
|---|---|---|
| AWS (cloud) | No | No cloud SDK, credential, region or infrastructure file; the listener is loopback-only |
| Docker | No | No `Dockerfile`, no compose file, no `.dockerignore`; no container runtime installed in the build environment |
| Terraform | No | No `*.tf` or `*.tfvars` file anywhere in the tree |
| GitHub Actions | No | No `.github` directory and no workflow YAML; the repository is a GitHub remote whose only automation is manual |
| Python / Flask | No | No Python module in the tree; `test.py.txt` is a zero-byte text file, not a module. No web framework of any kind (3.2) |
| Auth0 | No | No authentication surface at all (3.4.2) |
| MongoDB | No | No database driver and no storage of any kind (3.5) |
| Langchain | No | No AI, model or HTTP client dependency |
| React + TypeScript | No | No client tier, no `package.json` dependency, no `tsconfig.json`, no JSX or `.ts`/`.tsx` file |
| TailwindCSS | No | No stylesheet, build or PostCSS configuration |
| React Native + TypeScript | No | No mobile project or dependency |
| Swift (iOS) | No | No Xcode project, `Package.swift` or `.swift` file |
| Kotlin (Android) | No | No Gradle build or `.kt` file |
| Objective-C (macOS) | No | No Xcode project or `.m` file |
| ElectronJS (desktop) | No | No Electron dependency and no renderer process |

One language from a conventional enterprise stack does appear in the tree — Java, in `LoginTest.java` — but only as an inert 12-line stub whose `main` body is the undefined token `Web`. It cannot compile, no toolchain references it, and no JDK is installed in the build environment (3.1.1). The delivered system is a single-process Node.js program with no external services, and Section 3 documents that stack as it is rather than the reference catalogue.


## 3.5 Databases &amp; Storage

The system stores no data. There is no database, no cache, no object store and no file I/O at runtime; the only state that survives a request is the process's own three module-scope bindings.

### 3.5.1 Primary and Secondary Data Stores

| Store category | Present | Evidence |
|---|---|---|
| Relational database (PostgreSQL, MySQL, SQLite, …) | No | No driver, no connection string and no SQL text in the repository; `server.js` has one import and it is `http` (`server.js:1`) |
| Document or NoSQL database (MongoDB, DynamoDB, CouchDB, …) | No | No client library and no dependency block in `package.json` |
| Key-value store or cache (Redis, Memcached) | No | No client, no TTL configuration, no eviction logic |
| Embedded or file-backed store | No | No `fs`, `path` or `os` import; no `.db`, `.sqlite` or data directory in the tree |
| Object or blob storage | No | No SDK and no credential |
| Search index, message log or queue | No | No producer or consumer code path |
| ORM, query builder, schema or migration tooling | No | No `migrations/` or `schema/` directory and no migration script |
| In-process memory | Yes, but only as module-scope process state — not a cache or a store | `let server; let port; let shuttingDown = false;` (`server.js:13-15`) |

No connection management exists either: there is no pool, no client, no handshake, no retry policy and no health check for a data dependency, because there is no data dependency.

### 3.5.2 Data Persistence Strategy and Runtime State

Persistence strategy: none. Every value the process handles is transient, and each has a bounded lifetime:

| Data item | Where it lives | Lifetime | Evidence |
|---|---|---|---|
| `PORT` value as supplied | Local variable inside `start()` | Startup only | `server.js:159` |
| Resolved port | Module binding `port`, set once | Process lifetime; used in the startup and bind-failure messages | `server.js:14,167,104,110` |
| Server handle | Module binding `server` | Process lifetime | `server.js:13,168` |
| Shutdown latch | Module binding `shuttingDown` | Process lifetime; absorbs repeated signals | `server.js:15,137-142` |
| Request line (timestamp, method, target) | Formatted into one stdout line | One log line; never accumulated in memory | `server.js:45-47` |
| Parsed request target | Local `URL` object inside `handleRequest` | One request, then unreachable | `server.js:76` |
| Response bodies | String literals | One response write | `server.js:59,63,99` |

Two consequences follow, and both are measured rather than assumed. First, nothing is retained per request: the warmed-process resident-memory delta is 1,860 KB against a 10,240 KB acceptance bar, with a flat plateau to 8,000 requests (2.4.2; the 11,916 KB cold-start reading is the measurement-protocol gap G-3). Second, restart is the entire recovery procedure — a new process begins from the same fixed constants, so there is no durable state to restore, no recovery point objective, no backup schedule and no retention or erasure obligation to satisfy. The only durable record of activity is whatever the operator captured from stdout, and the project guide explicitly classifies such a capture as local scratch that must not be committed (guide §9.5).

### 3.5.3 Caching and Storage Services

| Capability | State | Evidence |
|---|---|---|
| Application-level cache (memoisation, LRU, TTL) | None — no cached value exists; the 1000 ms `SHUTDOWN_GRACE_MS` is a shutdown timer, not a cache TTL | `server.js:7,154-155` |
| HTTP caching directives | None — the application emits only status, `Content-Type` and `Content-Length`; no `Cache-Control`, `ETag`, `Last-Modified`, `Expires` or `Vary` header is ever written | `server.js:54`; `README.md:161` |
| Connection reuse | Transport-level only: Node keeps connections alive between requests, and idle ones are released at shutdown | `server.js:143-149` |
| CDN, reverse proxy cache, edge storage | None | No such component is defined or reachable (`server.js:6`) |
| Session or token store | None — there are no sessions or tokens | No auth surface exists (3.4.2) |
| Runtime filesystem writes | None — the process creates no file, log or temporary artefact; console streams are the only output channel | `server.js:46,104,141,86,113,162` |

Because every response is recomputed from constants on each request, there is nothing a cache could make faster, and because no caching directive is emitted, an intermediary cannot serve a stale body. If persistence were ever required, none of the current code would constrain the choice: store, driver, migration strategy and connection management are all unconstrained decisions that 1.3.2 and the project guide's chapter 8 classify as a new design exercise rather than a configuration change.


## 3.6 Development &amp; Deployment

### 3.6.1 Toolchain and Version Matrix

| Component | Declared in the repository | Observed | Evidence |
|---|---|---|---|
| Node.js (floor) | `>=18.0.0` via `engines.node`; enforced only as an npm warning | v22.23.5 satisfies it | `package.json:9-11`; `README.md:18-26` |
| Node.js (verified runtime) | Not pinned; nothing pins a minor or patch | v22.23.5, V8 12.4.254.21-node.57 | `node --version`; `process.versions.v8` |
| npm | Not declared; no `packageManager` field | 11.21.3 in this environment; the project guide records 11.21.0 for its acceptance run | `npm --version`; guide appendix D |
| curl | Not a project dependency; the verification client only | 8.5.0 in this environment; the guide records 8.18.0 | `README.md:59`; guide appendix D |
| Git | Not declared | 2.43.0; default branch `main`, one `origin` remote | `git --version`; `git branch -a` |
| Shell | POSIX shell for the documented commands; the background-stop recipes are Linux/macOS oriented | bash 5.2.21 on Linux 6.12 x86_64 | `README.md:183-198` |
| HTTP protocol | HTTP/1.1, plaintext, loopback only | Confirmed live: `200`/`404` with Node-generated `Date`, `Connection`, `Keep-Alive` | `server.js:6,174`; `README.md:133-161` |
| Module system | CommonJS, no `type` field | `require()` loads `http` | `package.json:1-13`; `server.js:1` |
| Lockfile format | `lockfileVersion` 3 | Present but locking zero packages | `package-lock.json:4-12` |
| Third-party packages | None | `npm ls --depth=0` reports an empty tree | `package.json`; guide appendix D |

### 3.6.2 Developer Tools in Use and Deliberately Absent

| Tool | Role in this project | Evidence |
|---|---|---|
| `node` CLI | Runs the server; `node --check server.js` is the only static check and passes cleanly | `package.json:5-8`; verified |
| `npm` CLI | Provides the `start` entry point, and `npm ls` / `npm ci` for dependency inspection | `package.json:5-8`; verified |
| `curl` | Issues the contracted requests and measures status, headers and body length | `README.md:57-111` |
| `grep` | Static sweeps: the single-`require` check, a placeholder sweep, and the security sweeps for `eval`, `fs`, `path`, `os` and outbound clients | guide appendix F |
| `xargs -P` | Parallel request batches for the concurrency and memory checks | guide appendix F |
| `ps -o rss=` | Resident-memory sampling before and after load; `ps` is present in the build environment | guide appendix F |
| `bash -n` | Confirms every command block in `README.md` parses | guide appendix F |
| `lsof -ti tcp:<port>` | Port-release checks in the guide's workflow; not installed in the build environment, so those checks rely on a rebind instead | guide appendix F; environment audit |
| **Absent:** linter, formatter, test runner, assertion library, bundler, minifier, type checker, coverage instrument, debugger configuration, pre-commit hook | Excluded by the zero-dependency mandate; the tool set above stands in for them | `package.json:1-13`; guide appendix F |

There is no editor or runtime configuration to keep in sync either: no `.eslintrc`, `.prettierrc`, `tsconfig.json`, `nodemon.json`, `.env`, `.nvmrc`, `Makefile`, `justfile` or `.tool-versions` file exists anywhere in the tree (verified by a repository-wide `find` for those patterns).

### 3.6.3 Build System and Entry Points

There is no build system. Nothing is compiled, transpiled, bundled, minified or generated: the file committed to Git is the file the runtime executes, which is why `node --check server.js` is sufficient as a pre-run gate and why there is no `dist/`, `build/` or `.cache/` directory in the tree. The manifest declares no `build`, `prestart`, `postinstall`, `test` or `lint` script; `start` is its only entry (`package.json:5-8`).

| Entry point | Mechanism | Observed result |
|---|---|---|
| `node server.js` | Direct execution of the entry file | Prints `Server listening on port <PORT>`; serves the contract |
| `node .` | Node resolves `main: server.js` | Same behaviour |
| `npm start` | `scripts.start` runs `node server.js`; npm echoes the banner first | `> nodejs-tutorial-hello-world@1.0.0 start` / `> node server.js`, then the startup line; `GET /hello` returned `200` in this environment |

The manifest declares no `bin`, `files`, `private` or `publishConfig` field, so the project is not packaged, published or globally installed: distribution is copying the files (`README.md:30`). Process readiness is signalled by the startup line written from the `listen` callback (`server.js:103-105`), which is why the documented workflow polls for that line rather than curling immediately (guide §9.5).

### 3.6.4 Containerization, Infrastructure as Code and CI/CD

| Capability | State | Evidence |
|---|---|---|
| Container image (`Dockerfile`, `.dockerignore`) | Absent | Repository-wide `find` for `Dockerfile*` and `.dockerignore` returns nothing |
| Compose / orchestration (docker-compose, Kubernetes, Helm, Nomad) | Absent | No YAML or manifest file of any kind in the tree |
| Infrastructure as Code (Terraform, CloudFormation, Pulumi, Ansible) | Absent | No `*.tf`, `*.tfvars`, `*.template` or playbook |
| CI/CD workflow (GitHub Actions, GitLab CI, Jenkins, CircleCI, Azure Pipelines) | Absent | No `.github` directory, no `*.yml`/`*.yaml` anywhere |
| Deployment automation (Procfile, systemd unit, deploy script, release tag) | Absent | No such file; no tags in the repository |
| Container runtime on the build host | Absent | `docker` and `terraform` are not installed; `java`, `javac`, `tsc` and `gh` are also absent |
| Version control and review workflow | Git with a `main` default branch and pull-request merges in history (`1b53a21 Merge pull request #5`); the branch is otherwise clean with no tags | `git log`, `git branch -a`, `git status` |

Consequences for any pipeline added later:

- It must resolve gap G-1 before starting with `npm ci`, because the tracked lockfile names `hello_world` and locks no packages. On this defect the record is split: the project guide reports `npm ci` failing, while the run recorded in 3.3.2 exited 0 on npm 11.21.3. A pipeline should not depend on either outcome until the lockfile is regenerated from the manifest.
- It must provision Node.js at or above 18.0.0 for the program, and at or above 20.17.0 if it intends to use npm 11 (3.1.3). Nothing in the repository pins a version, so the version choice is the pipeline's own decision.
- It has no test suite to invoke. The substitute is the documented command set: `node --check`, start with a fixed `PORT`, assert `200`/`11` bytes for `/hello` and `404`/`9` bytes for `/invalid`, then send `SIGINT` and assert exit status 0.
- It cannot rely on a health endpoint; readiness is the startup line on stdout, and the only machine-readable state is the exit status.
- It gains nothing from a build cache or artefact store: there is no build output to publish, and deployment reduces to placing three files (`server.js`, `package.json`, and optionally `README.md`) on a host with a Node runtime.

### 3.6.5 Deployment Topology and Runtime Requirements

The deployable unit is one foreground OS process per running instance, bound to loopback on a single port, with stdout and stderr as its only output channel and exit status as its only supervisor signal. Nothing in the repository defines a container, a service manager, a proxy or a scaling policy, so the topology is the process and the host — no more.

```mermaid
flowchart TB
    Client["HTTP client on loopback<br/>curl 8.5.0 or any HTTP/1.1 client"]
    Operator["Operator shell<br/>bash 5.2.21, CTRL+C or kill -INT"]

    subgraph Host["Developer or QA host — Linux x86_64, no container runtime present"]
        Env["PORT environment variable<br/>1024-65535, default 3000"]
        subgraph Runtime["Node.js runtime — v22.23.5 verified, >=18.0.0 declared"]
            App["server.js<br/>CommonJS, 177 lines, zero dependencies"]
            Core["Node core APIs<br/>http, URL, Buffer, process, timers"]
            App -->|"single require of http"| Core
        end
        Console["stdout and stderr<br/>three log sites, three error sites"]
        Tools["Toolchain in use<br/>node --check, npm start, curl, grep"]
    end

    Client -->|"GET /hello on 127.0.0.1"| App
    App -->|"200, 404 or 500"| Client
    Env -->|"read once at startup"| App
    App -->|"one line per event"| Console
    Operator -->|"SIGINT"| App
    App -->|"exit status 0, 1 or 143"| Operator
    Tools -->|"spawns or inspects"| App

    subgraph Absent["Not present in the repository"]
        Cloud["Cloud platform and IaC<br/>no SDK, no Terraform"]
        Registry["npm package tree<br/>zero dependencies, empty lockfile"]
        Store["Database, cache, object storage<br/>none"]
        Pipeline["CI/CD and container build<br/>no workflow, no Dockerfile"]
    end
```

| Host requirement | Requirement | Evidence |
|---|---|---|
| Runtime | Node.js 18.0.0 or newer; 20.17.0+ if npm 11 is the chosen launcher | `package.json:9-11`; npm's own `engines` |
| Network | A loopback interface and one free port in 1024–65535; no outbound egress, DNS resolution, proxy or certificate store | `server.js:4-6,17-43,174` |
| Privileges | None elevated — ports below 1024 are rejected, so the process never needs to bind a privileged port | `server.js:4,38-40`; `README.md:211` |
| Filesystem | Read-only with respect to the application: it writes no file, log or temporary artefact | `server.js` has no `fs` import |
| Process supervision | Deliver `SIGINT` for a graceful stop and interpret status 0, 1 or 143; `SIGTERM` is untrapped and terminates with 143 without the shutdown line | `server.js:173`; 2.4.1 F-012 |
| Configuration | One environment variable, `PORT`; no config file, flag, secret store or `.env` | `server.js:159` |
| Output capture | Attach a log consumer to stdout and stderr; the seven possible lines are catalogued in `README.md:163-171` | `server.js:46,104,141,86,113,162` |
| Scaling | More instances means more ports on the same host; `HOST` is a module constant, so an instance cannot be reached from another host without a source change | `server.js:6`; 2.4.3 |

Deployment is therefore a copy-and-run operation in the literal sense: place the files, set `PORT` if the default of 3000 is unsuitable, start the process, and confirm readiness from the startup line. Any step beyond that — image build, orchestration, reverse proxy, TLS termination, authentication layer or managed data store — is a new design exercise rather than a deployment option, as 1.3.2 and the project guide's chapter 8 both conclude.


## 3.7 References

Repository files and folders:

- `server.js` — the entire application: single `require('http')`, `HOST`/port constants, frozen `ROUTES`, `resolvePort`, `sendText`, `handleRequest`, `onSigint`, `start()`; established every platform API in 3.2.2 and every language-level construct in 3.1.1.
- `package.json` — seven-field manifest: package identity, `main`, the only script (`start`), `engines.node >=18.0.0`, and the absence of any dependency block; established the zero-dependency inventory in 3.3.1 and the compatibility floor in 3.2.3.
- `package-lock.json` — `lockfileVersion` 3, root name `hello_world`, zero locked packages, `license: MIT` only in the root entry; established the registry and lockfile state in 3.3.2.
- `README.md` — the behavioural contract used to justify the framework-free choice: "uses only the `http` module … no framework, no router, no packages" (line 6), "no database, no authentication and no external services" (line 16), the Node prerequisite (18-26), the "nothing needs to be installed" setup (30), the curl verification set (57-111), the header-ownership boundary (161) and the seven-line console catalogue (163-171).
- `LoginTest.java` — the 12-line `com.blitzyTest` stub whose `main` body is the undefined token `Web`; established that the only Java in the tree is inert and cannot compile.
- `industry.csv` — 44-line CSV of 43 industry labels plus header; established that the file is data cargo with no code reference.
- `test.py.txt`, `test.txt.txt` — both zero bytes; established that no Python module exists despite the file names.
- `100Pages.pdf`, `demo.jpg`, `sample.doc` — PDF 1.7 (9.4 MB), EXIF JPEG (2.1 MB) and OLE2 document (96 KB); established that the binary assets carry no stack relevance and are referenced by nothing.
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — the 563-line project guide: §9.1-9.4 prerequisites and dependency installation, appendix D technology versions, appendix E environment variable reference, appendix F developer tools guide, and the D9 / G-1 lockfile narrative whose claim about `npm ci` is compared with direct observation in 3.3.2.
- `blitzy/` — parent folder of the generated documentation; contains no code or configuration.
- `blitzy/documentation/` — holds the single project-guide file and nothing else.

Existing technical specification sections cross-referenced by this section:

- `1.2 System Overview` — boundary inventory, the eight in-file components, and the lockfile and engine-floor defects carried into 3.1.3 and 3.2.3.
- `1.3 Scope` — key technical requirements (Node 18+, standard library only, no build step, `PORT` as the only input) and the out-of-scope list that 3.4.4 and 3.5 reference.
- `2.4 Implementation Considerations` — F-014's CommonJS/no-build constraint, the §2.4.4 security treatments, F-012's exit-status set and gap G-2.
- `2.6 Assumptions and Constraints` — the standing constraints (single process, loopback plaintext HTTP/1.1, no persistence, auth or TLS) and gaps G-1 to G-4.

Git history cited as evidence:

- `83cf6ab` ("Add files via upload") — the repository's base commit, which shipped the original `hello_world` manifest and the 13-line lockfile that still contradicts it.
- `e2401fb`, `c2b3791` — the manifest rewrite to seven fields and the framework-free server rewrite on the delivered line.
- `7e078ca` — the only `.gitignore` ever committed in this history (`node_modules/`), absent from the current tree.
- `1f9a9d1` ("Add Express.js 5.2.1 dependency"), `a231af8`, `913ef22` — unmerged branches that introduced Express; established that the framework variant is not an ancestor of `main`.
- `1b53a21` ("Merge pull request #5") — current `main` head, confirming the pull-request review workflow with no CI configuration.

Web sources:

- [web] Node.js v18.2.0 release announcement — https://nodejs.org/en/blog/release/v18.2.0 — confirmed that `http.Server#closeIdleConnections()` and `closeAllConnections()` were added in v18.2.0, which is why the declared `>=18.0.0` floor admits two releases lacking them.
- [web] Node.js `http` API history at v18.2.0 — https://raw.githubusercontent.com/nodejs/node/v18.2.0/doc/api/http.md — the `added: v18.2.0` annotation for both socket-release methods.
- [web] Node.js release schedule — https://nodejs.org/en/about/previous-releases and https://raw.githubusercontent.com/nodejs/Release/main/schedule.json — release-line status used in 3.1.3: Node 18 end-of-life on 30 April 2025, Node 20 end-of-life on 30 April 2026, Node 22 and 24 in Maintenance LTS, Node 26 the Active LTS line as of 24 November 2026.
- [web] Node.js end-of-life announcement — https://nodejs.org/en/blog/announcements/node-18-eol-support — confirmed that end-of-life releases receive no updates, including security patches.
- [web] npm CLI changelog and npm 11 package metadata — https://docs.npmjs.com/cli/v11/using-npm/changelog and https://registry.npmjs.org/npm/11.17.0 — confirmed npm 11's `engines.node` range `^20.17.0 || >=22.9.0`, corroborated locally against npm 11.21.3.


# 4. Process Flowchart

## 4.1 System Workflows

Every runtime behaviour of this system is executed by `server.js`, the repository's only code-bearing file (confirmed by a tree-wide scan for `require(`, `import`, `listen(`, `process.env`, `fetch(`, `setTimeout` — the sole match is `server.js`). The file contains no `async`, `await`, `Promise` or `.then(`, so no workflow below spans an asynchronous boundary inside the application; every decision point is a synchronous branch inside a fixed function. The five process runs documented here are therefore exhaustive: a start, a matched request, an unmatched request, a handler failure, and a stop. Each is presented as a numbered step sequence anchored to line ranges, and each is drawn in 4.4 Required Diagrams using node labels that carry the same step identifiers.

### 4.1.1 Core Business Processes

| Process | Trigger | Steps | Terminal state | Diagram |
|---|---|---|---|---|
| P-1 Startup | Module load at `server.js:177` | S1–S12 | Listening on `127.0.0.1:<PORT>`, or exit 1 with no listener | 4.4.2.1 |
| P-2 Matched request | `GET /hello` reaching the handler | R1–R10 | `200` \`Hello world\`, 11 bytes | 4.4.2.2 |
| P-3 Unmatched request | Any other method/path the parser accepts | M1–M6 | `404` \`Not Found\`, 9 bytes | 4.4.2.2 |
| P-4 Handler failure | A throw inside the routing block | E1–E8 | `500` \`Internal Server Error\`, 21 bytes, or a torn-down connection | 4.4.3.1 |
| P-5 Shutdown | `SIGINT` signal | T1–T9 | Process exit with code 0 | 4.4.2.5 |

#### 4.1.1.1 End-to-End User Journeys

The system has two acting roles and no end users in the application sense: the **operator** runs a terminal command and reads the console, and the **HTTP client** (`curl`, a harness, or a browser) performs the exchange. `README.md:32-230` documents each journey below as a copy-paste sequence, and every printed line it promises was reproduced against a live process on Node.js v22.23.5.

| ID | Journey | Sequence | Observed outcome |
|---|---|---|---|
| J-01 | First contact | `node server.js`, then `curl -i /hello`, then CTRL+C | `Server listening on port 3000`, `200` with 11-byte body, `Server shutting down`, exit 0 |
| J-02 | Port override | `PORT=4000 node server.js`, request `/hello`, CTRL+C | `Server listening on port 4000`; same contract on 4000 |
| J-03 | Misconfiguration | `PORT=abc node server.js` | Exit 1, empty stdout, one stderr line quoting `"abc"`; no listener created |
| J-04 | Contended port | Second `node server.js` while 3000 is held | Exit 1, `Failed to start server: port 3000 is already in use (EADDRINUSE).` |
| J-05 | Exploration | `curl` against `/invalid`, `-X POST /hello`, `/hello/`, `/Hello` | `404` with 9-byte body in every case (method and path compared exactly) |
| J-06 | Blocked exit | Client opens a socket and never finishes its request head, then CTRL+C | Exit 0 after about one second; the stuck connection is dropped |

The journeys share one precondition: the process must reach the listening state, because no request can be served before `server.listen` completes (`server.js:174`). They share one postcondition: the operator surface is console text only — no file, database or dashboard receives any part of the flow (`README.md:163-171` catalogues the complete set of printable lines).

#### 4.1.1.2 Startup Journey (P-1)

| Step | Action | Evidence |
|---|---|---|
| S1 | Module evaluation reaches the trailing `start()` call, so importing the file has the side effect of listening | `server.js:177` |
| S2 | Read `process.env.PORT` — the repository's only environment read | `server.js:159` |
| S3 | `PORT` undefined → resolve to `DEFAULT_PORT` 3000 and skip validation | `server.js:18-20`, `server.js:3` |
| S4 | Otherwise escape control characters so a rejection still prints one stderr line | `server.js:23-26` |
| S5 | Trim surrounding whitespace, then require `/^\d+$/` digits-only | `server.js:29`, `server.js:33-35` |
| S6 | Convert with `Number`, require `Number.isInteger` and 1024 ≤ value ≤ 65535 | `server.js:37-40` |
| S7 | On any rejection: write the `Invalid PORT value "…"` line to stderr, set `process.exitCode = 1`, return before any socket exists | `server.js:161-165` |
| S8 | Record the resolved port at module scope and create the server with `handleRequest` as the single `'request'` listener | `server.js:167-168` |
| S9 | Attach the `'error'` listener and the `SIGINT` listener **before** binding | `server.js:172-173` |
| S10 | `server.listen(port, HOST, onListening)` with `HOST` fixed to `127.0.0.1` — loopback only, not configurable | `server.js:174`, `server.js:6` |
| S11a | Bind succeeds → `onListening` writes `Server listening on port <PORT>` to stdout once | `server.js:103-105` |
| S11b | Bind fails → `onServerError` writes the `EADDRINUSE`-specific or generic line to stderr, sets exit code 1; the readiness line never prints | `server.js:107-115` |
| S12 | Process idles in the event loop accepting loopback connections | `server.js:174` |

Two sequencing details are load-bearing. First, the `'error'` listener is attached before `listen()` because a bind failure is reported asynchronously; without the listener the failure would surface as an uncaught exception (`server.js:170-172`). Second, the readiness line is emitted from the `listen` callback rather than after the call, so its presence in the log is proof that the port is actually bound — the property polling harnesses depend on.

#### 4.1.1.3 Matched Request Journey (P-2)

| Step | Action | Evidence |
|---|---|---|
| R1 | Client opens TCP to `127.0.0.1:<PORT>`; Node accepts the socket | `server.js:174` |
| R2 | Node's HTTP parser parses the request line and headers. A request it cannot parse (bad method token, malformed line, header block over 16 KB) is answered `400` or `431` by Node and **never reaches the handler** | `README.md:129`; observed live |
| R3 | The `'request'` event invokes `handleRequest(req, res)` | `server.js:168`, `server.js:70` |
| R4 | `logRequest` writes one stdout line — ISO-8601 UTC timestamp, method, and the target exactly as sent | `server.js:71`, `server.js:45-47` |
| R5 | `new URL(req.url, 'http://127.0.0.1')` parses the target, discarding the query string and normalising an absolute-form target | `server.js:74-76` |
| R6 | `matchRoute('GET', '/hello')` finds the frozen route entry by strict equality on method and parsed pathname | `server.js:66-68`, `server.js:77`, `server.js:9-11` |
| R7 | The route's `handler` is invoked — `handleHello(req, res)` | `server.js:79-82`, `server.js:58-60` |
| R8 | `sendText` writes `200`, `Content-Type: text/plain`, `Content-Length: 11` and ends the body `Hello world` | `server.js:49-56` |
| R9 | Node adds `Date`, `Connection: keep-alive` and `Keep-Alive: timeout=5`; the application owns only the three headers it set | `README.md:161`; observed live |
| R10 | The socket returns to Node's keep-alive pool; no application state changes | `server.js:13-15` (no per-request state) |

#### 4.1.1.4 Mismatch Journey (P-3)

Steps M1–M6 are R1–R5 unchanged. At M5 the table lookup returns `undefined`, so the dispatch falls through to `handleNotFound` (`server.js:84`), which calls the same funnel with `404` and the 9-byte body `Not Found` (`server.js:62-64`). The journey is total: no request the parser accepts is left unanswered. Verified variants that land here — `POST /hello`, `PUT /hello`, `OPTIONS *`, `/invalid`, `/hello/`, `/Hello`, and `HEAD /hello`, which returns the `404` headers with the body suppressed by Node while `Content-Length: 9` still advertises it.

#### 4.1.1.5 Handler-Failure Journey (P-4)

| Step | Action | Evidence |
|---|---|---|
| E1–E4 | As R1–R4; the request is logged before any risk is taken | `server.js:71` |
| E5 | A throw occurs inside the `try` — reachable in practice when the WHATWG parser rejects the target (`--request-target 'http://['` yields `Invalid URL`) | `server.js:73-84`, `server.js:76` |
| E6 | `catch` writes one stderr line prefixed `Request handling failed: `, message only, no stack | `server.js:86` |
| E7a | If the response already ended → return silently | `server.js:88-90` |
| E7b | Else if headers were already sent → `res.destroy()`, tearing down the half-written exchange instead of leaving the socket open | `server.js:92-97` |
| E7c | Otherwise → `sendText(res, 500, 'Internal Server Error')`, 21 bytes, carrying no detail | `server.js:99` |
| E8 | The process keeps serving; the next request is answered normally | `server.js:85-100`; observed live (`500` then `200`) |

E7a and E7b are unreachable from any contracted request because both handlers are synchronous and total — the project guide records this at line 123 and warns that a future handler performing I/O before throwing would enter code no HTTP-level check has exercised.

#### 4.1.1.6 Shutdown Journey (P-5)

| Step | Action | Evidence |
|---|---|---|
| T1 | `SIGINT` arrives from CTRL+C or `kill -INT <pid>` | `README.md:175-196` |
| T2 | `onSigint` runs; Node's default terminate behaviour has been replaced by the listener | `server.js:173`, `server.js:134` |
| T3 | If `shuttingDown` is already true, return silently — a second CTRL+C prints and closes nothing | `server.js:137-139` |
| T4 | Write `Server shutting down` to stdout once | `server.js:141` |
| T5 | Set the latch | `server.js:142` |
| T6 | `server.close(onShutdownComplete)` stops accepting new connections; the callback fires only when every accepted connection has ended | `server.js:143` |
| T7 | Release idle keep-alive sockets when the runtime provides `closeIdleConnections` (Node ≥ 18.2.0) | `server.js:145-149` |
| T8 | Start an unref'd 1000 ms timer; on expiry call `closeAllConnections` when available, dropping anything still open | `server.js:151-155`, `server.js:125-132`, `server.js:7` |
| T9 | `onShutdownComplete` sets `process.exitCode = 0` only if no earlier failure set a status; the loop drains and the process exits | `server.js:117-123` |

Measured in this environment: 5 ms from signal to exit with only idle sockets open; 1011 ms with a client that had sent a partial request head; a request already in flight completed `200` during shutdown; a connection attempted after `close()` was refused (`curl` exit 7); two consecutive `SIGINT` signals produced one shutdown line and exit 0. `SIGTERM` is deliberately untrapped and ends the process with status 143.

#### 4.1.1.7 Decision Point Inventory

| ID | Decision | True branch | False branch | Evidence |
|---|---|---|---|---|
| DP-01 | Is `PORT` set? | Validate the value | Use 3000 | `server.js:18` |
| DP-02 | Digits only after trim? | Range-check | Reject: stderr + exit 1 | `server.js:33` |
| DP-03 | Integer within 1024–65535? | Bind | Reject: stderr + exit 1 | `server.js:38` |
| DP-04 | Did the bind succeed? | Ready line | `onServerError` | `server.js:172-174` |
| DP-05 | Is the bind error `EADDRINUSE`? | Port-specific message | Generic message | `server.js:109-111` |
| DP-06 | Did Node's parser accept the request? | Enter the handler | Node answers `400`/`431` | `README.md:129` |
| DP-07 | Does a route match? | Route handler | `handleNotFound` | `server.js:79-84` |
| DP-08 | Did parsing or dispatch throw? | Catch path | Normal response | `server.js:85` |
| DP-09 | Has the response already ended? | Drop the write | Continue | `server.js:50`, `server.js:88` |
| DP-10 | Have headers already been sent? | `res.destroy()` | Send `500` | `server.js:94-99` |
| DP-11 | Is shutdown already latched? | Absorb the signal | Begin shutdown | `server.js:137` |
| DP-12 | Is `closeIdleConnections` available? | Call it | Skip | `server.js:147` |
| DP-13 | Is `closeAllConnections` available? | Call it | Skip | `server.js:129` |
| DP-14 | Is an exit code already set? | Preserve it | Set 0 | `server.js:120-122` |

#### 4.1.1.8 Error Handling Paths

| Failure | Detection site | Client sees | Operator sees | Process outcome |
|---|---|---|---|---|
| Invalid `PORT` | `resolvePort` | Nothing — no listener exists | `Invalid PORT value "…"` on stderr | Exit 1 before any socket |
| Port in use | `'error'` event, `EADDRINUSE` | Nothing — no listener exists | `Failed to start server: port <PORT> is already in use (EADDRINUSE).` | Exit 1 |
| Other bind failure | `'error'` event | Nothing | `Failed to start server: <message>` | Exit 1 |
| Unparsable request | Node's parser, outside the handler | `400` or `431` | No line — the request never reaches the application | Unchanged; keeps serving |
| Unparsable target | WHATWG `URL` inside the `try` | `500`, 21 bytes, no detail | `Request handling failed: <message>` | Unchanged; keeps serving |
| Throw after headers sent | `catch` | Connection torn down | `Request handling failed: <message>` | Unchanged; keeps serving |
| Client never completes a request | Grace timer | Socket closed | `Server shutting down` (already printed) | Exit 0 within ~1 s of the signal |
| `SIGTERM` | No listener | Connection dropped | No line | Exit 143 |

### 4.1.2 Integration Workflows

#### 4.1.2.1 Boundary and Integration Inventory

The system has three boundaries and zero outbound integrations. A tree-wide scan for outbound-capable modules (`http.request`, `https`, `net`, `dns`, `fs`) returns no match in any repository file; `server.js:1` imports only the `http` module, and its single `listen` call at `server.js:174` is the only socket the process creates.

| Boundary | Direction | Mechanism | Contract |
|---|---|---|---|
| HTTP/1.1 over loopback | Inbound | `http.createServer` + `listen(port, '127.0.0.1')` | `GET /hello` → `200` 11 bytes; anything else → `404` 9 bytes; unparsable target → `500` 21 bytes |
| Console output | Outbound | `console.log` ×3, `console.error` ×3 | Three stdout lines and three stderr messages, catalogued at `README.md:165-171` |
| Process control | Inbound / outbound | `process.on('SIGINT')`, `process.exitCode` | Exit 0 clean, 1 for `PORT`/bind failures, 143 for `SIGTERM` |

There is no database, message broker, cache, object store, identity provider, telemetry collector or remote API in any code path — `README.md:16` states the absence and the scan confirms it. Consequently no data-flow workflow leaves the process, and no retry, circuit-breaker or reconciliation logic exists to model.

#### 4.1.2.2 HTTP API Interaction Flow

| Stage | Application behaviour | Evidence |
|---|---|---|
| Request line and headers | Parsed entirely by Node; the application receives a ready `req` | `server.js:70` |
| Observation | One stdout line per handled request, before routing, target verbatim including query | `server.js:45-47`, `server.js:71` |
| Normalisation | Only the parsed `pathname` is compared — query string dropped, absolute-form target reduced to its path | `server.js:74-77` |
| Matching | Strict `===` on method and path; no wildcards, patterns, prefixes or case folding | `server.js:67` |
| Dispatch | Exactly one of three outcomes: route handler, `handleNotFound`, or the catch path | `server.js:79-99` |
| Response | One `writeHead`/`end` pair from `sendText`, `Content-Length` from `Buffer.byteLength` | `server.js:49-56` |
| Framing headers | `Date`, `Connection`, `Keep-Alive` added by Node, outside the application contract | `README.md:161` |
| Connection reuse | Node keeps the socket alive per `Keep-Alive: timeout=5`; the application holds no connection state | Observed live |

Matching outcomes verified against a live process: `/hello` → `200`; `/hello?x=1` → `200`; absolute-form `http://127.0.0.1:<port>/hello` → `200`; `/hello/` → `404`; `/Hello` → `404`; `POST /hello` → `404`; `OPTIONS *` → `404`; `HEAD /hello` → `404` headers without a body; `http://[` → `500`.

#### 4.1.2.3 Event and Signal Processing Flows

| Event source | Handler | Processing model | Evidence |
|---|---|---|---|
| HTTP `'request'` | `handleRequest` | Synchronous, total, no I/O, no `await` | `server.js:70-101`, `server.js:168` |
| Server `'listening'` | `onListening` | One stdout line, once | `server.js:103-105`, `server.js:174` |
| Server `'error'` | `onServerError` | One stderr line, exit code 1 | `server.js:107-115`, `server.js:172` |
| Server `'close'` | `onShutdownComplete` | Exit code finalisation | `server.js:117-123`, `server.js:143` |
| `process` `'SIGINT'` | `onSigint` | Latched, one-shot shutdown sequence | `server.js:134-156`, `server.js:173` |
| 1000 ms timer | `onShutdownGraceExpired` | Unref'd; force-closes remaining sockets | `server.js:125-132`, `server.js:154-155` |

No queues, worker threads, child processes or custom `EventEmitter` instances exist. Because `handleRequest` performs no asynchronous work, two requests are never processed in parallel inside the application: concurrency is provided by multiple sockets pending in the event loop, and each is served to completion in one turn. That is why a burst of 100 parallel requests produced 100 × `200` with no queueing effect.

#### 4.1.2.4 Batch Processing Sequences

There is no batch, scheduled or streaming workflow in this system: no cron entry, scheduler, queue consumer, import job, report generator or file watcher appears in any repository file, and `package.json` declares no script beyond `start` (`package.json:6-8`). Two operator-driven sequences are the only repeating patterns, and both decompose into the single-request workflow P-2/P-3:

- **Verification sweep** — the documented `curl` sequence over `/hello`, `/invalid`, `POST /hello`, the query/trailing-slash/case variants and a contended start (`README.md:57-111`), producing one log line per handled request in issuance order.
- **Load sweep** — a shell loop or `xargs -P` batch, as used for the recorded latency and concurrency measurements (median 0.000472 s against a 0.010 s bar; 100 concurrent requests all `200`; project guide line 115). The server imposes no batching, throttling or rate limit on such a sweep; each request is independent and the only shared resource is the single event loop.


## 4.2 Flowchart Requirements

The diagrams in 4.4 follow one notation so that a reader can move from a step table in 4.1 to a flowchart without re-interpreting symbols. The conventions, boundary assignments, error states, timing constraints and validation rules that the diagrams encode are specified here.

### 4.2.1 Start and End Points per Workflow

| Workflow | Start node (entry state) | Success terminal | Failure terminals | Diagram |
|---|---|---|---|---|
| P-1 Startup | Module load, `start()` invoked (`server.js:177`) | Listening: readiness line printed (`server.js:103-105`) | Invalid `PORT` → exit 1 (`server.js:161-165`); bind failure → exit 1 (`server.js:107-115`) | 4.4.2.1 |
| P-2 Matched request | `'request'` event delivered (`server.js:168`) | `200`, 11 bytes, socket kept alive | — (this workflow has no failure branch) | 4.4.2.2 |
| P-3 Unmatched request | `'request'` event delivered | `404`, 9 bytes | — | 4.4.2.2 |
| P-4 Handler failure | Throw inside the `try` (`server.js:73-84`) | `500`, 21 bytes | Response already begun → connection destroyed (`server.js:88-97`) | 4.4.3.1 |
| P-5 Shutdown | `SIGINT` received (`server.js:173`) | Exit code 0 (`server.js:117-123`) | Exit code preserved from an earlier failure (DP-14) | 4.4.2.5 |
| Parser rejection | Request line or header block malformed | — | `400`/`431` written by Node; no handler entry (`README.md:129`) | 4.4.3.3 |

Two properties hold for every start point. Each is a single event, never a loop: no workflow re-enters its own start node, because `handleRequest` returns after one response and `start()` runs once at module load. Each terminal is externally observable — a status code on the wire, a console line, or a process exit status — so a diagram's endpoints are always assertable without instrumentation.

### 4.2.2 Process Steps and Decision Diamonds

| Element | Notation | Rule | Example |
|---|---|---|---|
| Terminal | Rounded / double-bordered node | Entry and exit only; carries no logic | `Ready`, `Rejected` |
| Process step | Rectangle | One numbered step from 4.1; label begins with its identifier | `R6 matchRoute(method, pathname)` |
| Decision | Diamond | One boolean or enumerated test; every out-edge labelled with its condition | `DP-07 route found?` |
| Boundary | Swim lane (subgraph) | Assigns each node to exactly one lane from 4.2.3 | `Node runtime`, `Application` |
| Annotation | Edge label | Condition text or emitted console line; no bare arrows leaving a diamond | `→ 200 OK` |

Each workflow's diamond count equals its entries in the DP-01…DP-14 inventory in 4.1.1.7 — fourteen decision diamonds across the five workflows, of which P-1 owns five (DP-01 to DP-05), routing owns three (DP-06 to DP-08), the failure path owns two (DP-09, DP-10) and shutdown owns four (DP-11 to DP-14). Steps without a decision are process rectangles; no diamond has more than two out-edges, so every diagram is binary-branching and statically checkable for completeness.

### 4.2.3 System Boundaries and User Touchpoints

| Lane | Actor | Responsibility in the flow | Touchpoint |
|---|---|---|---|
| Operator | Terminal user, script, supervisor | Sets `PORT`, launches the process, presses CTRL+C or sends `SIGINT`, reads console output and exit status | The only human-facing surface: three stdout lines and three stderr lines (`README.md:165-171`) |
| HTTP client | `curl`, harness, browser | Opens loopback connections, issues requests, reads status/headers/body | Request method and target; response status, `Content-Type`, `Content-Length`, body |
| Node.js runtime | Parser, event loop, socket layer | Parses HTTP, emits events, adds `Date`/`Connection`/`Keep-Alive`, manages keep-alive and timeouts, rejects malformed requests as `400`/`431` | Application sees only a parsed `req`/`res`; no socket API is used directly |
| Application (`server.js`) | Thirteen functions | Port resolution, routing, response construction, logging, lifecycle | Six print sites and three response sites (`server.js:59,63,99`) |
| Operating system | Port table, signal delivery | Grants or refuses the bind, delivers `SIGINT`, reaps the exited process | `EADDRINUSE` on contention; exit status to the shell |

The application boundary is deliberately narrow: the sole inbound transition into it is the `'request'` event at `server.js:70`, and the sole outbound transitions are `res.writeHead`/`res.end` inside `sendText` (`server.js:54-55`) and the six console calls. A diagram may therefore draw `server.js` as one box and remain correct, which is what the high-level workflow in 4.4.1 does.

### 4.2.4 Error States and Recovery Paths

| Error state | Diagram node | Recovery path | Actor who recovers | Recovery is automatic? |
|---|---|---|---|---|
| Invalid `PORT` | `InvalidPort` (`server.js:161-165`) | Correct the value and relaunch | Operator | No — process already exited 1 |
| Port held (`EADDRINUSE`) | `BindFailed` (`server.js:109-110`) | Stop the holder or relaunch with another `PORT` | Operator | No — process already exited 1 |
| Other bind failure | `BindFailed` generic (`server.js:111`) | Relaunch; no configuration change is available | Operator | No |
| Malformed request | `ParserReject` (`README.md:129`) | Client corrects the request; server needs nothing | Client | Yes — server state unchanged |
| Unparsable target | `HandlerFailed` → `500` (`server.js:86-99`) | Client corrects the target; server keeps serving | Client | Yes — next request is served normally |
| Throw after headers sent | `TearDown` (`server.js:94-97`) | Client retries on a new connection | Client | Yes for the server; the exchange is lost |
| Stalled client during shutdown | `GraceExpired` (`server.js:125-132`) | Socket closed after the 1000 ms bound; exit continues | Runtime | Yes |
| Untrapped termination | `Sigterm` | None — no cleanup runs | Operator | No |

Every recovery path terminates outside the application: there is no self-healing, replay, reconciliation or compensating action anywhere in `server.js`. The availability guarantee the design does provide is containment — one failed request never affects the next, verified by a `500` immediately followed by a `200` on the same process.

### 4.2.5 Timing and SLA Considerations

| Flow segment | Constraint | Measured / declared | Source |
|---|---|---|---|
| Startup to readiness line | No declared SLA; readiness is proven by the line, which is printed from the `listen` callback | Present within the first 50 ms poll interval in this environment | `server.js:103-105,174`; local probe |
| Request handling latency | Acceptance bar 0.010 s | Median 0.000472 s (about 21× under the bar); single live sample 0.000929 s | guide line 115, line 258; local probe |
| Concurrency | 100 parallel requests all answered | 100 × `200` | guide line 115; local probe |
| Shutdown with idle sockets only | Bounded by socket release, not by the grace timer | 6–8 ms recorded; 5 ms local | guide line 190; local probe |
| Shutdown with a stalled client | Bounded by `SHUTDOWN_GRACE_MS` = 1000 ms | ~1,030 ms recorded; 1011 ms local | `server.js:7,154-155`; guide line 190 |
| In-flight request during shutdown | Must finish before exit | Completed `200` with full body | local probe |
| Keep-alive idle timeout | Node-owned, not application-configured | `Keep-Alive: timeout=5` in every response | observed live; `README.md:141` |
| Request header arrival | Node's own header timeout applies while listening, and `close()` removes it — the reason the grace timer exists | Not application-visible | guide line 190 |
| Retry or backoff timing | Not applicable | No retry, backoff or circuit breaker exists | `server.js` (absent) |

No throughput, uptime or availability SLA is defined anywhere in the repository; the only quantitative acceptance criteria recorded are the latency median, the concurrency count and the memory bar in the project guide (lines 115, 166-167). Any diagram annotation that asserts a timing bound should carry either the 1000 ms grace constant or one of the measured figures above, never an invented target.

### 4.2.6 Validation Rules

#### 4.2.6.1 Business Rules at Each Step

| ID | Step | Rule | Violation effect | Evidence |
|---|---|---|---|---|
| BR-01 | S3 | Unset `PORT` resolves to 3000 | — (default branch) | `server.js:18-20` |
| BR-02 | S5 | After trimming, the value must match `/^\d+$/` | Reject: one stderr line, exit 1 | `server.js:29-35` |
| BR-03 | S6 | The integer must lie within 1024–65535 inclusive | Reject: same branch | `server.js:37-40` |
| BR-04 | S4 | Control characters are escaped as `\uXXXX` in the rejection message | Equivalently rejected; message stays one line | `server.js:23-26` |
| BR-05 | S6 | A set-but-empty `PORT` is rejected, never defaulted | Reject: `Invalid PORT value "".` | `server.js:33`; `README.md:214` |
| BR-06 | S9 | The `'error'` listener must exist before `listen` | Otherwise an uncaught exception instead of a clean exit 1 | `server.js:170-172` |
| BR-07 | S10 | Bind `HOST` `127.0.0.1` only; not configurable | No other interface is reachable | `server.js:6,174` |
| BR-08 | R6 | Method **and** parsed pathname must both equal the route entry | `404` | `server.js:67` |
| BR-09 | R5 | The query string never participates in matching | `/hello?x=1` → `200` | `server.js:74-77` |
| BR-10 | R6 | Case and trailing slash are significant; no normalisation | `/Hello`, `/hello/` → `404` | `README.md:85-91` |
| BR-11 | R8 | Every response leaves through `sendText`; status, `Content-Type` and `Content-Length` are set together | A second write path would break framing | `server.js:49-56` |
| BR-12 | R8 | `Content-Length` is derived from `Buffer.byteLength`, never hand-counted | Byte-exact framing for any body | `server.js:54` |
| BR-13 | E7c | The `500` body carries no error detail | Internals never reach the client | `server.js:99` |
| BR-14 | T4 | Shutdown prints exactly once per process | Repeat `SIGINT` absorbed by the latch | `server.js:137-141` |
| BR-15 | T9 | A completed shutdown never overwrites an earlier nonzero exit code | Failure status survives | `server.js:117-123` |
| BR-16 | P-3 | Every parser-accepted request receives a response | No request is left hanging | `server.js:84` |

#### 4.2.6.2 Data Validation Requirements

The only validated input in the entire system is the `PORT` environment variable, and it is validated twice in sequence: a lexical check (`/^\d+$/` after trim) then a semantic check (integer, 1024–65535). The lexical check must precede `Number()` because `Number('')` is `0` and `Number('3e3')` is `3000`; the source comment states this explicitly (`server.js:31-32`).

Client-supplied request data is not validated by the application at all, by design:

| Data | Treatment | Evidence |
|---|---|---|
| Request method and target | Anything Node's parser accepts reaches the handler; the target is parsed by the WHATWG `URL` constructor, whose throw is the only application-visible parse failure | `server.js:76` |
| Query string | Never read, never validated, preserved verbatim in the log line | `server.js:46,76` |
| Headers | Never read by the application; Node enforces a 16 KB header block limit with `431` | `README.md:129`; observed live |
| Request body | Never read, buffered or validated; a body on `GET /hello` does not change the outcome | observed live; `server.js` has no `req.on('data')` |
| Cookies, authentication headers | Never read | absent from `server.js` |

#### 4.2.6.3 Authorization Checkpoints

None exist. There is no authentication, session, token, API key, role, permission or IP allow-list in `server.js`, in `package.json` (no dependency could supply one) or in any other repository file; `README.md:16` states "no database, no authentication and no external services". Every request that reaches the handler is treated identically regardless of caller identity, source address or headers, and the `404` for an unknown route is the only access-like decision in the flow.

The single access restriction is network-level rather than an authorization checkpoint: `HOST` is fixed to `127.0.0.1` (`server.js:6,174`), so the listener is unreachable from any other host. A flowchart should draw that as a boundary on the client lane — "loopback only" — not as an authorization diamond.

#### 4.2.6.4 Regulatory and Compliance Checks

No regulatory or compliance control is implemented: the system stores no personal data, writes no files, has no audit log beyond stdout, calls no third-party processor, and performs no encryption, retention or deletion. The one data-handling fact worth recording is that the per-request log line reproduces the request target verbatim, query string included (`server.js:46`), so any sensitive value a client places in a query string would be written to the operator's console. No application-side escaping is applied to that value; malformed request lines are rejected by Node's parser before the handler (`400`), which was observed for an invalid method token.

Absent controls, stated so that no diagram implies otherwise: no encryption in transit (plaintext HTTP), no encryption at rest (nothing is stored), no consent, retention or erasure mechanism, no access audit trail, and no data-residency consideration.


## 4.3 Technical Implementation

The workflows in 4.1 are implemented by thirteen functions and three module-scoped variables. This sub-section specifies the state those variables carry, where (if anywhere) it is persisted, and how the process behaves when a step fails.

### 4.3.1 State Management

#### 4.3.1.1 State Variables and Transitions

The entire mutable state of a running server is three variables declared at `server.js:13-15`, plus the process exit code. Everything else in the file is a frozen constant or a pure function.

| Variable | Initial | Written | Value afterwards | Reset |
|---|---|---|---|---|
| `server` | `undefined` | `server.js:168` (`http.createServer`) | The single `http.Server` instance | Never |
| `port` | `undefined` | `server.js:167` | The resolved integer port, reused verbatim in the readiness and bind-failure messages | Never |
| `shuttingDown` | `false` | `server.js:142` | `true` | Never — a one-way latch, which is what absorbs a second `SIGINT` |
| `process.exitCode` | `undefined` | `server.js:163` (invalid `PORT`), `server.js:114` (bind failure), `server.js:121` (clean shutdown) | `1` or `0` | `0` is refused when a nonzero code already exists (DP-14) |

Two immutability devices protect the flow from mid-run change: the configuration constants (`DEFAULT_PORT`, `MIN_PORT`, `MAX_PORT`, `HOST`, `SHUTDOWN_GRACE_MS`) are `const` bindings at `server.js:3-7`, and the route table and each route entry are passed through `Object.freeze` at `server.js:9-11`, so routing data cannot be mutated while requests are in flight. There is no per-request state at all: no request identifier, no counter, no map, no timer associated with an in-flight exchange. The `ServerResponse` object's own `writableEnded` and `headersSent` flags are the only per-exchange state, and they are read — not written — by the application (`server.js:50`, `server.js:88`, `server.js:94`).

State transitions form a small, acyclic graph with two entry failures and one exit. The states are: `Uninitialised` (module evaluating), `Rejected` (`PORT` invalid, no socket created), `Binding` (`listen` called, outcome pending), `BindFailed` (`'error'` event), `Listening` (readiness line printed), `ShuttingDown` (`SIGINT` latched), and `Exited`. `Listening` is the only state in which request workflows run, and `ShuttingDown` admits no new connections because `close()` has already been called — behaviour confirmed live: a connection attempted after shutdown was refused while a request already in flight completed with `200`. The diagram for this machine is 4.4.5.1.

#### 4.3.1.2 Data Persistence Points

The system has no persistence layer: no `fs`, database driver, object store or cache client appears in any repository file, and the only import is Node's `http` module (`server.js:1`). Three artefacts survive the process, and none of them is application data:

| Persisted artefact | Where it lives | Written by | Survives process exit |
|---|---|---|---|
| Console lines | The operator's terminal, or a pipe/redirect it chose | Six print sites (`server.js:46,86,104,113,141,162`) | Only if the operator redirected them |
| Exit status | The parent shell or supervisor | `process.exitCode` (`server.js:114,121,163`) | Yes |
| Bound socket | Kernel port table | `server.listen` (`server.js:174`) | No — released at exit, confirmed by immediate rebind after shutdown |

Two consequences matter for a flowchart. First, no step needs a commit or rollback against a store, so no diagram carries a persistence node. Second, the request log line is written **before** routing and before the response (`server.js:71`), so a log line can exist for an exchange that never produced a response — the log is an observation of arrival, not a record of completion.

#### 4.3.1.3 Caching Requirements

No cache exists at any layer: no memoisation, no response cache, no DNS cache, no template or configuration cache, and no HTTP caching header (`Cache-Control`, `ETag`, `Last-Modified`) is emitted — the application sets only status, `Content-Type` and `Content-Length` (`server.js:54`). The `ROUTES` lookup at `server.js:67` is a linear scan of a one-entry array, which is a table read rather than a cache.

What can look like caching is Node's keep-alive connection reuse: a client socket is retained after a response so the next request need not re-connect, advertised as `Keep-Alive: timeout=5` in every response. That is transport-level, owned by the runtime, invisible to the application, and discarded at shutdown (`closeIdleConnections` at `server.js:147-149`). No diagram should label it a cache.

#### 4.3.1.4 Transaction Boundaries

| Boundary | Extent | Atomicity | Evidence |
|---|---|---|---|
| Response construction | One `sendText` call: `writeHead` then `end`, synchronously | Complete or not started — the guard at `server.js:50-52` prevents a second write, so a response cannot be framed twice | `server.js:49-56` |
| Aborted exception | A throw after headers were sent is not repairable, so the socket is destroyed rather than left half-written | The exchange is abandoned as a unit | `server.js:92-97` |
| Request handling | From `'request'` entry to response end, in one event-loop turn | No other request interleaves, because the handler is synchronous | `server.js:70-101` |
| Startup | `listen` is the commit point: nothing is observable before it, and a bind failure leaves no socket behind | All-or-nothing | `server.js:174`, `server.js:107-115` |
| Shutdown | `server.close` stops admission; the 1000 ms grace window is the deadline for accepted exchanges | Exchanges already in flight commit; anything still open is dropped together | `server.js:143-155` |

There is no distributed or multi-resource transaction, and no compensating action exists anywhere in the file — the only rollback-like behaviour is `res.destroy()`.

### 4.3.2 Error Handling

#### 4.3.2.1 Retry Mechanisms

The application never retries. There is no loop, backoff, attempt counter or re-dispatch anywhere in `server.js`, and no dependency that could supply one.

| Failure | Retried by the application? | Who retries | Mechanism |
|---|---|---|---|
| Invalid `PORT` | No | Operator | Correct the value and relaunch |
| Port in use | No | Operator | Free the port or choose another `PORT` |
| Malformed request (`400`/`431`) | No | Client | Resend a well-formed request |
| Unparsable target (`500`) | No | Client | Correct the target; the server continues serving |
| Throw after headers sent | No | Client | Retry on a fresh connection |
| `SIGINT` repeated | No | — | Absorbed by the latch (`server.js:137-139`) |

Non-retry is a deliberate design property: a bind retry would mask port contention that the operator must resolve, and a retry inside a request handler could produce a second response for one request, which the funnel guard exists to prevent.

#### 4.3.2.2 Fallback Processes

| Fallback | Trigger | Result | Evidence |
|---|---|---|---|
| Default port | `PORT` unset | Listens on 3000 | `server.js:18-20` |
| Catch-all route | No table match | `404` `Not Found` (9 bytes) | `server.js:84`, `server.js:62-64` |
| Generic bind message | Any bind error that is not `EADDRINUSE` | `Failed to start server: <message>` | `server.js:111` |
| Generic failure response | Throw with no bytes yet sent | `500` `Internal Server Error` (21 bytes), no detail | `server.js:99` |
| Forced socket release | Grace timer expiry | `closeAllConnections()` when available | `server.js:125-132` |
| Silent duplicate-signal absorption | Second `SIGINT` | No output, no second `close()` | `server.js:137-139` |

Note the asymmetry between the first two rows: an absent `PORT` falls back silently, while a set-but-empty `PORT` is rejected (`server.js:33`; `README.md:214`) — a default is applied only to an unset variable, never to a malformed one.

#### 4.3.2.3 Error Notification Flows

| Channel | Message | Trigger | Consumer contract |
|---|---|---|---|
| stderr | `Invalid PORT value "<value>". PORT must be an integer between 1024 and 65535.` | `PORT` rejected | Prefix `Invalid PORT value ` is stable; the quoted value may contain `\uXXXX` escapes |
| stderr | `Failed to start server: port <PORT> is already in use (EADDRINUSE).` | Bind contention | Names the port; accompanied by exit 1 |
| stderr | `Failed to start server: <message>` | Any other bind error | Same prefix, no port named |
| stderr | `Request handling failed: <message>` | Throw inside dispatch | Message only, no stack frame; body of the `500` carries none of it |
| stdout | `Server listening on port <PORT>` | Successful bind | Readiness signal |
| stdout | `<ISO-8601> <METHOD> <target>` | Every handled request | Target is the remainder of the line |
| stdout | `Server shutting down` | First `SIGINT` | Last stdout line in a clean run |
| Exit status | `0` / `1` / `143` | Clean shutdown / configuration or bind failure / untrapped `SIGTERM` | Machine-readable terminal signal |

Delivery order is guaranteed within the flow because the log line precedes the response (`server.js:71`) and the shutdown line precedes `close()` (`server.js:141-143`). The process never calls `process.exit()`: it sets `process.exitCode` and lets the event loop drain, because a `process.exit()` implementation delivered 65,536 of 300,001 piped bytes before the process left (project guide line 180, divergence D3). No notification leaves the host — there is no metrics endpoint, syslog sink, webhook or alerting integration.

#### 4.3.2.4 Recovery Procedures

| Observed state | Recovery procedure | Verification signal |
|---|---|---|
| Exit 1 after an invalid `PORT` | Correct the value, relaunch | `Server listening on port <PORT>` on stdout |
| Exit 1 after `EADDRINUSE` | Stop the holding process or relaunch with another `PORT` | Readiness line naming the new port |
| `500` on a single request | Read the `Request handling failed:` line; server needs no action | Next request answered normally |
| `400`/`431` from Node | Client fixes the request line or header block; no application trace exists to inspect | Request appears in the log once accepted |
| No readiness line and no stderr line | Process is still starting; poll stdout for the readiness line rather than probing the socket | Readiness line |
| Shutdown not completing | Wait for the 1000 ms bound; the grace timer force-closes remaining sockets | Exit 0 within about one second |
| Exit 143 | `SIGTERM` is untrapped by design; use `SIGINT` for a clean stop | `Server shutting down` line and exit 0 |

Recovery is uniformly operator- or client-driven, and every procedure is verifiable from a single console line or exit status — which is what makes the README's documented sequences usable as an acceptance script (`README.md:57-111`).


## 4.4 Required Diagrams

The fifteen diagrams below are the flowchart deliverables for this section. Node labels carry the step identifiers from 4.1 and the decision-point identifiers from 4.1.1.7, so a reader can move between a diagram and its step table without translation. Swim lanes follow the five-lane boundary model in 4.2.3.

### 4.4.1 High-Level System Workflow

The diagram shows one start path, one serving loop and one stop path, with the parser and framing that belong to Node.js drawn in their own lane. Every request the client issues enters the application through a single node — the `'request'` event — and every response leaves through a single node — `sendText`.

```mermaid
flowchart TD
    subgraph OperatorLane["Operator lane"]
        O1["Set PORT (optional)"]
        O2["node server.js / npm start / node ."]
        O3["CTRL+C or kill -INT"]
        O4["Read console lines and exit status"]
    end
    subgraph ClientLane["HTTP client lane, loopback only"]
        C1["Open TCP to 127.0.0.1:PORT"]
        C2["Read status, Content-Type, Content-Length, body"]
    end
    subgraph AppLane["Application lane: server.js"]
        A1{"DP-01: PORT set?"}
        A2["S4-S6: trim, digits-only, range 1024 to 65535"]
        A3{"DP-02 and DP-03: valid?"}
        A4["S7: stderr invalid PORT value, exit 1"]
        A5["S3: port := 3000"]
        A6["S8: http.createServer(handleRequest)"]
        A7["S9: attach error and SIGINT listeners"]
        A8["S10: listen on port, host 127.0.0.1"]
        A9["S11a: stdout 'Server listening on port N'"]
        A10["R3-R5: write log line, parse URL"]
        A11{"DP-07: route matched?"}
        A12["R7-R8: 200 Hello world, 11 bytes"]
        A13["M5-M6: 404 Not Found, 9 bytes"]
        A14["T4-T9: print shutdown line, close, grace timer, exit 0"]
        A15["S11b: stderr failed to start server, exit 1"]
    end
    subgraph RuntimeLane["Node.js runtime lane"]
        N1["Parse request line and headers; 400 or 431 on malformed input"]
        N2["Emit listening, request, error and close events"]
        N3["Append Date, Connection, Keep-Alive headers"]
        N4["Release socket, report exit status to the shell"]
    end
    O1 --> O2
    O2 --> A1
    A1 -->|"no"| A5
    A1 -->|"yes"| A2
    A2 --> A3
    A3 -->|"no"| A4
    A3 -->|"yes"| A6
    A5 --> A6
    A6 --> A7
    A7 --> A8
    A8 -->|"listening event"| A9
    A8 -->|"error event"| A15
    A9 --> N2
    C1 --> N1
    N1 --> N2
    N2 --> A10
    A10 --> A11
    A11 -->|"yes"| A12
    A11 -->|"no"| A13
    A12 --> N3
    A13 --> N3
    N3 --> C2
    O3 --> A14
    A14 --> N4
    N4 --> O4
    A4 --> O4
    A15 --> O4
```

### 4.4.2 Detailed Process Flows per Core Feature

#### 4.4.2.1 Startup and Port Validation (P-1, F-006 to F-010)

The flow takes two independent rejections — an invalid `PORT` before any socket exists, and a bind failure after the server object exists — and terminates both with exit status 1 and an empty stdout, so a launcher can distinguish "never listened" from "listening" by the presence of the readiness line alone.

```mermaid
flowchart TD
    S1["S1: module load, start() at line 177"] --> S2{"S3 DP-01: PORT undefined?"}
    S2 -->|"yes"| S3["S3: port := DEFAULT_PORT 3000"]
    S2 -->|"no"| S4["S4: escape control characters for reporting"]
    S4 --> S5["S5: trimmed := rawValue.trim()"]
    S5 --> S6{"DP-02: digits-only test"}
    S6 -->|"no"| X1["S7: stderr Invalid PORT value, quoted verbatim"]
    S6 -->|"yes"| S7["S6: candidate := Number(trimmed)"]
    S7 --> S8{"DP-03: integer within 1024 to 65535?"}
    S8 -->|"no"| X1
    S8 -->|"yes"| S9["S8: port := candidate, createServer(handleRequest)"]
    S3 --> S9
    S9 --> S10["S9: server.on error, process.on SIGINT"]
    S10 --> S11["S10: listen on port, host 127.0.0.1, onListening"]
    S11 --> S12{"DP-04: bind outcome"}
    S12 -->|"listening"| S13["S11a: stdout Server listening on port N"]
    S12 -->|"error"| S14{"DP-05: error.code is EADDRINUSE?"}
    S14 -->|"yes"| S15["stderr: port N already in use"]
    S14 -->|"no"| S16["stderr: failed to start server with message"]
    S15 --> S17["process.exitCode := 1"]
    S16 --> S17
    X1 --> S17
    S17 --> S18(["Exit 1: no listener, empty stdout"])
    S13 --> S19(["Ready: accepting loopback connections"])
```

Timing none of these paths defines: startup latency has no stated SLA, and the readiness line — not a socket probe — is the observable that proves the bind committed (`server.js:103-105`).

#### 4.4.2.2 Route Dispatch and Matching (P-2, P-3, F-001 to F-003)

Dispatch is one table lookup on values derived from the parsed target. The search is exhaustive over the `ROUTES` table (`server.js:9-11`) and the miss branch is a normal response rather than an error.

```mermaid
flowchart TD
    R1["R3: request event, handleRequest(req, res)"] --> R2["R4: logRequest writes ISO timestamp, method, raw url"]
    R2 --> R3["R5: new URL(req.url, base)"]
    R3 --> R4["R5: pathname := url.pathname, query string dropped"]
    R4 --> R5["R6: ROUTES.find with method and path equality"]
    R5 --> R6{"DP-07: route found?"}
    R6 -->|"yes"| R7["R7: route.handler, handleHello"]
    R6 -->|"no"| R8["M5: handleNotFound"]
    R7 --> R9["R8: sendText 200, text-plain, length 11, Hello world"]
    R8 --> R10["M6: sendText 404, text-plain, length 9, Not Found"]
    R9 --> R11["R9: Node appends Date, Connection, Keep-Alive"]
    R10 --> R11
    R11 --> R12["R10: socket returns to keep-alive pool, no application state"]
    R12 --> R13(["Exchange complete"])
```

| Request | Result | Why |
|---|---|---|
| `GET /hello` | `200`, 11 bytes | Method and pathname both equal the route entry |
| `GET /hello?x=1` | `200`, 11 bytes | Query string is parsed away before comparison |
| `GET http://127.0.0.1:PORT/hello` | `200`, 11 bytes | Absolute-form target reduced to its pathname |
| `GET /hello/`, `GET /Hello` | `404`, 9 bytes | Case and trailing slash are significant, no normalisation |
| `POST /hello`, `OPTIONS *` | `404`, 9 bytes | Method must match exactly as well |
| `HEAD /hello` | `404`, headers only | Same miss; Node suppresses the body |

#### 4.4.2.3 Response Framing Funnel (F-004)

All three response codes pass through one function, so the guard in this flow is the only thing standing between the system and a double-framed response.

```mermaid
flowchart TD
    F0["Callers: handleHello, handleNotFound, catch block"] --> F1["sendText(res, statusCode, body)"]
    F1 --> F2{"DP-09: writableEnded or headersSent?"}
    F2 -->|"yes"| F3(["Return: no bytes written"])
    F2 -->|"no"| F4["res.writeHead with status, text-plain, Content-Length from Buffer.byteLength"]
    F4 --> F5["res.end(body)"]
    F5 --> F6(["Single response committed to the socket"])
```

| Response | Status | `Content-Length` | Body |
|---|---|---|---|
| Matched route | `200` | 11 | `Hello world` |
| No route matched | `404` | 9 | `Not Found` |
| Handler threw, nothing sent | `500` | 21 | `Internal Server Error` |

#### 4.4.2.4 Handler-Exception Containment (P-4, F-005)

The catch distinguishes three response states in a fixed order. Only the third produces a status line; the other two exist so that a response already in progress is never written twice or left open.

```mermaid
flowchart TD
    E1["E5: throw inside the try block, URL parsing or dispatch"] --> E2["E6: stderr Request handling failed with message only"]
    E2 --> E3{"DP-09: res.writableEnded?"}
    E3 -->|"yes"| E4(["Return: response already complete"])
    E3 -->|"no"| E5{"DP-10: res.headersSent?"}
    E5 -->|"yes"| E6["E7b: res.destroy, begun exchange torn down"]
    E5 -->|"no"| E7["E7c: sendText 500 Internal Server Error, 21 bytes"]
    E6 --> E8(["E8: process keeps serving"])
    E7 --> E8
    E4 --> E8
```

Both handlers are synchronous and total, so E7b and the E3 branch are unreachable from any contracted request; the project guide records them as exercised only with injected throws (guide line 123).

#### 4.4.2.5 Graceful Shutdown (P-5, F-011, F-012)

Shutdown has two racing completions — the `'close'` event and the 1000 ms grace timer — and both converge on the same exit-status finalisation.

```mermaid
flowchart TD
    T0["T1: SIGINT from CTRL+C or kill -INT"] --> T1["T2: onSigint()"]
    T1 --> T2{"DP-11: shuttingDown already true?"}
    T2 -->|"yes"| T3(["Return: signal absorbed, nothing printed"])
    T2 -->|"no"| T4["T4: stdout Server shutting down"]
    T4 --> T5["T5: shuttingDown := true"]
    T5 --> T6["T6: server.close with onShutdownComplete"]
    T6 --> T7{"DP-12: closeIdleConnections available?"}
    T7 -->|"yes"| T8["T7: server.closeIdleConnections()"]
    T7 -->|"no"| T9["T7: skip, runtime older than Node 18.2.0"]
    T8 --> T10["T8: setTimeout 1000 ms, timer.unref()"]
    T9 --> T10
    T10 --> T11["T9a: close event fires when all connections end"]
    T10 --> T16{"grace timer expires first?"}
    T16 -->|"yes"| T17{"DP-13: closeAllConnections available?"}
    T17 -->|"yes"| T18["onShutdownGraceExpired: closeAllConnections()"]
    T17 -->|"no"| T19["skip: remaining sockets end with the runtime"]
    T18 --> T11
    T19 --> T11
    T11 --> T12{"DP-14: process.exitCode already set?"}
    T12 -->|"no"| T13["exitCode := 0"]
    T12 -->|"yes"| T14["preserve the earlier nonzero code"]
    T13 --> T15(["Process exits, port released"])
    T14 --> T15
```

Observed durations for this flow: 5 ms with idle sockets only, 1011 ms with a client that sent a partial request head (guide records 6–8 ms and ~1,030 ms), a request in flight completing `200`, a post-`close()` connection refused, and one shutdown line for two consecutive signals.

#### 4.4.2.6 Per-Request Logging (F-013)

The log line is emitted before routing, so it records arrival rather than outcome — the property that makes the log usable for confirming that a request reached the application at all.

```mermaid
flowchart LR
    L1["Request reaches handleRequest"] --> L2["logRequest(req)"]
    L2 --> L3["new Date().toISOString()"]
    L2 --> L4["req.method"]
    L2 --> L5["req.url verbatim: query string and absolute form preserved"]
    L3 --> L6["stdout line: timestamp, method, target"]
    L4 --> L6
    L5 --> L6
    L6 --> L7["Exactly one line per handled request"]
    L8["Request rejected by Node parser"] --> L9["400 or 431, no log line, no handler entry"]
```

### 4.4.3 Error Handling Flowcharts

#### 4.4.3.1 Request-Time Failure Decision Tree

This diagram is the union of P-2, P-3 and P-4: every request that reaches a loopback socket terminates in one of five states, three of them responses and two of them connections that carry no application response at all.

```mermaid
flowchart TD
    X1["Client request on a loopback socket"] --> X2{"DP-06: request line and headers parse?"}
    X2 -->|"no"| X3["Node answers 400 or 431: no handler entry, no log line"]
    X2 -->|"yes"| X4["handleRequest: log line written first"]
    X4 --> X5{"new URL throws?"}
    X5 -->|"yes"| X6["catch: stderr Request handling failed"]
    X5 -->|"no"| X7{"DP-07: route matched?"}
    X7 -->|"yes"| X8["sendText 200 Hello world, 11 bytes"]
    X7 -->|"no"| X9["sendText 404 Not Found, 9 bytes"]
    X6 --> X10{"DP-09 and DP-10: response state?"}
    X10 -->|"already ended"| X11(["Return: no bytes written"])
    X10 -->|"headers sent"| X12(["res.destroy: socket closed"])
    X10 -->|"untouched"| X13["sendText 500 Internal Server Error, 21 bytes"]
    X8 --> X14(["Process keeps serving, connection reusable"])
    X9 --> X14
    X11 --> X14
    X13 --> X14
    X12 --> X15(["Process keeps serving, connection gone"])
    X3 --> X14
```

#### 4.4.3.2 Startup Failure and Exit-Status Resolution

Three failure sources converge on exit status 1, and the clean-shutdown path writes 0 only when nothing has written a status before it.

```mermaid
flowchart TD
    Y1["start()"] --> Y2{"PORT validation outcome"}
    Y2 -->|"error"| Y3["stderr Invalid PORT value, port, range"]
    Y2 -->|"port resolved"| Y4["listen on 127.0.0.1"]
    Y3 --> Y5["process.exitCode := 1"]
    Y4 --> Y6{"bind outcome"}
    Y6 -->|"error"| Y7{"DP-05: EADDRINUSE?"}
    Y7 -->|"yes"| Y8["stderr: port N already in use"]
    Y7 -->|"no"| Y9["stderr: failed to start server, message"]
    Y8 --> Y5
    Y9 --> Y5
    Y5 --> Y10(["Exit 1 after stdout and stderr drain"])
    Y6 -->|"listening"| Y11["stdout readiness line, exitCode left undefined"]
    Y11 --> Y12(["Serving"])
    Y12 --> Y13["SIGINT: onShutdownComplete"]
    Y13 --> Y14{"DP-14: exitCode already set?"}
    Y14 -->|"no"| Y15(["Exit 0"])
    Y14 -->|"yes"| Y16(["Exit with the earlier code"])
```

#### 4.4.3.3 Parser-Level Rejections and the Application Boundary

Two failure classes never enter the application, and drawing them separately is the only way a flowchart stays honest about what the code does and does not handle.

```mermaid
flowchart TD
    Z1["Bytes arrive on the socket"] --> Z2{"Node HTTP parser accepts them?"}
    Z2 -->|"malformed request line or method token"| Z3["HTTP/1.1 400 Bad Request"]
    Z2 -->|"header block over 16 KB"| Z4["HTTP/1.1 431 Request Header Fields Too Large"]
    Z2 -->|"accepted"| Z5["request event: application boundary crossed"]
    Z3 --> Z6(["No log line, no stderr, process unchanged"])
    Z4 --> Z6
    Z5 --> Z7(["Application workflows P-2, P-3, P-4 begin"])
```

Both branches were reproduced live: a `BOGUS /x HTTP/1.1` request line produced `400`, and a 17 KB header block produced `431`, while the server log gained no line and stderr stayed empty.

### 4.4.4 Integration Sequence Diagrams

#### 4.4.4.1 Successful Request and Response Exchange

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operator
    participant Cl as HTTP client
    participant Nd as Node.js runtime
    participant App as server.js
    Op->>Nd: node server.js
    Nd->>App: module load, start()
    App->>Nd: http.createServer(handleRequest)
    App->>Nd: server.listen(port, 127.0.0.1)
    Nd-->>App: listening event
    App->>Op: stdout Server listening on port N
    Cl->>Nd: TCP connect to 127.0.0.1:PORT
    Cl->>Nd: GET /hello HTTP/1.1
    Nd->>App: request event
    App->>Op: stdout ISO timestamp, GET, /hello
    App->>App: new URL, pathname /hello
    App->>App: matchRoute returns the hello route
    App->>Nd: writeHead 200, text-plain, length 11
    App->>Nd: end with Hello world
    Nd-->>Cl: 200 OK plus Date, Connection, Keep-Alive
    Note over Nd,Cl: socket held for reuse, Keep-Alive timeout 5 seconds
```

#### 4.4.4.2 Failure Exchange and Continued Service

```mermaid
sequenceDiagram
    autonumber
    participant Cl as HTTP client
    participant Nd as Node.js runtime
    participant App as server.js
    participant Op as Operator terminal
    Cl->>Nd: request whose target cannot be parsed
    Nd->>App: request event
    App->>Op: stdout log line with raw target
    App->>App: new URL throws Invalid URL
    App->>Op: stderr Request handling failed Invalid URL
    App->>Nd: writeHead 500, length 21
    App->>Nd: end with Internal Server Error
    Nd-->>Cl: 500 with no diagnostic detail
    Cl->>Nd: GET /hello on the same process
    Nd->>App: request event
    App->>Nd: 200 with Hello world
    Nd-->>Cl: 200 OK
```

#### 4.4.4.3 Startup and Shutdown Signal Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operator
    participant Nd as Node.js runtime
    participant App as server.js
    participant OS as Operating system
    Op->>Nd: launch process with PORT
    Nd->>App: start()
    App->>App: resolvePort
    alt PORT rejected
        App->>Op: stderr Invalid PORT value
        App->>Nd: process.exitCode set to 1
        Nd->>OS: exit 1
    else PORT valid
        App->>Nd: listen on 127.0.0.1:PORT
        alt bind succeeded
            Nd-->>App: listening event
            App->>Op: stdout Server listening on port N
        else bind failed
            Nd-->>App: error event, EADDRINUSE
            App->>Op: stderr failed to start server
            App->>Nd: process.exitCode set to 1
            Nd->>OS: exit 1
        end
    end
    Op->>OS: CTRL+C or kill -INT
    OS->>Nd: SIGINT
    Nd->>App: onSigint
    App->>Op: stdout Server shutting down
    App->>Nd: server.close and closeIdleConnections
    App->>App: unref'd 1000 ms grace timer
    Nd-->>App: close event when connections end
    App->>Nd: exitCode set to 0
    Nd->>OS: exit 0
```

### 4.4.5 State Transition Diagrams

#### 4.4.5.1 Process Lifecycle States

Seven states, two of them failures, and no transition back into `Listening` once `ShuttingDown` begins.

```mermaid
stateDiagram-v2
    [*] --> Uninitialised
    Uninitialised --> Rejected: S7 PORT rejected
    Uninitialised --> Binding: S8 to S10 createServer and listen
    Binding --> BindFailed: DP-04 error event
    Binding --> Listening: DP-04 listening event and readiness line
    Listening --> Listening: request served as P-2, P-3 or P-4
    Listening --> ShuttingDown: SIGINT, latch set at DP-11
    ShuttingDown --> ShuttingDown: repeat SIGINT absorbed
    ShuttingDown --> Exited: close event, exitCode 0 at DP-14
    ShuttingDown --> Exited: grace timer then closeAllConnections
    BindFailed --> Exited: exitCode 1
    Rejected --> Exited: exitCode 1
    Listening --> Exited: SIGTERM untrapped, status 143
    Exited --> [*]
```

| State | Observable proof | Transitions out |
|---|---|---|
| `Uninitialised` | Process started, no output yet | `Rejected`, `Binding` |
| `Rejected` | One stderr line, empty stdout, exit 1 | `Exited` |
| `Binding` | No output; `listen` called | `Listening`, `BindFailed` |
| `BindFailed` | One stderr line, empty stdout, exit 1 | `Exited` |
| `Listening` | Readiness line on stdout | `Listening`, `ShuttingDown`, `Exited` via `SIGTERM` |
| `ShuttingDown` | Shutdown line on stdout, connections draining | `ShuttingDown`, `Exited` |
| `Exited` | Exit status 0, 1 or 143 | None |

#### 4.4.5.2 Response Object States per Request

The application observes three states of `ServerResponse` and enforces the transitions through two guards. `NoWrite` and `Destroyed` are unreachable from contracted requests today, which is why the guard states are drawn as separate terminals.

```mermaid
stateDiagram-v2
    [*] --> NotStarted: request event
    NotStarted --> HeadersSent: writeHead sets status and headers
    HeadersSent --> Ended: end delivers the body
    NotStarted --> NoWrite: guard finds the response already written
    HeadersSent --> Destroyed: catch sees headersSent and destroys the socket
    NoWrite --> [*]
    Ended --> [*]
    Destroyed --> [*]
```

| State | Flag observable to the application | Next state in a normal exchange |
|---|---|---|
| `NotStarted` | `headersSent` false, `writableEnded` false | `HeadersSent` |
| `HeadersSent` | `headersSent` true, `writableEnded` false | `Ended` |
| `Ended` | `writableEnded` true | Terminal; further writes skipped by the guard |
| `NoWrite` | Response already written when `sendText` is called | Terminal |
| `Destroyed` | Socket torn down after a begun response threw | Terminal |


## 4.5 References

Every claim in this section rests on the repository files below, on live observation of the unmodified process on Node.js v22.23.5, or on the project guide's recorded measurements. No web source was consulted for this section.

**Source files**

- `server.js` — the entire system. Establishes the constants and frozen route table (lines 3–11), module state (13–15), `resolvePort` validation order and control-character escaping (17–43), the `logRequest` line format (45–47), the `sendText` funnel and its guard (49–56), both handlers (58–64), `matchRoute` (66–68), the `handleRequest` dispatch and three-branch catch (70–101), `onListening` (103–105), `onServerError` with the `EADDRINUSE` branch (107–115), `onShutdownComplete` exit-code preservation (117–123), `onShutdownGraceExpired` (125–132), the latched `onSigint` sequence and unref'd grace timer (134–156), `start()` listener-before-`listen` ordering (158–175) and the module-load invocation (177). The comment at lines 145–146 records that `closeIdleConnections` arrived in Node 18.2.0 above the declared floor.
- `README.md` — the operator contract that the journeys in 4.1.1.1 reproduce: purpose and the absence of database, authentication and external services (16), execution and entry points (32–55), the verification command set and matching rules (57–111), the complete catalogue of printable lines (163–171), the 200/404/500 response blocks and the application-versus-Node header boundary (133–161), shutdown procedure and background-signal usage (173–198), and the `PORT` rules including the empty-value rejection (200–222).
- `package.json` — manifest facts that bound the startup and shutdown flows: `main` `server.js`, the single `start` script (6–8), and the declared engine floor `>=18.0.0` (9–11).
- `package-lock.json` — lockfileVersion 3 declaring the stale package name `hello_world` (lines 2, 8) while locking zero packages; it does not participate in any runtime flow.
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — recorded measurements and design rationale used in 4.2.5 and 4.3.2.3: latency median 0.000472 s and 100/100 concurrency (line 115), the unreachable begun-response branches (line 123), the `process.exit()` byte-loss measurement behind the exit-code design (line 180) and its narrative (line 188), the shutdown measurements of 6–8 ms and ~1,030 ms and the reason for the grace window (line 190), and the 21× latency headroom (line 258).

**Folders**

- `/` (repository root) — inventory confirming a flat nine-child project with no source directory, CI configuration, build output or dependency tree.
- `blitzy/` and `blitzy/documentation/` — contained only the generated project guide; no code, configuration or fixture used by any workflow.

**Live observations performed for this section**

- Runtime: Node.js v22.23.5, npm 11.21.3, curl 8.18.0.
- Startup and configuration: readiness line from the `listen` callback; `PORT` unset binds 3000; `abc`, `""` and `80` each exit 1 with empty stdout and one stderr line.
- Request handling: `GET /hello` → `200`/11 bytes (0.000929 s), `/invalid` → `404`, `POST /hello` → `404`, `/hello?x=1` → `200`, `/hello/` → `404`, `/Hello` → `404`, `HEAD /hello` → `404` headers only, unparsable target → `500`/21 bytes plus one `Request handling failed: Invalid URL` line with service continuing.
- Lifecycle: second instance on a held port exits 1 with the `EADDRINUSE` line; idle shutdown 5 ms; double `SIGINT` produces one shutdown line and exit 0; half-sent request head delays exit to 1011 ms; in-flight request completes `200` during shutdown; post-`close()` connection refused; `SIGTERM` exits 143.
- Parser boundary: `BOGUS /x HTTP/1.1` → `400`; 17 KB header block → `431`; neither produced a log line or stderr output.
- Concurrency: 100 parallel requests returned 100 × `200`.

**Related specification sections**

- 1.2 System Overview — component inventory and boundary set that 4.1.2.1 restates in workflow terms.
- 2.1 Feature Catalog — feature identifiers F-001 to F-016 referenced throughout 4.4.2, and the two verification gaps this section notes as unreachable branches.
- 4.2.3 and 4.4.1 — the lane model that every diagram in 4.4 follows.


# 5. System Architecture

## 5.1 High-Level Architecture

### 5.1.1 System Overview

**Architectural style.** The system is a single-process, single-file, dependency-free HTTP service built directly on Node.js's standard `http` module. Its internal structure is a flat module of thirteen functions, five constants and three module-scope bindings (`server.js:3-15`) rather than a layered or modular codebase: there is no framework, no router library, no middleware chain, no service layer and no persistence layer to compose. Three classical patterns carry the whole design — a **front controller** (`http.createServer(handleRequest)` at `server.js:168` is the only request entry point), **table-driven routing** (`ROUTES`, a frozen array of `{ method, path, handler }` records at `server.js:9-11`, resolved by `ROUTES.find` at `server.js:67`), and a **single response funnel** (`sendText` at `server.js:49-56` is the only `writeHead`/`end` site in the repository).

The execution model is Node's single-threaded event loop with non-blocking socket I/O, but every application-level code path is synchronous and total: `server.js` contains no `async`, `await`, `Promise` or `.then(` construct, and neither handler performs I/O. Each request therefore runs to completion inside one event-loop turn, and the only asynchronous machinery in the system is the one provided by Node itself — the socket accept/dispatch cycle, the `listening`, `error` and `close` events, and the single 1000 ms shutdown timer.

**Rationale.** The style follows the stated purpose rather than a deployment need. `README.md:1-2` identifies the repository as "test project for backprop integration. Do not touch!", `README.md:16` states "It is a tutorial, not a production template: it has no database, no authentication and no external services", and the manifest description and keyword set (`package.json:4,12`) frame it as a teaching artefact. A framework would insert a router, a middleware chain and a dependency tree between the reader and the socket; here `http.createServer(handleRequest)` sits two calls from `server.listen()` (`server.js:168-174`), so the entire request path is readable in one pass. The same choice makes the system reproducible: `package.json` declares no dependency block, so there is no install step, and the source file is the artefact that executes.

**Key architectural principles.**

- **One artefact, one module.** `server.js` is the whole runtime; `package.json` contributes only metadata, a `main`, a `start` script and an engine floor (`package.json:5-11`), with no `type` field, so the file is CommonJS executed as-is.
- **Front controller with no second entry.** Every request passes through `handleRequest` (`server.js:70-101`); no alternate route, listener or handler path exists.
- **Single response funnel.** All three response outcomes — 200, 404 and 500 — are written by `sendText` (`server.js:58-64,99`), so status, `Content-Type: text/plain` and a body-derived `Content-Length` are enforced in exactly one place (`server.js:54`).
- **Data over code for routing.** Adding an endpoint means appending a record to the frozen `ROUTES` table, not editing dispatch logic; `Object.freeze` is applied to both the array and its entry (`server.js:9-11`), so routes cannot be mutated at run time.
- **Fail fast, before side effects.** `PORT` is resolved and validated before `http.createServer` is reached (`server.js:159-168`), so an invalid configuration never opens a socket, and privileged ports are refused before any bind attempt is made.
- **Exit-status ownership.** The process assigns `process.exitCode` and lets the event loop drain (`server.js:114,121,163`); it never calls `process.exit()`, so buffered console output is never truncated, and a completed shutdown does not overwrite a failure status already recorded (`server.js:117-123`).
- **Per-request containment.** A throw during request handling is logged to stderr and answered with a constant, detail-free 500 while the process keeps serving (`server.js:85-100`).
- **No retained request state.** Module scope holds only the server handle, the resolved port and the shutdown latch (`server.js:13-15`); nothing derived from a request outlives it.
- **Capability detection over version branching.** Socket-release calls postdate the declared engine floor, so they are guarded with `typeof … === 'function'` rather than assumed (`server.js:129,147`).

**System boundaries and major interfaces.** The process touches its environment through seven surfaces and nothing else: three inbound (HTTP on loopback, the `PORT` variable, `SIGINT`) and four outbound (stdout, stderr, exit status, and the listener socket that carries responses). Static inspection confirms the absence of every other boundary: one `require('http')` (`server.js:1`), one `process.env` read (`server.js:159`), one listener (`server.js:174`), one signal registration (`server.js:173`), no filesystem module, no outbound HTTP client, and no credential of any kind.

| Boundary | Direction | Contract | Enforcement |
|---|---|---|---|
| HTTP/1.1 on `127.0.0.1:<PORT>` | Inbound | `GET /hello` → `200`, `text/plain`, 11-byte `Hello world`; anything else → `404`, 9-byte `Not Found`; unparsable target → `500`, 21 bytes | `HOST` constant (`server.js:6`) passed to the only `listen` call (`server.js:174`); dispatch at `server.js:66-101` |
| `PORT` environment variable | Inbound | Absent → 3000; otherwise digits-only integer in 1024–65535, trimmed | `resolvePort` (`server.js:17-43`), called once at `server.js:159` |
| `SIGINT` | Inbound | One clean shutdown, bounded at ~1 s, exit status 0 | `process.on('SIGINT', onSigint)` (`server.js:173`) |
| stdout | Outbound | Startup line, one per-request line, one shutdown line | `console.log` at `server.js:46,104,141` |
| stderr | Outbound | Invalid `PORT`, bind failure, request-handling failure — one line each | `console.error` at `server.js:86,113,162` |
| Exit status | Outbound | 0 on clean shutdown, 1 on configuration or bind failure | `process.exitCode` at `server.js:114,121,163` |
| Listening TCP socket | Outbound | HTTP/1.1 responses only, fixed-length framing | `sendText` (`server.js:49-56`) |

```mermaid
flowchart LR
    subgraph Host["Host machine — loopback only"]
        Proc["node server.js<br/>single process, single thread<br/>event loop + stdlib http"]
    end
    Client["HTTP client<br/>curl, harness, browser"] -->|"HTTP/1.1 request"| Proc
    Proc -->|"HTTP/1.1 response: text/plain"| Client
    Env["PORT environment variable"] --> Proc
    Sig["Operator CTRL+C — SIGINT"] --> Proc
    Proc -->|"stdout: startup, request, shutdown lines"| Console["Terminal or log capture"]
    Proc -->|"stderr: failure lines"| Console
    Proc -->|"exit status 0 or 1"| Shell["Invoking shell or supervisor"]
```

### 5.1.2 Core Components Table

All eight components are ranges of `server.js`; the file is the system. The names below are used consistently in [5.2 Component Details](#52-component-details) and match the component inventory in section 1.2.2.

| Component Name | Primary Responsibility | Key Dependencies & Integration Points | Critical Considerations |
|---|---|---|---|
| **Configuration constants and route table** (`server.js:3-11`) | Hold every fixed value the system has — `DEFAULT_PORT` 3000, `MIN_PORT` 1024, `MAX_PORT` 65535, `HOST` `127.0.0.1`, `SHUTDOWN_GRACE_MS` 1000 — plus the frozen single-entry `ROUTES` table binding `GET /hello` to `handleHello` | No dependencies. Read by the port resolver, the router and the shutdown path; the route table is the dispatch data the router consumes | Both the array and its entry are `Object.freeze`d, so routes are immutable at run time; the bind address is a constant, so exposure cannot be changed by configuration |
| **Port resolver** (`server.js:17-43`) | Turn `process.env.PORT` into a validated port number, or into one ready-to-print error message; default to 3000 when the variable is absent | Depends on the port constants; called only from the bootstrap (`server.js:159`); integrates with the process environment and stderr | The digits-only test must run before numeric conversion, because `Number('')` is 0 and `Number('3e3')` is 3000 (`server.js:31-35`); control characters are escaped so a rejected value still prints exactly one line (`server.js:22-26`) |
| **Bootstrap** (`server.js:158-177`) | Resolve configuration, create the server, attach listeners in the correct order, bind the socket, fail with status 1 when configuration or binding fails | Depends on the port resolver, `http.createServer`, and the lifecycle supervisor's callbacks; invoked at module load (`server.js:177`), so requiring the file starts listening | The `error` listener is attached *before* `listen()` (`server.js:172-174`), otherwise a bind failure surfaces as an uncaught exception; a rejected `PORT` returns before any server object exists (`server.js:161-165`) |
| **Router and dispatch** (`server.js:66-101`) | Log the request, parse the target, match method and parsed pathname against the route table, delegate to a handler or to the catch-all, and contain any failure | Depends on the request logger, the `URL` parser, the route table and the endpoint handlers; registered as the only `request` listener at `server.js:168` | Matching uses the parsed `pathname`, not `req.url` (`server.js:74-77`), so absolute-form targets resolve and query strings are ignored, while case and trailing slashes stay significant; request bodies are never read |
| **Response funnel** (`server.js:49-56`) | Write every response as status + `Content-Type: text/plain` + body-derived `Content-Length` + body, and refuse a second write to a response already begun or ended | Depends on `Buffer.byteLength`; called by both endpoint handlers and by the failure path — the only `writeHead`/`end` site in the repository | Framing is fixed-length, never chunked, so the header alone lets a client size the body; the guard on `writableEnded`/`headersSent` (`server.js:50-52`) is unreachable from contracted requests because both handlers are synchronous and total |
| **Endpoint handlers** (`server.js:58-64`) | Produce the two contracted outcomes: `handleHello` → `200` `Hello world`; `handleNotFound` → `404` `Not Found` | Depend only on the response funnel; `handleHello` is referenced from the route table, `handleNotFound` from the dispatch fallback (`server.js:84`) | Both are synchronous, total and I/O-free, which is what makes the 500 path and the guarded second write unreachable through HTTP; their bodies are fixed literals, so nothing from the request is reflected |
| **Request logger** (`server.js:45-47`) | Emit exactly one stdout line per handled request — ISO-8601 UTC timestamp with milliseconds, method, and the target exactly as sent | Depends on `Date` and `console.log`; called as the first statement of dispatch (`server.js:71`), outside the `try` block | Logging precedes routing, so 404s and failures are observable and a logged request is one the handler received; the target is verbatim and unescaped, which is an accepted low-severity exposure because the listener is loopback-only |
| **Lifecycle supervisor** (`server.js:103-156`) | Report readiness, classify bind failures, own the exit status across shutdown, absorb repeated signals, release idle sockets, and bound the exit with a grace timer | Depends on the server handle and process events; attached as the `listen` callback (`server.js:174`), the server `error` listener (`server.js:172`) and the `SIGINT` listener (`server.js:173`) | The `shuttingDown` latch makes a second CTRL+C a no-op (`server.js:137-139`); the grace timer is `unref()`'d so it cannot itself hold the process open (`server.js:154-155`); `close()` stops accepting but keeps open connections, so `closeIdleConnections`/`closeAllConnections` are what bound the exit |

### 5.1.3 Data Flow Description

**Startup flow.** The process begins executing `start()` at module load (`server.js:177`). `process.env.PORT` is read once (`server.js:159`) and passed to `resolvePort`, which returns either `{ port }` or `{ error }`. On error the message goes to stderr, `process.exitCode` becomes 1, and the function returns before any server object is created — the process then exits as the event loop drains. On success the server is created with `handleRequest` as its `request` listener, the `error` and `SIGINT` listeners are attached, and `listen(port, '127.0.0.1', onListening)` binds the socket. Readiness is signalled positively from the `listening` callback by the single line `Server listening on port <PORT>` (`server.js:103-105`), so a supervisor needs no socket probe.

**Request flow.** Node's parser accepts a request on the listener socket and invokes `handleRequest(req, res)`. The handler first writes one log line to stdout, before any routing decision (`server.js:71`). It then constructs `new URL(req.url, 'http://127.0.0.1')` to obtain a normalised `pathname` (`server.js:76`) and looks up `{ method, path }` in the frozen route table (`server.js:67`). A hit calls the bound handler; a miss calls `handleNotFound`. Either way the response leaves through `sendText`, which sets the status, `Content-Type: text/plain` and a `Content-Length` computed from the body's byte length, then ends the response (`server.js:54-55`). The ordering guarantee is that the operator's log line is written before the client's response (`README.md:121`). Request bodies are never consumed: `server.js` registers no `data` or `end` listener, so a request carrying a payload is answered without parsing it.

**Failure flow.** If URL parsing throws, the `catch` block logs `Request handling failed: <message>` to stderr, then answers `500` with the constant 21-byte body `Internal Server Error` (`server.js:85-100`). No exception text reaches the client. If the response had already begun, the begun exchange is torn down with `res.destroy()` instead of being completed with a contradictory status (`server.js:94-97`); if it had already ended, nothing is written. Requests that Node's parser rejects (bad method token, malformed request line, headers over the 16 KB default limit) are answered by Node with `400`/`431` and never reach the handler, so they produce no log line.

**Shutdown flow.** `SIGINT` sets the `shuttingDown` latch, prints `Server shutting down`, calls `server.close(onShutdownComplete)` so no new connection is accepted, then calls `closeIdleConnections()` where available to release keep-alive sockets that would otherwise hold the `close` event for `keepAliveTimeout` (`server.js:134-149`). An unref'd 1000 ms timer is armed; if it expires first, `onShutdownGraceExpired` calls `closeAllConnections()` to end whatever remains, which is what keeps a client that never completes a request head from holding the exit (`server.js:125-132`). When `close` fires, `process.exitCode` is set to 0 only if no earlier failure status was recorded (`server.js:117-123`).

**Integration patterns and protocols.** All application-level interaction is synchronous in-process function calls inside a single thread; the only event-driven seams are Node's `listening`, `error` and `close` events and the `SIGINT` signal. The external protocol is HTTP/1.1 with persistent connections — Node keeps connections alive between requests and adds the `Date`, `Connection: keep-alive` and `Keep-Alive` headers, which the application neither sets nor guarantees (`server.js:54`; `README.md:161`). There are no queues, no retries, no scheduled work, no message broker and no outbound call anywhere in the request path.

**Data transformation points.**

| Transformation | Input | Output | Location |
|---|---|---|---|
| Configuration text → port number | Raw `PORT` string or `undefined` | Trimmed, digits-only, range-checked integer, or an error string with control characters escaped | `resolvePort`, `server.js:17-43` |
| Raw request target → routing key | `req.url` in origin or absolute form, query string included | `URL.pathname`, the value compared against route paths | `handleRequest`, `server.js:76-77` |
| Route lookup → callable | `(method, pathname)` | A `handler` function reference, or no match | `matchRoute`, `server.js:66-68` |
| Body text → byte length | Response body string literal | `Content-Length` header value | `sendText`, `server.js:54` |
| Clock → log field | Current time | ISO-8601 UTC string with milliseconds and trailing `Z` | `logRequest`, `server.js:46` |
| Error object → operator text | Thrown `Error` or bind `Error` | One stderr line carrying only `error.message`, or the `EADDRINUSE` special case | `server.js:86,107-115,162` |
| Signal → lifecycle action | `SIGINT` | Latch set, line printed, listener closed, sockets released, exit status assigned | `onSigint`, `server.js:134-156` |

**Key data stores and caches.** None. The system has no database, no key-value store, no file I/O, no object store, no session store and no cache; the only state that outlives a request is module-scope process state.

| State item | Kind | Lifetime | Evidence |
|---|---|---|---|
| `server` | Module binding holding the `http.Server` handle | Process lifetime | `server.js:13,168` |
| `port` | Module binding holding the resolved integer; echoed in the startup and bind-failure lines | Process lifetime | `server.js:14,104,110,167` |
| `shuttingDown` | Module binding, the shutdown latch | Process lifetime | `server.js:15,137-142` |
| Parsed `URL` object | Request-local value | One request, then unreachable | `server.js:76` |
| Connection reuse | Node's transport-level keep-alive, not an application cache; idle sockets are released at shutdown | Governed by Node's `keepAliveTimeout` (5000 ms default on v22.23.5) | `server.js:143-149` |

Because every response is recomputed from constants on each request, nothing a cache could serve exists, and the application emits no `Cache-Control`, `ETag`, `Last-Modified`, `Expires` or `Vary` header, so an intermediary cannot serve a stale body. Section 3.5 records the same conclusion from the persistence angle.

### 5.1.4 External Integration Points

**There are no third-party systems.** The product makes no outbound connection, reads no remote service, holds no credential and exchanges data with no database, broker, identity provider, monitoring backend or cloud API. A static scan of every code file in the repository finds a single import — `require('http')` at `server.js:1` — and no occurrence of `http.request`, `https`, `net`, `dns`, `fetch` or `fs`. Integration therefore consists entirely of the process's own boundaries with the host, listed below.

| System Name | Integration Type | Data Exchange Pattern (Protocol / Format) | SLA Requirements |
|---|---|---|---|
| Loopback HTTP client (curl, a test harness, a browser) | Inbound synchronous request/response | HTTP/1.1 over TCP on `127.0.0.1:<PORT>`; `text/plain` bodies with fixed `Content-Length`; origin-form and absolute-form targets accepted, query strings ignored in matching | None contractual. Measured: median latency 0.000472 s against a 0.010 s acceptance bar; 100 of 100 concurrent requests answered `200` (project guide, chapter 3) |
| Operator console — log capture | Outbound, fire-and-forget | Line-oriented UTF-8 text on stdout: ISO-8601 timestamp + method + raw target per handled request | None contractual. The format is the contract: exactly one line per handled request, none for parser-rejected requests |
| Operator console — failure reporting | Outbound, fire-and-forget | Line-oriented UTF-8 text on stderr, three message families: invalid `PORT`, bind failure, request-handling failure | None contractual. One line per event is the contract; no stack traces are emitted |
| Process supervisor or invoking shell | Inbound signal, outbound status | POSIX `SIGINT` in; process exit status out (`0` clean, `1` configuration or bind failure) | None contractual. Shutdown bounded at about 1 s by the grace timer; `SIGTERM` is deliberately untrapped and yields status 143 |
| Node.js runtime | Host platform dependency | Standard-library API surface used: `http`, `URL`, `Buffer`, `console`, `process`, `setTimeout` | Declared floor `>=18.0.0` (`package.json:9-11`). Two shutdown APIs (`closeIdleConnections`, `closeAllConnections`) require 18.2.0+ and are `typeof`-guarded, so on 18.0.x/18.1.x shutdown falls back to Node's own timeouts |
| npm CLI (optional entry point) | Process launcher | `npm start` → `node server.js` per `package.json:6-8`; npm echoes a two-line banner before the startup line | None contractual. Requires no install step, since the manifest declares no dependencies |

Deliberately absent, and verified absent: relational or document databases, key-value stores and caches, message brokers and queues, object storage, identity providers and token services, TLS termination and certificates, reverse proxies and CDNs, APM and metrics collectors, and any cloud resource. Section 1.2.1 and the project guide's chapter 4 record the same finding; the project guide states plainly that the only boundaries are "HTTP/1.1 on `127.0.0.1` and line-oriented console output".


## 5.2 Component Details

### 5.2.1 Configuration Constants and Route Table

**Purpose and responsibilities.** This component is the single home of every fixed value in the system and the data that drives routing. Five constants (`server.js:3-7`) remove magic numbers from the rest of the file, and the frozen `ROUTES` array (`server.js:9-11`) makes dispatch a lookup rather than a chain of conditionals. Read-only and dependency-free, it is initialised once at module load and never mutated.

| Constant | Value | Role |
|---|---|---|
| `DEFAULT_PORT` | `3000` | Port used when `PORT` is absent (`server.js:18-20`) |
| `MIN_PORT` / `MAX_PORT` | `1024` / `65535` | Accepted range; `MIN_PORT` also pre-rejects privileged ports in the message text (`server.js:27-28,38`) |
| `HOST` | `'127.0.0.1'` | The only bind address, passed to the only `listen` call (`server.js:6,174`) |
| `SHUTDOWN_GRACE_MS` | `1000` | Bound on shutdown before remaining connections are closed (`server.js:7,154`) |

**Technologies and frameworks.** Plain ECMAScript objects and `Object.freeze`, applied to both the array and its single entry (`server.js:9-11`). No configuration library, no schema validator, no environment loader.

**Key interfaces and APIs.** A route record has the shape `{ method, path, handler }`; `matchRoute` reads `method` and `path` and dispatch invokes `handler` (`server.js:66-68,79-81`). The frozen table is the extension point: adding an endpoint means appending a record, and the dispatch code does not change.

**Data persistence requirements.** None. The values are literals held in process memory for the process lifetime; there is no configuration file, no database and no cached copy on disk.

**Scaling considerations.** Reads are constant-time constant loads, and the table lookup is linear in the number of routes (`Array.prototype.find`). With one route the distinction is immaterial; the honest observation is that the linear scan would become measurable only at a route count this system will never reach.

### 5.2.2 Port Resolver

**Purpose and responsibilities.** `resolvePort` (`server.js:17-43`) converts the raw environment string into a bound-ready integer, or into a single-line error message, applying the entire configuration policy in one pure function: defaulting, trimming, a digits-only gate, an integer range check, and safe rendering of rejected values.

| Input | Outcome | Evidence |
|---|---|---|
| `undefined` (variable absent) | `{ port: 3000 }` | `server.js:18-20` |
| `"8137"`, `" 8137 "`, `"08138"` | Accepted as `8137`, `8137`, `8138` after trimming and numeric conversion | `server.js:29-42` |
| `""` (set but empty) | Rejected — `Number('')` is `0`, so the digits-only test runs first | `server.js:31-35` |
| `"abc"`, `"3000.0"`, `"3e3"`, `"0x1F90"`, `"+3000"` | Rejected by `/^\d+$/` before any numeric coercion | `server.js:33-35` |
| `"80"`, `"1023"`, `"65536"` | Rejected by the range check; no bind is attempted | `server.js:37-40` |
| A value containing control characters | Rejected, with each control character rendered as `\uXXXX` so the message stays one line | `server.js:22-26` |

**Technologies and frameworks.** `String.prototype.replace` with a character-class regular expression, `String.prototype.trim`, a `/^\d+$/` regular expression, and `Number.isInteger`. No validation library.

**Key interfaces and APIs.** `resolvePort(rawValue)` returns either `{ port: number }` or `{ error: string }`. It is called exactly once, from `start()` (`server.js:159`), and the caller inspects `resolved.error` before creating a server.

**Data persistence requirements.** None. The resolved integer is copied into the module-scope `port` binding (`server.js:167`) and only re-read for the startup and bind-failure messages (`server.js:104,110`).

**Scaling considerations.** One invocation per process, before any socket exists. The cost is a handful of string operations, and the design deliberately trades configurability for a small, auditable surface: one variable, no flags, no config files.

### 5.2.3 Bootstrap

**Purpose and responsibilities.** `start()` (`server.js:158-177`) wires the system together in an order that makes failures observable: resolve configuration, fail with status 1 if invalid, create the server with the dispatch function, attach the `error` listener before binding, register the `SIGINT` handler, and bind the socket. It is invoked at module load (`server.js:177`), which is why `node server.js`, `npm start` and `node .` all start listening with no additional wiring.

**Technologies and frameworks.** `http.createServer` (`server.js:168`), `server.listen` with an explicit host and callback (`server.js:174`), `server.on('error', …)` (`server.js:172`) and `process.on('SIGINT', …)` (`server.js:173`). CommonJS module execution provides the entry point; no `type` field, no loader, no build step.

**Key interfaces and APIs.** `start()` takes no arguments and returns nothing; its effects are the created server handle, the resolved port binding and the listeners. Because the side effect happens at require time, the module is not importable for testing without also binding a port — a coupling that follows from the tutorial's single-entry-point design.

**Data persistence requirements.** None.

**Scaling considerations.** One process binds one listener; there is no `cluster` usage, no worker threads, no `SO_REUSEPORT` and no supervisor script, so horizontal scale would require multiple processes with distinct `PORT` values, and the loopback bind makes a multi-host deployment out of scope by construction.

### 5.2.4 Router and Dispatch

**Purpose and responsibilities.** `handleRequest` (`server.js:70-101`) is the front controller: it logs, parses the target, matches, delegates, and contains failures. `matchRoute` (`server.js:66-68`) applies the matching rule — exact equality on both HTTP method and parsed pathname — and returns the route record or `undefined`.

| Request | Result | Reason |
|---|---|---|
| `GET /hello` | `200 Hello world` | Method and pathname both match the single route |
| `GET /hello?x=1` | `200 Hello world` | Matching uses `URL.pathname`; the query string is never compared |
| `GET /hello/`, `GET /Hello` | `404 Not Found` | Exact string equality: no normalisation, no case folding |
| `POST /hello`, `OPTIONS *`, `HEAD /hello` | `404` (headers only for `HEAD`) | Method must match as well as path |
| Absolute-form target `http://127.0.0.1:<PORT>/hello` | `200 Hello world` | The parsed pathname is authoritative, not the raw target |

**Technologies and frameworks.** The WHATWG `URL` constructor (`server.js:76`), `Array.prototype.find`, and a `try`/`catch` block. No routing library, no regular-expression path patterns, no middleware pipeline.

**Key interfaces and APIs.** `handleRequest(req, res)` is the sole Node `request` listener; `matchRoute(method, pathname)` is internal. The handler contract is a synchronous `(req, res)` call expected to write through `sendText`; the router does not await a return value and never reads the request body.

**Data persistence requirements.** None. The parsed `URL` object is request-local, and no request-derived value is stored at module scope.

**Scaling considerations.** All routing work is a `URL` construction plus a linear scan of one record, executed on the single event loop thread. Because every handler is synchronous and I/O-free, no request can yield the loop mid-handler; any future handler that performed blocking work would stall all connections, which is the binding constraint on this design and the reason the 500 path's "begun response" branches are unreachable today.

```mermaid
flowchart TD
    In["handleRequest(req, res)"] --> Log["logRequest: one stdout line"]
    Log --> Parse["new URL(req.url, base)"]
    Parse -->|"throws"| Caught["catch: 500 Internal Server Error"]
    Parse -->|"parsed"| Lookup{"matchRoute(method, pathname)"}
    Lookup -->|"route found"| Hit["route.handler(req, res)"]
    Lookup -->|"no route"| Miss["handleNotFound(res)"]
    Hit --> Out["sendText: writeHead + end"]
    Miss --> Out
    Caught --> Out
```

### 5.2.5 Response Funnel

**Purpose and responsibilities.** `sendText(res, statusCode, body)` (`server.js:49-56`) is the only place in the repository that writes a response. It centralises three guarantees: fixed-length framing from `Buffer.byteLength(body)`, a constant `Content-Type: text/plain`, and a guard that refuses to write when the response has already ended (`res.writableEnded`) or already begun (`res.headersSent`).

**Technologies and frameworks.** `ServerResponse.writeHead` and `ServerResponse.end` (`server.js:54-55`); `Buffer.byteLength` for the byte count. No templating and no serialisation layer.

**Key interfaces and APIs.** `sendText(res, statusCode, body)` returns nothing. Its three call sites define the complete response contract:

| Call site | Status | Body | `Content-Length` |
|---|---|---|---|
| `server.js:59` | `200` | `Hello world` | 11 |
| `server.js:63` | `404` | `Not Found` | 9 |
| `server.js:99` | `500` | `Internal Server Error` | 21 |

The headers the application owns are status, `Content-Type` and `Content-Length`; `Date`, `Connection` and `Keep-Alive` are added by Node and explicitly not guaranteed (`README.md:161`).

**Data persistence requirements.** None; bodies are string literals.

**Scaling considerations.** Every body is a fixed literal of at most 21 bytes, so responses are written in a single `end` call with no streaming and no chunked framing. There is no compression, no content negotiation and no HTTP caching header, so response cost is constant regardless of load.

### 5.2.6 Endpoint Handlers

**Purpose and responsibilities.** Two functions produce the only two application outcomes. `handleHello` (`server.js:58-60`) answers `200` with `Hello world`; `handleNotFound` (`server.js:62-64`) answers `404` with `Not Found`. Both are total — no branch can throw — and both delegate framing entirely to the response funnel.

**Technologies and frameworks.** Plain functions referenced from data: `handleHello` is named in the route table (`server.js:10`) and `handleNotFound` is called by the dispatch fallback (`server.js:84`). No controller base class, decorator or dependency injection.

**Key interfaces and APIs.** Each has the Node handler signature `(req, res)` and neither uses `req`. The failure path adds a third logical outcome (`500`) that no handler produces directly: it is generated by the dispatcher's `catch` (`server.js:99`).

**Data persistence requirements.** None.

**Scaling considerations.** Constant work per call with no allocation beyond the response object, which is what the guide's measured figures reflect: 100 of 100 concurrent requests answered `200`, and a warmed resident-memory delta of 1,860 KB over a flat plateau to 8,000 requests.

### 5.2.7 Request Logger

**Purpose and responsibilities.** `logRequest(req)` (`server.js:45-47`) emits exactly one stdout line per handled request, before any routing decision: `new Date().toISOString()`, the method and `req.url` exactly as received. It is the system's only per-request observability mechanism.

**Technologies and frameworks.** The `Date` object's `toISOString()` and `console.log`. No logging library, no levels, no structured formatter and no sink abstraction.

**Key interfaces and APIs.** `logRequest(req)` returns nothing and reads only `req.method` and `req.url`. Two properties of its contract matter architecturally: the target is logged verbatim, so query strings and absolute-form targets appear as sent, and the call sits outside the `try` block (`server.js:71` versus `server.js:73`), so a request that later fails parsing is still logged. The corollary is that an exception raised inside the logger itself would not be contained by the handler's `catch`.

**Data persistence requirements.** None in-process: each line is formatted and written, never buffered into an array or file. Durability is entirely the operator's responsibility — redirection is the only way to retain the record.

**Scaling considerations.** One `toISOString()` and one write per request. `console.log` is synchronous when stdout is a terminal or file and asynchronous when it is a pipe, so under heavy load with piped output the writes queue in Node's stream buffer; the guide's 1,500-request load produced complete, ordered logs.

### 5.2.8 Lifecycle Supervisor

**Purpose and responsibilities.** Five callbacks own everything that happens outside a request: `onListening` reports readiness (`server.js:103-105`), `onServerError` classifies a bind failure and sets exit status 1 (`server.js:107-115`), `onShutdownComplete` assigns exit status 0 only when nothing else has set one (`server.js:117-123`), `onShutdownGraceExpired` destroys connections that outlive the grace window (`server.js:125-132`), and `onSigint` runs the shutdown sequence with a re-entry latch (`server.js:134-156`).

| Callback | Trigger | Effect | Exit status |
|---|---|---|---|
| `onListening` | `listening` event, via the `listen` callback | `Server listening on port <PORT>` on stdout | Unchanged |
| `onServerError` | Server `error` event | Dedicated `EADDRINUSE` message or generic message on stderr | 1 |
| `onShutdownComplete` | Server `close` event | Nothing printed | 0, only if `process.exitCode` is still `undefined` |
| `onShutdownGraceExpired` | Unref'd 1000 ms timer | `closeAllConnections()` when available | Unchanged |
| `onSigint` | `SIGINT` | Latch, shutdown line, `close()`, idle-socket release, grace timer | Unchanged at that moment |

**Technologies and frameworks.** Node's server event surface (`listening`, `error`, `close`), `process.on('SIGINT')`, `process.exitCode`, `setTimeout` with `unref()`, and feature-detected `server.closeIdleConnections` / `server.closeAllConnections`.

**Key interfaces and APIs.** The callbacks are registered in three places (`server.js:172-174`) and are not exported. The externally visible contract is the operator contract: one line per lifecycle event and an exit status that distinguishes clean shutdown (0) from configuration or bind failure (1), with `SIGTERM` left untrapped at 143 by design.

**Data persistence requirements.** None; the only retained state is the boolean latch.

**Scaling considerations.** These are per-process singletons. Because `close()` stops accepting but keeps established connections, the supervisor's correctness depends on the capability-detected socket-release calls; on Node 18.0.x/18.1.x, where they do not exist, the shutdown falls back to Node's own header and keep-alive timeouts rather than the one-second bound.

### 5.2.9 Component Interaction Diagram

The diagram shows the wired runtime: inbound edges from the client, environment and signal; the single dispatch path; and the console as the only outbound sink.

```mermaid
flowchart TD
    Env["process.env.PORT"] --> Resolve["Port resolver<br/>resolvePort()"]
    Resolve -->|"error"| ErrPort["stderr line + exitCode 1"]
    Resolve -->|"port"| Start["Bootstrap<br/>start()"]
    Start -->|"createServer"| Srv["HTTP server handle"]
    Start -->|"error listener"| Life["Lifecycle supervisor"]
    Start -->|"SIGINT listener"| Life
    Client["Loopback HTTP client"] -->|"HTTP/1.1 request"| Srv
    Srv --> Dispatch["handleRequest()"]
    Dispatch --> Log["Request logger<br/>logRequest()"]
    Log --> Console["stdout"]
    Dispatch --> Table["Route table<br/>ROUTES (frozen)"]
    Table --> Hello["handleHello()"]
    Dispatch --> NotFound["handleNotFound()"]
    Hello --> Funnel["Response funnel<br/>sendText()"]
    NotFound --> Funnel
    Dispatch -->|"throw in URL parsing"| Funnel
    Funnel --> Srv
    Srv -->|"HTTP/1.1 response"| Client
    Life --> Console
    Life --> ErrLog["stderr"]
    Life -->|"server.close / closeAllConnections"| Srv
    Life -->|"exit code"| Shell["Invoking shell"]
```

### 5.2.10 Process Lifecycle State Transitions

The process has one path to readiness, three terminal outcomes and a bounded shutdown window. Exit statuses are part of the transition contract, and the repeated-`SIGINT` self-loop is the re-entry latch.

```mermaid
stateDiagram-v2
    [*] --> ResolvingPort: start() runs at module load
    ResolvingPort --> PortRejected: PORT present and invalid
    ResolvingPort --> Binding: PORT absent or valid
    Binding --> Listening: listening event
    Binding --> BindFailed: error event, EADDRINUSE or other
    Listening --> Handling: request received
    Handling --> Listening: response ended, keep-alive retained
    Listening --> ShuttingDown: SIGINT
    Handling --> ShuttingDown: SIGINT
    ShuttingDown --> ShuttingDown: repeated SIGINT ignored by latch
    ShuttingDown --> Exiting: close event, or grace timer expiry
    PortRejected --> [*]: exit status 1, no socket opened
    BindFailed --> [*]: exit status 1, one stderr line
    Exiting --> [*]: exit status 0 unless a failure was already recorded
```

### 5.2.11 Sequence Diagrams for Key Flows

**Contracted request (`GET /hello`).** The log line is written before the routing decision and the response is the last step, which is the ordering the README documents.

```mermaid
sequenceDiagram
    autonumber
    participant C as Loopback client
    participant S as HTTP server
    participant H as handleRequest
    participant T as ROUTES table
    participant O as Operator console
    C->>S: GET /hello HTTP/1.1
    S->>H: handleRequest(req, res)
    H->>O: stdout: ISO timestamp, GET, /hello
    H->>H: new URL(req.url, 'http://127.0.0.1')
    H->>T: matchRoute(GET, /hello)
    T-->>H: route record, handler handleHello
    H->>S: sendText(res, 200, 'Hello world')
    S-->>C: 200, text/plain, Content-Length 11, Hello world
```

**Contained failure (unparsable target).** The diagnostic goes only to the operator; the client receives a constant body, and the process keeps serving.

```mermaid
sequenceDiagram
    autonumber
    participant C as Loopback client
    participant H as handleRequest
    participant P as WHATWG URL parser
    participant O as Operator console
    C->>H: GET with target http://[
    H->>O: stdout: raw target logged verbatim
    H->>P: new URL(req.url, base)
    P--xH: TypeError: Invalid URL
    H->>O: stderr: Request handling failed: Invalid URL
    H->>C: 500, text/plain, Content-Length 21, Internal Server Error
    Note over H: process keeps serving, no failure state retained
```

**Graceful shutdown (`SIGINT`).** The latch absorbs repeat signals, idle sockets are released immediately, and the unref'd timer bounds the wait for anything still open.

```mermaid
sequenceDiagram
    autonumber
    participant A as Operator, CTRL+C
    participant P as Process
    participant S as HTTP server
    participant K as Open connections
    A->>P: SIGINT
    P->>P: shuttingDown = true
    P->>A: stdout: Server shutting down
    P->>S: server.close(onShutdownComplete)
    P->>S: closeIdleConnections() when available
    P->>K: idle keep-alive sockets ended
    P->>P: setTimeout(1000 ms).unref()
    alt in-flight work finishes first
        S-->>P: close event
        P->>P: exitCode = 0 if unset
    else grace window expires
        P->>K: closeAllConnections() when available
        S-->>P: close event
        P->>P: exitCode = 0 if unset
    end
```


## 5.3 Technical Decisions

### 5.3.1 Architecture Style Decisions and Tradeoffs

The style decisions below are the ones a reviewer would otherwise have to infer from the absence of code: no framework, no build, no module system beyond CommonJS, no test runner. Each row states what the delivered tree does, what it replaces, and what the choice costs.

| Decision | Choice in the delivered system | Alternative rejected | Tradeoff accepted |
|---|---|---|---|
| Structural style | One flat module of thirteen functions, five constants and three bindings (`server.js:3-177`) | Layered packages, service classes, dependency injection | No module seams, no isolated unit tests, and the only way to exercise behaviour is over HTTP |
| HTTP framework | Node's built-in `http` module, the single import (`server.js:1`) | Express 5.2.1 — present in `package.json` on two unmerged branches (commits `9aeec53`, `a231af8`, `e73cbaf`) but never merged into `main` | Routing, framing and error handling are hand-written; in exchange the request path is two calls from the socket and the dependency set is empty |
| Module system | CommonJS; no `type` field in `package.json`, so `.js` files are CommonJS | ES modules, TypeScript | No static typing and no ESM interop; the source is executed exactly as written |
| Build step | None; `node server.js` runs the source, and `node --check` is the only static gate | Bundler, transpiler, minifier | No artefact pipeline and no build latency; also no dead-code elimination, polyfills or down-levelling |
| Verification | The README's documented `curl` command set, executed against a live process | `jest`/`mocha` suites, coverage instrumentation | Editing the server has no automated regression gate; the zero-dependency mandate forbids adding a runner (project guide, chapter 3) |
| Configuration | One environment variable, `PORT` (`server.js:159`) | Config files, CLI flags, `.env` loading | Deployment flexibility is traded for an auditable surface: one variable, validated, before any socket opens |
| Routing model | Frozen data table plus exact-match lookup (`server.js:9-11,66-68`) | Regex or prefix route patterns, middleware chain | No path parameters, wildcards or per-route middleware; adding a route is a data edit |
| Response construction | One funnel with explicit `Content-Length` (`server.js:49-56`) | Streamed or chunked responses, template rendering | Bodies must be known in full before the first byte; framing is fixed, so clients can size the body from the header |

**Tradeoff in summary.** The style buys transparency and reproducibility — the entire system is readable in one pass, and a clean machine needs no install — and pays for them in extensibility and operability: there is no plugin point, no type system, no test harness, no metrics surface and no configuration beyond a port. Section 1.2.1 and `README.md:16` frame the same tradeoff from the product side; `2.4.1` records the F-014 requirement as "CommonJS with no type field and no build step".

### 5.3.2 Communication Pattern Choices

| Communication path | Pattern chosen | Alternative rejected | Consequence |
|---|---|---|---|
| Inbound client protocol | HTTP/1.1 over TCP, persistent connections, `text/plain` bodies with fixed `Content-Length` | HTTP/2, WebSocket, gRPC, chunked streaming | No multiplexing or server push; `Date`, `Connection` and `Keep-Alive` framing is Node's and explicitly not guaranteed (`README.md:161`) |
| Routing handoff | Direct synchronous function call from the `request` listener to the matched handler | Middleware chain, event bus, promise pipeline, worker threads | A handler cannot yield the loop, so work per request must stay short; this is why no async construct appears in `server.js` |
| Request payload handling | Not read at all — no `data`/`end` listener exists | JSON or form body parsing, body-size limits | No injection surface through bodies; a request carrying a payload is answered without parsing it |
| Response emission | Single `writeHead` + `end` with a body-derived `Content-Length` (`server.js:54-55`) | Streaming, compression, content negotiation | Response cost is constant and framing is deterministic; a large or generated body would need a new code path |
| Operator observability | Line-oriented `console.log` / `console.error`, one line per event | Structured JSON logs, syslog, OpenTelemetry export | Recoverable with shell redirection only; no levels, no correlation identifiers and no machine-readable schema |
| Lifecycle control | POSIX `SIGINT` in, exit status out (`server.js:173,114,121,163`) | HTTP admin endpoint, `SIGTERM` handling, IPC control channel | `SIGTERM` terminates without a shutdown line (status 143), so a supervisor must send `SIGINT` to get the graceful path |

**Why direct dispatch rather than middleware.** With one route, a middleware chain would add frames between the listener and the handler without changing any observable behaviour. The chosen shape keeps the ordering guarantee that matters for observability — logging happens before routing (`server.js:71`) — and keeps failure containment in one `try`/`catch` around exactly the work that can throw (`server.js:73-100`). The cost is that cross-cutting behaviour which normally lives in middleware (auth, rate limiting, request-ID propagation, CORS) has no seam at all, and adding one means restructuring dispatch.

### 5.3.3 Data Storage and Caching Rationale

| Concern | Decision | Justification | Consequence |
|---|---|---|---|
| Primary data store | None | Every response is a string literal (`server.js:59,63,99`); there is no entity, schema or record the system could hold | No driver, no connection pool, no migration, no backup, no restore, and no data-protection obligation |
| Secondary or derived store | None | Nothing is computed from stored state, so there is nothing to index | No schema drift, no consistency model to reason about |
| Application cache | None | With two constant bodies there is no lookup a cache could accelerate; the recomputation cost is a string reference | No invalidation logic, no TTL, no eviction policy, no stale-read path |
| HTTP caching | No `Cache-Control`, `ETag`, `Last-Modified`, `Expires` or `Vary` header is ever written (`server.js:54`) | The bodies never change, so a validator would be noise; correctness does not depend on caching behaviour | An intermediary cannot serve a stale body; equally, clients get no caching hint |
| Session or token store | None | No authentication surface exists, so there is no session to keep | No cookie handling, no token lifetime, no logout path |
| Runtime state | Three module bindings only: `server`, `port`, `shuttingDown` (`server.js:13-15`) | The system needs the handle to close, the port to report, and a latch to absorb repeat signals | Restart is the whole recovery procedure: a new process begins from the same constants |
| Connection reuse | Delegated to Node: keep-alive sockets held by the runtime, released at shutdown (`server.js:143-149`) | Connection reuse is a transport concern and Node already implements it | Shutdown correctness depends on the socket-release calls, which are capability-detected |

Nothing in the current code constrains a future persistence choice: store, driver, schema and connection management are all unconstrained decisions. Section 3.5 reaches the same conclusion and classifies persistence as a new design exercise rather than a configuration change.

### 5.3.4 Security Mechanism Selection

Security here is achieved by removing surface rather than by adding controls. The table records each mechanism, why it was chosen, and what remains.

| Mechanism | Implementation | Rationale | Residual risk |
|---|---|---|---|
| Network exposure control | `HOST` is the constant `'127.0.0.1'`, passed to the only `listen` call (`server.js:6,174`); the bind address is not configurable | A loopback-only listener cannot be reached from another host, so exposure cannot be introduced by configuration alone | Any network-facing use is a new project: TLS, auth and rate limiting would all have to be added |
| Privileged-port refusal | Range check starts at `MIN_PORT = 1024` and runs before `http.createServer` (`server.js:37-40`) | The process never needs elevation, and the generic non-`EADDRINUSE` bind branch becomes unreachable | None within scope |
| Authentication and authorization | None | There is no user, tenant, role or protected resource; the single endpoint returns a constant | No identity is established anywhere, so logging cannot attribute requests to a caller |
| Transport security | Plain HTTP/1.1 on loopback; no TLS, no certificate handling | Traffic never leaves the host, so confidentiality in transit is provided by the host boundary | Repurposing for network use without TLS would expose request targets in plaintext |
| Input-surface reduction | Request bodies unread, query strings never parsed, no request value reflected into a response (`server.js:58-64,76`) | The only request-derived value used for control flow is the parsed pathname, compared by exact equality | Path matching is exact, so no traversal or parameter-injection path exists |
| Error-detail containment | Constant 21-byte 500 body; stderr carries `error.message` only, never a stack (`server.js:86,99`) | Prevents internal detail from reaching a client while keeping the operator informed | The operator console is the only diagnostic channel; there is no alerting |
| Log-integrity control | Rejected `PORT` values render control characters as `\uXXXX` so each rejection stays one line (`server.js:22-26`) | Closes log-line forgery through an environment value (CWE-117) | The equivalent escaper is *not* applied to the logged request target, which is written verbatim (`server.js:46`) — an accepted low-severity exposure because the listener is loopback-only (project guide, chapter 6) |
| Supply chain | Zero dependencies; one built-in import (`server.js:1`, `package.json` has no dependency block) | No third-party code executes, so there is no package compromise path and no licence obligation | Nothing is gained either: no security patches arrive from anywhere but Node itself |
| Availability controls | None beyond Node's defaults: `headersTimeout` 60 s, `requestTimeout` 300 s, `maxHeaderSize` 16 KB on v22.23.5; no rate limiting, no connection cap | Loopback-only exposure makes abuse a local concern | A local client can exhaust the single event-loop thread with concurrent requests |

No cross-origin mechanism exists: the server emits no CORS header and answers `OPTIONS` with `404`, so a browser-based cross-origin caller is out of scope rather than merely unconfigured.

### 5.3.5 Process Lifecycle Decisions

| Decision | Choice | Alternative rejected | Rationale and consequence |
|---|---|---|---|
| How to terminate | Assign `process.exitCode` and let the event loop drain (`server.js:114,121,163`); no `process.exit()` call exists | Direct `process.exit(code)` | A forced exit can truncate buffered stdout; the project guide's divergence record (chapter 5, D3) notes that `process.exit()` delivered 65,536 of 300,001 bytes through a pipe, so the exit-code approach is what keeps redirected output complete |
| Exit-status precedence | `onShutdownComplete` assigns 0 only when `process.exitCode === undefined` (`server.js:117-123`) | Unconditional assignment of 0 | A completed shutdown can never mask a failure that already happened |
| Shutdown trigger | `SIGINT` only (`server.js:173`) | Also trapping `SIGTERM` | Matches the operator flow the README documents (CTRL+C); a supervisor that sends `SIGTERM` gets default termination with status 143 and no shutdown line, which the README's console catalogue does not claim otherwise |
| Shutdown ordering | Latch → print → `server.close()` → `closeIdleConnections()` → arm grace timer (`server.js:137-155`) | `server.close()` alone | `close()` stops accepting but keeps established connections and removes the header timeout, so idle keep-alive sockets and half-sent request heads would hold the exit without the extra steps |
| Shutdown bound | Unref'd 1000 ms timer, then `closeAllConnections()` (`server.js:7,125-132,154-155`) | Unbounded wait, or a forced `process.exit()` | Bounds the exit at about one second for every client state; the timer is `unref()`'d so it cannot itself keep the process alive. Guide measurements: 6–8 ms with idle sockets, ~1,030 ms with a half-sent request head |
| Signal re-entry | Boolean latch returns early on a second `SIGINT` (`server.js:137-139`) | Relying on `server.close()` being idempotent | Guarantees exactly one shutdown line and one close, since trapping `SIGINT` replaces Node's default exit |
| Runtime capability handling | `typeof … === 'function'` guards around both socket-release calls (`server.js:129,147`) | Raising the engine floor, or branching on `process.versions.node` | Keeps the declared floor `>=18.0.0` honest for startup and serving while degrading shutdown only on 18.0.x/18.1.x, where the calls do not exist. The floor itself remains unverified on 18.0.x (project guide risk table) |

### 5.3.6 Architecture Decision Tree

The tree records how each architectural choice follows from the scope the system was given. Every branch that would require capability outside the tutorial's scope terminates in an explicit "out of scope" leaf rather than a silent gap.

```mermaid
flowchart TD
    Root["System scope: teaching server, loopback, one endpoint"] --> Runtime{"Is a Node.js runtime of 18.0.0+ present?"}
    Runtime -->|yes| Stdlib["Stdlib http, one process, one file"]
    Runtime -->|no| OutRuntime["Out of scope: no fallback runtime or polyfill"]
    Stdlib --> Persist{"Does any flow need to remember data?"}
    Persist -->|no| NoStore["No database, no cache, module-scope state only"]
    Persist -->|yes| OutStore["Out of scope: new design with store, driver and migrations"]
    NoStore --> Bodies{"Are response bodies fixed literals?"}
    Bodies -->|yes| Fixed["Explicit Content-Length, single write funnel"]
    Bodies -->|no| OutStream["Out of scope: streaming, chunking, generated content"]
    Fixed --> Reach{"Must it be reachable off-host?"}
    Reach -->|no| Loopback["Bind 127.0.0.1, plaintext HTTP, no auth"]
    Reach -->|yes| OutNet["Out of scope: TLS, authentication, rate limiting"]
    Loopback --> Lifecycle{"Does an operator need a clean stop?"}
    Lifecycle -->|yes| Bounded["SIGINT latch, close, idle release, 1 s grace, exitCode"]
    Lifecycle -->|no| OutKill["Out of scope: forced termination truncates output"]
```

### 5.3.7 Architecture Decision Records

Each record names the decision in force in the delivered tree, its consequences, and its status. Records ADR-003 and ADR-007 are qualified rather than fully closed, because each depends on evidence the project guide lists as outstanding.

| ADR | Decision | Consequences | Status |
|---|---|---|---|
| **ADR-001** | Standard library only, single file, no framework; the Express 5.2.1 variant on two unmerged branches is not adopted | Maximum readability and zero install; no router, no middleware seam, no test harness, no plugin point | Accepted — enforced by the zero-dependency mandate |
| **ADR-002** | Bind `127.0.0.1` only, plaintext HTTP/1.1, no TLS | Remote exposure is impossible by configuration; any network-facing reuse needs TLS and a new design | Accepted — appropriate for a local teaching artefact |
| **ADR-003** | Table-driven exact-match routing with a catch-all `404` | No path parameters, wildcards or middleware; every unmatched request is answered, never dropped. The engine floor (18.0.0) admits releases where the shutdown APIs are absent, so capability detection stays necessary | Accepted |
| **ADR-004** | One response funnel with an explicit `Content-Length`; no streaming, chunking or compression | Deterministic framing from a single `writeHead` site; bodies must be known in full, so buffered responses are the only supported shape | Accepted |
| **ADR-005** | No persistence and no cache; module-scope state only | No migrations, backups or restore path; restart is recovery; nothing can be served stale | Accepted |
| **ADR-006** | Assign `process.exitCode`, never call `process.exit()`, and preserve an earlier failure status | Redirected output is never truncated; exit statuses stay machine-readable (0 clean, 1 failure) | Accepted |
| **ADR-007** | Bounded graceful shutdown: latch, `close()`, release idle sockets, unref'd 1000 ms grace timer, then destroy stragglers | Shutdown is bounded at about one second for every client state; on Node 18.0.x/18.1.x the socket-release calls are skipped and the bound weakens | Accepted with an open verification item on the 18.0.x runtime |
| **ADR-008** | One validated environment variable, resolved and rejected before any socket is created | Invalid configuration fails with one stderr line and status 1 without opening a port; deployment flexibility is nil | Accepted |
| **ADR-009** | No authentication, authorization, rate limiting or CORS layer | No identity, quota or cross-origin surface to attack; nothing attributes a request to a caller | Accepted — loopback-only listener is the compensating control |

**The decisions with the longest reach.** ADR-001 sets the ceiling on every later choice: with no framework there is no middleware seam, which is why ADR-009 has to be a scope decision rather than a missed control. ADR-004 and ADR-006 together define the operator contract — fixed framing on the wire and complete output on the way out — and any redesign of either would change what a harness or CI step can assert. ADR-007 is the only record whose correctness is version-dependent, and its guard makes the system honest about that rather than silently relying on an API the declared floor does not guarantee.


## 5.4 Cross-Cutting Concerns

### 5.4.1 Monitoring and Observability

Observability in this system is the console. There is no metrics endpoint, no health route, no APM agent, no trace export and no dashboard: the application contains six print sites total — three `console.log` (`server.js:46,104,141`) and three `console.error` (`server.js:86,113,162`) — and those produce the complete catalogue of seven line families the server can ever emit (`README.md:165-171`).

| Signal | Channel | Trigger | What it tells an operator |
|---|---|---|---|
| `Server listening on port <PORT>` | stdout, once | `listening` event, after a successful bind (`server.js:103-105`) | Readiness, and the effective port after defaulting, trimming and validation |
| `<ISO-8601 timestamp> <METHOD> <target>` | stdout, once per handled request | First statement of dispatch, before routing (`server.js:45-47,71`) | Liveness of request handling, traffic shape, and which target a client actually sent |
| `Server shutting down` | stdout, once | `SIGINT` with the latch clear (`server.js:141`) | That the graceful path started; it is the last stdout line in a clean run |
| `Invalid PORT value "<value>". …` | stderr, once | Configuration rejected (`server.js:162`) | A startup misconfiguration, before any socket existed |
| `Failed to start server: port <PORT> is already in use (EADDRINUSE).` | stderr, once | Bind collision (`server.js:109-110`) | The specific port to free |
| `Failed to start server: <error message>` | stderr, once | Any other bind error (`server.js:111`) | Safety net; unreachable by any configuration the system accepts |
| `Request handling failed: <error message>` | stderr, once per failure | Exception inside dispatch (`server.js:86`) | That a request was answered `500`, and the parser's reason, without a stack trace |

**Readiness and liveness probing.** There is no health endpoint to probe: a request to any path other than `/hello` is answered `404` by design, so an HTTP status probe would report every wrong path as a failure and cannot distinguish healthy from unhealthy. Readiness must be read from the startup line, and liveness from the presence of the process plus its per-request lines. This is why the project guide's verification procedure captures stdout and stderr separately rather than polling a socket.

**What is not observable.** Latency, throughput, error rate, memory and connection counts are not measured by the application at any point; there is no counter, histogram or gauge. The figures in [5.4.5](#545-performance-requirements-and-service-levels) come from external measurement of the running process, not from inside it.

### 5.4.2 Logging and Tracing Strategy

**Logging.** The strategy is a strict two-channel split: stdout for the normal lifecycle (startup, every handled request, shutdown) and stderr for failures (invalid configuration, bind failure, request-handling failure). The split is what makes a healthy run detectable — the project guide records stderr as 0 bytes for a successful start — and it is the contract a shell redirection can rely on.

| Aspect | Implementation | Gap |
|---|---|---|
| Level scheme | Two implicit levels: normal (stdout) and failure (stderr) | No `debug`/`info`/`warn`/`error` field, no level filtering, no per-module control |
| Request record format | `<ISO-8601 UTC with milliseconds> <METHOD> <target as sent>` (`server.js:46`) | No client address, status code, duration, body size or user agent; success and failure requests look identical in the log |
| Ordering | One line written before routing, so a logged request is one the handler received | A 404 and a 200 are indistinguishable in the log |
| Escaping | The rejected `PORT` value escapes control characters as `\uXXXX` (`server.js:22-26`) | The logged request target is **not** escaped; absolute-form targets and control characters appear verbatim. Accepted because the listener is loopback-only (project guide, chapter 6) |
| Timestamps | ISO-8601 UTC with trailing `Z` on request lines (`server.js:46`) | stderr lines carry no timestamp at all, so correlating a failure with a request relies on terminal ordering |
| Correlation | None | No request ID, no trace or span identifier, no propagation of an inbound correlation header; two concurrent requests cannot be told apart beyond their targets |
| Tracing | None | No OpenTelemetry SDK, no exporter, no span, and no outbound call that a trace could span |
| Retention and rotation | None in-process | Durability is whatever the operator's redirection or terminal scrollback captured; the project guide treats a captured log as local scratch that must not be committed |
| Log forging | Addressed for the environment value only | Not addressed for the request target, which is the field an untrusted client fully controls |

**Tracing conclusion.** The system has nothing to trace beyond a single synchronous function call chain inside one process. The absence of tracing is therefore a structural consequence rather than a missing integration: there is no distributed boundary, no downstream dependency and no asynchronous continuation that a trace would illuminate.

### 5.4.3 Error Handling Patterns

Failures are handled in three tiers, separated by when they can occur and whether the process survives. The governing rules are consistent across all three: report exactly one line to stderr, disclose nothing to the client beyond a constant body, and let the exit status carry the machine-readable outcome.

| Tier | Failure | Handling | Process outcome |
|---|---|---|---|
| Startup configuration | `PORT` not digits-only, out of range, or empty | One stderr line; no server object is created (`server.js:161-165`) | Exits with status 1, no socket opened |
| Startup binding | `EADDRINUSE`, or any other bind error | Dedicated message naming the port, or the generic message; reported through the `error` listener attached before `listen()` (`server.js:107-115,172`) | Exits with status 1 |
| Per-request handling | Unparsable request target; any future handler throw | One stderr line carrying only `error.message`; client answered `500` with the constant 21-byte body; process keeps serving (`server.js:85-100`) | Survives; no failure state retained |
| Per-request, response already begun | Throw after headers were sent | `res.destroy()` tears the exchange down instead of completing it with a contradictory status (`server.js:94-97`) | Survives |
| Transport parsing | Malformed request line, unknown method token, headers over Node's 16 KB limit | Answered by Node itself with `400`/`431`; the handler never runs and no log line is produced | Survives |

**Deliberate containment boundaries.** Three placement decisions define the pattern. First, `logRequest` runs outside the `try` (`server.js:71` versus `server.js:73`), so a request that fails parsing is still recorded; the tradeoff is that an exception inside the logger would not be contained by the handler's `catch`. Second, the `error` listener is registered before `listen()` (`server.js:172-174`), because a bind failure is delivered asynchronously and an unattached listener would turn it into an uncaught exception. Third, the response funnel refuses a write to a response already begun or ended (`server.js:50-52`), so a late failure can neither duplicate a response nor leave a half-open exchange.

**Known unreachable paths.** Two branches are documented but cannot be reached by any contracted request, because both handlers are synchronous and total: the funnel's guarded return (`server.js:50-52`) and the catch's `headersSent` teardown (`server.js:94-97`). The generic non-`EADDRINUSE` bind message (`server.js:111`) is likewise unreachable, since the host is fixed to loopback and privileged ports are rejected before a bind is attempted. All three exist as guards for future extensions, and the project guide records them as exercised only with injected throws.

```mermaid
flowchart TD
    subgraph StartupTier["Startup failure tier"]
        PortCheck{"PORT value valid?"}
        BindCheck{"bind error event raised?"}
    end
    subgraph RequestTier["Per-request failure tier"]
        ParserCheck{"Node HTTP parser accepts the request?"}
        UrlCheck{"new URL throws?"}
        EndedCheck{"response already ended?"}
        SentCheck{"headers already sent?"}
    end
    Boot["start()"] --> PortCheck
    PortCheck -->|no| ErrPort["stderr: Invalid PORT value ...<br/>exitCode 1, no socket"]
    PortCheck -->|yes| Listen["server.listen(port, 127.0.0.1)"]
    Listen --> BindCheck
    BindCheck -->|"EADDRINUSE or other"| ErrBind["stderr: Failed to start server ...<br/>exitCode 1"]
    BindCheck -->|no| Ready["Listening"]
    Ready --> ParserCheck
    ParserCheck -->|no| NodeReject["Node answers 400 or 431<br/>handler never runs, no log line"]
    ParserCheck -->|yes| UrlCheck
    UrlCheck -->|no| Route["matchRoute then sendText<br/>200 or 404"]
    UrlCheck -->|yes| ErrLog["stderr: Request handling failed: message"]
    ErrLog --> EndedCheck
    EndedCheck -->|yes| NoWrite["write nothing, return"]
    EndedCheck -->|no| SentCheck
    SentCheck -->|yes| Destroy["res.destroy(): tear down begun exchange"]
    SentCheck -->|no| Resp500["sendText: 500 Internal Server Error<br/>constant 21-byte body"]
```

### 5.4.4 Authentication and Authorization Framework

**There is none, by design.** `server.js` reads no request header, parses no credential, sets no cookie and holds no user, role or permission concept. The only request-derived values the system uses are `req.url`, `req.method` for matching and logging, and the parsed pathname for dispatch (`server.js:46,71,76-77`). There is no session store, no token validation, no signature check and no authorization decision anywhere in the request path.

**What compensates for the absence.** Two controls bound the exposure rather than the identity. The listener binds the constant `127.0.0.1` (`server.js:6,174`), so the only principals who can reach the endpoint are processes on the same host, and the operating system's process model is the effective authentication boundary. The endpoint itself returns a constant string and reflects nothing from the request (`server.js:58-60`), so an unauthenticated caller gains no data beyond the fixed body.

**Consequences to carry forward.**

- No request can be attributed to a caller: log lines carry method and target only (`server.js:46`), so there is no audit trail of who did what.
- No quota, throttling or per-principal isolation exists, so a single local client can monopolize the event loop.
- No cross-origin mechanism exists either: no CORS header is emitted and `OPTIONS` is answered `404`, so browser-based cross-origin callers are outside the supported surface.
- Any repurposing for network use requires TLS, authentication, authorization and rate limiting as a new design; section 1.3.2 classifies all four as out of scope, and section 5.3.4 records the residual risks of the current posture.

### 5.4.5 Performance Requirements and Service Levels

No service-level agreement is contracted: the product is a tutorial with no consumers to bind and no availability obligation. What the repository does provide is a set of acceptance bars and the measurements taken against them, recorded in the project guide's chapter 3 and reproduced below. They describe the delivered implementation, not a guarantee to any consumer.

| Measure | Bar used in acceptance | Recorded result | Note |
|---|---|---|---|
| Median request latency | 0.010 s | 0.000472 s | About 21× inside the bar, over a 1,500-request load run |
| Concurrency | 100 parallel requests | 100 of 100 answered `200` | No error responses under the tested burst |
| Warmed-memory retention | 10,240 KB delta | 1,860 KB delta, flat plateau to 8,000 requests | Confirms no per-request retention |
| Cold-start memory | 10,240 KB delta | 11,916 KB | Overshoots the bar for an implementation that retains nothing; tracked as open item N3 |
| Shutdown, idle sockets open | Bounded at ~1 s | 6–8 ms, exit status 0 | `closeIdleConnections()` removes the keep-alive wait |
| Shutdown, half-sent request head | Bounded at ~1 s | ~1,030 ms, exit status 0 | The grace timer, not Node's timeout, ends the wait |
| Acceptance volume | — | 117 of 117 checks passed in ~104 s | Includes 1,500 load requests on Node v22.23.5 |

A direct check in this environment reproduces the contracted behaviour: `GET /hello` → `200` (11 bytes), an unknown path → `404` (9 bytes), an unparsable target → `500` (21 bytes) with exactly one stderr line, and `SIGINT` → exit status 0 in about 5 ms.

**What determines the performance.** Four architectural properties do all the work: handlers are synchronous and I/O-free, so no request yields the event loop; response bodies are fixed literals of at most 21 bytes, written in a single `end` with no chunking or compression; no request-derived value is retained, so memory does not grow with traffic; and nothing calls out to a network or disk, so there is no dependency latency to bound. The corollary is the design's hard limit — any handler that blocked would stall every connection, because the process has a single event-loop thread and no worker, cluster or replication path.

**Timeouts and limits inherited from Node** (probed on Node v22.23.5; the application overrides none of them):

| Setting | Effective value | Effect |
|---|---|---|
| `server.keepAliveTimeout` | 5000 ms | How long an idle keep-alive socket is held — the interval the shutdown path short-circuits |
| `server.headersTimeout` | 60000 ms | Bound on receiving a complete request head; a client that stalls is dropped by Node |
| `server.requestTimeout` | 300000 ms | Bound on a whole request |
| `server.timeout` | 0 | No socket inactivity timeout beyond the two above |
| `http.maxHeaderSize` | 16384 bytes | Oversized headers are rejected with `431` before the handler runs |

### 5.4.6 Disaster Recovery Procedures

**Recovery model.** Restart is the entire procedure. Because the process holds no durable state — no database, no file, no cache, no session (`server.js:13-15`, and section 3.5) — there is nothing to restore, so the recovery point objective is not applicable and the recovery time objective is the time to start one process: one Node invocation, no install step, no dependency resolution and no migration. A restarted process begins from the same five constants and the same frozen route table, so it is behaviourally identical to the one that stopped.

| Failure | Detection | Recovery action | Data loss |
|---|---|---|---|
| Process killed or crashed | Missing request lines; process absent from `pgrep -f "node server.js"` | Start again with `node server.js`, `npm start` or `node .` | None from any store. Any uncaptured stdout since the last redirection is lost because the console is the only record |
| Port already in use | One stderr line naming the port, exit status 1 (`server.js:109-114`) | Free the port, or start on another with `PORT=<n>` | None |
| Invalid `PORT` value | One stderr line, exit status 1, empty stdout (`server.js:161-165`) | Correct the value (integer 1024–65535, or unset for 3000) | None |
| Shutdown appears to hang | No exit within about a second of `SIGINT` | None needed: the grace timer destroys remaining connections; a second `SIGINT` is absorbed by the latch | In-flight responses beyond the one-second window are cut, which the project guide records as an accepted risk for I/O-free handlers |
| Supervisor sends `SIGTERM` | Exit status 143 with no shutdown line | Send `SIGINT` instead for the graceful path; the README documents the signal, and `SIGTERM` handling is out of scope | In-flight responses are truncated by the default termination |
| `npm ci` fails on the tracked lockfile | npm reports the package-name mismatch | Start with `node server.js` or `npm start`, which need no install; regenerate or remove the lockfile before adding CI (project guide, risk table) | None |

**Not applicable: backups, replication and failover.** There is no persistent data to back up, no replica to promote and no secondary site; the system runs as one process on one host and a loopback listener cannot be failed over in any meaningful sense. Equally, there is no recovery from the one failure mode that would need it — the absence of automated regression checks means a bad edit is caught only by re-running the README's command set (project guide, chapter 6, "Accepted — by the zero-dependency mandate").


## 5.5 References

- `server.js` — the entire runtime: five constants (`:3-7`), the frozen route table (`:9-11`), module state (`:13-15`), `resolvePort` (`:17-43`), `logRequest` (`:45-47`), `sendText` (`:49-56`), `handleHello` (`:58-60`), `handleNotFound` (`:62-64`), `matchRoute` (`:66-68`), `handleRequest` (`:70-101`), `onListening` (`:103-105`), `onServerError` (`:107-115`), `onShutdownComplete` (`:117-123`), `onShutdownGraceExpired` (`:125-132`), `onSigint` (`:134-156`), `start` (`:158-175`) and its invocation at load (`:177`). Established the single-import, single-funnel, single-listener architecture; the absence of `process.exit()`, request-body reading and async constructs; and the Node 18.2.0 note that motivates capability detection (`:146`).
- `package.json` — manifest identity, `main`, the only `start` script, the `>=18.0.0` engine floor and the complete absence of a dependency block; basis for the zero-dependency and entry-point claims.
- `package-lock.json` — `lockfileVersion` 3 with the `hello_world` name (`:2,8`) and zero locked packages, contradicting the manifest and blocking `npm ci`.
- `README.md` — the operator contract: purpose and the "tutorial, not a production template" statement (`:16`), the output catalogue of seven line families (`:165-171`), the log-line format (`:131`), the response blocks and the note that `Date`, `Connection` and `Keep-Alive` are Node's (`:161`), the matching rules (`:88-91`), and the shutdown and `PORT` procedures (`:173-231`).
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — recorded execution evidence used for the acceptance bars and measurements: 117/117 checks over ~104 s (chapter 3), latency 0.000472 s against a 0.010 s bar, 100 of 100 concurrent `200`s, 1,860 KB warmed-memory delta against a 10,240 KB bar, 11,916 KB cold start (open item N3), shutdown 6–8 ms idle and ~1,030 ms against a half-sent request head (chapters 3 and 5), the unreachable failure branches and generic bind message (chapter 4), the `process.exit()` truncation measurement behind the exit-code decision (chapter 5, D3), and the risk register covering the engine floor, lockfile and plaintext loopback posture (chapter 6).
- `blitzy/` and `blitzy/documentation/` — contained no code, configuration or assets, only the project guide; established that no other documentation source exists.
- `LoginTest.java` — a twelve-line, non-compiling stub in package `com.blitzyTest` whose `main` body is the bare token `Web`; confirmed as inert and unreferenced by the runtime.
- `industry.csv`, `100Pages.pdf`, `demo.jpg`, `sample.doc`, `test.py.txt`, `test.txt.txt` — unreferenced artefacts of the original upload; no code path, manifest field or documentation section depends on them, and the two `.txt` files are zero bytes.
- Git history and refs (`main` at `1b53a21`, plus `origin/QA-16-july-branch` and `origin/blitzy-4b0953cf-0f64-4557-820e-1ca8449d57c0`) — established that the Express 5.2.1 variant (`9aeec53`, `a231af8`, `e73cbaf`) exists only on unmerged branches and is not an ancestor of `main`, which grounds ADR-001; also confirmed the framework-free rewrite `c2b3791` and the seven-field manifest rewrite `e2401fb`.
- Runtime probes in this environment (Node v22.23.5) — established the inherited HTTP limits the system relies on: `keepAliveTimeout` 5000 ms, `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `timeout` 0, `maxHeadersCount` null, `maxRequestsPerSocket` 0, `http.maxHeaderSize` 16384 bytes, and the presence of `closeIdleConnections`/`closeAllConnections`; plus a live lifecycle run on port 8341 confirming `200`/`404`/`500` behaviour, the single stderr line for an unparsable target, and exit status 0 within about 5 ms of `SIGINT`.
- Cross-referenced specification sections — `1.2 System Overview` for the authoritative component inventory and boundary table (component names reused verbatim in 5.2), `2.2 Functional Requirements Table` for the `F-001`–`F-016` requirement identifiers, and `3.5 Databases & Storage` for the no-persistence, module-scope-state-only finding.


# 6. SYSTEM COMPONENTS DESIGN

## 6.1 Core Services Architecture

### 6.1.1 Applicability Determination

**Core Services Architecture is not applicable for this system.**

The delivered system is one OS process executing one 177-line CommonJS file. It opens one TCP listener, serves one routed endpoint, imports one module (`http` from the Node.js standard library), makes no outbound call, and holds no durable state (`server.js:1,9-11,13-15,168,174`). A core services architecture presumes that a system is decomposed into separately deployable units that reach each other across a network; none of the four prerequisites of that premise holds here, and each was checked against the tree rather than assumed.

| Prerequisite of a services architecture | State in this repository | Evidence |
|---|---|---|
| Two or more independently deployable units, each with its own build and release lifecycle | Exactly one deployable artefact — `server.js` — plus a seven-field manifest with a single `start` script; no build output, container image, orchestration manifest or deployment descriptor exists | `package.json:5-11`; [3.6.3](#363-build-system-and-entry-points), [3.6.4](#364-containerization-infrastructure-as-code-and-cicd) |
| A network boundary between internal components, with a wire protocol, payload schema and version negotiation | Every internal seam is a synchronous function call in one event-loop turn; `server.js` contains no `async`, `await`, `Promise` or `.then(`, and no handler performs I/O | `server.js:66-101`; [5.1.1](#511-system-overview) |
| A remote dependency that would have to be discovered, load-balanced, retried or circuit-broken | No outbound call of any kind: no HTTP client, socket client, DNS lookup, broker or database driver; the single `require` is `http` | `server.js:1`; [5.1.4](#514-external-integration-points) |
| A routing, discovery or scaling layer in front of the instances | No registry, proxy, load balancer, autoscaler or health endpoint; the bind address is a module constant and every path other than `/hello` answers `404` by contract | `server.js:6,84,174`; [5.4.1](#541-monitoring-and-observability); [1.3.2](#132-out-of-scope) |

The term "service" therefore has exactly one referent in this repository: the process itself.

| Attribute of the single service | Value | Evidence |
|---|---|---|
| Deployment unit | One foreground `node server.js` process per running instance; started by `node server.js`, `node .` or `npm start` | `package.json:5-11`; [3.6.5](#365-deployment-topology-and-runtime-requirements) |
| Address and protocol | `127.0.0.1:<PORT>` over plaintext HTTP/1.1; unreachable from any other host because `HOST` is a constant passed to the only `listen` call | `server.js:6,174` |
| Contract surface | One routed endpoint (`GET /hello`) plus a catch-all; request bodies are never read or parsed | `server.js:9-11,84` |
| State | Server handle, resolved port and a shutdown latch; no durable or shared state to replicate | `server.js:13-15` |
| Operator surface | Seven line families on stdout/stderr and an exit status — the entire machine-visible state | `README.md:165-171`; `server.js:46,104,141,86,113,162` |

**The absence is by design, not an omission.** `README.md:16` states that the project "is a tutorial, not a production template: it has no database, no authentication and no external services", and `README.md:1-2` records its purpose as an integration test target ("test project for backprop integration. Do not touch!"). [1.3.2](#132-out-of-scope) records clustering, worker threads, multi-process scaling, reverse proxies, load balancers, API gateways, health endpoints and orchestration manifests as explicitly excluded. Even the alternative implementation preserved on the unmerged remote branches — commit `a231af8`, "Migrate server.js from Node http to Express with two GET endpoints", which declares Express `^5.2.1` — is a single `server.js` with two `app.get` handlers, a hardcoded `port = 3000` and one `app.listen` on loopback, so no branch of this repository has ever contained a second deployable unit. [3.6.5](#365-deployment-topology-and-runtime-requirements) draws the conclusion this section inherits: any step toward a network-facing, multi-service design "is a new design exercise rather than a deployment option".

**How the remainder of this section answers the assignment.** Because the requested areas are defined in terms of components that do not exist, each is answered on two planes: the in-process mechanism that performs the nearest equivalent function, and the plain statement of what is absent and what would have to change before it could exist. "Service component" throughout [6.1.2](#612-service-components) means one of the eight components inside `server.js` catalogued in [5.1.2](#512-core-components-table); the boundaries between them are function seams, not network boundaries. [6.1.5](#615-architecture-diagrams) renders the three required diagrams against this actual runtime rather than against a hypothetical distributed one, so a reader can see the single-process shape rather than an idealized service mesh.


### 6.1.2 Service Components

There are no service components in the distributed sense: nothing in the repository is separately deployable, separately addressable or separately versioned. The nearest structure is the eight components that share the single address space of `server.js`, catalogued in [5.1.2](#512-core-components-table) — configuration constants and route table, port resolver, bootstrap, router and dispatch, response funnel, endpoint handlers, request logger, lifecycle supervisor. The sub-sections below treat each required services-architecture concern against those in-process boundaries.

#### 6.1.2.1 Service Boundaries and Responsibilities

A boundary here is a function seam: a caller, a callee and a contract carried in the call's arguments and return value. Every seam is synchronous, in one thread, inside one event-loop turn.

| Seam (caller → callee) | Contract on the boundary | Failure behaviour | Evidence |
|---|---|---|---|
| Bootstrap → Port resolver | `resolvePort(rawValue)` returns `{ port }` or `{ error }`; never throws | One stderr line, `process.exitCode = 1`, and no server object is created | `server.js:17-43,159-165` |
| Bootstrap → HTTP server | `http.createServer(handleRequest)`; the router is registered as the only `request` listener | Bind failure is delivered to the `error` listener, which is attached before `listen()` | `server.js:168-174` |
| Router → Route table | `ROUTES.find` requires exact equality on method **and** parsed pathname; the table and its entry are frozen at definition | No match falls through to the catch-all `404` | `server.js:9-11,66-68,84` |
| Router → Endpoint handler | `handler(req, res)`, synchronous and total; no return value is consumed | A throw is contained by the router's `try`/`catch` and answered as a constant `500` | `server.js:58-64,79-81,85-100` |
| Endpoint handler → Response funnel | `sendText(res, status, body)` is the only response writer in the repository | A response already begun or ended is left untouched | `server.js:49-56` |
| Router → Failure path | Constant 21-byte `500`, or `res.destroy()` when headers were already sent | The process keeps serving; no failure state is retained | `server.js:85-100` |
| Router → Request logger | One stdout line written before any routing decision, called outside the `try` block | A throw inside the logger is not contained by the router's `catch` | `server.js:45-47,71,73` |
| Node runtime → Lifecycle supervisor | Callbacks for `listening`, `error`, `close` and the `SIGINT` signal | Idempotent latch on repeat signals; exit status is preserved across shutdown | `server.js:103-156,172-174` |

**No seam carries a wire contract.** None has a payload schema, content negotiation, version header, timeout, or remote failure mode; the only two failure modes that cross any boundary are a bind error and a throwing handler. Coupling is data coupling through arguments throughout. The only shared mutable state is the module-scope triple `server`, `port`, `shuttingDown` (`server.js:13-15`), read by the bootstrap and the lifecycle supervisor and by nothing else. Responsibility exclusivity is verifiable statically: one `createServer` site (`:168`), one `listen` site (`:174`), one `writeHead` site (`:54`), one `process.env` read (`:159`) and one signal registration (`:173`).

**What a boundary change would cost.** A new endpoint is a data edit to the frozen route table (`server.js:9-11`) and needs no new deployable unit, no registration and no redeploy of anything else. Conversely, reaching the listener from another host is a source change to the `HOST` constant (`server.js:6`), not a configuration or deployment change — which is the sharpest single indicator that no service boundary exists.

#### 6.1.2.2 Inter-Service Communication Patterns

All application-level interaction is a synchronous in-process function call. The only asynchronous seams are the four event callbacks Node invokes and the single shutdown timer.

| Interaction | Mechanism | Framing / guarantee | Evidence |
|---|---|---|---|
| Client → process | HTTP/1.1 request/response over TCP on loopback | `text/plain` with a body-derived `Content-Length`; Node adds `Date`, `Connection` and `Keep-Alive` | `server.js:6,54,174`; `README.md:133-161` |
| Router → handler | In-process call, no serialization | Request enters and leaves in one event-loop turn | `server.js:77-84`; [5.1.1](#511-system-overview) |
| Handler → response funnel | In-process call carrying `(statusCode, body)` where the body is a string literal | Fixed-length framing, never chunked; largest body is 21 bytes | `server.js:54,59,63,99` |
| Process → operator | Line-oriented UTF-8 on stdout and stderr, fire-and-forget | Seven line families; one line per handled request, one per failure | `server.js:46,104,141,86,113,162`; `README.md:165-171` |
| Supervisor → process | POSIX `SIGINT` in; exit status out | `0` clean shutdown, `1` configuration or bind failure, `143` on untrapped `SIGTERM` | `server.js:114,121,163,173` |
| Node runtime → application | Event callbacks: `request`, `listening`, `error`, `close` | One registration each; no polling, no long-poll, no callback chain | `server.js:103-115,143,168,172` |
| Application → event loop | One `setTimeout` for the shutdown grace window, immediately `unref()`'d | Cannot keep the process alive by itself | `server.js:154-155` |

**Absent patterns, stated plainly.** There is no message broker, queue, topic, RPC, gRPC, event bus, webhook, web socket or server-sent-event channel anywhere in the tree; the repository-wide search for broker, queue, socket-client and outbound-client references returns nothing, consistent with [1.3.2](#132-out-of-scope). No request body is ever consumed — `server.js` registers no `data` or `end` listener — so no streaming, chunking or back-pressure path exists between components; a request carrying a payload is answered without being read.

**Ordering and correlation.** The log line is written before routing and therefore before the response (`server.js:71` precedes `79-84`), which is what makes a logged request one the handler actually received. There are no correlation identifiers, so two concurrent requests can be distinguished only by their targets — the gap recorded in [5.4.2](#542-logging-and-tracing-strategy). Persistent connections are transport-level socket reuse by Node, not a session between components; Node's 5000 ms `keepAliveTimeout` governs their lifetime, and shutdown releases them explicitly ([5.4.5](#545-performance-requirements-and-service-levels); `server.js:147-149`).

#### 6.1.2.3 Service Discovery Mechanisms

No discovery mechanism exists. There is no registry, no DNS resolution, no sidecar, no configuration service and no mesh: the process cannot find another instance and cannot be found by one.

| Discovery concern | Mechanism present | Evidence | Consequence |
|---|---|---|---|
| Where the instance listens | `HOST` constant plus a validated `PORT`, announced once on stdout when `listening` fires | `server.js:6,17-43,103-105` | The address is operator knowledge, not a discoverable fact |
| Registration with a catalogue | None — no outbound call exists, so an instance cannot announce itself | `server.js:1`; [5.1.4](#514-external-integration-points) | No catalogue, no stale-entry handling, no TTL |
| Readiness and liveness probing | No health or status route; every path other than `/hello` is `404` by contract | `server.js:84`; [5.4.1](#541-monitoring-and-observability) | An HTTP status probe cannot separate healthy from unhealthy |
| Machine-readable state | Exit status only (`0`, `1`, `143`) | `server.js:114,121,163` | Readiness must be read from the startup line or inferred from process presence |
| Resolving another component | Not required — components are function references in one module | `server.js:66-101` | No naming, no resolution retry, no partial-failure mode |

The startup line `Server listening on port <PORT>` (`server.js:103-105`) is the only announcement the process makes, and it is addressed to a human reading a terminal: it is not a structured record, carries no address for any other component, and is emitted only after a successful bind. The documented workflows confirm this posture — the readiness check is to poll stdout for that line, and the only "lookup" documented anywhere is the operator-side `pgrep -f "node server.js"` used to recover a lost process id (`README.md:196`; [3.6.5](#365-deployment-topology-and-runtime-requirements)).

#### 6.1.2.4 Load Balancing Strategy

No load balancer exists at any layer, and the architecture actively prevents the configuration that would make one meaningful.

| Layer | Strategy present | Evidence | Consequence |
|---|---|---|---|
| Edge or reverse proxy | None: no nginx, HAProxy, gateway or proxy configuration in the tree; load balancing is recorded out of scope | [3.6.4](#364-containerization-infrastructure-as-code-and-cicd); [1.3.2](#132-out-of-scope) | No TLS termination, no fan-out, no health-based routing |
| One address, several instances | Impossible: a second bind on a held port produces one stderr line and exit status 1 | `server.js:107-115`; `README.md:101-111` | No port sharing, so instances cannot form a pool behind one address |
| Several instances | One distinct `PORT` per instance, all on loopback | `README.md:93-99`; [3.6.5](#365-deployment-topology-and-runtime-requirements) | Any balancing would be external and would require a `HOST` source change first |
| Concurrency inside one process | Node's event loop runs each request to completion; no worker pool, no yields | [5.1.1](#511-system-overview); [5.4.5](#545-performance-requirements-and-service-levels) | Effectively a run-to-completion queue in arrival order, not a distributor |
| Measured behaviour under a burst | 100 of 100 parallel requests answered `200`; median latency 0.000472 s against a 0.010 s acceptance bar | Project guide chapter 3, as recorded in [5.4.5](#545-performance-requirements-and-service-levels) | One process absorbs the tested burst without distribution |

The deliberate refusal of a second bind is the closest thing to a routing policy in the system: on `EADDRINUSE` the process reports the conflicting port and exits `1` rather than retrying, falling back to another port or continuing in a degraded state (`server.js:107-115,161-165`). That fail-closed choice rules out accidental dual-binding and silent traffic splitting, which is the correct behaviour for a single-instance tutorial and the wrong one for a service pool. The structural limit is stated in [5.4.5](#545-performance-requirements-and-service-levels): a single event-loop thread with no worker, cluster or replication path means one blocked handler would stall every connection.

#### 6.1.2.5 Circuit Breaker Patterns

No circuit breaker exists, and the pattern has no subject here: a breaker protects a caller from a failing remote dependency, and this process makes no outbound call ([5.1.4](#514-external-integration-points)). What the code does contain is a set of guards that bound the blast radius of a failure without ever opening a circuit.

| Guard present | What it protects | Behaviour | Evidence |
|---|---|---|---|
| Startup configuration validation | The listener socket | Rejects `PORT` before `createServer` is reached; one stderr line, exit `1` | `server.js:161-165` |
| Bind-failure classification | Operator diagnosis | `EADDRINUSE` gets a port-naming message; any other bind error gets a generic one; exit `1` | `server.js:107-115` |
| Per-request containment | The process | A throw is logged, answered with a constant `500`, and the process keeps serving | `server.js:85-100` |
| Response-funnel guard | The response | A response already begun or ended is left alone, so a late failure cannot duplicate it | `server.js:50-52` |
| Begun-exchange teardown | The socket | `res.destroy()` ends the exchange instead of completing it with a contradictory status | `server.js:94-97` |
| Shutdown latch | The lifecycle | A second `SIGINT` is a no-op, so `close` cannot run twice | `server.js:137-142` |
| Socket-release escalation | A stuck exit | Idle connections released, then all remaining connections after the grace window | `server.js:125-132,147-155` |

**Explicitly absent:** no failure counter, error-rate threshold, open/half-open/closed state machine, probe request, breaker timeout, bulkhead, semaphore or fallback dependency. The consequence is that an internal fault never suspends traffic — the failing request degrades to a constant `500` while the next request takes the identical path with no memory of the failure. That is acceptable precisely because of what is missing: each request is independent and I/O-free, there is nothing to shed load away from, and there is no downstream whose recovery a half-open probe could detect.

#### 6.1.2.6 Retry and Fallback Mechanisms

No retry logic exists anywhere in the system. `server.js` contains no loop over a remote call, no attempt counter, no backoff schedule and no jitter; the file's only timer is the shutdown grace window (`server.js:154-155`). Fallbacks that do exist are routing and failure-reporting fallbacks, not transport retries.

| Fallback | Trigger | Result | Evidence |
|---|---|---|---|
| Catch-all route | No table entry matches method and pathname | `404` with the 9-byte `Not Found` body | `server.js:62-64,84` |
| Constant failure body | Unparsable target, or any future handler throw | `500` with the detail-free 21-byte body; the cause goes to stderr only | `server.js:85-100` |
| Generic bind message | Bind error other than `EADDRINUSE` | `Failed to start server: <message>`, exit `1` | `server.js:111` |
| Exit-status preservation | Shutdown after an earlier failure | `0` is assigned only when no code was already written | `server.js:117-123` |
| Shutdown escalation ladder | Connections still open at `SIGINT` | `close()` → `closeIdleConnections()` → unref'd 1 s timer → `closeAllConnections()` | `server.js:143-155,125-132` |
| Port fallback | Any bind failure | None, deliberately: no second attempt and no alternate port, just one actionable line and exit `1` | `server.js:107-115,161-165` |

The shutdown escalation ladder is the only retry-shaped behaviour in the repository: one bounded pass that releases idle sockets and then, after `SHUTDOWN_GRACE_MS` (1000 ms, `server.js:7`), ends whatever remains, with the latch making it idempotent. Retrying a bind is deliberately refused; remediation is assigned to the operator, who is told exactly which port to free or replace (`README.md:230`). On the client side the server emits no `Retry-After` header and offers no retry guidance, but because every response is recomputed from constants on each request, repeating `GET /hello` is idempotent and therefore safe for any caller that chooses to retry.


### 6.1.3 Scalability Design

The system scales in exactly one dimension — more independent processes, each on its own loopback port — and does so manually, because nothing in the tree observes load, publishes a metric or reacts to one. The properties that would normally make scaling hard are absent rather than solved: there is no state to shard, no session to pin, no cache to warm and no dependency to saturate ([5.1.3](#513-data-flow-description)).

#### 6.1.3.1 Horizontal and Vertical Scaling Approach

| Scaling vector | Support in the repository | Mechanism | Limiting evidence |
|---|---|---|---|
| Vertical — more CPU per instance | None: the process is single-threaded and starts no workers | Node's event loop only; no `cluster`, no `worker_threads`, no `child_process` anywhere in the tree | `server.js:1,168`; [1.3.2](#132-out-of-scope); [5.4.5](#545-performance-requirements-and-service-levels) |
| Vertical — more memory or a faster core | Implicit; nothing caps either resource | Whole gain comes from a faster single core, since additional cores are unused by the application | [5.4.5](#545-performance-requirements-and-service-levels); no `maxConnections` or memory setting in `server.js` |
| Horizontal — several instances on one host | Supported, one process per port | Start another `node server.js` with a different `PORT`; instances share nothing and are interchangeable | `README.md:93-99`; `server.js:13-15`; [3.6.5](#365-deployment-topology-and-runtime-requirements) |
| Horizontal — instances on more than one host | Not supported without a source change | `HOST` is the module constant `127.0.0.1` passed to the only `listen` call; no bind address is configurable | `server.js:6,174`; [3.6.5](#365-deployment-topology-and-runtime-requirements) |
| Horizontal — orchestrated scale-out | Not supported | No container image, compose file, Kubernetes/Helm manifest, IaC template or deployment descriptor exists | [3.6.4](#364-containerization-infrastructure-as-code-and-cicd) |

Statelessness is what makes the manual pattern work at all: each instance rebuilds every response from five constants and a frozen route table, holds only a server handle, a port and a shutdown latch (`server.js:3-15`), and therefore requires no affinity, no hand-off and no warm-up. The corollary is that scale-out buys capacity for a workload that does not need it — a single instance already answered 100 of 100 parallel requests with a median latency of 0.000472 s on the acceptance host (project guide chapter 3, as recorded in [5.4.5](#545-performance-requirements-and-service-levels)).

#### 6.1.3.2 Auto-Scaling Triggers and Rules

No auto-scaling trigger or rule exists, because no signal a controller would consume is produced.

| Signal a scaling controller would need | Present | Evidence | What exists instead |
|---|---|---|---|
| HTTP readiness or health endpoint | No | `server.js:84`; [5.4.1](#541-monitoring-and-observability) — every non-`/hello` path is `404` by contract | The startup line on stdout, emitted once after the bind |
| Metrics: request rate, latency, error rate, CPU, queue depth | No | Six print sites only; no counter, histogram or exporter (`server.js:46,104,141,86,113,162`) | One unstructured stdout line per handled request |
| Load-balancer or registry membership signal | No | No proxy, registry or mesh in the tree ([3.6.4](#364-containerization-infrastructure-as-code-and-cicd)) | Operator-supplied port numbers |
| Graceful drain on a controller's stop signal | No | Only `SIGINT` is registered (`server.js:173`); `SIGTERM` is untrapped and exits `143` with no shutdown line | `SIGINT`, which is the signal a keyboard sends, not the one an orchestrator sends |
| Machine-readable lifecycle state | Partial | Exit status only: `0`, `1`, `143` (`server.js:114,121,163`) | Process presence plus stdout parsing |

The practical consequence is that scaling is an operator action: start another process with another `PORT`, and stop it with `SIGINT`. A controller could be built to key on process presence and log lines, but it would be reading an interface designed for a human, and the untrapped `SIGTERM` means a conventional orchestrator's stop would bypass the graceful path entirely.

#### 6.1.3.3 Resource Allocation Strategy

Allocation is static and entirely inherited: the application requests nothing, limits nothing, and configures no pool, queue or admission control.

| Resource | Allocation | Configuration point | Evidence |
|---|---|---|---|
| CPU | One event-loop thread per process; no worker pool and no thread configuration | None — the application makes no such call | `server.js:1,168`; [5.1.1](#511-system-overview) |
| Memory | No limit imposed; no allocation retained per request | None; measured cold start 11,916 KB, warmed delta 1,860 KB flat to 8,000 requests | Project guide chapter 3, per [5.4.5](#545-performance-requirements-and-service-levels) |
| Connections | No cap: `server.maxConnections` is never set, and no per-connection accounting exists | None | `server.js` contains no connection accounting; [1.3.2](#132-out-of-scope) |
| Sockets and request timeouts | Node defaults only: `keepAliveTimeout` 5000 ms, `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `server.timeout` 0, `maxHeaderSize` 16384 bytes | None overridden by the application | [5.4.5](#545-performance-requirements-and-service-levels) |
| Ports | Exactly one per instance, from `PORT`; 1024–65535 inclusive, below 1024 refused | `resolvePort` called once at startup | `server.js:4-5,17-43,159` |
| Shutdown timer | One 1000 ms grace timer per shutdown, `unref()`'d so it cannot hold the process open | The `SHUTDOWN_GRACE_MS` constant | `server.js:7,154-155` |
| Disk | None: the application never opens a file | None | No `fs` import anywhere; [3.5](#35-databases--storage) |

Because the workload allocates nothing per request and caps nothing, the only resource that grows without bound is the operator's console capture: one line per handled request, whose length is dominated by the request target logged verbatim (`server.js:46`). That growth is external to the process and must be bounded by redirection or log rotation on the host.

#### 6.1.3.4 Performance Optimization Techniques

The performance story is a set of omissions that happen to be optimizations: no I/O, no allocation, no framing overhead and no retained state.

| Technique | Implementation | Effect | Evidence |
|---|---|---|---|
| Run-to-completion handlers | Every handler is synchronous and total; the file contains no `async`, `await`, `Promise` or `.then(` | No request yields the event loop, so there is no interleaving cost and no partial state | `server.js:58-64,70-101` |
| Fixed-length response framing | One `writeHead` with `Content-Length` computed by `Buffer.byteLength`, then a single `end` | No chunked encoding, no compression, no second write, no flush heuristic | `server.js:49-56` |
| Bodies held as constants | Largest possible body is the 21-byte `500` body | Serialization and framing cost is constant and negligible | `server.js:54,59,63,99` |
| Request bodies ignored | No `data` or `end` listener is registered | No buffering, no parsing, no memory proportional to payload | `server.js` contains no request-body listener |
| No per-request retained state | Module scope holds only `server`, `port` and `shuttingDown` | Memory stays flat under sustained load | `server.js:13-15`; measured plateau in [5.4.5](#545-performance-requirements-and-service-levels) |
| Constant-time route lookup | `ROUTES.find` over a single frozen entry, keyed on exact method and pathname | Lookup cost is independent of traffic and of history | `server.js:9-11,66-68` |
| No transport security or compression work | Plaintext loopback, `text/plain`, no TLS, no gzip | No handshake, no cipher, no compressor in the path | `server.js:174`; [1.3.2](#132-out-of-scope) |
| Fast, bounded shutdown | `closeIdleConnections()` releases keep-alive sockets immediately; the unref'd timer bounds the rest | Measured 6–8 ms exit with idle sockets, ~1,030 ms worst case | `server.js:143-155`; [5.4.5](#545-performance-requirements-and-service-levels) |

The counterpart is the design's hard ceiling: because there is one thread and no worker path, any blocking call added to a handler would stall every connection on the instance ([5.4.5](#545-performance-requirements-and-service-levels)). Performance headroom today is a consequence of the handlers doing no work, not of any tuning.

#### 6.1.3.5 Capacity Planning Guidelines

The repository contracts no service level; the figures below are the project's own acceptance measurements on one host (project guide chapter 3, as recorded in [5.4.5](#545-performance-requirements-and-service-levels)) and should be re-measured on the target host, because the application emits no metric of its own.

| Planning input | Basis available | Guideline |
|---|---|---|
| Per-instance request capacity | Median 0.000472 s latency against a 0.010 s bar; 100 of 100 concurrent requests answered `200` | Plan one instance for the acceptance burst and above; treat the ten-millisecond bar, not the measured figure, as the planning number, since no latency is recorded in production |
| Instances per host | One port each from a 1024–65535 range (64,512 theoretical); ~11.9 MB cold-start RSS per instance | Bound instance count by memory and file descriptors, not by port number; each instance also holds one listening socket plus its accepted connections |
| Memory per instance | Cold start 11,916 KB; warmed delta 1,860 KB flat to 8,000 requests | Provision on the cold-start figure, then confirm the warmed plateau before adding instances to a host |
| Restart and drain budget | 6–8 ms shutdown with idle sockets; ~1,030 ms with a half-sent request head | Budget one second per instance stop, and expect the worst case whenever a client stalls mid-request |
| Log volume | One line per handled request on stdout, one per failure on stderr; target length is unbounded because it is logged verbatim | Size log capture on peak request rate, and rotate or truncate on the host — nothing in the process bounds it |
| Network and storage | Loopback only; no egress, no disk, no persistence | No bandwidth, egress or storage capacity planning applies; none of these resources is consumed |

Two planning rules follow from the absence of a queue and of any admission control. First, capacity is accept rate: there is no backlog to measure, so an instance is at capacity when latency degrades, and nothing sheds load before that point. Second, because scaling requires a new process on a new port and a client that knows which port to use, capacity added beyond one instance is only usable by a caller the operator has configured — the discovery gap recorded in [6.1.2.3](#6123-service-discovery-mechanisms).


### 6.1.4 Resilience Patterns

Resilience in this system means one thing: the single process survives a bad request and terminates predictably when told to stop. There is no second instance, no replica and no recovery site, so every pattern below operates inside one address space. The operator-facing recovery procedure itself is recorded in [5.4.6](#546-disaster-recovery-procedures); this sub-section records the pattern-level mechanisms and, for each, what has no counterpart.

#### 6.1.4.1 Fault Tolerance Mechanisms

| Fault | Containment mechanism | Blast radius | Evidence |
|---|---|---|---|
| Invalid `PORT` value | Rejected before `createServer` is reached; one stderr line, exit `1` | No socket is ever created, so nothing is half-initialised | `server.js:161-165,17-43` |
| Port already held, or any bind error | `error` listener attached before `listen()`; classified message; exit `1` | The instance never becomes reachable; other processes on the host are unaffected | `server.js:107-115,170-174` |
| Unparsable request target, or any handler throw | Router `try`/`catch`; constant `500`; process keeps serving | One request; the next request takes the identical path with no retained failure state | `server.js:85-100` |
| Throw after headers were sent | `res.destroy()` ends the exchange rather than completing it with a contradictory status | One connection | `server.js:94-97` |
| Malformed request line, unknown method token, headers over 16 KB | Node's parser answers `400`/`431`; the handler never runs and writes no log line | One connection; the application is not entered | `README.md:129`; [5.4.5](#545-performance-requirements-and-service-levels) |
| Client that stalls mid-request during shutdown | Unref'd 1000 ms grace timer, then `closeAllConnections()` | One connection; the exit is bounded at about one second | `server.js:125-132,154-155`; measured ~1,030 ms |
| Repeated `SIGINT` | `shuttingDown` latch; second signal returns immediately | No double `close`, no duplicate shutdown line | `server.js:137-142` |

**What is not tolerated, and by design.** `SIGTERM` is untrapped, so an orchestrator's stop terminates the process with status `143` and no drain ([1.3.2](#132-out-of-scope)). Nothing supervises the process from inside it: there is no watchdog, no self-restart, no supervisor unit and no restart policy, so a process that exits `1` on a bind failure stays down until an operator acts. Isolation is the OS process boundary, and the same single-threaded limitation that makes each request cheap makes the instance brittle to any future blocking call — one stalled handler would stall every connection on it ([5.4.5](#545-performance-requirements-and-service-levels)).

#### 6.1.4.2 Disaster Recovery Procedures

Recovery is a restart, and that is the whole procedure: the process holds no durable state, so there is nothing to restore, no migration to replay and no cache to rebuild. The recovery point objective is not applicable; the recovery time objective is one Node invocation, with no install step and no dependency resolution, because the file committed to Git is the artefact that executes ([3.6.3](#363-build-system-and-entry-points); [5.1.3](#513-data-flow-description)).

| Failure | Detection | Recovery action | Exposure |
|---|---|---|---|
| Process crashed or killed | Process absent; request lines stop | Start again with `node server.js`, `node .` or `npm start` | Uncaptured stdout since the last redirection is lost — the console is the only record |
| Bind failure on restart | One stderr line naming the port; exit `1` | Free the port, or start on another `PORT` | None |
| Rejected `PORT` after an edit | One stderr line; empty stdout; exit `1` | Correct the value (integer 1024–65535, or unset for 3000) | None |
| Host lost | No instance reachable | None available: the listener is loopback-only, so there is no remote instance to fail to | Total, until the host is rebuilt and the three files are placed on it |

Three properties make the restart reliable: the artefact is the running code, so no build or release step can diverge from it; the only configuration is one environment variable supplied at start, so there is no configuration store to restore; and a restarted process is behaviourally identical to the one that stopped because it starts from the same five constants and the same frozen route table (`server.js:3-11`). The corresponding gap is that recovery cannot be rehearsed automatically — the repository ships no test suite or health check, so confirming a recovery means re-running the documented command set by hand ([3.6.4](#364-containerization-infrastructure-as-code-and-cicd)).

#### 6.1.4.3 Data Redundancy Approach

There is no redundancy of any kind, because the system owns no durable data to replicate. The complete inventory of state is three module bindings, all rebuilt on every start.

| Data | Where it is held | Redundant copy | Loss exposure |
|---|---|---|---|
| Resolved port | Module binding `port`, echoed in the startup and bind-failure lines | No — re-derived from `PORT` at each start | None; it is recomputed (`server.js:14,159-167`) |
| Server handle and shutdown latch | Module bindings `server`, `shuttingDown` | No — recreated by `start()` | None; rebuilt at start (`server.js:13-15,168`) |
| Route table and constants | Frozen literals in `server.js` | Git is the only copy, and the working tree is the executing copy | Loss requires losing the source; redistribution is copying files (`README.md:30`) |
| Per-request data | Nothing retained beyond the response | Not applicable — no store, no cache, no session | None (`server.js:13-15`) |
| Request and failure logs | stdout and stderr only, never persisted in-process | No — whatever the operator redirects or the terminal keeps | Any uncaptured line is gone; rotation and durable retention are entirely the host's responsibility |

The recovery point objective is therefore not applicable and the redundancy factor is one. The consequence for operations is that console capture is the only durability mechanism the system has: an operator who redirects stdout to durable storage preserves the sole record of traffic, and one who does not has no history at all ([5.4.2](#542-logging-and-tracing-strategy)).

#### 6.1.4.4 Failover Configurations

No failover configuration exists: no standby process, no shared virtual address, no replica, no health-based reroute and no leader or lease mechanism. Failover is an operator restarting the process.

| Failover capability | Present | Evidence | Consequence |
|---|---|---|---|
| Standby or hot spare | No | No supervision, no second listener, no process manager unit in the tree ([3.6.4](#364-containerization-infrastructure-as-code-and-cicd)) | Recovery begins only when a human or an external supervisor acts |
| Address takeover | No — the `HOST` constant and a single `PORT` pin the instance to one loopback address | `server.js:6,174` | Nothing to move; a replacement takes the same address or a different one the caller must be told about |
| Overlap during replacement | Not on the same port: a second bind yields `EADDRINUSE` and exit `1` | `server.js:107-115` | Zero-downtime replacement on one port is impossible; a swap needs a different port or an accepted gap |
| Health-driven reroute | No health surface to drive it | `server.js:84`; [5.4.1](#541-monitoring-and-observability) | No traffic manager could decide when to shift load |
| Split-brain protection | Consequential | `server.js:107-115` | The refusal of a second bind on a held port makes dual ownership impossible |

The practical result is a cold restart: stop with `SIGINT` (bounded at about one second), then start again. Because a clean shutdown releases the port immediately — verified by rebinding straight after an exit `0` — the outage window is the gap between the two invocations rather than a lingering socket timeout. Everything that a failover configuration would otherwise provide is absent, which matches the finding in [5.4.6](#546-disaster-recovery-procedures) that a loopback listener cannot be failed over in any meaningful sense.

#### 6.1.4.5 Service Degradation Policies

Degradation is graded but narrow: the system chooses between refusing to start, serving with a constant failure response, and draining, and it offers nothing in between.

| Stage | Trigger | Behaviour | Evidence |
|---|---|---|---|
| Refuse to start | `PORT` absent-and-invalid, empty, non-numeric or out of range | One stderr line, exit `1`, no socket created — fail closed rather than defaulting | `server.js:161-165` |
| Fail fast | Any bind error | Classified stderr line, exit `1`, no retry and no alternate port | `server.js:107-115` |
| Degrade per request | Handler throw or unparsable target | Constant `500` with a detail-free body; the process continues to serve other requests | `server.js:85-100` |
| Abandon without misreporting | Throw after headers were sent | `res.destroy()`: the client sees a truncated exchange, never a contradictory status | `server.js:94-97` |
| Drain | `SIGINT` | Stop accepting, release idle sockets, let in-flight responses finish, exit `0` if no failure was recorded | `server.js:134-156,117-123` |
| Escalate | Connections still open after the grace window | `closeAllConnections()` ends them, so a stalled client cannot hold the exit | `server.js:125-132` |

**Absent degradation policies, stated explicitly:** no feature flags, no read-only or reduced-capability mode, no load shedding, rate limiting or per-client quota ([1.3.2](#132-out-of-scope)), no queue in which to buffer work, and no signal to the caller that the service is degraded — no `503`, no `Retry-After`, no status route. A caller therefore cannot distinguish a single failed request from an unhealthy instance, which is consistent with there being no health surface to consult. The one quality the ladder does preserve is confidentiality: degradation never discloses internals, because the `500` body is a constant and the cause is written to the operator's stderr alone (`server.js:86,99`).


### 6.1.5 Architecture Diagrams

The three diagrams required of this section are rendered against the delivered runtime rather than against a hypothetical distributed one. Each therefore shows a single process, and each explicitly marks the components a services architecture would place around it as absent — which is the finding the diagrams exist to communicate.

| Required diagram | Figure | What it renders | Primary sections supported |
|---|---|---|---|
| Service interaction | Figure 6.1-1 | The complete request path across the in-process component seams, with no outbound edge of any kind | [6.1.2](#612-service-components) |
| Scalability architecture | Figure 6.1-2 | One thread per process, one port per instance, and the manual scale-out vector on a loopback-only host | [6.1.3](#613-scalability-design) |
| Resilience pattern implementations | Figure 6.1-3 | The three guard tiers — startup, per-request, shutdown — with their latch, timer and escalation | [6.1.4](#614-resilience-patterns) |

**Figure 6.1-1 — Service interaction across the single process.** Every arrow between components is a synchronous in-process call inside one event-loop turn; the only edges leaving the process are console lines and the exit status. Nothing in the dashed group exists in the repository.

```mermaid
flowchart LR
    Client["HTTP client on loopback<br/>curl or test harness"]
    Env["PORT environment variable"]
    Console["Operator console<br/>stdout and stderr"]

    subgraph Proc["node server.js — one process, one address space"]
        Bootstrap["Bootstrap start()<br/>server.js:158-177"]
        Router["Router and dispatch<br/>server.js:70-101"]
        Logger["Request logger<br/>server.js:45-47"]
        Table["Frozen route table<br/>GET /hello only"]
        Hello["handleHello<br/>200 Hello world"]
        NotFound["handleNotFound<br/>404 Not Found"]
        Catch["Failure path<br/>constant 500 or res.destroy"]
        Funnel["Response funnel sendText<br/>server.js:49-56"]
        Bootstrap -->|"createServer + listen"| Router
        Router -->|"one line before routing"| Logger
        Router -->|"match method + pathname"| Table
        Table -->|"hit"| Hello
        Router -->|"no match"| NotFound
        Router -->|"throw"| Catch
        Hello --> Funnel
        NotFound --> Funnel
        Catch --> Funnel
    end

    subgraph Absent["Not present in the repository — no edge reaches these"]
        Registry["Service registry or discovery"]
        Balancer["Load balancer or reverse proxy"]
        Broker["Message broker or queue"]
        DataStore["Database, cache or object store"]
        RemoteSvc["Any outbound service dependency"]
    end

    Env -->|"read once at startup"| Bootstrap
    Client -->|"HTTP/1.1 request"| Router
    Funnel -->|"text/plain with Content-Length"| Client
    Logger --> Console
    Catch --> Console
    Bootstrap -->|"startup or bind-failure line"| Console
```

**Figure 6.1-2 — Scalability architecture.** Capacity is added by starting another process on another port, and only a caller already told which port to use can reach it: there is no distributor in front of the instances and no way to bind a second process to a port already held.

```mermaid
flowchart TB
    Client["Loopback client<br/>knows the port it was configured with"]
    Operator["Operator action<br/>start node server.js with a new PORT"]
    Blocked["Second bind on a held port<br/>one stderr line, exit status 1"]
    NoScale["Absent: registry, load balancer,<br/>autoscaler, health endpoint,<br/>metrics exporter"]

    subgraph Host["Single host — 127.0.0.1 only, no cross-host reachability"]
        subgraph Inst1["Instance 1 — PORT=3000"]
            Sock1["Listener 127.0.0.1:3000"]
            Loop1["Event loop, one thread<br/>run-to-completion handlers"]
            Sock1 --> Loop1
        end
        subgraph Inst2["Instance 2 — PORT=4000"]
            Sock2["Listener 127.0.0.1:4000"]
            Loop2["Event loop, one thread<br/>run-to-completion handlers"]
            Sock2 --> Loop2
        end
    end

    Client -->|"explicit port"| Sock1
    Client -->|"explicit port"| Sock2
    Operator -->|"manual scale-out"| Sock2
    Operator -.->|"attempted"| Blocked
    NoScale -.->|"would be required to route or scale"| Host
```

**Figure 6.1-3 — Resilience pattern implementations.** Three guard tiers bound every failure: configuration and bind guards before the socket exists, a per-request guard that keeps the process serving, and a shutdown ladder that cannot run twice and cannot be held open indefinitely.

```mermaid
flowchart TD
    subgraph Startup ["Startup guards"]
        Start["start() at module load<br/>server.js:177"]
        Port{"PORT valid — digits only,<br/>1024 to 65535?"}
        Reject["stderr: Invalid PORT value ...<br/>exit 1, no socket created"]
        BindErr{"bind error event raised?"}
        BindFail["stderr: Failed to start server ...<br/>exit 1"]
        Ready["Listening<br/>startup line on stdout"]
        Start --> Port
        Port -->|"no"| Reject
        Port -->|"yes"| BindErr
        BindErr -->|"yes"| BindFail
        BindErr -->|"no"| Ready
    end

    subgraph Request ["Per-request guards"]
        Parse{"Node parser accepts request?"}
        NodeReject["Node answers 400 or 431<br/>handler never runs, no log line"]
        Url{"new URL throws?"}
        Route["matchRoute then handler<br/>200 or 404 via sendText"]
        Ended{"response already ended?"}
        NoWrite["write nothing and return"]
        Sent{"headers already sent?"}
        Destroy["res.destroy — begun exchange torn down"]
        Resp500["sendText 500 Internal Server Error<br/>constant 21-byte body"]
        Parse -->|"no"| NodeReject
        Parse -->|"yes"| Url
        Url -->|"no"| Route
        Url -->|"yes"| Ended
        Ended -->|"yes"| NoWrite
        Ended -->|"no"| Sent
        Sent -->|"yes"| Destroy
        Sent -->|"no"| Resp500
    end

    subgraph Shutdown ["Shutdown ladder"]
        Sig{"SIGINT raised and latch clear?"}
        Absorbed["no-op — second CTRL+C absorbed"]
        Close["server.close + closeIdleConnections"]
        Timer["unref'd 1000 ms grace timer"]
        Force["closeAllConnections"]
        Exit0["exit status 0 unless a failure code was already set"]
        Sig -->|"no"| Absorbed
        Sig -->|"yes"| Close
        Close --> Timer
        Timer --> Force
        Force --> Exit0
    end

    Ready --> Parse
    Resp500 --> Sig
    Route --> Sig
    NodeReject --> Sig
```


### 6.1.6 References

- `server.js` — the entire runtime; cited for the constants and frozen route table (`:3-11`), module state (`:13-15`), port resolver (`:17-43`), request logger (`:45-47`), response funnel (`:49-56`), endpoint handlers (`:58-64`), router and dispatch including the failure path (`:66-101`), lifecycle supervisor (`:103-156`), bootstrap and listener (`:158-177`), and the `HOST` constant at `:6`
- `package.json` — the single `start` script (`:5-8`) and the `engines.node` floor (`:9-11`) that make one artefact the only deployable unit
- `README.md` — the tutorial-not-production statement (`:16`), copy-only distribution (`:30`), one-port-per-instance scale-out (`:93-99`), the documented `EADDRINUSE` outcome (`:101-111`), Node-side parser rejections (`:129`), the contracted response shapes (`:133-161`), the seven line families (`:165-171`), operator process lookup (`:196`) and bind-failure remediation (`:230`)
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — the acceptance measurements reused for capacity planning: median latency 0.000472 s, 100 of 100 concurrent requests answered `200`, warmed-memory delta 1,860 KB, cold-start RSS 11,916 KB, shutdown 6–8 ms idle and ~1,030 ms with a half-sent request head (chapter 3)
- `blitzy/documentation/` — the folder holding the generated project guide; it is the only non-source subtree in the repository
- `origin/QA-16-july-branch` (git ref, commit `a231af8`) — the unmerged Express 5 implementation with two `app.get` handlers, a hardcoded `port = 3000` and one `app.listen`, cited as evidence that no branch of this repository contains a second deployable unit

Cross-referenced specification sections, whose evidence this section reuses rather than restates:

- [1.3 Scope](#13-scope) — the explicit exclusion of clustering, worker threads, multi-process scaling, load balancers, health endpoints and orchestration
- [3.5 Databases & Storage](#35-databases--storage) — the absence of any store, which makes redundancy and recovery-point objectives inapplicable
- [3.6 Development & Deployment](#36-development--deployment) — the single-process topology, the absence of container, IaC and CI-CD artefacts, and the loopback-only reachability limit
- [5.1 High-Level Architecture](#51-high-level-architecture) — the eight in-process components, their line ranges and the internal seams that [6.1.2](#612-service-components) treats as service boundaries
- [5.4 Cross-Cutting Concerns](#54-cross-cutting-concerns) — the observability surface, the error-handling tiers, the Node timeout defaults, the measured performance figures and the restart-only recovery procedure


## 6.2 Database Design

### 6.2.1 Applicability Determination and Evidence

**Database Design is not applicable to this system.**

The delivered system is one 177-line CommonJS file executed as one OS process: it reads one environment variable, answers one routed endpoint from a string literal, writes one log line per request, and holds no record of anything it has handled (`server.js:1-177`). A database design specifies how persistent facts are modelled, keyed, indexed, partitioned, replicated, migrated and backed up. This repository has no persistent fact to model, so each prerequisite of the discipline was checked against the tree rather than assumed:

| Prerequisite of a database design | State in this repository | Evidence |
|---|---|---|
| A domain entity or record that outlives a request | None. The three bodies the server can emit are string literals in the source | `server.js:59,63,99` |
| A schema, table, collection or key space | None. No `.sql`, `.db`, `.sqlite`, `migrations/`, `schema/` or `models/` path exists in the working tree or in the added-path history of any branch | `git ls-files`; `git log --all --diff-filter=A` |
| A driver, client library, ORM or query builder | None. The only `require` in the repository is `http`; `package.json` declares no dependency block and the lockfile locks zero packages | `server.js:1`; `package.json:1-13`; `package-lock.json:6-12` |
| A connection string, credential or store endpoint | None. No `.env`, config file or secret literal exists anywhere in the tree | repository inventory; `server.js:159` is the only configuration read |
| A write path (insert, update, delete) | None. The process's only outputs are the HTTP response, stdout and stderr | `server.js:46,54,86,104,113,141,162` |
| A read path beyond constant lookup | None. `matchRoute` scans a frozen array of length one and the matched handler returns a literal | `server.js:9-11,66-68` |

A binary-safe sweep of all twelve tracked files for datastore products, drivers, ORMs, migration tools, queues, brokers, schema, partition, replication, backup, retention and audit vocabulary returns no functional hit. The only matches are prose: `README.md:16` ("it has no database, no authentication and no external services"), the phrase "query string" in a comment and in the documentation of matching rules (`server.js:75`; `README.md:88,131`), and unrelated text inside two unreferenced binary artefacts — `sample.doc`, an IEEE conference-paper template, and `100Pages.pdf`, a PDF-1.7 image document.

**A runtime probe confirms the same absence at the process boundary.** With the server listening on `127.0.0.1:8231`, its `/proc/<pid>/fd` directory held only the standard streams, redirect targets, pipes, `anon_inode:[eventpoll]`, `[io_uring]` and `[eventfd]` entries, and exactly one socket — the listener, recorded in `/proc/<pid>/net/tcp` as `0100007F:2027` in state `0A` (LISTEN). There was no open data file, journal, lock file or client connection to any store. A 1 MB `POST` body sent to `/hello` was answered `404` in 0.000970 s without being consumed, which shows there is no ingestion path in which data could be captured.

**The complete inventory of data the process touches.** This table is exhaustive: nothing else is held, at any moment, by any code path.

| Data item | Where it lives | Lifetime | Evidence |
|---|---|---|---|
| `PORT` as supplied | Local variables inside `resolvePort` | One startup call | `server.js:17-43,159` |
| Resolved port | Module binding `port`, assigned once | Process lifetime; echoed in the startup and bind-failure lines | `server.js:14,104,110,167` |
| Server handle | Module binding `server`, assigned once | Process lifetime | `server.js:13,168` |
| Shutdown latch | Module binding `shuttingDown` | Process lifetime; absorbs repeat signals | `server.js:15,137-142` |
| Route table (`method`, `path`, `handler`) | Frozen array literal | Module load to exit; immutable | `server.js:9-11` |
| Parsed request target | Local `URL` object in `handleRequest` | One request, then unreachable | `server.js:76` |
| Request log line (timestamp, method, target) | Formatted into one stdout write | One line; never accumulated in memory | `server.js:45-47` |
| Response body | String literal | One response write | `server.js:59,63,99` |

**The absence is by design, not an omission.** `README.md:16` states that the project "is a tutorial, not a production template: it has no database, no authentication and no external services", and `README.md:1-2` records its purpose as an integration-test target ("test project for backprop integration. Do not touch!"). §5.3.7 records the corresponding decision as **ADR-005 — "No persistence and no cache; module-scope state only"**, accepted because every response is a string literal and there is no entity, schema or record the system could hold. §3.5 reaches the same conclusion and §1.3.2 lists persistence among the explicitly excluded capabilities.

**How the remainder of this section answers the assignment.** Because the requested areas are defined in terms of objects that do not exist, each is answered on two planes: the nearest in-process mechanism that performs the equivalent function, and a plain statement of what is absent and what would have to change before it could exist. "Entity", "record" and "index" therefore refer to the in-memory structures catalogued in [6.2.2](#622-schema-design) — not to any stored object. [6.2.6](#626-database-diagrams) renders the three required diagrams against this actual model, so a reader sees the single-process shape rather than an idealized schema of tables that were never created. If persistence were ever required, none of the current code would constrain the choice: store, driver, schema and connection management are unconstrained decisions, consistent with the classification in §3.5.3 of persistence as a new design exercise rather than a configuration change.


### 6.2.2 Schema Design

No schema exists in the declarative sense: no table, column, type, constraint, index or version is defined anywhere in the tree, because there is no engine to define them to. What does exist is a small in-memory model — the frozen route-table entry declared at module load (`server.js:9-11`), the three mutable module bindings (`server.js:13-15`), the five immutable constants (`server.js:3-7`) and the transient locals of one request. The sub-sections below treat each required schema concern against that model, and whatever is stated here as "relation" or "key" is an object-reference relationship inside one address space, never a stored one.

#### 6.2.2.1 Entity Relationships

| Logical entity | Instances | Relationships | Evidence |
|---|---|---|---|
| Route table (`ROUTES`) | Exactly one, frozen at module load | Contains the route entries; the only lookup structure in the system | `server.js:9-11` |
| Route entry | Exactly one today | References exactly one handler; matched zero or one time per request | `server.js:10,66-68` |
| Handler function | One reachable from the table; the catch-all and failure bodies are invoked by the router directly | Called with `(req, res)`, synchronous and total | `server.js:58-64,79-84,99` |
| Process state | Exactly one per process | Holds the server handle, the resolved port and the shutdown latch | `server.js:13-15` |
| Request context | One per request, transient | Matched against zero or one route entry; emits exactly one log line; selects exactly one response body | `server.js:70-101` |
| Log record | One per handled request | Derived from the request context; no identity and no stored copy | `server.js:45-47` |

Every cardinality above is resolved by a function call or an object reference. The one relationship that can fail to resolve is the route match, where `ROUTES.find` returns `undefined` and the router takes the catch-all branch (`server.js:66-68,79-84`). There are no foreign keys, no referential-integrity constraints, no cascade or orphan rules, and no transactional boundary, because no entity outlives the request that created it. The view is rendered as Figure 6.2-1 in [6.2.6.1](#6261-schema-and-entity-relationship-view).

#### 6.2.2.2 Data Models and Structures

The route entry is the only record with named fields, and it is the closest thing in the repository to a data model:

| Field | Type | Constraint in force | Evidence |
|---|---|---|---|
| `method` | string | Literal `'GET'`; compared by exact, case-sensitive equality | `server.js:10,67` |
| `path` | string | Literal `'/hello'`; exact match on the parsed pathname, so a query string is ignored while a trailing slash or a different case does not match | `server.js:10,67,76-77` |
| `handler` | function reference | `handleHello`; synchronous and total, so it has no throw path of its own | `server.js:10,58-60` |

Module state is the only mutable structure, and each binding has exactly one mutation point:

| Binding | Type | Mutation point | Evidence |
|---|---|---|---|
| `server` | `http.Server` | Assigned once in `start()` | `server.js:13,168` |
| `port` | integer | Assigned once in `start()`, after validation | `server.js:14,167` |
| `shuttingDown` | boolean | Set `true` once, in `onSigint` | `server.js:15,142` |

The five constants complete the model; each carries a constraint that the code enforces rather than declares:

| Constant | Value | Enforcement | Evidence |
|---|---|---|---|
| `DEFAULT_PORT` | 3000 | Applied when `PORT` is unset | `server.js:3,18-20` |
| `MIN_PORT` / `MAX_PORT` | 1024 / 65535 | Inclusive range check before any socket is created | `server.js:4-5,38-40` |
| `HOST` | `'127.0.0.1'` | Passed as the only bind address; not configurable | `server.js:6,174` |
| `SHUTDOWN_GRACE_MS` | 1000 | Delay before remaining connections are destroyed | `server.js:7,154-155` |

Transient values are function-scoped and die with the call: `rawValue`, `received`, `trimmed` and `candidate` inside `resolvePort` (`server.js:22-42`), the `url` object and matched `route` inside `handleRequest` (`server.js:76-77`), the caught `error` in the failure path (`server.js:85-86`) and the unref'd `graceTimer` of a shutdown (`server.js:154-155`).

**The constraints the model enforces are the frozen literals themselves.** `Object.freeze` applied to the array and to its single entry (`server.js:9-11`) makes the route table immutable after load. Beyond that there is no uniqueness rule, no type check, no nullability rule, no default value, no field validation and no referential constraint, and no engine exists to validate any of them — the model is enforced solely by the code that reads it.

#### 6.2.2.3 Indexing Strategy

| Index concept | Present | Nearest mechanism in force | Evidence |
|---|---|---|---|
| Primary or unique key | No | The (`method`, `pathname`) pair behaves as a logical composite key, resolved by array scan | `server.js:66-68` |
| Secondary, covering or partial index | No | None; the matched handler supplies the body with no further lookup | `server.js:58-64` |
| Index structure (B-tree, hash, inverted, geospatial) | No | Linear scan of a frozen array | `server.js:67` |
| Planner, statistics, `EXPLAIN` | No | Scan cost is fixed by the array's length, which is one | `server.js:9-11` |
| Index maintenance, rebuild, bloat, vacuum | No | Immutability removes the need; the table cannot change while the process runs | `server.js:9-11` |

The lookup therefore costs one pair of string comparisons per request and is independent of traffic volume and of history. Its only scaling property is linear: had the table grown to *n* entries, `find` would cost *n* comparisons (`server.js:67`). **Uniqueness is not enforced** — two entries sharing a method and path would both be accepted, and the first declared would win — so the sole defence against a duplicate key is review of a five-line literal. No index, constraint or statistic is declared anywhere in the repository because there is no engine to declare it to.

#### 6.2.2.4 Partitioning Approach

| Partitioning concept | Present | Nearest mechanism in force | Consequence |
|---|---|---|---|
| Horizontal partitioning or sharding | No — no data to shard | The process is the partition boundary: each instance holds independent state and shares nothing | `server.js:13-15`; `README.md:93-99` |
| Vertical partitioning (column families, tablespaces) | No | Not applicable — no columns exist | — |
| Time-based partitioning or rollover | No | A timestamp is written per log line and never accumulated | `server.js:46` |
| Partition pruning or routing | Analogous only | The parsed pathname splits the request space into two disjoint sets: `/hello` answered `200`, every other path answered `404` | `server.js:77-84` |

Partitioning exists here as a process-level pattern rather than a storage pattern, matching [6.1.3.1](#6131-horizontal-and-vertical-scaling-approach). A second instance on a second port is a second partition of capacity with no shared mutable state, so there is no partition key to choose, no rebalancing to perform and no hot partition to detect. The single partitioning decision the code encodes is the routing split above: the request target is the only value that ever selects a code path.

#### 6.2.2.5 Replication Configuration

| Replication concept | Present | Evidence | Consequence |
|---|---|---|---|
| Primary/replica topology | No | No client, no replica set, no topology setting anywhere in the tree | Nothing to converge between nodes |
| Streaming replication, log shipping, quorum | No | No replication log, WAL or change stream exists | No lag to measure, no quorum to lose |
| Read replicas and read consistency | No | Every instance answers from its own constants | Reads are locally consistent by construction |
| Conflict resolution or last-writer-wins | No | No two instances can write to a shared record | Conflicts are impossible, not resolved |

Replicas are unnecessary rather than unimplemented. Each instance rebuilds its state from five constants and one frozen array (`server.js:3-11`), so any two instances start behaviourally identical, and because neither can mutate anything the other reads, they cannot diverge. The only replicated artefact is the source itself, and Git is its sole authority: `main` at `1b53a21` with eleven commits. Replication architecture is rendered as Figure 6.2-3 in [6.2.6.3](#6263-replication-architecture).

#### 6.2.2.6 Backup Architecture

| Asset | Backup mechanism | Restore procedure | Evidence |
|---|---|---|---|
| Route table, constants and handlers — the entire "schema" | Git history, eleven commits on `main` | Check out the commit, then `node server.js` | `server.js:3-11`; `README.md:30,36-44` |
| Runtime state (port, latch, server handle) | None — regenerated at each start | Restart the process | `server.js:13-15,158-175` |
| Request log lines | Operator's stdout capture, outside the process | Re-read the captured file | `server.js:46`; `README.md:165-171` |
| Volumes, dumps, WAL archives, snapshots | None exist | Not applicable | No storage artefact on any branch |

There is no backup job, schedule, retention window or restore drill in the tree, and nothing a backup would capture. The recovery point objective is not applicable; the recovery time objective is one `node server.js`, with no install step, because the file committed to Git is the artefact that executes (`README.md:30`). The only loss that is irrecoverable is console output the operator never redirected — and the project guide classifies that capture as local scratch that must not be committed, which fixes the durability boundary precisely: the system guarantees recovery of its behaviour, never of its history.


### 6.2.3 Data Management

There is no data lifecycle to manage, because no datum crosses a process boundary in either direction. What this sub-section documents is therefore the set of nearest equivalents: how a change to the in-memory model reaches a running process, what is versioned and what is not, where an activity record can go, how a request is answered without a store, and why the correct caching policy is none.

#### 6.2.3.1 Migration Procedures

| Kind of change | Procedure | Rollback | Evidence |
|---|---|---|---|
| Add, remove or alter a route | Edit the `ROUTES` literal, restart the process | Revert the edit and restart | `server.js:9-11` |
| Change the port policy | Edit `DEFAULT_PORT`, `MIN_PORT` or `MAX_PORT`, restart | Revert the constants and restart | `server.js:3-5` |
| Change the bind address | Edit the `HOST` constant, restart — a source change, not a configuration change | Revert and restart | `server.js:6,174` |
| Change shutdown timing | Edit `SHUTDOWN_GRACE_MS`, restart | Revert and restart | `server.js:7,154-155` |

There is no schema to migrate, so there is no migration script, no ordered migration set, no migration ledger, no forward/backward-compatibility window and no data backfill. The procedure is uniform and trivial: the model is a source literal, so a change is a code edit plus a restart, and rollback is the reverse edit plus a restart. Two properties follow. First, **no change takes effect without a restart** — there is no hot reload, no file watcher and no `SIGHUP` handler anywhere in the tree, so a long-running process keeps serving the constants it loaded. Second, **no upgrade can meet incompatible data**, because the process begins every start from the same five constants and one frozen array and carries nothing forward from the previous run (`server.js:177`).

#### 6.2.3.2 Versioning Strategy

| Versionable artefact | Identifier in force | Scheme | Evidence |
|---|---|---|---|
| Application package | `"version": "1.0.0"` | A SemVer-shaped literal, declared but unenforced — no tooling reads it | `package.json:3` |
| Lockfile identity | Name `hello_world`, version `1.0.0` | Contradicts the manifest name `nodejs-tutorial-hello-world` (gap G-1) | `package-lock.json:2-3,8-9` |
| Route table and data model | None | Modelled only by the source that declares it | `server.js:9-11` |
| HTTP API surface | None — `/hello` is unversioned and no version header or media-type negotiation exists | Path and header conventions unused | `README.md:64-91`; `server.js:54` |
| Stored data format | None | Nothing is stored, so no format version can exist | `server.js:13-15` |
| Source history | Git commits on `main` | No `CHANGELOG`, no tags, no release notes in the tree | repository inventory |

The only version in the repository describes the package, not the data, and nothing enforces even that: the two identifiers disagree, which is gap G-1 as recorded in [2.4.1](#241-implementation-considerations-by-feature). Because no data survives a restart, an upgrade has no compatibility surface — any version of this source can replace any other without a migration, a compatibility check or a data conversion. The API carries no version either, which is defensible only while the response bodies are constants: a caller cannot detect a version and does not need to.

#### 6.2.3.3 Archival Policies

| Record type | Produced at | In-process archival mechanism | Retention | Evidence |
|---|---|---|---|---|
| Request line (timestamp, method, target) | stdout, one per handled request | None — fire-and-forget write | Whatever the operator captures or the terminal keeps | `server.js:45-47` |
| Startup and shutdown notices | stdout, once each | None | Same | `server.js:103-105,141` |
| Failure lines | stderr, once per failure | None | Same | `server.js:86,113,162` |
| Application data | Does not exist | Not applicable | Not applicable | — |

Nothing is archived by the system, and nothing can be: there is no file sink, no rotation, no truncation, no compression, no tiering and no deletion path. The only record that could ever need archiving is the console capture, and the project guide treats it as local scratch that must not be committed, which places it firmly outside the system under host control. One property deserves note: the log line's length is unbounded because the request target is written verbatim (`server.js:46`), so captured volume grows with both request count and target length — the system's only unbounded growth vector, and it lives outside the process. Consistent with [3.5.3](#353-caching-and-storage-services), the console is the sole output channel.

#### 6.2.3.4 Data Storage and Retrieval Mechanisms

The retrieval path is short enough to state in full, and it never leaves memory:

| Step | Mechanism | Evidence |
|---|---|---|
| Receive | Node's HTTP parser accepts the request line and headers; the body is never read — no `data` or `end` listener is registered | `server.js:1,70` |
| Parse the target | `new URL(req.url, 'http://127.0.0.1')`, so the pathname is extracted and the query string is discarded | `server.js:76` |
| Match | `ROUTES.find` compares the method and the parsed pathname by exact equality | `server.js:66-68,77` |
| Retrieve | The matched handler returns a string literal; no store is consulted and no value is deserialized | `server.js:58-64` |
| Emit | One `writeHead` carrying the status, `Content-Type: text/plain` and a `Content-Length` derived from `Buffer.byteLength`, then one `end` | `server.js:49-56` |

There is no write path for data. The three writes the process performs are the response onto the socket, one stdout line per handled request and one stderr line per failure (`server.js:46,54,86,113,162`). No file is created, opened for writing, renamed or deleted; no temporary artefact is produced; no value survives the request that produced it. The measured behaviour confirms the shape: a 1 MB `POST` body sent to `/hello` was answered `404` in 0.000970 s, because the payload is never consumed and therefore cannot be stored. Request-derived data is read-only inside the process — the pathname drives routing and nothing else, and no request value is reflected into a response.

#### 6.2.3.5 Caching Policies

| Cache tier | Present | Evidence | Consequence |
|---|---|---|---|
| Application cache (memoisation, LRU, TTL) | No | No map, no TTL constant and no eviction logic; the 1000 ms `SHUTDOWN_GRACE_MS` is a shutdown timer, not a cache lifetime | `server.js:7,154-155` |
| HTTP cache directives | No | Responses carry only status, `Content-Type` and `Content-Length`; a probe sending `If-None-Match` and `If-Modified-Since` returned no `ETag`, `Cache-Control`, `Last-Modified`, `Expires` or `Vary` header | `server.js:54`; `README.md:161` |
| Conditional request handling | No | Neither validator is consulted, and `/hello` always answers `200` | `server.js:58-60` |
| Session or token store | No | There is no authentication surface, so there is no session to cache | — |
| Transport-level connection reuse | Yes, delegated to Node | Idle sockets are released at shutdown | `server.js:143-149` |
| Warm in-memory state | Yes, by construction | Constants and the frozen table are resident from module load, so the first request costs the same as any later one | `server.js:3-11` |

The caching policy is none, and that is the correct policy rather than an omission: a cache would add invalidation logic in front of a lookup whose entire cost is dereferencing a string literal (`server.js:59,63,99`). Correctness never depends on caching behaviour either, because the bodies are constants — an intermediary that cached any response could not serve a stale one. The only reuse the system relies on is transport-level keep-alive, which is Node's and is bounded by its 5000 ms `keepAliveTimeout`.


### 6.2.4 Compliance Considerations

Compliance obligations attach to data the system holds. This system holds none, so the obligations reduce to a single question — what the operator does with the console output — plus the standing constraints that make the absence durable. Each area below states the rule in force, and the one place where a real obligation can arise.

#### 6.2.4.1 Data Retention Rules

| Dataset | Retained by the system | Retention period in force | Evidence |
|---|---|---|---|
| Domain or business records | None exist | Not applicable | `server.js:13-15` |
| Request log lines | Not retained in process | Unbounded; governed solely by the operator's capture | `server.js:45-47` |
| Configuration (`PORT`) | Held for the process lifetime | The life of the process; re-read at each start | `server.js:14,159` |
| Response bodies | Constants in the source | As long as the source exists in Git | `server.js:59,63,99` |

No retention schedule, ageing rule, purge job or erasure endpoint exists, because no record is retained to which one could apply. The single obligation that can arise is on the operator's capture file, which sits outside the system and outside its control: deleting that file and restarting the process erases every trace the system produced, and there is no second store to purge. This bounded surface is a direct consequence of the design recorded in ADR-005 (§5.3.7).

#### 6.2.4.2 Backup and Fault Tolerance Policies

| Failure | Tolerance mechanism | Data loss | Evidence |
|---|---|---|---|
| Throwing handler, or unparsable request target | Router `try`/`catch`; constant `500`; process keeps serving | None — nothing was stored | `server.js:85-100` |
| Malformed request line, unknown method, oversized headers | Node's parser answers `400`/`431` before the handler runs | None; no log line is even written | `README.md:129` |
| Port already held | One stderr line, exit `1`, no retry and no fallback port | None | `server.js:107-115` |
| Process killed, host lost | Restart from source; no restore step exists | Console output not redirected since the last capture | [6.1.4.2](#6142-disaster-recovery-procedures) |
| Client stalls mid-request during shutdown | Unref'd 1000 ms grace timer, then `closeAllConnections()` | None | `server.js:125-132,154-155` |

The recovery point objective is not applicable and the recovery time objective is one `node server.js`, as [6.1.4.2](#6142-disaster-recovery-procedures) records. No snapshot, dump, WAL archive or restore drill exists, and none could: there is nothing to include in a backup. Fault tolerance is confined to keeping the single process serving through a bad request and letting it stop predictably.

#### 6.2.4.3 Privacy Controls

| Privacy control | State | Evidence |
|---|---|---|
| Data minimisation | Achieved by omission: request bodies are never read, query strings are never parsed for storage, and no cookie, identifier or session is issued | `server.js:76`; no `data`/`end` listener exists |
| Storage limitation | Nothing is stored, so nothing can be over-retained | `server.js:13-15` |
| Purpose limitation and consent | No collection occurs, so there is no purpose to declare and nothing to consent to | — |
| Third-party transfer | None: no outbound call of any kind exists in the source | `server.js:1` |
| Right-of-erasure interface | Not needed; erasure is deleting the operator's capture and restarting | `server.js:45-47` |

**The one genuine privacy surface is the request log line.** `logRequest` writes the raw request target verbatim (`server.js:46`) with no redaction and no escaping, so a client that puts data in a path — `GET /hello?email=…` — causes that data to appear in the operator's capture. Two facts bound the exposure. The listener is loopback-only by constant (`server.js:6,174`), so only a local caller can supply such a target; and the application never persists the line itself, so the exposure exists only if the operator redirects output and keeps it. The contrast with the port path is deliberate and worth recording: rejected `PORT` values have their control characters escaped so a rejection stays one line (`server.js:22-26`), while the logged target does not — the accepted low-severity asymmetry recorded in §5.3.4.

#### 6.2.4.4 Audit Mechanisms

| Audit question | Mechanism in force | Durability | Evidence |
|---|---|---|---|
| Who made the request? | No identity is established anywhere | Not applicable | No authentication surface exists |
| What was requested? | One stdout line: ISO-8601 timestamp, method and raw target | Not durable in process | `server.js:45-47` |
| What was returned? | The status is never logged; a `404` and a `200` leave identical record shapes | Not durable | `server.js:54,84` |
| Did the process fail? | One stderr line plus exit status `1` | Process lifetime | `server.js:113,163` |
| Was a request mishandled? | `Request handling failed: <message>` on stderr; the client sees a constant `500` | One line, no stack | `server.js:86,99` |

The system produces an activity log, not an audit trail. It carries no actor, no outcome, no correlation identifier and no integrity protection, and its record length is at the caller's discretion because the target is written verbatim. There is no exporter, no file sink, no syslog destination and no alerting in the tree, so anything audit-grade would require an external collector reading the console — and would still lack the outcome field. This is consistent with [5.4.2](#542-logging-and-tracing-strategy).

#### 6.2.4.5 Access Controls

| Control plane | Mechanism | Evidence |
|---|---|---|
| Database users, roles, grants, row-level security | Not applicable: no database exists and no credential appears anywhere in the tree | `package.json:1-13`; credential sweep over all source and documentation files |
| Network reachability of the listener | `HOST` is the constant `127.0.0.1` passed to the only `listen` call; not configurable | `server.js:6,174` |
| Privilege requirement | Range check starts at 1024, so the process never needs elevation | `server.js:4,37-40` |
| Authentication and authorization of callers | None: every caller that reaches the socket is served the same constant | `server.js:58-64` |
| Protection of the only durable artefact | The source tree, protected by host filesystem permissions and Git access | repository inventory |
| Access to the activity record | Whoever can read the terminal or the redirect target; no access log of the console exists | `server.js:46` |

Access control in this system is entirely infrastructural — the OS account that runs the process, the host's filesystem permissions on the source, and the loopback boundary. There is no application principal, no token, no session and no authorization decision anywhere in the code, which is the accepted posture recorded as ADR-009 in §5.3.7 and bounded by [1.3.2](#132-out-of-scope).


### 6.2.5 Performance Optimization

The performance properties of a data tier are absent along with the tier, and what remains is measured rather than asserted: median latency 0.000472 s against a 0.010 s acceptance bar, 100 of 100 concurrent requests answered `200`, and a warmed resident-memory delta of 1,860 KB that stays flat to 8,000 requests (project guide chapter 3, as recorded in [5.4.5](#545-performance-requirements-and-service-levels)). Each required area below names the nearest mechanism in force and why the optimisation it usually describes has no subject here.

#### 6.2.5.1 Query Optimization Patterns

| Optimisation concern | Approach in force | Effect | Evidence |
|---|---|---|---|
| Lookup cost | Linear scan of a frozen one-entry array, comparing method and parsed pathname | Constant per request; independent of traffic and history | `server.js:66-68` |
| Serialisation | Bodies are string literals; `Content-Length` from `Buffer.byteLength` | No encoder, no per-byte allocation, no serialisation library | `server.js:54` |
| Framing | One `writeHead` followed by one `end` | No chunked encoding, no compression, no flush heuristic, no second write | `server.js:49-56` |
| Round trips per request | Zero: no store is consulted, so there is no connection, no query, no plan and no network hop | Latency is the cost of a function call and one socket write | `server.js:58-64` |
| Payload handling | Request bodies are never read | No buffering, no parsing, no memory proportional to payload | no `data`/`end` listener exists |

There is no query to optimise: no plan to inspect, no N+1 pattern to eliminate, no join to reorder, no index scan to convert into a seek, and no statement cache to warm. The one optimisation the code does embody is skipping work altogether — the matched handler holds no reference to request data other than the routing decision, so the response construction is a constant.

#### 6.2.5.2 Caching Strategy

| Strategy | Decision | Rationale | Evidence |
|---|---|---|---|
| Result or query cache | None | Recomputation is a reference to a string literal; a cache would add lookup and invalidation cost to a no-cost operation | `server.js:59,63,99` |
| Prepared statements or plan cache | None | No statement and no engine exist | — |
| HTTP cache directives | None emitted | Validators would be noise because the bodies never change, and their absence guarantees no intermediary can serve a stale response | `server.js:54` |
| Warm in-memory state | Constants and the route table resident from module load | The first request costs the same as the ten-thousandth | `server.js:3-11` |
| Runtime memory profile | No per-request retention | Warmed delta 1,860 KB flat to 8,000 requests; cold start 11,916 KB is the measurement-protocol gap G-3 | project guide chapter 3; [3.5.2](#352-data-persistence-strategy-and-runtime-state) |

The caching strategy is therefore none, and it is the optimal one for this workload: every response is recomputed from constants at negligible cost, so a cache could only introduce staleness and invalidation without removing any work.

#### 6.2.5.3 Connection Pooling

| Pool concern | State | Mechanism in force | Evidence |
|---|---|---|---|
| Outbound client pool | None | No outbound connection of any kind exists | `server.js:1` |
| Inbound connection management | Node's server socket lifecycle; no pool object and no cap | `server.maxConnections` is never set (undefined on Node v22.23.5); `keepAliveTimeout` 5000 ms, `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `maxHeaderSize` 16384 bytes | `server.js:168,172-174` |
| Reuse across requests | Transport-level keep-alive | Measured: two sequential requests completed over one TCP connection, the second reporting zero new connects | probe on a live instance |
| Idle and straggler release | Explicit at shutdown | Idle sockets closed first, all remaining sockets destroyed after the grace window | `server.js:143-149,125-132` |

There is nothing to pool. The only sockets the process owns are accepted client connections, whose lifetime and reuse Node manages, and the process holds no client connection to a store, so no pool sizing, exhaustion, lease timeout or leak-detection concern arises. The absence of a connection cap is the one genuine capacity caveat: a local client can open connections without limit, and because handlers are run-to-completion on a single thread there is no admission control beyond Node's own timeouts (see [6.1.3.3](#6133-resource-allocation-strategy)).

#### 6.2.5.4 Read/Write Splitting

| Splitting concern | Present | Reason | Evidence |
|---|---|---|---|
| Read replicas and read routing | No | No read path to a store exists | `server.js:58-64` |
| Write primary and write routing | No | No write path exists; the only outputs are the response, stdout and stderr | `server.js:46,54` |
| Read/write divergence or routing logic | No | One code path answers every request | `server.js:70-101` |
| Cross-instance consistency model | Not applicable | Instances share no mutable state, so no staleness window can open | `server.js:13-15` |

Reads and writes would have to exist before they could be split. The nearest analogue is that the entire system is read-only in the storage sense: every request reads constants, no operation can mutate shared state, and two instances therefore cannot disagree. Load is not directed to different nodes by operation type but by the client's choice of port, which is why [6.1.2.4](#6124-load-balancing-strategy) finds no distributor at any layer.

#### 6.2.5.5 Batch Processing Approach

| Batch mechanism | Present | Evidence |
|---|---|---|
| Scheduler, cron or periodic job | None; the only timer in the file is the unref'd 1000 ms shutdown grace timer | `server.js:7,154-155` |
| Queue, worker pool or consumer | None; no broker, producer or worker exists | `server.js:1-177` |
| Bulk insert, update, export or ETL | None; there is no dataset to move | `server.js:13-15` |
| Unit of work | One request, executed to completion in a single event-loop turn | `server.js:70-101` |
| Bulk-shaped workload observed | 100 parallel requests all answered `200`; the acceptance run issued 1,500 load requests | project guide chapter 3; [5.4.5](#545-performance-requirements-and-service-levels) |

The system has no batch layer because it has no dataset, and it needs none: each request is independent and idempotent, so there is no accumulating work to amortise. Any future batching — bulk ingestion, scheduled archival, compaction — would have to introduce the store first, at which point the batch boundary, checkpointing and partial-failure semantics would all become new design decisions rather than existing behaviour.


### 6.2.6 Database Diagrams

The three diagrams required of this section are rendered against the model that actually exists rather than against a hypothetical schema. Each shows the same small in-memory structure from a different angle, and each marks the data-tier components a database design would place around it as absent — which is the finding the diagrams exist to communicate.

| Required diagram | Figure | What it renders | Primary sections supported |
|---|---|---|---|
| Database schema and ERD | Figure 6.2-1 | The complete record graph of the process: route table, route entry, module state, per-request context, with no keys and no persisted entity | [6.2.2.1](#6221-entity-relationships), [6.2.2.2](#6222-data-models-and-structures) |
| Data flow | Figure 6.2-2 | The single read path from socket to response, with no read or write edge into any store | [6.2.3.4](#6234-data-storage-and-retrieval-mechanisms) |
| Replication architecture | Figure 6.2-3 | One source of truth, independent loopback instances that share no state, and restart as the only copy mechanism | [6.2.2.5](#6225-replication-configuration) |

#### 6.2.6.1 Schema and Entity-Relationship View

**Figure 6.2-1 — Entity-relationship view of the only record graph in the system.** There are no primary keys, no foreign keys and no stored attributes: every cardinality shown is an object reference or a per-request relationship inside one address space, and the attributes listed are descriptive labels rather than persisted columns. The dashed edge marks the one relationship that may resolve to nothing, which is the catch-all path.

```mermaid
erDiagram
    PROCESS_STATE ||--|| SERVER_HANDLE : holds
    PROCESS_STATE ||--|| PORT_VALUE : resolves
    PROCESS_STATE ||--|| SHUTDOWN_LATCH : sets
    ROUTE_TABLE ||--|| ROUTE_ENTRY : contains
    ROUTE_ENTRY ||--|| HANDLER : references
    REQUEST_CONTEXT }o..o| ROUTE_ENTRY : matches
    REQUEST_CONTEXT ||--|| LOG_RECORD : emits
    REQUEST_CONTEXT ||--|| RESPONSE_BODY : selects

    PROCESS_STATE {
        string durability
    }
    ROUTE_TABLE {
        string mutability
    }
    ROUTE_ENTRY {
        string method
        string path
        string handler
    }
    REQUEST_CONTEXT {
        string parsedTarget
    }
    LOG_RECORD {
        string timestamp
        string method
        string target
    }
```

The entity attribute blocks carry one label each on purpose: `PROCESS_STATE.durability` is "process lifetime only" and `ROUTE_TABLE.mutability` is "frozen at module load", which is the whole schema contract. A conventional ERD would show types, keys and nullability; none of those exist here, because nothing is declared to an engine that could enforce them (see [6.2.2.2](#6222-data-models-and-structures)).

#### 6.2.6.2 Data Flow Diagram

**Figure 6.2-2 — The request data path, with the absent data tier.** Every edge inside the process is a synchronous call in one event-loop turn; the only edges leaving it are the response and the console lines. No edge reaches the dashed group, which is why the section opens by declaring the discipline inapplicable.

```mermaid
flowchart LR
    Client["HTTP client on loopback"]
    Env["PORT environment variable"]
    Console["Operator console<br/>stdout and stderr"]

    subgraph Proc["node server.js — one process, one address space"]
        Resolve["resolvePort<br/>server.js:17-43"]
        Parse["new URL(req.url, base)<br/>server.js:76"]
        Match["matchRoute — exact method and pathname<br/>server.js:66-68"]
        Table["Frozen ROUTES table<br/>one entry: GET /hello"]
        Handler["handleHello / handleNotFound<br/>string-literal bodies"]
        Log["logRequest — one line before routing<br/>server.js:45-47"]
        Funnel["sendText — writeHead plus end<br/>server.js:49-56"]
        Resolve --> Parse
        Parse --> Log
        Log --> Match
        Match --> Table
        Table --> Handler
        Handler --> Funnel
    end

    subgraph AbsentTier["Absent data tier — no edge reaches any of these"]
        CacheTier["Cache or session store"]
        DbTier["Relational or document database"]
        BlobTier["Object or blob storage"]
        FileTier["Data file, journal or lock file"]
        QueueTier["Queue, broker or ETL job"]
    end

    Env -->|"read once at startup"| Resolve
    Client -->|"request line and headers<br/>body never read"| Parse
    Funnel -->|"text/plain with Content-Length"| Client
    Log --> Console
```

The flow is unidirectional in the sense that matters for a data design: data enters, selects a constant, and leaves. Nothing is written that a later request could read, so the diagram has no backward edge — there is no read-after-write path to draw.

#### 6.2.6.3 Replication Architecture

**Figure 6.2-3 — Replication architecture: none, and none needed.** Each instance is a complete, independent copy of the same source; no instance holds a replica of another's state, and the only propagation mechanism is copying files and starting a process. The dashed group lists the components a replicated topology would require.

```mermaid
flowchart TB
    Source["Git working tree — server.js<br/>five constants, one frozen route entry"]
    Fresh["Restarted process<br/>state rebuilt from source"]

    subgraph Host["Single host, loopback only"]
        subgraph I1["Instance 1 — PORT=3000"]
            L1["Listener 127.0.0.1:3000"]
            S1["Module state: server, port, shuttingDown"]
            L1 --> S1
        end
        subgraph I2["Instance 2 — PORT=4000"]
            L2["Listener 127.0.0.1:4000"]
            S2["Module state: server, port, shuttingDown"]
            L2 --> S2
        end
    end

    Source -->|"copy files and start"| L1
    Source -->|"copy files and start"| L2
    Source -->|"restart after any failure"| Fresh

    subgraph AbsentReplication["Not present in the repository"]
        Topology["Primary and replica topology"]
        WAL["Replication log, WAL or change stream"]
        Quorum["Quorum, lag monitoring or promotion"]
        Failover["Health-driven failover"]
    end
```

The two instances in this figure are drawn side by side precisely because they never communicate: they share no store, exchange no change stream and cannot detect one another, so a write to one is invisible to the other and no conflict is possible. That is what makes replication a non-subject here — the replica set would have nothing to replicate, and a restart reproduces the state exactly from the same literals (`server.js:3-11,158-177`).


### 6.2.7 References

- `server.js` — the entire runtime and the only structured data model: constants (`:3-7`), the frozen route table and its single entry (`:9-11`), module state (`:13-15`), the port resolver and its control-character escaper (`:17-43`), the request logger that writes the target verbatim (`:45-47`), the single response funnel (`:49-56`), the two endpoint handlers (`:58-64`), routing by exact method and parsed pathname with the catch-all (`:66-84`), the failure path and its constant body (`:85-100`), the startup notice (`:103-105`), bind-failure reporting (`:107-115`), and the lifecycle supervisor with its socket-release escalation (`:117-156,158-177`)
- `package.json` — the seven-field manifest with no dependency block, one `start` script, package version `1.0.0` and the `engines.node` floor (`:1-13`); establishes that no driver or ORM can be resolved
- `package-lock.json` — `lockfileVersion` 3 locking zero packages and declaring the contradicting name `hello_world` (`:2-12`); evidence for the versioning and gap G-1 findings
- `README.md` — the tutorial-not-production statement that no database exists (`:16`), copy-only distribution with no install step (`:30`), entry points and one-port-per-instance execution (`:36-44,93-99`), matching rules for query string, trailing slash and case (`:85-91`), the Node-side `400`/`431` rejections (`:129`), the guaranteed header set (`:133-161`), and the complete seven-line console catalogue (`:165-171`)
- `sample.doc` — an unreferenced IEEE conference-paper template whose strings are the only occurrences of "storage", "replication" and "transaction" in the repository; establishes that the keyword sweep's residual hits are prose, not persistence
- `100Pages.pdf` — an unreferenced PDF-1.7 image document whose internal object names account for the remaining keyword hits; establishes the same
- repository root (folder) — the twelve tracked paths swept for datastore, ORM, queue, migration, backup and audit vocabulary, and the inventory showing no `.env`, config file, `.sql`, `.db` or data directory anywhere
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — the acceptance measurements reused here (median latency 0.000472 s against a 0.010 s bar, 100 of 100 concurrent requests answered `200`, warmed-memory delta 1,860 KB flat to 8,000 requests, cold-start RSS 11,916 KB) in chapter 3, and the statement that the console capture "is local scratch: do not commit it" at line 320
- `blitzy/documentation/` — the folder holding that guide; it is the only non-source subtree in the repository
- `main` at commit `1b53a21` (git ref) — eleven commits of history, cited as the sole version store for the route table and constants and as the only restore source for the "schema"

Live verification performed against the unmodified repository with Node.js v22.23.5: the running process's `/proc/<pid>/fd` inventory and its single listening socket, the absence of any cache, validator or cookie header on a response, connection reuse across two sequential requests, and a 1 MB request body answered without being read. No external web source was required for this section; the Node.js HTTP server defaults quoted (`keepAliveTimeout` 5000 ms, `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `maxHeaderSize` 16384 bytes, unset `maxConnections`) were read from the runtime itself.

Cross-referenced specification sections, whose evidence this section reuses rather than restates:

- [1.3.2 Out-of-Scope](#132-out-of-scope) — persistence, authentication and every storage-adjacent capability explicitly excluded from the system
- [2.4.1 Implementation Considerations by Feature](#241-implementation-considerations-by-feature) — gap G-1, the lockfile identity mismatch cited in the versioning analysis
- [3.5 Databases & Storage](#35-databases--storage) — the store inventory, the persistence-strategy table and gap G-3, which this section extends into schema, management, compliance and performance terms
- [5.3.4 Security Mechanism Selection](#534-security-mechanism-selection) — the accepted asymmetry between the escaped `PORT` rejection and the verbatim request-target log line
- [5.3.7 Architecture Decision Records](#537-architecture-decision-records) — ADR-005 "No persistence and no cache; module-scope state only" and ADR-009 "No authentication, authorization, rate limiting or CORS layer", the decisions this section instantiates
- [5.4.5 Performance Requirements and Service Levels](#545-performance-requirements-and-service-levels) — the source of the measured latency, concurrency and memory figures reused in [6.2.5](#625-performance-optimization)
- [5.4.2 Logging and Tracing Strategy](#542-logging-and-tracing-strategy) — the observability surface evaluated as an audit mechanism in [6.2.4.4](#6244-audit-mechanisms)
- [6.1.2.4 Load Balancing Strategy](#6124-load-balancing-strategy), [6.1.3.1 Horizontal and Vertical Scaling Approach](#6131-horizontal-and-vertical-scaling-approach), [6.1.3.3 Resource Allocation Strategy](#6133-resource-allocation-strategy) and [6.1.4.2 Disaster Recovery Procedures](#6142-disaster-recovery-procedures) — the scaling, pooling and recovery conclusions this section's data-management and compliance areas build on


## 6.3 Integration Architecture

### 6.3.1 Applicability Determination and Evidence

**Integration Architecture is not applicable for this system.**

The delivered system is one OS process executing one 177-line CommonJS file (`server.js`). It initiates no outbound connection, consumes no external API, subscribes to no broker or queue, holds no credential, and exposes exactly one inbound endpoint — `GET /hello` — to processes running on the same host. An integration architecture describes how a system exchanges messages with other systems across a network boundary: the discovery, protocol, payload, delivery and failure semantics that govern that exchange. This repository has one such boundary, in the inbound direction only, and no counterpart on the other side of it. Each prerequisite of the discipline was therefore checked against the tree rather than assumed.

| Prerequisite of an integration architecture | State in this repository | Evidence |
|---|---|---|
| Two or more systems exchanging messages, at least one of them remote | Zero remote systems. The only reachable principal is a process on the same host, because the bind address is the module constant `127.0.0.1` passed to the only `listen` call | `server.js:6,174`; [3.4.3](#343-integration-requirements-toward-external-systems) |
| An outbound client — HTTP client, vendor SDK, database driver, broker producer | None. The single import in the repository is `require('http')` (`server.js:1`), used once for `http.createServer` (`server.js:168`); no `https`, `fetch`, `http.request`, `net`, `dns` or `fs` reference exists in the file, and a `git grep` across every commit on every ref finds no outbound client | `server.js:1,168`; [5.1.4](#514-external-integration-points) |
| A message channel with delivery semantics — queue, topic, stream, subscription | None. `package.json` declares no dependency block, so no client library can be resolved, and `package-lock.json` locks zero packages | `package.json:1-13`; `package-lock.json:6-12` |
| A payload contract negotiated with a counterpart — schema, media type, version | None negotiated. The three possible response bodies are string literals, `Accept` is never inspected, and the request body is never read because no `data` or `end` listener is registered | `server.js:54,59,63,99` |
| An external system of record, identity provider, gateway or telemetry backend | None. No credential, endpoint, region, account or trust store appears anywhere in the tree | [3.4.1](#341-external-service-inventory); [3.4.2](#342-authentication-monitoring-and-cloud-posture) |

**What integration does exist: one inbound HTTP contract and four operator channels.** These seven surfaces are the complete set; nothing else in the repository crosses the process boundary in either direction.

| Boundary | Direction | Contract | Evidence |
|---|---|---|---|
| HTTP/1.1 on `127.0.0.1:<PORT>` | Inbound | `GET /hello` → `200`, `text/plain`, 11-byte `Hello world`; anything else → `404`, 9-byte `Not Found`; an unparsable target → `500`, 21 bytes | `server.js:6,66-101,174` |
| `PORT` environment variable | Inbound | Absent → `3000`; otherwise digits-only integer in `1024`–`65535`, trimmed, empty rejected | `server.js:17-43,159` |
| `SIGINT` | Inbound | One bounded graceful drain, exit status `0` | `server.js:134-156,173` |
| stdout | Outbound | Startup line, one line per handled request, shutdown line | `server.js:46,104,141` |
| stderr | Outbound | Invalid `PORT`, bind failure, request-handling failure — one line each, no stack traces | `server.js:86,113,162` |
| Exit status | Outbound | `0` clean shutdown, `1` configuration or bind failure, `143` on the deliberately untrapped `SIGTERM` | `server.js:114,121,163` |
| Listening socket | Outbound | HTTP/1.1 responses framed with a fixed `Content-Length` | `server.js:49-56` |

**The external dependency inventory is the Node.js standard library and nothing else.** The dependency closure has no package in it, so there is no fourth-party, transitive or version-conflict surface to document.

| Dependency | Version in force | How it enters the system | Evidence |
|---|---|---|---|
| Node.js runtime | Declared floor `>=18.0.0`; probed on `v22.23.5` | Host platform prerequisite; no install step | `package.json:9-11`; `README.md:18-26` |
| npm packages | None — zero resolved, zero locked | No `dependencies` or `devDependencies` block exists, so `npm install` has nothing to do | `package.json:1-13`; `package-lock.json:6-12` |
| Standard-library surfaces | `http`, `URL`, `Buffer`, `console`, `process`, `setTimeout` | `createServer` (`:168`), target parsing (`:76`), `Content-Length` (`:54`), three log and three error sites (`:46,104,141,86,113,162`), `env`/`exitCode`/`on('SIGINT')` (`:159,114,121,163,173`), shutdown timer (`:154-155`) | `server.js:1-177` |
| Build, lint, format and test tooling | None | No script beyond `start`; no lockfile entry, no config file, no CI workflow | `package.json:5-8`; repository inventory |

**Live confirmation of the absence.** Each result below was measured against the unmodified repository on Node `v22.23.5`.

| Probe | Result | What it establishes |
|---|---|---|
| `GET /hello` | `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Content-Length: 11`, `Hello world` | The one contracted exchange carries no authentication, versioning or cache header |
| `HEAD` and `OPTIONS /hello` with an `Origin` and `Access-Control-Request-Method` header | `404 Not Found` both times; no `Access-Control-Allow-*` header is ever emitted | Routing is method-specific, and no cross-origin mechanism exists |
| `GET /hello` carrying `Authorization: Bearer …`, `X-Api-Key: …` and `Content-Type: application/json` | `200 OK` | No credential is read or validated |
| `/v1/hello`, `/hello/v2`, `/api/hello`, `/health`, `/status`, `/metrics` | `404` for all six | No versioned namespace, no path prefix, no operations or health endpoint |
| 300 sequential and 50 parallel `GET /hello` | `300 × 200` and `50 × 200`; no `429`, no `RateLimit-*`, no `Retry-After` | No rate limiting, quota or admission control at any layer |
| Request head padded to 20 KB | `431 Request Header Fields Too Large`, written by Node; no request line appears in the log | The transport tier rejects before the application is entered |
| `POST /hello` with a JSON body | `404 Not Found`, body never read | Request payloads are not an integration surface |
| HTTP/1.0 request line | Answered `HTTP/1.1 200 OK` with `Connection: close` | Protocol-version handling belongs to Node, not the application |
| Absolute-form target `http://127.0.0.1:<PORT>/hello` | `200 OK`; the log line records the absolute target verbatim | The router matches the parsed pathname while the log preserves raw input |
| `/proc/<pid>/fd` inventory and `ps --ppid` | One socket only — the listener; no child process | No outbound connection is ever opened |

**No branch of this repository has ever contained an integration.** Ten branches exist. Four of them — `origin/QA-16-july-branch` and three `origin/blitzy-*` branches — declare `"dependencies": {"express": "^5.2.1"}`, which is an inbound HTTP framework rather than an outbound client; the other six declare no dependency block at all. The Express variant is still a single `server.js` with two `app.get` handlers and one `app.listen` on loopback ([6.1.1](#611-applicability-determination)), and a `git grep` over `git rev-list --all` finds no outbound-client token on any commit.

**How the remainder of this section answers the assignment.** Every requested area is defined in terms of a counterpart that does not exist, so each is answered on two planes: the mechanism that actually operates at the inbound boundary, and the plain statement of what is absent and what would have to change before it could exist. Throughout, "API" means the single `GET /hello` contract, "message" means one HTTP request or one console line, and "external system" includes the process supervisor and the log consumer — the only counterparts this system has. [6.3.5](#635-integration-diagrams) renders the three required diagrams against this actual runtime rather than against a hypothetical integrated one.


### 6.3.2 API Design

The system publishes exactly one API — an inbound HTTP interface on the loopback address — and consumes none. Its entire design is one frozen route record (`server.js:9-11`), one response funnel (`server.js:49-56`) and one catch-all (`server.js:84`); there is no client library, no SDK, no request schema, no specification artefact and no governance process. Each area below states the property in force, the evidence for it, and the consequence a caller integrates under.

#### 6.3.2.1 Protocol Specifications

| Property | Specification in force | Evidence |
|---|---|---|
| Transport | Plaintext TCP on the loopback interface. No TLS, no certificate, no key, no SNI, no trust store anywhere in the tree | `server.js:6,174`; find sweep for `*.conf`, `*.pem`, `*.crt` |
| Bind address and port | `127.0.0.1` fixed by constant; port `1024`–`65535` from `PORT`, default `3000` | `server.js:3-6,17-43,174` |
| Request versions accepted | HTTP/1.1 and HTTP/1.0. An HTTP/1.0 request line was answered `HTTP/1.1 200 OK` with `Connection: close`, decided by Node's parser, not by the application | probe; `server.js:1` |
| Response version | Always `HTTP/1.1` | probe |
| Methods routed | `GET` only. `POST`, `HEAD`, `PUT`, `DELETE`, `PATCH` and every other token reach the catch-all and are answered `404` | `server.js:10,67,84`; `HEAD /hello` → `404` |
| Status codes from the application | `200`, `404`, `500` — the only three the code can write | `server.js:59,63,99` |
| Status codes from the transport tier | `400 Bad Request` for a malformed request line or unrecognised method token; `431 Request Header Fields Too Large` for a head over `maxHeaderSize` (16384 bytes). Neither reaches the handler | `README.md:129`; probe (20 KB head → `431`, no log line) |
| Message framing | Fixed-length only: one `writeHead` carrying a `Content-Length` derived from `Buffer.byteLength`, then one `end`. Never chunked, never compressed | `server.js:49-56` |
| Media type | `text/plain` with no `charset` parameter in the single supported direction. `Accept`, `Accept-Encoding` and `Accept-Language` are never read, so no content negotiation occurs | `server.js:54`; probe |
| Request headers | None inspected. No header name appears anywhere in `server.js`, so no conditional request, no content type, no authorization and no correlation header influences the response | `server.js:1-177` |
| Response headers | Application-owned: status line, `Content-Type`, `Content-Length`. Node-owned and variable: `Date`, `Connection`, `Keep-Alive` | `server.js:54`; `README.md:161` |
| Target forms accepted | Origin-form (`/hello`) and absolute-form (`http://127.0.0.1:PORT/hello`); matching uses the parser's `pathname`, so both resolve | `server.js:76-77`; probe (absolute-form → `200`) |
| Query string | Discarded during matching — `/hello?x=1` is answered `200` | `server.js:76-77`; `README.md:88` |
| Path matching rules | Exact and case-sensitive; a trailing slash is significant (`/hello/` → `404`; `/Hello` → `404`) | `server.js:67`; `README.md:89-91` |
| Connection lifetime | Persistent by default; Node holds an idle socket for `keepAliveTimeout` 5000 ms and advertises `Keep-Alive: timeout=5` | probe; [5.4.5](#545-performance-requirements-and-service-levels) |
| Transport limits | `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `server.timeout` 0, `maxHeaderSize` 16384 bytes — all Node defaults, none overridden | [5.4.5](#545-performance-requirements-and-service-levels) |
| Request body | Never read: no `data`, `end`, `readable` or `pipeline` usage exists, so a payload is neither buffered nor validated nor acknowledged | `server.js:1-177`; probe (JSON `POST` → `404`) |

The complete endpoint contract follows. Every row is a behaviour a caller can depend on, and there are no other rows.

| Method | Path | Response | Written by |
|---|---|---|---|
| `GET` | `/hello` | `200 OK`, `text/plain`, `Content-Length: 11`, body `Hello world` | `handleHello` → `sendText` (`server.js:58-60,54`) |
| `GET` or any other method | any path other than `/hello` | `404 Not Found`, `text/plain`, `Content-Length: 9`, body `Not Found` | `handleNotFound` → `sendText` (`server.js:62-64,84`) |
| Any method | `/hello` when the method is not `GET` | `404 Not Found`, 9-byte `Not Found` — identical to an unknown path | `matchRoute` finds no entry (`server.js:66-68,84`) |
| Any method | a target that `new URL` cannot parse | `500 Internal Server Error`, `text/plain`, `Content-Length: 21`, body `Internal Server Error` | the catch block (`server.js:85-100`) |
| Any method | a request head Node rejects | `400` or `431` with Node's own body; the handler never runs and no log line is written | Node's HTTP parser (`README.md:129`) |

**Protocol handling is almost entirely delegated.** The application writes three headers and reads one property of the parsed target; everything else the protocol requires — version negotiation, header parsing, `Date` generation, keep-alive management, `400`/`431` rejection, connection teardown — belongs to the `http` module. That division is the reason the API surface is one page long: there is no protocol logic to get wrong beyond routing and framing. The full exchange across those tiers is rendered in Figure 6.3-3 ([6.3.5.3](#6353-message-flow-diagrams)).

#### 6.3.2.2 Authentication Methods

**No authentication method exists.** Nothing in the request path establishes, verifies or propagates an identity, and no credential is stored, compared or transmitted anywhere in the repository.

| Authentication mechanism | Present | Evidence |
|---|---|---|
| API key in a header or query parameter | No. `X-Api-Key: secret` alongside a valid request was answered `200`, and no query parameter is read | probe; `server.js:76` |
| Bearer token, JWT or opaque session token | No. `Authorization: Bearer …` was answered `200`; there is no token parse, no signature check and no `crypto` import | probe; `server.js:1` |
| OAuth 2.0 / OIDC client or resource server | No. No client id, secret, token endpoint, scope or introspection call exists, and no dependency could supply one | `package.json:1-13` |
| HTTP Basic credentials | No. The `Authorization` header is never read, so a Basic challenge is neither issued nor honoured | `server.js:1-177` |
| Mutual TLS or client certificates | No. The listener is plaintext and no certificate or trust configuration exists | `server.js:174` |
| Cookie or server-side session | No. No `Set-Cookie` is emitted and no session store, identifier or expiry exists | `server.js:1-177`; [6.2.3.5](#6235-caching-policies) |
| HMAC or request-signature verification | No. No canonicalisation, no shared secret and no digest comparison exists | `server.js:1-177` |
| Network-level restriction | Yes, and it is the only control: the process binds the constant `127.0.0.1`, so only processes on the same host can reach the socket | `server.js:6,174` |

**Consequence and compensating controls.** Any process that can open a socket to `127.0.0.1:<PORT>` is served identically, and no request can be attributed to a caller (§5.4.4). What bounds the exposure is not identity but three design facts: the bind is loopback-only, so the operating system's process model is the effective authentication boundary; both success bodies are constants that reflect nothing from the request, so an anonymous caller gains no data beyond a fixed string; and privileged ports are refused before any bind is attempted, so the process never needs elevation. This posture is recorded as ADR-009 in [5.3.7](#537-architecture-decision-records) and authentication is listed as out of scope in [1.3.2](#132-out-of-scope). A consumer requiring authentication would need a credential source, a verification step, a failure response and a way to attribute the result — four things the system does not have and provides no hook for.

#### 6.3.2.3 Authorization Framework

**No authorization framework exists.** There is no principal to authorize, no resource to protect and no policy to evaluate: the single endpoint returns a constant to every caller who reaches it.

| Authorization concern | State in this repository | Evidence |
|---|---|---|
| Principal model (user, service, tenant) | None. No caller identity is derived, so authorization has no subject | `server.js:1-177` |
| Roles, scopes, claims or permissions | None. No role, scope, claim or permission name appears anywhere in the tree | repository-wide sweep |
| Policy decision and enforcement point | None. The only decision the code makes is exact string equality on `(method, pathname)` in `matchRoute` | `server.js:66-68` |
| Per-endpoint permission | None. The one entry in the frozen route table is served to every caller without a check | `server.js:9-11,79-81` |
| Resource-level or row-level access control | Not applicable: the system holds no resource and no store, so there is nothing to scope a grant to | [6.2.1](#621-applicability-determination-and-evidence) |
| Delegated authorization (token introspection, scope enforcement) | None, and impossible while no token exists | `server.js:1-177` |
| Deny-by-default posture | The nearest analogue exists: unknown paths are answered `404` rather than falling through to a handler, so the reachable surface is exactly what the frozen table lists | `server.js:9-11,84` |
| Effective authorization boundary | The host's process and filesystem model: whoever can run a process on the host can call the listener, and nobody else can reach it | `server.js:6,174`; [3.4.2](#342-authentication-monitoring-and-cloud-posture) |

**Consequence.** Adding an endpoint is a data edit to the frozen route table rather than a code change in the router ([6.2.3.1](#6231-migration-procedures)), which is a genuine convenience but also the reason no authorization seam exists: there is no per-route hook, no middleware chain and no interceptor at which a policy could be attached. Any future consumer requiring differentiated access would need the framework introduced before the endpoint, not after it.

#### 6.3.2.4 Rate Limiting Strategy

**No rate limiting exists at any layer of this system.** The strategy in force is none, and it is a design choice rather than an omission: the endpoint performs no I/O, holds no state and answers from a string literal, so there is no contended resource a limit would protect.

| Control | Present | Evidence |
|---|---|---|
| Per-client request-rate limit | No. 300 sequential requests were answered `300 × 200`; no `429` was returned and no `Retry-After` header was emitted | probe |
| Concurrent-connection cap | No. `server.maxConnections` is never set; 50 parallel requests were answered `50 × 200` ([5.4.5](#545-performance-requirements-and-service-levels) records 100 of 100) | `server.js:168-174`; probe |
| Token bucket, leaky bucket, fixed or sliding window | No. No counter, clock reading, client key or window state is retained anywhere; module scope holds only `server`, `port` and `shuttingDown` | `server.js:13-15` |
| Quota, plan or billing enforcement | No. There is no caller identity to attach a quota to | [6.3.2.2](#6322-authentication-methods) |
| Load shedding, `503` back-pressure or queue-depth trigger | No. No code path can emit `503`, and there is no queue whose depth could trigger one | `server.js:49-100` |
| Edge, gateway or proxy limiting | No. Nothing sits in front of the listener, and no proxy configuration exists in the tree | [6.3.4.3](#6343-api-gateway-configuration) |
| Transport-level backstops | Yes, incidentally: Node drops a stalled head after `headersTimeout` 60000 ms, a whole request after `requestTimeout` 300000 ms, and a head over 16384 bytes with `431` | [5.4.5](#545-performance-requirements-and-service-levels); probe |

**Consequence.** Capacity is accept rate with no admission control: a single local client can occupy the only event-loop thread and delay every other connection (§5.4.4; [6.1.3.3](#6133-resource-allocation-strategy)). Because handlers are synchronous and I/O-free the effect is bounded in practice, but nothing in the system detects the condition, sheds the load or tells the caller to slow down. This is ADR-009 again, and the absence becomes a real gap the moment a handler acquires a cost — a network call, a disk read or a computation — because the system would then have a contended resource and no mechanism to protect it.

#### 6.3.2.5 Versioning Approach

**The API is unversioned, in every sense the phrase allows.**

| Versioning dimension | In force | Evidence |
|---|---|---|
| Path versioning (`/v1/hello`) | None. `/v1/hello`, `/hello/v2` and `/api/hello` all answer `404` | `server.js:10`; probe |
| Header versioning (`Accept-Version` or a custom header) | None. No request header is read at all | `server.js:1-177` |
| Media-type versioning (`application/vnd.x.v2+json`) | None. There is no content negotiation and one media type, `text/plain` | `server.js:54` |
| Query-parameter versioning (`?version=2`) | None. The query string is discarded during matching | `server.js:76-77` |
| Deprecation and sunset signalling | None. No `Deprecation`, `Sunset`, `Warning` or `Link` header is emitted | `server.js:54` |
| Backward-compatibility guarantee | Implicit only: the body is a constant, so a caller reading `Hello world` keeps working across every release that leaves the literal untouched | `server.js:59` |
| Package identity | `"version": "1.0.0"`, SemVer-shaped but read by no tool; the tracked lockfile declares the contradicting package name `hello_world`, which is gap G-1 | `package.json:3`; `package-lock.json:2-9`; [2.4.1](#241-implementation-considerations-by-feature) |
| Release tags, changelog or image tags | None anywhere in the tree | repository inventory |

**Consequence.** A breaking change is a source edit plus a restart. The route table and the constants are frozen literals (`server.js:3-11`), so nothing can change at run time; a renamed path produces a hard `404` rather than a silently mismatched payload, because matching is exact. That behaviour is tolerable only while the response is a constant and the only caller is a local test harness ([6.3.4.4](#6344-external-service-contracts)). An external consumer would require either path versioning with a second table entry or header-based negotiation, plus a deprecation window — none of which exists, and each of which would be new design rather than configuration.

#### 6.3.2.6 Documentation Standards

**No machine-readable API description exists.** The contract is documented in prose and in runnable examples, and it is verified by running them.

| Documentation artefact | Present | Evidence |
|---|---|---|
| OpenAPI / Swagger document | No. No `openapi`, `swagger`, `*.yaml`, `*.yml` or specification JSON exists in the tree | find sweep; `git ls-files` |
| JSON Schema, AsyncAPI, RAML or `.proto` IDL | No. No payload schema exists to describe — the bodies are three string literals | `server.js:59,63,99` |
| Postman collection or `.http` request files | No | repository inventory |
| Generated reference or doc build | No. There is no doc generator, build step or pipeline | `package.json:5-8` |
| Prose contract | Yes — `README.md` is the specification: the route, both bodies, the exact response blocks and the three matching rules | `README.md:57-161` |
| Executable examples | Yes — `curl` invocations for the `200`, the `404`, the method mismatch, the ignored query string, the significant trailing slash and the case-sensitive path | `README.md:61-91` |
| Operational contract | Yes — the seven console line families, each with its channel and exit status | `README.md:165-171` |
| Guarantee boundary stated explicitly | Yes — which headers the application owns and which Node adds and may vary | `README.md:161` |

**The standard in force is prose plus observation.** Because no schema exists, the document has to draw the line the schema would otherwise draw, and `README.md:161` does exactly that: status, `Content-Type`, `Content-Length` and the body are guaranteed; `Date`, `Connection` and `Keep-Alive` are Node's and may differ between responses. Nothing mechanically enforces agreement between the document and `server.js`, and the history shows the drift that follows — commit `1fa7702` ("Correct README statements about the server's observable behaviour") and commit `7df9457` ("Qualify the README handler-failure bullet to match the code") both repaired documentation that had diverged from the code. For any future external consumer the missing baseline is an OpenAPI document plus a schema for the response body, and a lint or contract check that keeps both true; today the response schema is three constants a reader can verify by eye.


### 6.3.3 Message Processing

The system has no message-processing tier: no broker, queue, topic, partition, consumer group, stream processor, scheduler or job runner, and no dependency that could supply one (`package.json` declares no dependency block; `package-lock.json` locks zero packages). What it has is one delivery path — Node's event loop hands an accepted HTTP request to one handler, which runs to completion inside a single turn — and one output channel, a line written to the console. Each area below names the mechanism that exists and states what is absent.

#### 6.3.3.1 Event Processing Patterns

| Event | Emitter | Listener registered | Effect |
|---|---|---|---|
| `request` | `http.Server` | once, `handleRequest`, at `server.js:168` | Routes and answers synchronously; the only entry point into application code |
| `listening` | `http.Server` | once, `onListening`, as the `listen` callback at `server.js:174` | One stdout line announcing readiness (`server.js:103-105`) |
| `error` | `http.Server` | once, `onServerError`, attached **before** `listen()` at `server.js:172` | Classifies the bind failure, writes one stderr line, sets `process.exitCode = 1` (`server.js:107-115`) |
| `close` | `http.Server` | the callback passed to `server.close` at `server.js:143` | Assigns exit status `0` only when no earlier failure code was written (`server.js:117-123`) |
| `SIGINT` | `process` | once, `onSigint`, at `server.js:173` | Sets the latch, prints, drains, arms the grace timer (`server.js:134-156`) |
| timer fire | `setTimeout` | one per shutdown, immediately `unref()`'d at `server.js:154-155` | Ends whatever connections remain so a stalled client cannot hold the exit |

**Delivery semantics in force.**

- **In-process and synchronous.** Node invokes the `request` listener inline on the event-loop turn that parsed the request. There is no queue, buffer or dispatcher between the parser and the handler, so there is no redelivery, no duplicate suppression, no consumer lag and no acknowledgement step.
- **Producers and consumers are the same process.** There is no event bus, no custom `EventEmitter`, no domain-event type, no subscriber registry and no publish/subscribe relationship of any kind.
- **At-most-once, with no correlation.** Each request is an independent command carrying no correlation identifier, so two concurrent requests cannot be paired with their log lines (§5.4.2). The only ordering guarantee is that the log line is written before routing and therefore before the response (`server.js:71` precedes `server.js:79-84`).
- **The one event that leaves the process is fire-and-forget.** A console line has no acknowledgement, no retry, no sequence number and no delivery guarantee beyond whatever the operator captured ([6.3.4.4](#6344-external-service-contracts)).
- **No notifications outward.** Nothing is pushed to any other system: no webhook, no event stream, no message publication.

#### 6.3.3.2 Message Queue Architecture

**No queue exists at any layer.** The nearest mechanism is the kernel's accept queue in front of Node's listener, whose depth the application neither sets nor observes.

| Queue concern | State | Nearest mechanism in force | Evidence |
|---|---|---|---|
| Broker or transport | None | — | `server.js:1` is the only import; `package.json` has no dependency block |
| Durable queue, topic or partition | None | — | `package-lock.json:6-12` locks zero packages |
| In-memory queue or backlog object | None | Node's per-socket buffering plus the kernel accept queue; no application-level buffer exists | `server.js:168-174` |
| Producer, consumer, consumer group | None | Every request is produced and consumed within one turn of one thread | `server.js:70-101` |
| Acknowledgement, visibility timeout, redelivery | None | The response is written once; the funnel guard refuses a second write to a begun or ended response | `server.js:50-52` |
| Dead-letter queue or poison-message handling | None | A failing request is answered with a constant `500` and forgotten; no failure state is retained | `server.js:85-100` |
| Ordering guarantee | Arrival order in a single event-loop thread | Synchronous handlers mean completion order equals arrival order, because no handler yields | `server.js:58-64,70-101` |
| Delay, schedule or message TTL | One 1000 ms timer, used only for shutdown | The `SHUTDOWN_GRACE_MS` constant | `server.js:7,154-155` |

**Consequence.** A burst is absorbed only by the kernel accept queue and Node's socket buffers, so there is no queue depth to monitor and no backlog to drain ([6.1.3.5](#6135-capacity-planning-guidelines)). Because handlers run to completion in a single turn, arrival order and completion order coincide — a property that holds only while no handler performs I/O. A single slow call inside a handler would convert the whole instance into a serial queue with no observable depth, which is the structural limit recorded in [5.4.5](#545-performance-requirements-and-service-levels).

#### 6.3.3.3 Stream Processing Design

**No stream processing exists.** There is no streaming ingress, no streaming egress and no windowing, aggregation or watermark of any kind.

| Stream concern | State | Evidence |
|---|---|---|
| Request-body consumption | None. No `data`, `end`, `readable` or `pipeline` usage exists, so a payload is never read, never buffered and never validated | `server.js:1-177`; a `POST` carrying JSON was answered `404` with the body untouched |
| Response streaming | None. One `writeHead` followed by one `end` | `server.js:54-55` |
| Chunked transfer encoding or compression | Never used; framing is fixed-length by construction, so the header alone lets a client size the body | `server.js:54` |
| Server-sent events, long polling or WebSocket | None. No `upgrade` listener is registered and no `Connection: Upgrade` path exists | `server.js:1-177` |
| Back-pressure propagation | No subject: the largest body the system can emit is the 21-byte `500`, so there is nothing to apply pressure to | `server.js:59,63,99` |
| Large-object, file or archive transfer | None. No `fs` import and no pipe anywhere in the file | `server.js:1` |
| Windowing, exactly-once, checkpointing | Not applicable — there is no stream to aggregate and no position to checkpoint | — |

**Consequence.** The system supports no upload, download or push interface, and therefore no streaming integration pattern. A caller that sends a body receives its response before the body is consumed: a 1 MB `POST` to `/hello` was answered `404` in 0.000970 s without the payload being read ([6.2.3.4](#6234-data-storage-and-retrieval-mechanisms)). Any future ingest path would have to add body consumption, a framing decision and a failure mode for a truncated payload — three decisions the current design has never had to make.

#### 6.3.3.4 Batch Processing Flows

**No batch layer exists.** The unit of work is one request, executed to completion inside one event-loop turn; nothing accumulates between requests because nothing is retained.

| Batch mechanism | State | Evidence |
|---|---|---|
| Scheduler, cron entry or interval job | None. The only timer in the file is the unref'd shutdown grace timer | `server.js:154-155` |
| Worker pool, job runner or consumer loop | None. No `cluster`, `worker_threads` or `child_process` reference exists, and the running process spawns no child | `server.js:1-177`; probe (`ps --ppid` empty) |
| Bulk or range endpoint, pagination, cursor | None. One path, and no query parameter or body field is ever read | `server.js:9-11,76` |
| ETL, import/export, file drop or watched directory | None. No `fs` import, so the process cannot open a file that a batch job might leave behind | `server.js:1` |
| Checkpointing, partial-failure semantics, retry of a failed batch | None, and not applicable — no multi-item unit of work exists | `server.js:70-101` |
| Batch-shaped load actually exercised | 100 parallel requests answered `200` for `200`, over a 1,500-request acceptance run; 50 parallel and 300 sequential re-verified for this section | [5.4.5](#545-performance-requirements-and-service-levels); probe |

**Consequence.** Each request is independent and idempotent, so there is no accumulating work to amortise, no batch boundary to define and no bulk ingestion surface to integrate against. Bulk-shaped traffic is handled correctly only because it decomposes into independent single-request units; a genuine batch job — backfill, export, reconciliation — would require a store and a runner, both of which [6.2.5.5](#6255-batch-processing-approach) records as absent.

#### 6.3.3.5 Error Handling Strategy

Failures are handled in five tiers, separated by where they occur and whether the process survives. The rule is identical in every tier: one line to stderr at most, nothing about the cause disclosed to the caller, and the exit status carries the machine-readable outcome.

| Tier | Trigger | Client sees | Operator sees |
|---|---|---|---|
| Transport parse (Node) | Malformed request line, unrecognised method token, or request head over 16384 bytes | `400 Bad Request` or `431 Request Header Fields Too Large`, written by Node | Nothing — the handler never runs and no request line is logged (`README.md:129`; probe: 20 KB head → `431`, no log line) |
| Dispatch (application) | `new URL(req.url, …)` throws, or any future handler throws | `500 Internal Server Error` with the constant 21-byte body and no detail | One line `Request handling failed: <message>`; the process keeps serving (`server.js:85-100`) |
| Response already begun | A throw after headers were sent | A truncated exchange: the connection is destroyed rather than completed with a contradictory status | The same stderr line; no second write is attempted (`server.js:88-97`) |
| Response funnel guard | A second write to a response already begun or ended | Nothing changes — the first response stands | Nothing is written (`server.js:50-52`) |
| Startup and lifecycle | Invalid `PORT`, or any bind failure | Nothing: the connection is refused because no socket was ever created | One stderr line naming the cause; `process.exitCode = 1` (`server.js:107-115,161-165`) |

**Retry, backoff and circuit breaking: none exist.** `server.js` contains no attempt counter, no retry loop, no backoff schedule, no jitter, no failure threshold, no breaker state machine and no fallback dependency. The only retry-shaped behaviour in the repository is the shutdown escalation ladder — `close()` → `closeIdleConnections()` → unref'd 1000 ms timer → `closeAllConnections()` — which is a single bounded pass, not a retry. A bind failure is deliberately *not* retried: the process reports the conflicting port and exits `1` rather than trying another ([6.1.2.6](#6126-retry-and-fallback-mechanisms)).

**What a caller can rely on instead.** Because every response is recomputed from constants, repeating `GET /hello` is idempotent and therefore safe for any client that chooses to retry. The server offers no assistance beyond that: no `Retry-After`, no idempotency key, no `503` and no error-code catalogue wider than the five statuses it can emit.

**Failure disclosure is disciplined.** Every body is a fixed literal, no stack trace is ever written to a response, and `error.message` goes only to the operator's stderr (`server.js:86,99`). That discipline is what allows the endpoint to serve any local caller without authentication ([6.3.2.2](#6322-authentication-methods)).

**Three branches are unreachable through HTTP.** The funnel guard, the `headersSent` teardown and the generic non-`EADDRINUSE` bind message are all documented but cannot be triggered by a contracted request, because both handlers are synchronous and total and the bind address is a fixed loopback constant (§5.4.3). They exist as guards for future extension and were exercised only with injected faults.

**Signal-time failure.** `SIGTERM` is untrapped, so an orchestrator's stop terminates the process with exit status `143`, no shutdown line and no drain; the graceful path is `SIGINT` only (`server.js:173`; [6.1.3.2](#6132-auto-scaling-triggers-and-rules)).


### 6.3.4 External Systems

No external system is integrated in either direction. The process makes no outbound connection of any kind, holds no credential, and the only endpoint it knows is its own loopback listener; the integrations it does participate in are inbound calls from local processes and the operator's console. Each area below states the pattern, the evidence of its absence, and what would have to change before the pattern could exist.

#### 6.3.4.1 Third-Party Integration Patterns

| Integration pattern | Present | Evidence |
|---|---|---|
| Outbound REST or GraphQL client | No. No client call exists; the single `http` usage is `http.createServer` | `server.js:1,168` |
| Vendor SDK or cloud client library | No. No dependency can be resolved, so no SDK is installed | `package.json:1-13`; `package-lock.json:6-12` |
| Outbound webhook or event publication | No. Nothing is posted anywhere; the only outputs are the response, stdout and stderr | `server.js:46,54,86` |
| Inbound webhook receiver | No. There is no signature verification, no event payload parse and no receiver route | `server.js:9-11,84` |
| Polling or scheduled synchronisation | No. The only timer is the shutdown grace timer | `server.js:154-155` |
| Message consumer or producer | No. No broker client exists on any branch or in any commit | `package.json`; `git grep` over `git rev-list --all` |
| Identity provider or token service | No. No token, client id or discovery document exists | [3.4.1](#341-external-service-inventory) |
| Payment, email, SMS or map provider | No. No client, no credential, no configuration | `server.js:1-177` |
| Analytics, APM or log-shipping agent | No. No exporter, agent or collector endpoint; the console is the only telemetry | [5.4.1](#541-monitoring-and-observability) |
| Feature-flag or configuration service | No. Configuration is one environment variable read once at startup | `server.js:159` |
| Secret manager or key-management service | No. No credential is read, stored or transmitted | `server.js:1-177` |
| DNS-based discovery or service registry | No. The bind address is the literal `127.0.0.1` and target parsing uses a constant base URL | `server.js:6,76` |
| TLS termination or certificate trust store | No. There is no TLS at all, so no trust decision is ever made | `server.js:174` |

**The one integration pattern that does exist is inverted.** `README.md:1-2` describes the repository as a "test project for backprop integration": the system is not an integrator but an *integration target*. A local harness, or a human with `curl`, integrates *into* it by choosing the port and asserting on the response. That inversion explains the design of the whole contract — one deterministic endpoint, constant bodies, fixed `Content-Length`, and one deterministic log line per request are exactly the properties an automated check needs, and they are the reason the system publishes breadth nowhere ([6.3.4.4](#6344-external-service-contracts)).

**No branch has ever held an outbound client.** Ten branches exist; the table groups them by what their `package.json` declares.

| Refs | Dependency block | Outbound integration |
|---|---|---|
| `main`, `origin/main`, `origin/12-june`, `origin/15-june`, `origin/blitzy-1d3b2906-…`, `origin/blitzy-9e59b721-…`, `origin/blitzy-ac6f86f9-…` | none | none |
| `origin/QA-16-july-branch`, `origin/blitzy-4b0953cf-…`, `origin/blitzy-4d0bae1a-…`, `origin/blitzy-cfabd31b-…` | `express ^5.2.1` — an inbound HTTP framework | none |

The Express variant is still one `server.js` with two `app.get` handlers, a hardcoded `port = 3000` and a single `app.listen` on loopback ([6.1.1](#611-applicability-determination)), and a `git grep` across `git rev-list --all` returns no occurrence of `https`, `fetch`, `axios`, `http.request` or `net.connect` on any commit.

#### 6.3.4.2 Legacy System Interfaces

| Legacy interface kind | Present | Evidence |
|---|---|---|
| SOAP, WSDL or XML-RPC | No. No XML document, schema or SOAP client exists in the tree | repository inventory |
| CORBA, DCOM, EDI or AS2 | No. No IDL, no EDI document and no gateway configuration exists | find sweep for `*.conf`, `*.yaml`, `*.yml`, `*.toml`, `*.ini`, `*.tf` |
| Fixed-width or delimited file exchange, FTP or SFTP drop | No. No `fs` import, no client and no scheduled job | `server.js:1` |
| Database link, ODBC or JDBC connection | No. No driver, no connection string and no query anywhere | `package.json:1-13`; `server.js:1-177` |
| Mainframe connector, terminal emulation or screen scraping | No. No socket client and no protocol library | `server.js:1` |
| Message-queue bridge or protocol adaptor | No. No broker client on any branch | [6.3.4.1](#6341-third-party-integration-patterns) |

**Five artefacts resemble legacy interfaces but are inert.** None is imported, executed, parsed or referenced by `server.js`, `package.json` or `README.md`, and beyond the source file Node loads, the process opens no file at all.

| Artefact | Content | Why it is not an interface |
|---|---|---|
| `LoginTest.java` | 128 bytes: package `com.blitzyTest`, class `LoginTest`, a `main` whose entire body is the bare, undefined token `Web` | It cannot compile, no build file or manifest references it, and no JDK participates in the project ([3.4.4](#344-reconciliation-with-the-reference-default-stack)) |
| `industry.csv` | A single-column list of 43 canonical industry sector labels | Seed data for a dropdown that does not exist; no code path opens it |
| `sample.doc` | An IEEE conference-paper template | Documentation debris; nothing reads it |
| `100Pages.pdf`, `demo.jpg` | A PDF-1.7 image document and a photograph | Unreferenced binary assets |
| `test.py.txt`, `test.txt.txt` | Both zero bytes | Empty placeholders |

**Consequence.** There is no file-based, protocol-based or database-based interface to a legacy system, and no adaptor layer a legacy system could be attached to. Adding one would mean introducing a client, a credential, a failure mode and a payload contract — none of which the current design contains a seam for.

#### 6.3.4.3 API Gateway Configuration

**No gateway, proxy or edge configuration exists, and the listener's design forecloses one without a source change.**

| Gateway function | State | What would be required first |
|---|---|---|
| Configuration artefact (nginx, Envoy, Kong, HAProxy, a managed API gateway) | None. No `*.conf`, `*.yaml`, `*.yml`, `*.toml`, `*.ini` or `*.tf` file, no `Dockerfile` and no `.github` directory exists | A deployment descriptor, which the tree does not contain ([3.6.4](#364-containerization-infrastructure-as-code-and-cicd)) |
| TLS termination | Absent: plaintext listener, no certificate, no key, no trust store | A proxy, plus a bind change to make the process reachable from it |
| Path-based routing or prefix stripping | Absent, and blocked: matching uses the parsed pathname against `/hello` exactly, so an upstream prefix such as `/api/hello` answers `404` | A change to the frozen route table (`server.js:9-11`) |
| Authentication and authorization offload | Absent | A backend that reads identity — the handler never consults a header |
| Rate limiting and quota enforcement at the edge | Absent | A proxy, since none exists ([6.3.2.4](#6324-rate-limiting-strategy)) |
| Request or response transformation | Absent: bodies are constants and headers are fixed | A schema and a mapping, neither of which exists |
| Health and readiness checks | Absent: every path other than `/hello` is `404`, so a status probe cannot distinguish healthy from unhealthy | A health route ([5.4.1](#541-monitoring-and-observability)) |
| Upstream discovery and load balancing | Absent | Multiple reachable instances ([6.1.2.4](#6124-load-balancing-strategy)) |
| Forwarded-header trust (`X-Forwarded-For`, `X-Forwarded-Proto`) | Absent: no request header is read and the log line records the target only | Header inspection code in the request logger |

**The blocking constraint is the bind address.** `HOST` is the module constant `127.0.0.1` (`server.js:6`) passed to the single `listen` call (`server.js:174`). A proxy on the same host could reach the listener; a proxy on another host could not, and nothing in the system can change that bind at run time. [3.4.3](#343-integration-requirements-toward-external-systems) and [2.4.1](#241-implementation-considerations-by-feature) (F-008) classify making the bind configurable as a source change rather than a configuration change, and [1.3.2](#132-out-of-scope) records API gateways, reverse proxies and load balancers as explicitly out of scope.

#### 6.3.4.4 External Service Contracts

**The system owes no contract to any external service; it has four obligations on its counterparts.** These are the only integration commitments the repository makes, and each is stated as what the other side must do.

| Counterpart | Contract it must honour | Enforced or assumed | Evidence |
|---|---|---|---|
| Local HTTP client | Speak plaintext HTTP/1.0 or 1.1 to `127.0.0.1:<PORT>`; address the path exactly (`/hello`, case-sensitive, no trailing slash); treat `text/plain` as the only media type; treat `Date`, `Connection` and `Keep-Alive` as variable; expect no redirect, no authentication challenge and no successful CORS preflight | Assumed — nothing validates a request beyond the parser | `server.js:6,54,67,174`; `README.md:85-91,161` |
| Process supervisor or invoking shell | Deliver `SIGINT` for a graceful stop; interpret exit status `0`, `1` and `143`; read readiness from the startup line rather than probing a socket | Enforced only for the signal the code registers; `SIGTERM` is untrapped | `server.js:173,114,121,163`; [6.1.3.2](#6132-auto-scaling-triggers-and-rules) |
| Log consumer | Capture line-oriented UTF-8 on stdout and stderr separately; parse `<ISO-8601> <METHOD> <target>` positionally; tolerate a target of unbounded length whose content is unescaped | Assumed — the format is the contract, and the target is written verbatim | `server.js:46`; `README.md:165-171` |
| Environment provider | Supply `PORT` as a digits-only integer in `1024`–`65535`, or leave it unset for `3000`; an empty value is a startup error rather than a default | Enforced — rejected before any socket exists | `server.js:17-43,161-165` |

**What is explicitly not contracted.** No service-level agreement, no availability commitment, no published latency target (the measured median is 0.000472 s against a 0.010 s acceptance bar, [5.4.5](#545-performance-requirements-and-service-levels)), no schema registry, no version negotiation, no deprecation window, no published rate limit, no idempotency key — although `GET /hello` is naturally idempotent — no authentication contract, no error-code catalogue beyond the five statuses it can emit, and no support or escalation path.

**No outbound contract is owed either.** Because the process initiates no connection, it requires no egress allowlist, no proxy setting, no DNS resolution, no certificate trust and no credential rotation from the host ([3.4.3](#343-integration-requirements-toward-external-systems)). That is the practical meaning of the finding this section opens with: there is exactly one integration contract to honour, it is inbound, and it fits in the five-row table above.


### 6.3.5 Integration Diagrams

The three required diagram types are rendered against the delivered runtime rather than against a hypothetical integrated one. Each therefore shows a single process, one inbound boundary and no outbound edge, and each marks the integration components a distributed system would place around it as absent — which is the finding the diagrams exist to communicate.

| Required diagram | Figure | What it renders | Sections supported |
|---|---|---|---|
| Integration flow | Figure 6.3-1 | The complete set of edges that cross the process boundary, with every absent integration partner grouped and unconnected | [6.3.1](#631-applicability-determination-and-evidence), [6.3.4](#634-external-systems) |
| API architecture | Figure 6.3-2 | The two tiers that serve the API — Node's transport layer and the application layer — and the API concerns implemented at neither | [6.3.2](#632-api-design) |
| Message flow | Figure 6.3-3, Figure 6.3-4 | The inbound request/response exchange as a time-ordered sequence, and the fire-and-forget console channel | [6.3.3](#633-message-processing), [6.3.4.4](#6344-external-service-contracts) |

#### 6.3.5.1 Integration Flow Diagram

**Figure 6.3-1 — Integration flow: one inbound boundary and four operator channels.** Four edges leave the process and one enters it. Nothing reaches the grouped partners on the right, which is the whole of the applicability finding: no outbound call, no broker, no identity provider, no store, no webhook and no gateway exists to draw an edge to.

```mermaid
flowchart LR
    Env["PORT environment variable"]
    Sig["Operator CTRL+C — SIGINT"]

    subgraph Host["Host machine — loopback only"]
        Client["Local HTTP client<br/>curl, test harness, browser"]
        Proc["node server.js<br/>one process, one event-loop thread"]
    end

    Console["Operator console<br/>stdout and stderr"]
    Shell["Invoking shell or supervisor"]

    subgraph AbsentInt["Absent from the repository — no edge reaches these"]
        ExtApi["Third-party REST, GraphQL<br/>or SOAP API"]
        Broker["Message broker, queue or topic"]
        IdP["Identity provider or token service"]
        Store["Database, cache or object store"]
        Hook["Outbound webhook or event stream"]
        Gateway["API gateway or reverse proxy"]
    end

    Env -->|"read once at startup"| Proc
    Sig -->|"graceful stop"| Proc
    Client -->|"HTTP request to 127.0.0.1:PORT"| Proc
    Proc -->|"response, text/plain, fixed Content-Length"| Client
    Proc -->|"startup, request and failure lines"| Console
    Proc -->|"exit status 0 or 1"| Shell
```

The flow has two properties worth naming. First, it is **complete**: every arrow in the figure has a line range behind it (`Env` → `resolvePort` at `server.js:159`; `Sig` → `onSigint` at `server.js:173`; client → listener at `server.js:174`; response at `server.js:54`; console lines at `server.js:46,104,141,86,113,162`; exit status at `server.js:114,121,163`). Second, it is **unidirectional in the sense that matters**: the process is the terminus of every inbound edge and the origin of every outbound one, so no request path passes through a second system and no response depends on one.

#### 6.3.5.2 API Architecture Diagram

**Figure 6.3-2 — API architecture: two tiers and the concerns implemented at neither.** The transport tier belongs to Node's `http` module and the application tier to `server.js`. No edge crosses from the application tier to the grouped concerns at the bottom, because no authentication, authorization, rate limiting, versioning, schema validation, description or gateway exists at any layer.

```mermaid
flowchart TB
    Caller["Local HTTP client<br/>curl or test harness"]

    subgraph NodeLayer["Transport tier — Node.js http module"]
        Socket["Listening socket<br/>127.0.0.1 and a constant port"]
        Parser["HTTP parser<br/>answers 400 or 431 itself"]
    end

    subgraph AppLayer["Application API tier — server.js"]
        Log["Request logger<br/>one stdout line before routing"]
        Router["Router<br/>exact method and pathname equality"]
        Table["Frozen route table<br/>one entry, GET /hello"]
        Hello["handleHello<br/>200 with 11-byte Hello world"]
        NotFound["handleNotFound<br/>404 with 9-byte Not Found"]
        Funnel["sendText<br/>the only response writer"]
        Failure["Catch block<br/>constant 500 or res.destroy"]
    end

    subgraph AbsentApi["Implemented at neither tier"]
        AuthN["Authentication and authorization"]
        Limit["Rate limiting and quotas"]
        Version["Versioning and deprecation"]
        Schema["Request schema validation"]
        Spec["OpenAPI or schema document"]
        Edge["API gateway or reverse proxy"]
    end

    Caller -->|"HTTP request"| Socket
    Socket --> Parser
    Parser -->|"accepted request"| Log
    Log --> Router
    Router --> Table
    Table -->|"match"| Hello
    Router -->|"no match"| NotFound
    Router -->|"throw"| Failure
    Hello --> Funnel
    NotFound --> Funnel
    Failure --> Funnel
    Funnel -->|"status, text/plain, Content-Length"| Caller
```

The diagram makes the API's architecture legible in one glance: the tier boundary is the `request` event registration (`server.js:168`), everything above it is Node's, and everything below it is one funnel. It also shows why the concerns at the bottom have no place to attach — there is no middleware chain, no interceptor and no per-route hook between `Log` and `Router`, so each would be a new component rather than a configuration option.

#### 6.3.5.3 Message Flow Diagrams

**Figure 6.3-3 — The inbound message flow, as a sequence.** This is the only end-to-end message exchange in the system. The handler runs to completion inside the single turn that the `request` event opens, so the sequence has no asynchronous segment, no retry and no continuation: every step that is not Node's parser is a synchronous function call.

```mermaid
sequenceDiagram
    autonumber
    participant C as Local HTTP client
    participant N as Node.js HTTP parser
    participant R as Router
    participant T as Frozen route table
    participant H as Endpoint handler
    participant F as Response funnel

    Note over N: A malformed head or one over 16384 bytes is answered 400 or 431 here, before the handler runs
    C->>N: connect and send request line to 127.0.0.1 at the configured port
    N->>R: request event carrying req and res
    R->>R: write one stdout line with timestamp, method and raw target
    R->>T: match exact method and exact parsed pathname
    alt Route found
        T-->>R: handleHello
        R->>H: handler with req and res
        H->>F: sendText 200 with Hello world
    else No route
        R->>H: handleNotFound with req and res
        H->>F: sendText 404 with Not Found
    end
    F-->>C: HTTP/1.1 status, text/plain, Content-Length and body
    Note over R,F: A throw inside dispatch ends here as a constant 500, or as a destroyed connection when headers were already sent
```

Two properties of the sequence are integration-relevant. The log line is emitted **before** the routing decision (`server.js:71` precedes `server.js:79-84`), so a recorded request is one the handler received — an ordering a harness can rely on. And the response is written by exactly one participant, so a caller can depend on a single frame carrying the status, the media type, the length and the body in one write ([6.3.2.1](#6321-protocol-specifications)).

**Figure 6.3-4 — The console channel, as a sequence.** This is the system's only outward message flow. Both streams are fire-and-forget: the application writes a line and never learns whether anything read it, which is why the format is the entire contract and why the operator's capture is the only durability the record has.

```mermaid
sequenceDiagram
    autonumber
    participant P as Supervisor or shell
    participant A as Application server.js
    participant O as Operator console or capture

    Note over A,O: Fire-and-forget on both channels — no acknowledgement, no retry, no correlation id
    A->>O: stdout — Server listening on port PORT
    loop Every handled request, written before the response
        A->>O: stdout — ISO-8601 timestamp, method, raw target
    end
    opt Failure path
        A->>O: stderr — one line, message only, no stack trace
    end
    P->>A: SIGINT
    A->>O: stdout — Server shutting down
    A-->>P: exit status 0, or 1 when a failure code was already set
```

Read together, the two figures are the message architecture: one request in, one response out, and one log line per request out — with no queue between any of the steps, no acknowledgement on any edge, and no correlation identifier to tie the request to its line (§5.4.2).


### 6.3.6 References

- `server.js` — the entire runtime and the only integration surface: the single `require('http')` import (`:1`), the constants including the loopback `HOST` (`:3-7`), the frozen single-entry route table (`:9-11`), module state (`:13-15`), the port resolver (`:17-43`), the request logger that writes the target verbatim (`:45-47`), the only response writer with its `Content-Type` and `Buffer.byteLength` `Content-Length` (`:49-56`), the two endpoint handlers and their constant bodies (`:58-64`), exact method-and-pathname routing with the catch-all (`:66-84`), the failure path and its constant 500 (`:85-100`), the readiness line (`:103-105`), bind-failure classification (`:107-115`), the shutdown ladder and its exit-status preservation (`:117-156`), and the bootstrap whose single `listen` call pins the bind address (`:158-177`)
- `package.json` — the seven-field manifest with no dependency block, one `start` script, package version `1.0.0` and the `engines.node` floor `>=18.0.0` (`:1-13`); establishes that no third-party client, SDK or broker library can be resolved
- `package-lock.json` — `lockfileVersion` 3 locking zero packages and declaring the contradicting name `hello_world` (`:2-12`); evidence for the external-dependency inventory and for gap G-1 in the versioning analysis
- `README.md` — the sole API specification: the tutorial-not-production statement with no external services (`:16`), prerequisites (`:18-26`), the `curl` examples including the method mismatch and the three matching rules (`:57-91`), Node's own `400`/`431` rejections (`:129`), the contracted response blocks and the application-versus-Node header ownership (`:133-161`), the seven console line families (`:165-171`), and the project's purpose as an integration test target (`:1-2`)
- `LoginTest.java` — the 128-byte inert stub whose `main` body is the undefined token `Web`; evidence that no legacy Java interface exists
- `industry.csv` — the single-column list of 43 sector labels; evidence that the CSV is unreferenced seed data rather than a file interface
- `sample.doc`, `100Pages.pdf`, `demo.jpg`, `test.py.txt`, `test.txt.txt` — unreferenced binary assets and two zero-byte placeholders; evidence that no inert artefact is an interface
- repository root (folder, path `""`) — the complete nine-child inventory, and the `find` sweep establishing that no `Dockerfile`, `.github` directory, `*.conf`, `*.yaml`, `*.yml`, `*.toml`, `*.ini` or `*.tf` file exists anywhere in the tree
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — the acceptance record reused here: median latency 0.000472 s against a 0.010 s bar, 100 of 100 concurrent requests answered `200`, the 1,500-request load run, and the statements that "External integrations: none exist" (line 149) and "Integration risk: none exists" (line 211)
- `blitzy/documentation/` — the folder holding that guide; the only non-source subtree in the repository
- git refs `main`, `origin/main`, `origin/12-june`, `origin/15-june`, `origin/QA-16-july-branch`, `origin/blitzy-1d3b2906-…`, `origin/blitzy-4b0953cf-…`, `origin/blitzy-4d0bae1a-…`, `origin/blitzy-9e59b721-…`, `origin/blitzy-ac6f86f9-…`, `origin/blitzy-cfabd31b-…` — ten branches, four of which declare `express ^5.2.1` and none of which declares an outbound client; the `git grep` over `git rev-list --all` that confirms it
- commits `1fa7702` ("Correct README statements about the server's observable behaviour") and `7df9457` ("Qualify the README handler-failure bullet to match the code") — evidence that the documented contract drifted from the code and was corrected by hand, since nothing enforces agreement

Live verification performed against the unmodified repository on Node.js `v22.23.5`, all recorded in [6.3.1](#631-applicability-determination-and-evidence): the `200` response and its full header set; `HEAD` and `OPTIONS` answered `404` with no `Access-Control-*` header; `Authorization`, `X-Api-Key` and `Content-Type` headers ignored; `/v1/hello`, `/api/hello`, `/health`, `/status` and `/metrics` answered `404`; 300 sequential and 50 parallel requests all answered `200` with no `429`, `RateLimit-*` or `Retry-After`; a 20 KB request head answered `431` with no log line; a JSON `POST` answered `404` with the body unread; an HTTP/1.0 request answered `HTTP/1.1` with `Connection: close`; an absolute-form target answered `200` and logged verbatim; and a `/proc/<pid>/fd` inventory showing exactly one socket — the listener — with no child process. No external web source was needed for this section; the Node.js HTTP defaults quoted (`keepAliveTimeout` 5000 ms, `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `maxHeaderSize` 16384 bytes) were read from the runtime itself.

Cross-referenced specification sections, whose evidence this section reuses rather than restates:

- [1.3.2 Out-of-Scope](#132-out-of-scope) — authentication, authorization, rate limiting, API gateways, reverse proxies, load balancers and external services all explicitly excluded
- [2.4.1 Implementation Considerations by Feature](#241-implementation-considerations-by-feature) — gap G-1, the manifest/lockfile identity mismatch, and F-008, the finding that changing the bind address is a source change
- [3.4 Third-Party Services](#34-third-party-services) — the external service inventory, the authentication and cloud posture, and the counterpart requirements this section's contracts table extends
- [3.6.4 Containerization, IaC and CI/CD](#364-containerization-infrastructure-as-code-and-cicd) — the absence of any gateway, proxy, container or pipeline artefact that a gateway configuration would live in
- [5.1.4 External Integration Points](#514-external-integration-points) — the boundary table and the "no third-party systems" finding that this section's applicability determination builds on
- [5.3.7 Architecture Decision Records](#537-architecture-decision-records) — ADR-009 "No authentication, authorization, rate limiting or CORS layer", the decision this section instantiates four times in [6.3.2](#632-api-design)
- [5.4.1 Monitoring and Observability](#541-monitoring-and-observability), [5.4.2 Logging and Tracing Strategy](#542-logging-and-tracing-strategy) and [5.4.3 Error Handling Patterns](#543-error-handling-patterns) — the console-only observability surface, the absent correlation identifier, and the three failure tiers plus unreachable branches behind [6.3.3.5](#6335-error-handling-strategy)
- [5.4.4 Authentication and Authorization Framework](#544-authentication-and-authorization-framework) and [5.4.5 Performance Requirements and Service Levels](#545-performance-requirements-and-service-levels) — the no-credential and no-CORS posture, and the Node timeout defaults and measured latency figures quoted throughout
- [6.1.1 Applicability Determination](#611-applicability-determination), [6.1.2.4 Load Balancing Strategy](#6124-load-balancing-strategy), [6.1.2.6 Retry and Fallback Mechanisms](#6126-retry-and-fallback-mechanisms), [6.1.3.2 Auto-Scaling Triggers and Rules](#6132-auto-scaling-triggers-and-rules), [6.1.3.3 Resource Allocation Strategy](#6133-resource-allocation-strategy) and [6.1.3.5 Capacity Planning Guidelines](#6135-capacity-planning-guidelines) — the single-deployable-unit finding, and the absences of a distributor, a retry, an admission control and a queue depth that this section's API, message and gateway areas depend on
- [6.2.1 Applicability Determination and Evidence](#621-applicability-determination-and-evidence), [6.2.3.1 Migration Procedures](#6231-migration-procedures), [6.2.3.4 Data Storage and Retrieval Mechanisms](#6234-data-storage-and-retrieval-mechanisms), [6.2.3.5 Caching Policies](#6235-caching-policies) and [6.2.5.5 Batch Processing Approach](#6255-batch-processing-approach) — the absence of any store to scope an authorization grant to, the route table as the only change point, the unread-payload measurement, and the absent batch layer


## 6.4 Security Architecture

### 6.4.1 Applicability Determination

**Detailed Security Architecture is not applicable for this system.**

The delivered system is one 177-line CommonJS file (`server.js`) that exposes a single inbound endpoint — `GET /hello` — on the loopback interface, answers with an 11-byte constant, and holds nothing worth protecting: no credential, no user, no session, no file, no store, no outbound connection and no request header ever read (`server.js:1-177`; `README.md:16`, "no database, no authentication and no external services"). Each discipline this section is asked to describe presupposes at least one of four prerequisites, and the repository was checked against all four rather than assumed to lack them.

| Prerequisite of a security architecture | State in this repository | Evidence |
|---|---|---|
| A principal whose identity must be established | None. No credential, header, certificate, token or cookie is read, stored or compared anywhere | `server.js:1-177`; runtime probe: `Authorization: Bearer abc` and `Cookie: sid=1` both answered `200`, identically to an anonymous request |
| A resource or record protected by a permission | None. The only response is a constant string, and the process opens no file, database, cache or queue | `server.js:1,54,59,63,99`; the sole import is `require('http')` |
| Data at rest or in transit over an untrusted network | No data at rest of any kind; the only transport is plaintext HTTP bound to `127.0.0.1` | `server.js:6,174`; `<i>find</i>` sweep for certificates, keys or config files returns nothing |
| A policy decision to evaluate per request | None. The only decision is exact equality on `(method, pathname)` against one frozen route record | `server.js:9-11,66-68,79-84` |

Four security-relevant properties nevertheless exist as properties of the delivered code, not of a hypothetical system. They are documented here because a reader of this specification must be able to audit them: the **access-control boundary is the loopback interface** and nothing else; the **failure path** obeys a deliberate non-disclosure rule while its one client-controlled output channel does not obey the corresponding escaping rule; the **supply chain** is zero packages deep but its manifest admits an end-of-life runtime and its lockfile cannot satisfy `npm ci`; and the **operator console** is the only record the system produces, with no identity, status code or integrity protection. The tables below state which parts of the requested architecture are truly absent and what stands in their place.

| Requested area | Verdict | What actually operates | Section |
|---|---|---|---|
| Authentication framework | Not implemented, and not required by the design | Reachability of `127.0.0.1` plus the host's process model | [6.4.3](#643-authentication-framework) |
| Authorization system | Not implemented, beyond a deny-by-default route table | Exact method-and-path matching; every other request answered `404` | [6.4.4](#644-authorization-system) |
| Data protection | Partially applicable — transport and log hygiene only | Loopback-only plaintext listener; constant bodies; console logging | [6.4.5](#645-data-protection) |
| Security control matrix | Applicable as a record of what is and is not in force | Preventive, detective and corrective controls enumerated with verification | [6.4.6](#646-security-control-matrix) |
| Security diagrams | Applicable as evidence of the absences | Authentication flow, authorization flow and zone diagrams | [6.4.7](#647-security-diagrams) |
| Compliance requirements | Applicable to runtime, licence and build integrity only | Zero packages, Node floor `>=18.0.0`, no licence file, stale lockfile | [6.4.8](#648-compliance-requirements) |

**Standard security practices that are followed instead.** These are the controls the delivered code does implement. Each is a property of a specific line range, and each is verified rather than asserted.

| Practice in force | How it is implemented | Evidence |
|---|---|---|
| Deny-by-default network exposure | The bind address is the module constant `127.0.0.1`, passed to the only `listen` call, so no off-host principal can reach the socket | `server.js:6,174`; `/proc/net/tcp` shows the single listener `0100007F:0BB8`; a request to the host's own `10.11.0.52:3000` was refused |
| Least privilege at start-up | Ports below `1024` are rejected before any socket is created, so the process never needs to run as root or hold `CAP_NET_BIND_SERVICE` | `server.js:4,38`; `README.md:211` |
| Validation of the only external input | `PORT` is trimmed, restricted to `/^\d+$/`, range-checked `1024`–`65535`, and an empty value is rejected rather than defaulted | `server.js:17-43,159-165` |
| Log-forging resistance (CWE-117) on the configuration channel | Control characters in a rejected `PORT` value are rendered as `\uXXXX` so a rejected value still produces exactly one stderr line | `server.js:22-26`; `README.md:222`; Project Guide D5 (line 182) |
| Non-disclosure on the client channel | A throw is answered with the constant 21-byte body `Internal Server Error`; `error.message` goes only to the operator's stderr, and no stack frame is ever written to a response | `server.js:85-100`; Project Guide compliance matrix (line 163) |
| No reflection and no injection surface | Both success bodies are string literals; no request-derived value is written into a response; no `eval`, `new Function`, `vm`, `child_process` or dynamic dispatch exists | `server.js:54,59,63,99`; runtime probe with `?q=<script>alert(1)</script>` returned the constant body |
| No deserialisation or payload parser | No request body is read — no `data`, `end` or `readable` listener exists — so no payload format can be attacked | `server.js:1-177`; a JSON `POST` to `/hello` is answered `404` with the body unread |
| Bounded resource use per connection | Node's defaults apply because `http.createServer` is called with no options: 16 KB header cap (`431`), 60 s `headersTimeout`, 300 s `requestTimeout`, 5 s `keepAliveTimeout` | `server.js:168`; probed values `16384`, `60000`, `300000`, `5000`; a 20 KB head returned `431` |
| Bounded shutdown against a stalled client | `close()` → `closeIdleConnections()` → unref'd 1000 ms grace timer → `closeAllConnections()` ends anything still open, so a half-sent request head cannot hold the process | `server.js:125-156`; measured ~1030 ms with a half-sent head, exit status `0` |
| Minimal supply chain | `package.json` declares no dependency block and `package-lock.json` locks zero packages, so nothing from the npm registry executes in the process | `package.json:1-13`; `package-lock.json:1-12` |

**What this section is not.** It does not describe a control that would exist after a security review, and it does not recommend a target architecture: authentication, authorization, TLS, rate limiting and secret management are recorded as out of scope in [1.3.2](#132-out-of-scope) and as accepted risk by Project Guide chapter 6 (lines 208-209). Any network-facing reuse of this code is a new design, not a configuration change, because the bind address itself is a source constant.


### 6.4.2 Security Posture, Assets and Trust Boundaries

**The posture in one sentence.** The system is an unauthenticated, unencrypted, single-endpoint service confined to the loopback interface, whose protection comes entirely from the operating system's process model and whose entire information holding is three string literals.

**Assets.** Four assets exist, and none of them is held by the application for longer than one function call.

| Asset | Where it lives | Exposure | Evidence |
|---|---|---|---|
| The two constant response bodies (`Hello world`, `Not Found`) and the constant failure body | String literals in `server.js` | Public to any host process that can open a socket; reveals nothing | `server.js:59,63,99` |
| The access record — one line per handled request carrying timestamp, method and the raw target | The operator's console, via `console.log` | Leaves the process in cleartext and is retained only by whatever the operator captured | `server.js:45-47` |
| The effective listening port and bind address | Module constants plus the resolved `PORT` | Disclosed to any local observer and to the operator at start-up | `server.js:3-6,104,174` |
| Process integrity — the running code and its exit status | The Node process and its parent shell | Governed by host filesystem and process permissions, which the repository neither sets nor documents | `server.js:114,121-123,163` |

No credential, key, token, personal record, customer identifier or secret exists to add to that list: a scan of every tracked file, including the binary fixtures and every commit on every ref, found no key, certificate, password or token material.

**Trust boundaries.** Two boundaries exist in the request path and one exists outside it.

| Boundary | What crosses it | Control in force | Assessment |
|---|---|---|---|
| Host loopback → process socket | HTTP/1.1 request frames from any local process, under any host user | None inside the application; the bind address plus host user and process isolation are the whole control | The single trust boundary. Any local process can call the endpoint, and the request carries no identity |
| Process → operator console | Startup, access, shutdown and failure lines | None: the write is unauthenticated, unencrypted and unescaped for the request target | The only egress. Its content may include client-supplied text, including userinfo or tokens in an absolute-form target |
| Operator → process | `PORT` on start-up, `SIGINT` at shutdown | Range and character validation on `PORT`; an idempotency latch on `SIGINT` | The only inputs the operator supplies; both are validated as far as their types allow |

**Threat model.** Each STRIDE category was evaluated against the delivered code. "Bounded" means a specific line range limits the exposure; "not applicable" means there is no asset of the kind the threat targets.

| Threat category | Applicability | What bounds it, or why nothing exists to attack | Evidence |
|---|---|---|---|
| Spoofing | Not applicable | No identity is asserted or consumed, so there is nothing to impersonate. Any local process is served identically | `server.js:1-177`; probe with forged `Authorization` header answered `200` |
| Tampering | Not applicable in flight; host-level only | No state is written, no file is opened and the route table is frozen; tampering is possible only by editing `server.js` or its runtime on disk | `server.js:9-11`; no `fs` import |
| Repudiation | **Applicable and unmitigated** | The access line carries no identity, no status code and no client address, so no action can be attributed or disproved | `server.js:45-47`; [6.4.4.5](#6445-audit-logging) |
| Information disclosure | Bounded | Bodies are constants and reflect nothing; the one disclosure path is the raw request target written to the console | `server.js:46,54`; probe: `GET http://user:pass@127.0.0.1:3000/hello` logged with the credentials intact |
| Denial of service | **Applicable and only partly mitigated** | No rate limit or quota exists; Node's header and request timeouts plus the one-second shutdown bound limit a single connection, and the single event-loop thread is the shared resource | `server.js:168`; 300 requests at concurrency 50 all answered `200`; [6.4.6](#646-security-control-matrix) |
| Elevation of privilege | Not applicable | No privilege exists to elevate: no user, role, capability, privileged port or elevated operation | `server.js:4,38`; no `child_process`, `os` or file access |

**Verified probes.** Every statement in the preceding tables was measured against the unmodified repository on Node.js `v22.23.5`.

| Probe | Result | What it establishes |
|---|---|---|
| `GET /hello` with no credential | `200`, `text/plain`, `Content-Length: 11` | The endpoint is anonymous by construction |
| Same request with `Authorization: Bearer abc` and `Cookie: sid=1` | `200`, byte-identical response | Credentials are neither required nor consulted |
| `curl https://127.0.0.1:3000/hello` | TLS handshake fails, curl exit `35` | No TLS terminator and no HTTPS listener exists |
| Connection to the host's non-loopback address on the same port | Refused, curl exit `7`; `/proc/net/tcp` lists only `127.0.0.1:3000` | The loopback bind is the effective access control |
| Request head padded to 20 KB | `431 Request Header Fields Too Large`, written by Node; no log line | Transport limits are enforced before application code runs |
| Request target containing `ESC` or `NUL` | `400 Bad Request`, written by Node; no log line | The parser, not the application, prevents control-character forgery of log lines |
| `GET /hello?q=<script>alert(1)</script>` and a script-shaped path | `200` with `Hello world`, `404` with `Not Found`; the payload appears only in the stdout log | No response reflects request input |
| 300 requests at concurrency 50 | 300 × `200`, no `429`, no `Retry-After` | No admission control exists at any layer |
| Full-text search for `password`, `secret`, `jwt`, `oauth`, `bcrypt`, `set-cookie`, `private key` across every tracked file and every commit | Zero matches in code; only incidental English prose in the inert fixtures | No credential handling exists to review |

**Residual security risks carried by the delivered system** are registered with severities in [6.4.6.3](#6463-residual-risk-register) and were already accepted by the Project Guide's risk table (chapter 6, lines 208-209): plaintext transport, no authentication, no rate limiting, and a verbatim request target in the console record.


### 6.4.3 Authentication Framework

**No authentication framework exists.** `server.js` reads no request header, parses no credential, issues no challenge, sets no cookie and holds no identity. The five areas below are therefore documented in the same shape: the mechanism that is absent, the evidence of its absence, the mechanism that substitutes for it, and what would have to be added for the area to become real. The substitutes are structural rather than cryptographic — the bind address and the constancy of the response — and they are the reason the absence is tolerable for a local teaching artifact.

#### 6.4.3.1 Identity Management

**No identity is established, stored or propagated.** There is no user record, no directory, no identity provider, no credential store, no registration path and no principal type. The only request-derived values the system uses are `req.method` and `req.url` for routing and logging, and the parsed pathname for dispatch (`server.js:46,71,76-77`).

| Identity concern | State | Evidence |
|---|---|---|
| Principal types (human, service, tenant) | None defined. No `user`, `account`, `tenant`, `client` or `subject` concept appears in the code | `server.js:1-177` |
| Identity source (header, certificate, cookie, query) | None. No header name appears anywhere in the file; the query string is discarded during matching | `server.js:76-77`; `README.md:88` |
| Identity store or directory | None. No `fs` import, no database, no cache, so no store exists to query | `server.js:1`; [6.4.5.1](#6451-encryption-standards) |
| Identity propagation to logs or downstream systems | None. Nothing is attributed to a caller, and nothing is called downstream | `server.js:46` |
| Effective identity boundary | The host's process model: every process on the machine can call the endpoint, under whatever user it runs as | `server.js:6,174` |

The consequence is that the system cannot distinguish two callers at all, not even to count them. What bounds the exposure is that an anonymous caller receives only a fixed string: `handleHello` returns the same 11 bytes to every request (`server.js:58-60`), so there is no data an identity could be used to withhold.

#### 6.4.3.2 Multi-Factor Authentication

**Not present, and not applicable.** Multi-factor authentication protects an identity-establishing step; this system has no such step to strengthen, no factor to enrol, no second-factor challenge, no one-time-password generator and no cryptographic comparison. A search of every tracked file for `mfa`, `totp`, `hotp`, `webauthn`, `otp` and `sso` returns no implementation, and `package.json` declares no dependency that could supply one (`package.json:1-13`).

The nearest analogue in force is at the network layer and outside the repository: reaching the socket requires code execution on the same host, so the host's own authentication — login, screen lock, sudo policy — is the only factor that gates access, and the application neither observes nor enforces it.

#### 6.4.3.3 Session Management

**No session exists.** The application creates, stores, looks up and expires nothing between requests. Module state holds exactly three mutable values — `server`, `port` and `shuttingDown` (`server.js:13-15`) — and none of them is per-client: they describe the single listening process, not any caller.

| Session concern | State | Evidence |
|---|---|---|
| Session identifier or cookie | None. No `Set-Cookie` is emitted and no cookie header is read | `server.js:49-56`; every response carries only `Content-Type`, `Content-Length` and Node's `Date`, `Connection`, `Keep-Alive` |
| Server-side session store | None. No store, no map keyed by caller, no TTL, no eviction | `server.js:13-15` |
| Idle and absolute timeouts | Only transport-level: `keepAliveTimeout` 5000 ms governs an idle socket, and `requestTimeout` 300000 ms bounds a whole request. Neither is a session concept | `server.js:168`; probed defaults |
| Fixation, rotation, revocation | Not applicable — there is no identifier to fix, rotate or revoke | `server.js:1-177` |
| Cross-request state | None. Each request is answered from constants, and no response depends on an earlier one | `server.js:58-64` |

The security consequence is favourable: no session store means no session store to breach, no fixation attack, no cross-site request forgery surface (no ambient credential is ever attached to a request) and no revocation gap. It also means no caller can be held to a quota or isolated from another; see the denial-of-service row of [6.4.6.1](#6461-control-matrix-by-category).

#### 6.4.3.4 Token Handling

**No token is issued, accepted, validated or forwarded.** There is no signing key, no signature verification, no expiry check, no audience or issuer claim, no introspection call and no `crypto` import — the single import in the file is `require('http')` (`server.js:1`). An `Authorization: Bearer …` header is not merely ignored in effect; the code path that would read it does not exist, because the request headers object is never accessed.

The one place a token-shaped value can enter the system is the request target itself, and it is not handled as a token there: `/hello?access_token=…` matches the route on the parsed pathname and is answered `200` exactly like `/hello`, while the full target is written to the operator's console (`server.js:46,76`). That is a logging exposure, not token handling, and it is registered in [6.4.5.3](#6453-data-masking-and-log-hygiene).

#### 6.4.3.5 Password Policies

**No password exists, so no policy applies.** No credential is stored, hashed, compared or transmitted; there is no password field, no hashing function, no salt, no cost parameter, no rotation rule, no lockout and no complexity requirement. A search across every tracked file for `password`, `passwd`, `bcrypt`, `scrypt`, `argon2` and `pbkdf2` returns zero matches in code.

| Password-policy control | State | Evidence |
|---|---|---|
| Storage format and hashing | None — nothing to hash | `server.js:1-177` |
| Strength, rotation and reuse rules | None | `package.json:1-13`; no configuration file exists |
| Failed-attempt lockout or throttling | None, at any layer; 300 rapid requests were answered `200` | probe; [6.4.6.1](#6461-control-matrix-by-category) |
| Recovery or reset path | None | no endpoint other than `GET /hello` exists (`server.js:9-11`) |

The only credential-adjacent input the system accepts is the `PORT` environment variable, and its handling is validation rather than authentication: digits only, integer, `1024`–`65535`, with control characters escaped in the rejection message (`server.js:17-43`). [6.4.8.1](#6481-runtime-support-and-patching) records the operator's obligation to keep that environment value free of sensitive content, since the rejected form of it is printed to stderr.


### 6.4.4 Authorization System

**No authorization system exists.** With no principal to authorize, no protected resource to scope and no policy to evaluate, the only decision the application makes is exact string equality on `(method, pathname)`. That decision is a router, but it does produce one genuinely security-relevant property: anything the frozen route table does not name is refused rather than served, so the reachable surface is exactly one record (`server.js:9-11,66-68,84`).

#### 6.4.4.1 Role-Based Access Control

**No roles exist.** There is no role definition, no role-to-permission mapping, no role assignment and no caller attribute from which a role could be derived.

| RBAC element | State | Evidence |
|---|---|---|
| Role catalogue | None. No `role`, `group`, `scope`, `claim` or `permission` identifier appears anywhere in the tree | repository-wide search |
| Role assignment | None. There is no principal to assign a role to | `server.js:1-177` |
| Role resolution per request | None. No request attribute is inspected beyond method and target | `server.js:76-77` |
| Distinct outcomes by role | None possible: one handler, one constant body, no conditional on any request attribute | `server.js:58-60` |

Because no role exists, the endpoint cannot behave differently for any caller, which removes a class of vulnerability outright — there is no privilege combination to misconfigure and no elevation path. Equally, there is no seam at which a role check could be introduced: the dispatch chain is `logRequest` → `matchRoute` → `route.handler`, three synchronous calls with no middleware, interceptor or per-route hook between them (`server.js:70-84`).

#### 6.4.4.2 Permission Management

**No permission model, no grant store, no administration surface.** There is no way to express "caller X may do Y", no place such a statement would be stored and no actor who could make it. Permission management in this system is a source edit to a frozen array: adding a route means adding an object literal to `ROUTES` (`server.js:9-11`), which is a code change subject to whatever review the repository's VCS policy imposes, not a runtime administrative action.

| Permission concern | State | Evidence |
|---|---|---|
| Permission vocabulary | None | `server.js:1-177` |
| Grant store or policy file | None. No `*.json` policy, no `*.rego`, no `*.conf`, no `*.yaml` policy artefact exists | repository inventory |
| Administrative interface | None. No endpoint other than `GET /hello`; no CLI flag other than `PORT` | `server.js:9-11,159` |
| Change control | Git commits on the repository; no CI check, no branch protection recorded in the tree | `package.json:5-8`; no `.github` directory exists |

#### 6.4.4.3 Resource Authorization

**No resource is protected, and the system holds none.** The response body is a literal, so there is no row, object, tenant or file whose owner could be compared with a caller. Resource-level authorization is therefore not "missing" in the sense of a gap to close: it has no subject matter.

What the application does enforce is a **resource-shaped boundary by omission**: any path other than `/hello`, and any method other than `GET` on `/hello`, is answered `404` with the constant body `Not Found` (`server.js:62-64,84`). The behaviour is verified in the repository's own documentation — `POST /hello`, `/hello/` and `/Hello` are all documented as `404` (`README.md:79-91`) — so a caller cannot reach an unintended code path by varying the target, and no directory traversal, path canonicalisation or file-inclusion surface exists because no path is ever used to reach a file (`server.js:1` imports only `http`).

#### 6.4.4.4 Policy Enforcement Points

**One enforcement point exists, and it is the router.** A policy enforcement point is a location where the system can refuse an action. In `server.js` that is the return value of `matchRoute` at the dispatch site; there is no second gate.

| Potential enforcement point | Present | Where a refusal would occur |
|---|---|---|
| Network edge (gateway, proxy, firewall) | No. Nothing sits in front of the listener and no proxy configuration exists | Nowhere; the bind address is the only edge (`server.js:6,174`) |
| Transport or TLS client authentication | No. The listener is plaintext and there is no trust store | Nowhere ([6.4.5.4](#6454-secure-communication)) |
| Request authentication filter | No. No header is read | Nowhere ([6.4.3](#643-authentication-framework)) |
| Router / dispatcher | **Yes** — the only one | `handleRequest` calls `handleNotFound` when `matchRoute` returns nothing (`server.js:79-84`) |
| Handler-level ownership check | No, and not needed: no handler touches a resource | Nowhere |
| Response filter or data-redaction layer | No. The single writer `sendText` emits fixed bodies | Nowhere; redaction is unnecessary because nothing is reflected (`server.js:49-56`) |

The enforcement point is *fail-closed for unknown routes and fail-open for callers*: any caller may exercise the one route, and any target outside the table is refused. The order also matters for audit: the access line is written **before** the routing decision (`server.js:71` precedes `server.js:79-84`), so refused requests are recorded, but nothing in the record distinguishes a refusal from a success.

#### 6.4.4.5 Audit Logging

**An access log exists; an audit log does not.** The distinction is material: the system records that a request arrived, but not who made it, what happened to it or whether it was refused.

| Attribute of an audit record | Present | Evidence |
|---|---|---|
| Timestamp | Yes — ISO-8601 UTC with milliseconds, from `new Date().toISOString()` | `server.js:46`; `README.md:131` |
| Actor identity | No — no identity exists to record | `server.js:45-47` |
| Action and outcome (method, target, status) | Partial: method and raw target are recorded, the status code is **not** | `server.js:46`; a `200` and a `404` produce identical line shapes |
| Source address, correlation identifier, integrity protection | None — no client address, no request ID, no signature or sequence number, no append-only store | `server.js:45-47` |

The record's own trustworthiness is bounded in two directions. **Log forging:** the request target is written unescaped, so its content is whatever the client sent — but Node's parser rejects control characters in the target with `400` before the handler runs (verified with `ESC` and `NUL`), so a client cannot manufacture a line break or an escape sequence; only printable text can be injected. **Log disclosure:** the same unescaped field carries whatever the client put in the target, so an absolute-form target with userinfo, or a query string carrying a credential, is persisted verbatim in the operator's console. Both behaviours were reproduced: `GET http://user:pass@127.0.0.1:3000/hello` was logged with the credentials intact, and `GET /hello?access_token=SUPERSECRET` was logged with the value intact. The Project Guide accepts this as the one security risk of the logging design (chapter 6, line 208) on the grounds that the listener is loopback-only and the output is confined to the operator's terminal, noting that the escaper used for the rejected port value would close the gap if the format were ever relaxed.

Retention is whatever the operator captured: the application writes to stdout and stderr and never to a file, so there is no rotation, no durable store and no deletion control (`server.js:45-47,86,104,113,141,162`). Durability, correlation and tracing gaps are covered in [5.4.2](#542-logging-and-tracing-strategy).


### 6.4.5 Data Protection

**Data protection is applicable in two narrow respects and inapplicable in the rest.** The system stores nothing, so there is no data at rest to encrypt, mask or delete; it transmits three constants over plaintext loopback, so confidentiality depends entirely on the interface rather than on cryptography; and it writes one client-influenced field to the operator's console, which is the single point where a data-handling rule has any effect. Each area below states that boundary precisely.

#### 6.4.5.1 Encryption Standards

**No encryption is implemented, because no ciphertext would protect anything.** There is no symmetric or asymmetric operation, no hashing, no message authentication, no key derivation and no `crypto` module reference in the repository; the sole import is `require('http')` (`server.js:1`).

| Encryption concern | State | Evidence |
|---|---|---|
| Data at rest | Not applicable: the process opens no file, no database, no cache and no queue, so there is no stored data | `server.js:1`; no `fs`, `net` or database client |
| Data in transit | Plaintext HTTP/1.1 only, over loopback. A TLS handshake attempt against the listener fails (curl exit `35`) | `server.js:6,168,174`; probe |
| Hashing or integrity digests | None. No `createHash`, no digest comparison, no signature; `Content-Length` is the only integrity-adjacent field and it is a framing value | `server.js:54` |
| Cryptographic library availability | None resolvable: `package.json` declares no dependency, so no crypto package could be installed without a manifest change | `package.json:1-13` |

What substitutes for encryption is the **compartmentalisation of the trust boundary**: the listener refuses to exist on any address other than `127.0.0.1`, so the traffic never crosses a network segment where it could be observed, and the host's own kernel policy is the confidentiality control. On the same host, any process running as any user can still read the plaintext, which is why the Project Guide records plaintext transport as accepted risk rather than a mitigation (chapter 6, line 209).

#### 6.4.5.2 Key Management

**No key, secret, certificate or credential exists anywhere in the repository, so there is no key lifecycle to manage.** A scan of every tracked file — including the binary fixtures and every commit on every ref — found no private key, certificate, API key, token or password material.

| Key-management function | State | Evidence |
|---|---|---|
| Key generation, storage, rotation, revocation | None. No key exists, and no key store, KMS client, vault path or `*.pem`/`*.crt` file is present | `server.js:1-177`; repository inventory |
| Secret injection into the process | None. `process.env` is read once, at `server.js:159`, for `PORT` only; no other variable is read, and there is no config file, CLI flag or secret store | Project Guide appendix E, lines 530-532 |
| Configuration surface an operator must protect | `PORT` alone: digits-only, integer, `1024`–`65535`, and its rejected form is echoed to stderr with control characters escaped | `server.js:17-43,161-165` |
| Deployment-time secret delivery | No deployment artefact exists — no Dockerfile, compose file, IaC template, CI workflow, process manager unit or environment template | `find`/`ls -a` sweep; [3.6.4](#364-containerization-infrastructure-as-code-and-cicd) |

The absence is a genuine strength rather than a gap: a process that reads one validated integer from its environment and nothing else cannot leak a credential, cannot be made to trust a wrong certificate and requires no rotation procedure. It also means the system has no mechanism to accept a secret should one become necessary — that would be a new design, not a configuration change.

#### 6.4.5.3 Data Masking and Log Hygiene

**No masking is required on the client channel; the log channel is the one place an untrusted value survives into an artefact.** Two rules therefore apply, and only one of them is implemented.

| Channel | Does untrusted input reach it | Rule in force | Evidence |
|---|---|---|---|
| Response body | No. All three bodies are fixed literals, and a probe with `<script>` in the query and in the path returned the constant bodies | No reflection, so no output encoding is needed | `server.js:59,63,99`; probe |
| Response headers | No. The funnel writes only `Content-Type` and the computed `Content-Length` | No header injection: no request value is copied into a header | `server.js:54` |
| stderr | Yes, but only for a rejected `PORT`: control characters are rendered `\uXXXX` and the value is interpolated into one line | Escaping rule applied (CWE-117 mitigated) | `server.js:22-28,162` |
| stdout access line | Yes — the raw request target, unescaped | **No escaping rule applied.** The line is `${timestamp} ${method} ${req.url}` | `server.js:46` |

Three consequences follow. First, the exposure is bounded by the HTTP parser rather than by the application: a target containing control characters is rejected with `400` before the handler is reached (verified), so an attacker cannot forge a second log line or inject a terminal escape sequence; only printable text can be carried in. Second, printable sensitive content is carried verbatim: an absolute-form target with `user:pass@` userinfo, or a query string carrying a token, is written to the console intact. Third, no value from the access line is ever re-sent to a client, so the log exposure cannot escalate into a reflected-content vulnerability.

**Handling rule for operators**, consequent on the above: treat any captured console output as potentially containing client-supplied identifiers, keep it on the host, and do not commit it to the repository. The Project Guide reaches the same conclusion for its own acceptance captures.

#### 6.4.5.4 Secure Communication

**Transport security is provided by the interface, not by a protocol.** The response header set is exactly `Content-Type`, `Content-Length` and Node's `Date`, `Connection` and `Keep-Alive`; no `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Cache-Control` or `Access-Control-Allow-Origin` header is emitted (`server.js:49-56`; verified on live responses).

| Communication control | State | Assessment |
|---|---|---|
| Transport encryption | None — plaintext HTTP on loopback; a TLS attempt fails at the handshake | Acceptable only because the socket is unreachable from off-host |
| Certificate and trust-store management | None | Not applicable; no trust decision is ever made |
| Security response headers | None | Low consequence for a `text/plain` body with a fixed `Content-Length` and no browser-consumed content; relevant if the code is ever reused to serve HTML |
| CORS policy | No CORS header is emitted and `OPTIONS /hello` is answered `404` | Cross-origin browser callers are outside the supported surface rather than permitted by a policy |
| Framing and smuggling resistance | Fixed-length framing from `Buffer.byteLength`, one `writeHead` then one `end`, never chunked and never compressed | Strong: the message boundary cannot be ambiguous ([6.3.2.1](#6321-protocol-specifications)) |
| Transport limits | `maxHeaderSize` 16384 bytes, `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `keepAliveTimeout` 5000 ms — all Node defaults, none overridden | The only backstop against a slow or oversized client |
| Plaintext egress | The console line leaves the process in cleartext | Bounded to the operator's terminal or capture |

The practical rule is that confidentiality and integrity of the exchange rest on the loopback bind (`server.js:6,174`) and on the fixed framing (`server.js:54`). Neither is a substitute for TLS across a network boundary, which is why exposing this listener on any other interface is classified as a new project rather than a deployment decision ([6.3.4.3](#6343-api-gateway-configuration)).

#### 6.4.5.5 Compliance-Relevant Data Controls

**No regulated data category is processed, so the data-protection controls those regimes require — lawful basis, subject access, erasure, retention, cross-border transfer, breach notification — have no subject matter here.** The determination rests on what the code touches, not on an assertion about intent.

| Question a data-protection reviewer would ask | Answer | Evidence |
|---|---|---|
| Does the system collect or store personal data? | No. No request body is read, no record is written, nothing is persisted between requests | `server.js:1-177`; no `fs`, no store |
| Does any personal data appear in the repository? | No. A pattern scan for email addresses, phone numbers and government-identifier shapes across every tracked file, including binaries, returned no matches | repository-wide scan |
| Could client-supplied personal data still end up in an artefact? | Yes, in one place: whatever the client puts in the request target is echoed into the console record | `server.js:46`; probe with userinfo and with a token-shaped query value |
| Is there a retention or deletion control? | No. Retention is the operator's capture; there is no in-process rotation or deletion | `server.js:45-47` |

That residual path is the whole of the system's data-protection surface, and it is why the handling rule in [6.4.5.3](#6453-data-masking-and-log-hygiene) is stated as an operator obligation. Runtime-support, licence and build-integrity obligations, which are the compliance matters this system genuinely carries, are enumerated in [6.4.8](#648-compliance-requirements).


### 6.4.6 Security Control Matrix

The matrices below are the auditable summary of this section: which controls are in force, at which layer they act, how each was verified, and which weakness classes remain open. Controls are attributed to the layer that implements them — the Node.js runtime, the application, or the operating environment — because attributing a runtime control to the application would misstate what a future edit could break.

#### 6.4.6.1 Control Matrix by Category

**Preventive controls** act before a request is served.

| Control | Layer | Verified state | Evidence |
|---|---|---|---|
| Loopback-only bind as the sole access control | Application | In force; the only listener is `127.0.0.1:3000`, off-host connections refused | `server.js:6,174`; `/proc/net/tcp`; curl exit `7` |
| Deny-by-default routing | Application | In force; any method-and-path pair outside the frozen table is refused | `server.js:9-11,66-68,84` |
| Refusal of privileged ports | Application | In force; ports below `1024` rejected before any socket exists | `server.js:4,33-40,161-165` |
| Configuration input validation | Application | In force; digits-only, integer, range-checked, empty rejected | `server.js:17-43` |
| Header-size and slow-client limits | Node runtime | In force by default; 20 KB head answered `431`; 60 s and 300 s timeouts unmodified | `server.js:168`; probed defaults |
| Request-body parsing disabled | Application | In force by construction; no `data`/`end` listener, so no payload is buffered or parsed | `server.js:1-177` |
| No dynamic code evaluation | Application | In force; no `eval`, `new Function`, `vm` or dynamic `require` | `server.js:1-177` |
| Non-disclosure in error responses | Application | In force; constant 21-byte `500` body, message to stderr only | `server.js:85-100` |
| No third-party packages in the runtime | Manifest | In force on `main`; zero resolved and zero locked packages | `package.json:1-13`; `package-lock.json:1-12` |
| Bounded shutdown against a stalled client | Application | In force; one-second grace then force-close, exit status preserved | `server.js:125-156` |

**Detective controls** reveal that something happened.

| Control | Layer | Verified state | Evidence |
|---|---|---|---|
| Per-request access line | Application | In force; timestamp, method and raw target, written before routing | `server.js:45-47,71` |
| Failure line on stderr with the parser's reason | Application | In force; one line, `error.message` only, no stack trace | `server.js:86`; `README.md:171` |
| Start-up and bind-failure reporting | Application | In force; distinct line for `EADDRINUSE`, exit status `1` | `server.js:107-115,161-165` |
| Log-forging detection or escaping on the access line | Application | **Absent.** Relies on the parser to reject control characters in the target | `server.js:46`; `400` probe |
| Caller identity, status code or client address in the record | Application | **Absent.** A `200` and a `404` are indistinguishable in the log | `server.js:46` |
| Metrics, health probe, APM or trace export | Application | **Absent.** The console is the only signal | [5.4.1](#541-monitoring-and-observability) |
| Integrity protection or off-host shipping of the record | Application | **Absent.** Retention is the operator's capture | `server.js:45-47` |

**Corrective controls** limit damage or restore service.

| Control | Layer | Verified state | Evidence |
|---|---|---|---|
| Per-failure containment | Application | In force; a handler throw is answered `500` and the process keeps serving | `server.js:85-100` |
| Torn-down exchange on a begun response | Application | In force; `res.destroy()` rather than a contradictory status | `server.js:92-97` |
| Graceful signal-driven stop with exit statuses | Application | In force for `SIGINT`; `SIGTERM` untrapped, exit `143` | `server.js:134-156,173` |
| Restart as the recovery procedure | Operating environment | Available and trivial; no state to restore, no install step | [5.4.6](#546-disaster-recovery-procedures) |
| Rate limiting, quota or load shedding | — | **Absent** at every layer; 300 requests at concurrency 50 all answered `200` | `server.js:168`; probe |
| Credential rotation or incident revocation | — | Not applicable; no credential exists | `server.js:1-177` |

**Control coverage by layer.** Ten preventive, three detective and three corrective controls are implemented, all of them in the application or inherited from Node's defaults; none is implemented at an edge, because no edge exists. Of the eight detective and corrective concerns that are absent, seven share one cause — there is no identity and no persistent record — which is why closing them is a redesign rather than a patch.

#### 6.4.6.2 Weakness-Class Mapping

The table maps the weakness classes a reviewer would test for to the delivered code. "Not present" means the precondition does not exist; "present, accepted" means the class exists and is a recorded risk.

| Weakness class | Verdict | Basis | Evidence |
|---|---|---|---|
| CWE-306 Missing authentication for a critical function | Present by design, accepted | The only function is a constant-read; the loopback bind is the compensating control | `server.js:6,58-60,174` |
| CWE-862 Missing authorization | Present by design, accepted | No principal and no protected resource; unknown routes are refused | `server.js:9-11,84` |
| CWE-209 Generation of error message containing sensitive information | Not present | Constant response body; detail written only to the operator's stderr | `server.js:99`; Project Guide line 163 |
| CWE-117 Improper neutralisation of log output | Partly present, accepted | Mitigated for the `PORT` value; not mitigated for the request target, where the parser's rejection of control characters bounds it | `server.js:22-26` versus `server.js:46`; `400` probe |
| CWE-200 Exposure of sensitive information to an unauthorised actor | Partly present, accepted | Only path is the request target echoed to the console record | `server.js:46`; userinfo and token probes |
| CWE-79 Cross-site scripting | Not present | No HTML is produced; no request value is reflected; media type is `text/plain` | `server.js:54,59,63,99`; `<script>` probe |
| CWE-89 SQL injection, CWE-78 OS command injection | Not present | No database, no query, no shell, no `child_process`, no `exec` | `server.js:1-177` |
| CWE-22 Path traversal, CWE-98 file inclusion | Not present | No file is opened; the only import is `http` | `server.js:1` |
| CWE-502 Deserialisation of untrusted data | Not present | No request body is read and no serialiser is used | `server.js:1-177` |
| CWE-311 Missing encryption of sensitive data | Present by design, accepted | Plaintext loopback, and no sensitive data exists to encrypt | `server.js:6,174`; TLS probe exit `35` |
| CWE-319 Cleartext transmission of sensitive information | Present by design, accepted | Same as above; the console channel is also cleartext | `server.js:46,174` |
| CWE-770 Allocation of resources without limits | Present, partly mitigated | No rate limit or quota; Node timeouts and the one-second shutdown bound a single connection | `server.js:168,151-155`; burst probe |
| CWE-1104 Unmaintained components, CWE-1395 dependency risk | Present in the declared floor, not in the tree | Zero packages, but `engines.node >=18.0.0` admits an end-of-life runtime | `package.json:9-11`; [6.4.8.1](#6481-runtime-support-and-patching) |
| CWE-798 Hard-coded credentials | Not present | No credential of any kind in code, history or fixtures | repository-wide and history scan |

#### 6.4.6.3 Residual Risk Register

Each entry records a risk that remains after the controls above, its severity **for the delivered purpose** (a local teaching artifact and acceptance target), and the condition under which the severity changes.

| Risk | Severity now | Severity if repurposed | Why it is carried |
|---|---|---|---|
| No authentication: any local process is served identically, and the endpoint cannot be closed to a caller | Low | High | Intended for a tutorial whose only caller is a local test harness; the bind address is the compensating control |
| Plaintext transport with no TLS, no security headers and no CORS policy | Low | High | Traffic never leaves the host; a TLS terminator would require a bind change the code cannot make |
| No rate limiting, quota or admission control on a single event-loop thread | Low | Medium | Handlers are synchronous and I/O-free, so a burst cannot compound; the property fails as soon as a handler performs I/O |
| Access record carries no identity, status or client address, and no integrity protection | Low | Medium | There is no identity to record and the record is the operator's own console; sufficient to see traffic, insufficient for attribution |
| Request target logged verbatim, so client-supplied userinfo or tokens reach the console in cleartext | Low | Medium | Loopback-only listener and operator-confined output; the existing `PORT` escaper is the ready fix if the format is relaxed |
| Declared runtime floor admits Node.js 18, end-of-life since 30 April 2025 | Medium | High | The operator chooses the runtime; the probed runtime `v22.23.5` is a maintained line |
| Stale lockfile defeats `npm ci`, so no reproducible build or dependency gate exists | Medium | High | `node server.js` needs no install, so the tutorial runs regardless; a pipeline would fail at its first step |
| No automated security regression check: the README's command set is the only guard | Medium | High | Zero-dependency mandate excludes a test framework; a bad edit is caught by re-running documented commands |

The first five rows correspond to the accepted-risk entries in the Project Guide's risk table (chapter 6, lines 208-209); the runtime, lockfile and test-coverage rows correspond to its open items (lines 202-207).


### 6.4.7 Security Diagrams

The three required diagram types are rendered against the delivered runtime. Each therefore shows the path a request actually takes and marks, explicitly, the control that would occupy the same position in an authenticated system — which is the finding the diagrams exist to communicate.

| Required diagram | Figure | What it renders | Sections supported |
|---|---|---|---|
| Authentication flow | Figure 6.4-1 | The complete request path, with the five absent authentication stages marked at the point they would sit | [6.4.3](#643-authentication-framework) |
| Authorization flow | Figure 6.4-2 | The single decision point, its two outcomes, and the absent policy decisions no edge reaches | [6.4.4](#644-authorization-system) |
| Security zones | Figure 6.4-3 | Three zones that exist and three that do not, with the direction of every crossing edge | [6.4.2](#642-security-posture-assets-and-trust-boundaries) |

#### 6.4.7.1 Authentication Flow

**Figure 6.4-1 — The authentication flow that exists: none.** The request crosses from a local process into the application, is routed and answered, with no credential presented by the caller and none requested by the server. The note marks the exact segment in which an authentication framework would have to operate; no participant in this sequence performs any part of it.

```mermaid
sequenceDiagram
    autonumber
    participant C as Local process on the host
    participant P as Node HTTP parser
    participant R as handleRequest
    participant H as handleHello
    participant O as Operator console

    Note over C,P: No credential, certificate or cookie is presented or requested
    C->>P: GET /hello over plaintext HTTP to 127.0.0.1 at the configured port
    P->>R: request event, no identity attached
    Note over P,R: Absent in this segment: credential extraction, signature or hash verification, session lookup, second-factor challenge, identity assertion to the handler
    R->>O: stdout line with timestamp, method and raw target
    R->>H: exact match on method and pathname
    H-->>C: 200 with constant Hello world, no Set-Cookie and no WWW-Authenticate
    Note over C,H: The only gate in force is reachability of 127.0.0.1 under the host's process model
```

Two properties of the sequence are security-relevant. The caller is answered identically whether it presents credentials or not, so the endpoint cannot be used as an oracle to test a credential's validity; and the access line is written before routing, so even a refused request leaves a record — an ordering that matters for [6.4.4.5](#6445-audit-logging).

#### 6.4.7.2 Authorization Flow

**Figure 6.4-2 — The authorization flow that exists: one decision, two outcomes.** Every request passes the parser, is logged, has its target parsed, and then meets exact equality on method and pathname. The grouped nodes at the bottom are the authorization decisions a role-based system would make; no edge in the graph reaches them.

```mermaid
flowchart TD
    Req["Inbound request on 127.0.0.1"] --> Parse{"Node parser accepts the request head?"}
    Parse -->|"no"| NodeReject["400 or 431 written by Node<br/>handler never entered, no log line"]
    Parse -->|"yes"| Log["Write one stdout line<br/>timestamp, method, raw target"]
    Log --> Url{"new URL parses the target?"}
    Url -->|"no"| Err500["500 with constant body<br/>reason written to stderr only"]
    Url -->|"yes"| Match{"method is GET and<br/>pathname is exactly /hello?"}
    Match -->|"yes"| Allow["handleHello<br/>200 with constant body"]
    Match -->|"no"| Deny["handleNotFound<br/>404 with constant body"]

    subgraph AbsentAuthz["Absent authorization decisions - no edge reaches these"]
        Principal["Caller identity established"]
        RoleCheck["Role or permission evaluated"]
        ResourceCheck["Resource or owner consulted"]
        PolicyHook["Per-route policy hook"]
    end
```

The graph is the whole of the authorization architecture: two terminal handlers, one comparison, and no branch in which a caller's attributes could change the outcome. It also shows why the absence is not a missing hook — `Log` and `Match` are adjacent statements in one function (`server.js:71-84`), so a policy seam would have to be created rather than enabled.

#### 6.4.7.3 Security Zones

**Figure 6.4-3 — Three zones that exist and three that do not.** The loopback interface is the perimeter, the process is the trust domain, and the console is the only egress. The grouped zone at the right lists the network-security components a deployed service would place around it; no edge reaches any of them.

```mermaid
flowchart LR
    subgraph ZoneHost["Zone 1: host loopback interface"]
        Client["Any process on the host<br/>any user, curl or harness"]
        Socket["Listening socket<br/>127.0.0.1, port 1024 to 65535"]
    end

    subgraph ZoneProcess["Zone 2: the Node.js process, one event-loop thread"]
        Parser["HTTP parser<br/>16 KB head cap, 400 handling"]
        App["server.js<br/>frozen route table<br/>constant bodies"]
        Teardown["res.destroy on a begun response"]
    end

    subgraph ZoneConsole["Zone 3: operator console, outside the process"]
        OutStream["stdout capture<br/>startup, access, shutdown lines"]
        ErrStream["stderr capture<br/>one failure line, message only"]
    end

    subgraph ZoneAbsent["Absent: no perimeter component exists"]
        NoTls["TLS terminator, gateway or WAF"]
        NoIdP["Identity provider or secret manager"]
        NoAudit["Audit store, SIEM or log shipper"]
    end

    Client -->|"plaintext HTTP request, no identity"| Socket
    Socket --> Parser
    Parser -->|"accepted request"| App
    App -->|"200 or 404 constant body"| Client
    App --> OutStream
    App -->|"failure path"| ErrStream
    App -.->|"headers already sent"| Teardown
```

| Zone | Trust level | What it contains | Control at its edge |
|---|---|---|---|
| 1 — Host loopback | Shared with every local process, whatever user runs it | Client processes, the listening socket | The bind address is the only admission control; no identity, no TLS, no client certificate |
| 2 — Node process | The trust domain: validated constants, frozen route table, constant bodies | Parser, router, handlers, response funnel | Input validation (`PORT` only), deny-by-default routing, non-disclosure on the client channel |
| 3 — Operator console | Outside the process; durability and confidentiality are the operator's | stdout and stderr captures | None in-process: no redaction of the access line, no integrity protection, no off-host shipping |


### 6.4.8 Compliance Requirements

The system carries no regulatory data obligations, because it processes no personal, health or payment data ([6.4.5.5](#6455-compliance-relevant-data-controls)). The obligations it does carry are engineering ones: the runtime must be a supported release, the code's provenance must be redistributable, and the build must be reproducible. All three have an open finding.

#### 6.4.8.1 Runtime Support and Patching

**Requirement:** the process must run on a Node.js release that still receives security patches, so that vulnerabilities in the parser, the TLS stack and the standard library are fixed upstream rather than carried by the application.

| Fact | Value | Evidence |
|---|---|---|
| Declared floor | `engines.node` `>=18.0.0`, with no upper bound and no pinning of a patch level | `package.json:9-11` |
| Node.js 18 support status | End-of-life since **30 April 2025**; the project states that end-of-life releases "receive no updates, including security patches" | Node.js release schedule and the Node.js end-of-life announcement (see [6.4.9](#649-references)) |
| Runtime this section was verified on | `v22.23.5`, a Maintenance LTS line (supported until 30 April 2027) | probed `node --version`; Node.js release schedule |
| Runtime actually used by an operator | Whatever `node` resolves to on the host; the repository neither pins nor checks a version at run time | no version check exists in `server.js` |

The floor therefore admits a runtime that no longer receives fixes, and nothing in the code detects it. The remedy is a manifest and documentation change, not a code change: raise `engines.node` to a maintained LTS floor, and treat the deployment host's Node version as a patching obligation, since the application has no self-check and no CI to run one. A second, smaller consequence of the floor is functional rather than security-related and is already recorded by the Project Guide: on 18.0.x and 18.1.x the two socket-release methods used by the shutdown ladder do not exist, although both calls are `typeof`-guarded (`server.js:129,147`; Project Guide line 202).

#### 6.4.8.2 Licence and Provenance

| Item | Observed state | Obligation it creates |
|---|---|---|
| Repository `LICENSE` file | None exists at any path | A redistributor has no explicit grant, whatever the manifest or lockfile says |
| `package.json` licence field | Absent — the manifest has seven fields and no `license` | The declared licence of the package itself is unstated |
| `package-lock.json` licence field | `"license": "MIT"` on a root entry named `hello_world` | Contradicts the manifest and does not fix the missing grant, because it is stale (Project Guide D9) |
| Third-party packages on `main` | Zero, so no third-party notice file, attribution list or copyleft obligation applies | None; the only runtime dependency is Node.js itself, under its own licence |
| Third-party packages on other branches | Four branches declare `"dependencies": {"express": "^5.2.1"}` — `origin/QA-16-july-branch`, `origin/blitzy-4b0953cf-…`, `origin/blitzy-4d0bae1a-…`, `origin/blitzy-cfabd31b-…` | An Express tree brings transitive licences and advisories; none of those branches carries a lockfile in the inspected tree, so the closure is unaudited |
| Credentials or secrets in history | None found on any commit or ref | No secret-rotation obligation, and no leaked material to purge |

The finding to close before any redistribution is a single `LICENSE` file plus a `license` field in the manifest; the lockfile's `MIT` claim should be treated as unverified metadata rather than as the project's decision.

#### 6.4.8.3 Build Integrity and Supply Chain

| Control | State | Consequence |
|---|---|---|
| Reproducible install (`npm ci`) | **Fails.** The tracked lockfile declares the package name `hello_world`, which does not match the manifest's `nodejs-tutorial-hello-world`, and locks zero packages | No pipeline can start from a frozen dependency graph; running the tutorial is unaffected because no install is needed (Project Guide D9, line 186) |
| Dependency scanning or SBOM generation | None. No scanner configuration, no SBOM artefact, no dependency-update automation | No machine-readable inventory of what ships, though that inventory is trivially empty on `main` |
| CI gate (lint, test, security check) | None. No `.github` directory, no pipeline file, no script beyond `start` | Every check in this specification was run by hand against the working tree |
| Artefact provenance (container image, signed build) | None. No Dockerfile, no registry reference, no signature, no attestation | Distribution is "copy the files", so provenance is whatever the VCS history shows |
| Secret scanning in the repository | Not configured, and nothing to find: no secret exists in code, fixtures or history | No exposure, but no control either |

The supply-chain risk for `main` is genuinely small — the dependency closure is the Node.js standard library — and the Project Guide records that as the reason the zero-dependency mandate was acceptable (line 207). The gap is institutional rather than technical: nothing would notice if a dependency were added.

#### 6.4.8.4 Data-Protection Regimes

| Regime | Applicability | Reasoning |
|---|---|---|
| GDPR, UK GDPR, CCPA/CPRA and similar privacy laws | Not applicable | No personal data is collected, stored, transmitted off-host or retained; the only residue is client-supplied text in the operator's console capture ([6.4.5.3](#6453-data-masking-and-log-hygiene)) |
| HIPAA, PCI DSS, and other sectoral data standards | Not applicable | No health information, cardholder data or authentication data exists, and no system of record is integrated |
| SOC 2, ISO/IEC 27001 and similar control frameworks | Not applicable as an attestation target; would not be satisfied if attempted | The trust-services criteria presume access control, change management, monitoring and audit evidence; the system has none of the four (§5.4.1, [6.4.4.5](#6445-audit-logging)) |

Stated positively: no compliance obligation arises from the data the system handles. The obligations that do arise come from the runtime support window, licence provenance and build integrity above, and each is a repository-level fix rather than a runtime control.

#### 6.4.8.5 Alignment with Published Control Catalogues

Mapping the delivered code to a control catalogue is informative only where a requirement has a subject in this system; the table records that honestly rather than claiming coverage.

| Catalogue area | Alignment | Why |
|---|---|---|
| Input validation (OWASP ASVS V5-style) | Partially met | The one external input (`PORT`) is strictly validated (`server.js:17-43`); there is no other input surface, including no request body |
| Output encoding and injection prevention (V1/V5) | Met by construction | No reflected value, no HTML, no query, no shell, no deserialisation (§6.4.6.2) |
| Authentication (V2) and session management (V3) | Not applicable | No identity and no session exist to secure |
| Access control (V4) | Partially met | Deny-by-default routing only; no principal, role or resource |
| Communication security (V9) | Not met | Plaintext loopback with no TLS and no security headers; acceptable only because the interface is unreachable off-host |
| Logging and monitoring (V7) | Not met | An access line without identity, outcome or integrity, and no monitoring ([5.4.1](#541-monitoring-and-observability)) |
| Secure development (NIST SSDF, OWASP SAMM) | Not met | No CI, no test suite, no dependency gate, no security review step recorded in the tree |


### 6.4.9 References

- `server.js` — the entire runtime and the only security-relevant code: the single `require('http')` import (`:1`), the constants including the loopback `HOST` and the port bounds (`:3-7`), the frozen single-entry route table (`:9-11`), module state (`:13-15`), the `PORT` validator with its control-character escaper (`:17-43`), the unescaped access line (`:45-47`), the only response writer with its two headers (`:49-56`), the constant bodies (`:58-64,99`), exact-match routing and the catch-all (`:66-84`), the non-disclosure failure path and `res.destroy()` on a begun response (`:85-100`), the readiness line (`:103-105`), bind-failure classification (`:107-115`), the idempotent `SIGINT` handler with its one-second grace timer and feature-guarded socket methods (`:117-156`), and the bootstrap whose single `listen` call pins `127.0.0.1` and whose `createServer` passes no options (`:158-177`)
- `package.json` — the seven-field manifest: no dependency block, one `start` script, no `license` field, and the `engines.node` floor `>=18.0.0` (`:1-13`)
- `package-lock.json` — `lockfileVersion` 3, root name `hello_world`, zero locked packages, an `MIT` licence claim the manifest does not repeat (`:1-12`); the artefact behind the `npm ci` finding
- `README.md` — the security-relevant statements the documentation makes: "no database, no authentication and no external services" (`:16`), the routing and method rules (`:57-91`), Node's own `400`/`431` rejections (`:129`), the application-versus-Node header ownership (`:133-161`), the seven console line families (`:165-171`), the refusal of privileged ports (`:211`), and the `PORT` escaping rule (`:222`)
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — the acceptance and risk record: the compliance matrix row for security constraints (line 169) and error disclosure (line 163), divergence D5 on control-character escaping (line 182), the risk table's two accepted security entries for the verbatim logged target and for plain HTTP with no authentication or rate limiting (lines 208-209), the runtime-floor and lockfile open items (lines 202-207), and appendix E's statement that `PORT` is the only variable read and no secret store exists (lines 526-532)
- `blitzy/documentation/` — the folder holding that guide; the only non-source subtree in the repository
- repository root (folder, path `""`) — the complete inventory establishing that no `LICENSE`, `.gitignore`, `Dockerfile`, compose file, CI workflow, `*.conf`, `*.yaml`, `*.toml`, `*.tf`, `*.pem` or `*.crt` file exists
- `LoginTest.java`, `industry.csv`, `sample.doc`, `100Pages.pdf`, `demo.jpg`, `test.py.txt`, `test.txt.txt` — inert fixtures, none referenced by `server.js`, `package.json` or `README.md`; scanned for credential and personal-data patterns with no matches
- git refs `main`, `origin/main`, `origin/12-june`, `origin/15-june`, `origin/QA-16-july-branch`, `origin/blitzy-1d3b2906-…`, `origin/blitzy-4b0953cf-…`, `origin/blitzy-4d0bae1a-…`, `origin/blitzy-9e59b721-…`, `origin/blitzy-ac6f86f9-…`, `origin/blitzy-cfabd31b-…` — eleven refs, four of which declare `"dependencies": {"express": "^5.2.1"}` and the rest none; the `git log -p --all` sweep that found no secret, key or credential on any commit
- [web] Node.js Release Working Group, release schedule — v18 support ended 2025-04-30; v22 in Maintenance LTS until 2027-04-30; v24 and v26 as the current LTS lines
- [web] nodejs.org, "Beware of End-of-Life Node.js Versions" — the project's statement that end-of-life releases receive no updates, including security patches
- [web] nodejs.org, previous releases table — v18 listed as end-of-life
- [web] Node.js `http` documentation (v22.x and v24.x) and the CLI documentation for `--max-http-header-size` — the defaults verified in this environment: `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `keepAliveTimeout` 5000 ms, `http.maxHeaderSize` 16384 bytes

Live verification performed against the unmodified repository on Node.js `v22.23.5`, all recorded in [6.4.2](#642-security-posture-assets-and-trust-boundaries): anonymous `200` with the contracted headers; the same response with forged `Authorization` and `Cookie` headers; a failed TLS handshake (curl exit `35`); a refused connection to the host's non-loopback address with `/proc/net/tcp` showing only `127.0.0.1:3000`; a 20 KB head answered `431`; `ESC` and `NUL` in the target answered `400` with no log line; an absolute-form target with userinfo and a token-shaped query value both logged verbatim; `<script>` payloads in query and path answered with the constant bodies; 300 requests at concurrency 50 all answered `200`; and the runtime defaults read from the process itself.

Cross-referenced specification sections, whose evidence this section reuses rather than restates:

- [1.3.2 Out-of-Scope](#132-out-of-scope) — authentication, authorization, TLS, rate limiting and secret management recorded as excluded
- [3.6.4 Containerization, IaC and CI/CD](#364-containerization-infrastructure-as-code-and-cicd) — the absence of any deployment artefact a transport or secret control could live in
- [5.3.7 Architecture Decision Records](#537-architecture-decision-records) — ADR-009, the decision to ship without authentication, authorization, rate limiting or CORS, which this section documents the consequences of
- [5.4.1 Monitoring and Observability](#541-monitoring-and-observability), [5.4.2 Logging and Tracing Strategy](#542-logging-and-tracing-strategy) and [5.4.3 Error Handling Patterns](#543-error-handling-patterns) — the console-only signal set, the missing correlation identifier, and the failure tiers behind [6.4.4.5](#6445-audit-logging)
- [5.4.4 Authentication and Authorization Framework](#544-authentication-and-authorization-framework) — the summary this section expands into a control record
- [5.4.6 Disaster Recovery Procedures](#546-disaster-recovery-procedures) — restart as the only recovery, which is the corrective control in [6.4.6.1](#6461-control-matrix-by-category)
- [6.3.2.1 Protocol Specifications](#6321-protocol-specifications), [6.3.2.2 Authentication Methods](#6322-authentication-methods), [6.3.2.3 Authorization Framework](#6323-authorization-framework) and [6.3.4.3 API Gateway Configuration](#6343-api-gateway-configuration) — the protocol and credential facts, the fixed framing, and the bind address as the blocking constraint on any edge control

Official Node.js pages consulted for the support-window statements in [6.4.8.1](#6481-runtime-support-and-patching): the release schedule, the end-of-life announcement, the previous-releases table, and the `http` and CLI documentation for the timeout and header-limit defaults. No repository behaviour was inferred from them; every behavioural claim above rests on the files and probes cited.


## 6.5 Monitoring and Observability

### 6.5.1 Applicability Determination

**Detailed Monitoring Architecture is not applicable for this system.**

The determination rests on what the repository actually contains. A detailed monitoring architecture presumes four tiers: an application that emits metrics, a collection and aggregation tier, an alerting tier that routes on thresholds, and a presentation tier of dashboards. This repository has none of the four. Its complete telemetry surface is six console call sites — three `console.log` (`server.js:46,104,141`) and three `console.error` (`server.js:86,113,162`) — which produce the seven line families catalogued in `README.md:163-171`, plus the process exit status. There is no dependency block in `package.json:1-13`, so no metrics client, log shipper, tracing SDK or APM agent could be present even in principle, and a case-insensitive sweep of every tracked file for `health`, `metrics`, `prometheus`, `opentelemetry`, `tracing`, `sentry`, `datadog`, `newrelic`, `grafana`, `alert`, `monitor`, `telemetry`, `liveness`, `readiness`, `sla`, `dashboard`, `winston`, `pino`, `morgan`, `statsd` and `apm` returns only the words "Healthcare" in `industry.csv:19` and "significant" in `README.md:89`.

| Requested capability | State in this repository | Evidence |
|---|---|---|
| Metrics collection | Absent. No counter, histogram or gauge exists; nothing is exported, scraped or pushed | Six print sites only: `server.js:46,104,141` (stdout), `86,113,162` (stderr) |
| Log aggregation | Absent in-process. stdout and stderr must be captured by the launcher; the application writes no file | `server.js` has no `fs` import; [3.4.2](#342-authentication-monitoring-and-cloud-posture) |
| Distributed tracing | Not applicable. One process, one synchronous call chain, no outbound call and no correlation identifier | `server.js:1,70-101`; [5.4.2](#542-logging-and-tracing-strategy) |
| Alert management | Absent. No rule, threshold, notification channel, webhook or paging integration appears anywhere in the tree | Repository-wide keyword sweep; zero dependencies in `package.json` |
| Dashboard design | Absent. No dashboard definition, query, APM configuration or telemetry backend exists | `package.json:1-13`; `blitzy/` holds documentation only |
| Health, readiness or status endpoint | Absent by contract. Every path other than `GET /hello` answers `404`, so a probe cannot distinguish healthy from unhealthy | `server.js:62-64,84`; `GET /health` measured `404` |
| Structured log format | Absent. Lines are free-text with no level field, no status code, no duration, no client address and no request identifier | `server.js:46`; [5.4.2](#542-logging-and-tracing-strategy) |
| Supervisor or incident automation | Absent. No systemd unit, Procfile, restart policy, watchdog or orchestrator manifest; `SIGTERM` is untrapped (exit `143`) | [3.6.4](#364-containerization-infrastructure-as-code-and-cicd); measured `143` on `SIGTERM` |

**Why the absence is correct rather than an omission.** Five properties of the delivered system remove the need for the tiers listed above, and each is established elsewhere in this specification rather than asserted here.

| Ground | What it eliminates | Evidence |
|---|---|---|
| One endpoint, two constant bodies, no I/O | Nothing to measure beyond request counts that the console already prints one line at a time | `server.js:9-11,58-64`; [5.4.5](#545-performance-requirements-and-service-levels) |
| Loopback-only listener (`127.0.0.1`) | No remote fleet, no multi-tenant traffic and no externally observable availability target | `server.js:6,174`; [1.3.2](#132-out-of-scope) |
| Zero dependencies, no build step | No agent to install, no sidecar to deploy and no exporter to configure | `package.json:1-13`; `README.md:30` |
| No consumers and no contracted service level | No availability obligation that a monitor would enforce or an alert would breach | `README.md:16`; [5.4.5](#545-performance-requirements-and-service-levels) |
| Monitoring backends, log shippers and exporters explicitly out of scope | The absence is a recorded scope decision, not an unfinished feature | [1.3.2](#132-out-of-scope); [3.4.2](#342-authentication-monitoring-and-cloud-posture) |

The remaining observability requirement is therefore satisfied by operator practice around the console and the exit status, and that practice is documented in the repository itself rather than improvised.

**Basic monitoring practices followed instead.** These eight practices are what the system's monitoring consists of. Each is either implemented in `server.js` or documented in `README.md` or the project guide, and each is periodically executable by hand with no tooling beyond the shell.

| Practice | Mechanism | Where it is established |
|---|---|---|
| Capture both streams at launch | Redirect stdout and stderr to a durable scratch file so the only record survives the terminal | Project guide §9.5 (`> server.log 2>&1`), and the "local scratch: do not commit it" rule |
| Treat the startup line as the readiness gate | Poll the captured file for `Server listening on port <PORT>` instead of curling immediately, because the line is written from the `listen` callback | `server.js:103-105`; project guide §9.5 poll loop (50 × 0.1 s) |
| Treat exit status as the alarm | `0` clean shutdown, `1` invalid `PORT` or bind failure, `143` terminated without the graceful path | `server.js:114,121,163`; measured `0`, `1` and `143` respectively |
| Assert an empty stderr on a healthy run | A successful start and serve writes zero bytes to stderr; any stderr content is a finding | Measured `0` bytes on a healthy start; project guide chapter 3 |
| Read the line families rather than counts | Seven possible lines; four of them indicate failure, and the request line is the only traffic signal | `README.md:163-171`; `server.js:46,104,141,86,113,162` |
| Bound the capture on the host | One line per handled request with the target verbatim, so the file grows without limit; rotate or truncate externally | `server.js:46`; [6.1.3.3](#6133-resource-allocation-strategy) |
| Stop with `SIGINT`, never `SIGTERM` | `SIGINT` releases connections, prints one line and exits `0`; `SIGTERM` exits `143` with no shutdown line | `server.js:134-156,173`; measured both |
| Re-verify after every change | No test suite exists by design, so the README's command set (`200`/`404`/`500` cases, port rejection, clean shutdown) is the regression check | `README.md:57-111`; [3.6.2](#362-developer-tools-in-use-and-deliberately-absent) |

**How the remainder of this section is organised.** Because the requested areas describe components the system does not have, each is answered on two planes: the in-process or operator-side mechanism that performs the nearest equivalent function, and a plain statement of what is absent and what would have to exist before it could be present. [6.5.2](#652-monitoring-infrastructure) covers the five infrastructure areas, [6.5.3](#653-observability-patterns) the five observability patterns with the metric definitions and the service-level position, [6.5.4](#654-incident-response) the five incident-response practices including the runbooks the repository actually ships, [6.5.5](#655-required-diagrams) renders the three required diagrams against the delivered runtime, and [6.5.6](#656-references) lists the evidence. Any operator-side recommendation is labelled as a recommendation and distinguished from behaviour the code implements.


### 6.5.2 Monitoring Infrastructure

The infrastructure is the operating system console and the process exit status. Everything an operator can observe is produced by six call sites, travels as line-oriented UTF-8 on stdout or stderr, and is retained only for as long as the terminal, a redirect or a capture file holds it. Each of the five areas below therefore records the nearest equivalent mechanism, the exact signal it produces, and the tier that is missing.

#### 6.5.2.1 Metrics Collection

No metrics instrument exists. Nothing in `server.js` counts, times, samples or exports anything: there is no counter, histogram, gauge, timer, `/metrics` route or scrape endpoint, and `package.json` declares no dependency through which one could be added (`server.js:1`; `package.json:1-13`). Measurement is entirely post hoc — an operator derives a metric by parsing captured lines or by measuring the process from outside.

**Complete signal catalogue.** These seven are every observation the process can emit; there is no eighth.

| Signal | Stream | Emitted when | Exact record shape |
|---|---|---|---|
| Startup announcement | stdout | Once, from the `listening` callback, after a successful bind | `Server listening on port <PORT>` — the effective port after defaulting, trimming and range validation |
| Request record | stdout | Once per request the handler receives, before any routing decision | `<ISO-8601 UTC with milliseconds> <METHOD> <target as sent>` |
| Shutdown notice | stdout | Once, on the first `SIGINT` | `Server shutting down` |
| Configuration rejection | stderr | When `PORT` fails validation, before any socket is created | `Invalid PORT value "<value>". PORT must be an integer between 1024 and 65535.` |
| Bind collision | stderr | When the `error` listener receives `EADDRINUSE` | `Failed to start server: port <PORT> is already in use (EADDRINUSE).` |
| Other bind failure | stderr | Any other bind error | `Failed to start server: <error message>` |
| Handler failure | stderr | When dispatch throws and the client is answered `500` | `Request handling failed: <error message>` |

Five of the seven are one-shot for the process lifetime — startup, shutdown and the three startup failures — so only the request record and the handler-failure line can serve as a time series at all. Each print site is `server.js:46,104,141` for stdout and `server.js:86,113,162` for stderr; the same seven families are documented operator-side in `README.md:163-171`.

**Derived metric definitions.** The definitions below are the only metrics the captured record supports. The first four are computable exactly; the fifth is the gap that limits every error-rate question an operator can ask.

| Metric | Derived from | Computation | Limitation |
|---|---|---|---|
| Requests per target | Request record | Split each line on its first two spaces; group the third field by path | The target is logged verbatim, so a query string makes `/hello?x=1` a distinct key from `/hello` |
| Request rate | Request record | Count lines per unit of wall time using the embedded ISO-8601 timestamp | Timestamp resolution is one millisecond; no monotonic clock is recorded |
| Handler-failure count | Handler-failure line | Count occurrences of the `Request handling failed:` prefix | stderr lines carry no timestamp, so a failure can be placed in time only by its position in the interleaved capture |
| Instance availability | Startup and shutdown lines plus exit status | Present startup line with no shutdown line and a live process means serving; exit status gives the terminal outcome | No periodic heartbeat: an idle healthy process and a hung one look identical |
| Response outcome split (`200` vs `404`) | — | Not derivable | The request record carries no status code, so the two contracted outcomes are indistinguishable in the log ([5.4.2](#542-logging-and-tracing-strategy)) |

**Measurement performed from outside the process.** Because the application instruments nothing, the recorded baselines in [5.4.5](#545-performance-requirements-and-service-levels) were produced by external tooling rather than by the code: `curl -w '%{time_total}'` for per-request latency, `xargs -P` for concurrency bursts, and `ps -o rss=` for resident memory before and after load (project guide appendix F). Those tools observe the process, not the application, so they measure whatever the runtime and host add as well as the handler — which is the accepted trade for an instrument-free process. The metric definitions and recorded values are given in [6.5.3.2](#6532-performance-metrics).

#### 6.5.2.2 Log Aggregation

There is no aggregation tier: no shipper, no collector, no sidecar, no file sink and no rotation inside the process. The application never opens a file, so aggregation begins and ends with whatever the launching shell redirects.

**The two-channel split is the aggregation contract.** stdout carries the normal lifecycle (`server.js:46,104,141`) and stderr carries failures (`server.js:86,113,162`). The split is what makes a healthy run verifiable at all: a successful start and serve writes zero bytes to stderr, which was confirmed by direct measurement and is the basis of the project guide's stream-discipline check. Two capture patterns follow from it — a combined capture (`> server.log 2>&1`, the form the project guide's §9.5 readiness loop uses) for a single ordered timeline, or separate streams when the check under way is specifically "is stderr empty".

| Aggregation aspect | State in this repository | Consequence for the operator |
|---|---|---|
| Sink | stdout and stderr only; no file, socket or syslog target in code | Capture is entirely a launch-time shell decision |
| Shipper or agent | None; zero dependencies | No shipping, no buffering, no remote store |
| Format | Free text, one record per line, no JSON and no key-value pairs | Parsing is positional: timestamp, method, target |
| Timestamp coverage | Request lines carry ISO-8601 UTC with milliseconds; stderr lines carry none | Failure timing is known only by position in an interleaved capture |
| Correlation | No request identifier, no trace or span context, no client address | Two concurrent requests to the same target are indistinguishable |
| Retention and rotation | None in-process; the project guide treats the capture as local scratch that must not be committed | Durability is the host's responsibility; nothing bounds file growth |
| Volume | One line per handled request, target logged verbatim, so line length is client-influenced | Size the capture on peak request rate and rotate externally ([6.1.3.3](#6133-resource-allocation-strategy)) |
| Write integrity at exit | `process.exitCode` is used instead of `process.exit()` so buffered writes drain; a `process.exit()` trial delivered only 65,536 of 300,001 piped bytes | The final lines of a run are not lost, which is what makes the capture trustworthy ([5.4.3](#543-error-handling-patterns)) |
| Forging surface | Escaped in the rejected `PORT` value (`\uXXXX`, `server.js:22-26`); not escaped in the logged request target | A target containing control characters reaches the console verbatim (project guide §6, risk table) |

#### 6.5.2.3 Distributed Tracing

Distributed tracing is not applicable, and the reason is structural rather than a missing integration. A trace exists to follow one logical operation across process, network and asynchronous boundaries; this system has none of the three. The whole request path is a synchronous call chain inside one event-loop turn — `handleRequest` calls `new URL`, `matchRoute`, a handler and `sendText` in sequence — and the file contains no `async`, `await`, `Promise`, `.then(`, timer or callback in the request path (`server.js:70-101`).

| Tracing concern | State | Evidence |
|---|---|---|
| Span creation and export | Absent | No tracing SDK, exporter or collector configuration anywhere in the tree |
| Context propagation | Absent — no inbound header is read, so nothing could be correlated or forwarded | `server.js:70-101` reads `req.url` and `req.method` only |
| Correlation and trace identifiers | Absent, including for local correlation | `server.js:46` records timestamp, method and target only |
| Sampling policy | Not applicable — no spans exist to sample | — |
| Service map or dependency graph | Not applicable — one process, no outbound call | `server.js:1`; [3.4](#34-third-party-services) |
| Latency breakdown by stage | Absent; total latency can be timed only from outside the process | [6.5.3.2](#6532-performance-metrics) |

The nearest available correlator is the millisecond ISO-8601 timestamp prepended to each request line, which orders requests and separates bursts but assigns no identity to a request. A failure recorded on stderr cannot be linked to the request that caused it except by adjacency in an interleaved capture. Closing that gap would require a request identifier in the record format — a change to `logRequest` (`server.js:45-47`) and to the documented line grammar in `README.md:131`.

#### 6.5.2.4 Alert Management

No alert management tier exists: no rule engine, no threshold evaluation, no notification channel, no webhook, no paging integration and no ticket creation. The application never compares an observed value against a limit, so an alert in this system is a human reading a line or a wrapper inspecting an exit status. Two conditions are machine-detectable — a non-zero exit status and any stderr content at startup — and everything else requires an operator to read the log.

The code itself enforces only three hard limits, and each fails closed rather than notifying: the `PORT` range 1024–65535 inclusive (`server.js:4-5,38-40`), the digits-only format test that rejects an empty or signed value (`server.js:33-35`), and the 1000 ms shutdown grace window (`server.js:7,154-155`).

**Alert threshold matrix.** The thresholds below are operator policy, not implemented behaviour: nothing in the repository evaluates them, and each is stated with the documented fact it is derived from. They are the recommended response set for anyone supervising the process in place of an alerting product.

| Condition | Threshold | Recommended operator response | Basis |
|---|---|---|---|
| Startup line not seen | No `Server listening on port` within 5 s of launch | Inspect stderr for the invalid-`PORT` or bind-failure line, correct the value or free the port, restart | Readiness poll of 50 × 0.1 s (project guide §9.5, `server.js:103-105`) |
| Non-zero exit at startup | Any exit status other than `0` | Read the single stderr line; `1` means a rejected `PORT` or an unbound port, never a partial start | `server.js:114,163` |
| Termination by signal | Exit status `143` | Stop sending `SIGTERM`; send `SIGINT` so the graceful path runs | Measured `143` on `SIGTERM`; only `SIGINT` is registered (`server.js:173`) |
| Unexpected stderr output | Any bytes on a run expected to be healthy | Treat as a configuration fault or a handler failure; correlate with the preceding request line | Measured `0` bytes on a healthy start |
| Handler failure | One or more `Request handling failed:` lines | A client received `500`; read the message for the parser reason, and expect the process to keep serving | `server.js:85-100`; `README.md:159,171` |
| Traffic stops | No request line for an interval appropriate to the workload | Probe `GET /hello` expecting `200` and an 11-byte body; check process presence | No heartbeat exists; liveness is process presence plus recent lines |
| Capture file growth | File size approaching the host's storage budget | Rotate or truncate the capture; the process never bounds its own output | `server.js:46`; [6.1.3.3](#6133-resource-allocation-strategy) |
| Shutdown duration | No exit within about 1 s of `SIGINT` | None required; the grace timer ends remaining connections and the process exits `0` | `server.js:125-132,154-155`; measured ~1,030 ms worst case |

#### 6.5.2.5 Dashboard Design

There is no dashboard. No dashboard definition, query, panel, telemetry backend or APM configuration exists in the repository, and none could exist without a metrics store to read, because the application publishes nothing a dashboard could poll.

The substitute is a live or followed view of the capture file — `tail -f` over the combined stdout/stderr log — which shows the three lifecycle lines and the two recurring lines in arrival order. That view supports the two questions the system actually answers: is the process up, and what traffic is it taking. It cannot show latency, error rate by status, memory, connection count or saturation, because none of those is recorded.

| Dashboard tier | State | What replaces it |
|---|---|---|
| Application metrics panels | Absent | Line-per-request console output, counted by eye or by `grep -c` |
| Error-rate and SLO panels | Absent | Handler-failure line count only; no status code is logged |
| Infrastructure and host panels | Absent from the repository | Whatever the host provides outside the project (`ps`, `lsof`) |
| Log tail or stream view | The only available view | `tail -f` on the captured file |
| Alert annotations or incident timeline | Absent | Git history and the operator's own notes |

If a dashboard is required by the supervising environment, it must be assembled from the capture file rather than scraped from the process. [6.5.5.3](#6553-dashboard-layouts) lays out the four panels such a view would carry and names the log field behind each one; it is a recommended layout, not a description of delivered software.


### 6.5.3 Observability Patterns

Observability here is deliberate rather than instrumented: the process announces readiness once, records every request it handles, reports failures on a second channel, and terminates with a status. The five patterns below state how each requested concern is satisfied by that surface, what it costs, and where the pattern stops.

#### 6.5.3.1 Health Checks

There is no health endpoint, and there cannot be one without changing the route table. `ROUTES` holds exactly one entry, `GET /hello`, and every other request falls through to a contract `404` (`server.js:9-11,62-64,84`). A probe against `/health` was measured and returned `404`, which is the same answer an unhealthy instance would give — so an HTTP status probe can neither confirm health nor detect its absence.

Health checking is therefore a five-level manual procedure, and each level proves something different.

| Check level | Mechanism | Procedure or signal | What it proves |
|---|---|---|---|
| Readiness | Startup line on stdout, written from the `listen` callback | Poll the capture for `Server listening on port <PORT>` | `PORT` was valid, the socket bound, and the listener is accepting |
| Liveness | Process presence plus an unset exit status | `pgrep -f "node server.js"`, or the shell's own job state | The process has not exited; says nothing about its ability to answer |
| Functional | Contract request against the one route | `curl -i http://127.0.0.1:<PORT>/hello` expecting `200`, `Content-Type: text/plain`, `Content-Length: 11` | Router, handler and response funnel all executed |
| Negative contract | Catch-all request | `curl -i http://127.0.0.1:<PORT>/invalid` expecting `404` and a 9-byte `Not Found` | The route table is intact and unmatched traffic is still handled deterministically |
| Lifecycle | Graceful stop | `kill -INT <pid>` expecting one `Server shutting down` line, exit status `0`, port released | The shutdown ladder, latch and status handling work |

Two constraints shape the procedure. The probe must run on the host, because the listener binds the constant `127.0.0.1` and is unreachable from anywhere else (`server.js:6,174`). And it must address `127.0.0.1` rather than `localhost`, because a `localhost` that resolves to `::1` first produces a `Connection refused` that looks like a server fault (project guide §9.10). Readiness is taken from the startup line for exactly this reason: the line is emitted only after the bind succeeds, so polling it is strictly more reliable than curling immediately ([3.6.3](#363-build-system-and-entry-points)).

#### 6.5.3.2 Performance Metrics

The application measures none of its own performance: no timer wraps a handler, no duration or byte count enters a log line, and no histogram exists. Every figure below was obtained by observing the running process from outside, and each is reproduced from the acceptance record in [5.4.5](#545-performance-requirements-and-service-levels).

| Metric | Definition | External measurement | Recorded baseline |
|---|---|---|---|
| Request latency | Wall time from request to complete response for `GET /hello` | `curl -w '%{time_total}'` | Median 0.000472 s against a 0.010 s acceptance bar |
| Concurrency tolerance | Requests answered correctly under a parallel burst | `xargs -P` batch of parallel requests | 100 of 100 answered `200` |
| Cold-start memory | Resident set at first startup line | `ps -o rss=` | 11,916 KB (exceeds the 10,240 KB bar; open item N3) |
| Memory under load | RSS delta after sustained traffic | `ps -o rss=` before and after | 1,860 KB, flat to 8,000 requests |
| Shutdown duration | Time from `SIGINT` to exit, idle sockets open | Shell timing around `kill -INT` and `wait` | 6–8 ms, exit status `0` |
| Shutdown duration | Same, with a client stalled mid-request-head | Same | ~1,030 ms, bounded by the grace timer |
| Throughput | Requests served per unit time | Not recorded as a separate figure | Derivable only as requests per second from the request lines' timestamps |

The design properties behind those numbers are what an operator is really watching: handlers are synchronous and I/O-free, bodies are fixed literals of at most 21 bytes written in a single `end`, and no request-derived value is retained. The corollary is the ceiling — one event-loop thread with no worker, cluster or replication path means a single blocking handler would stall every connection ([6.1.3.4](#6134-performance-optimization-techniques)).

#### 6.5.3.3 Business Metrics

The business surface is one endpoint with two fixed ASCII bodies, so the meaningful business questions are contract conformance and request volume, not conversion or revenue. The record supports some of those questions exactly and none of the interesting ones.

| Business question | Answerable from the system? | From what |
|---|---|---|
| How many requests were handled, and to which target? | Yes | Request lines; group the target field |
| How many requests were answered `500`? | Yes | Handler-failure lines on stderr, one per failure |
| How many requests were answered `200` versus `404`? | No | The request record carries no status code, so both outcomes look identical |
| Who made the requests? | No | No client address, no user agent, no authentication, loopback-only reachability |
| How long did each request take? | No | No duration field; measurable only externally per request |
| Which release served the traffic? | Indirectly | No version is printed; the capture's start time and the checked-out commit bound the window |

The conformance metrics that matter for this artefact are the three contracted outcomes, each of which is verified by status and byte count rather than by a Counter: `GET /hello` → `200` with 11 bytes, any unmatched request → `404` with 9 bytes, and an unparsable target → `500` with a 21-byte detail-free body plus exactly one stderr line (`server.js:54,59,63,99`; `README.md:133-159`). Because `README.md:1-2` records the project as an integration test target and `README.md:16` as a tutorial rather than a production template, those conformance checks are the business metric in the only sense the product has.

#### 6.5.3.4 SLA Monitoring

No service-level agreement is contracted, so there is no SLA monitor, no error budget, no SLO dashboard and no compliance report. The product is a tutorial with no consumers to bind and no availability obligation, as [5.4.5](#545-performance-requirements-and-service-levels) records; the figures the project does hold are acceptance bars used during delivery, not guarantees to any caller.

| Service-level dimension | Contracted requirement | Monitoring capability today | Basis |
|---|---|---|---|
| Availability and uptime | None | Liveness inferred from process presence and recent request lines; no heartbeat | `server.js:103-105`; no health route (`server.js:84`) |
| Request latency | None | Measurable only per request from outside the process | Acceptance bar 0.010 s ([5.4.5](#545-performance-requirements-and-service-levels)) |
| Error rate | None | Countable for `500` only; `200` versus `404` is not recorded | `server.js:46,86` |
| Throughput | None | Derivable as requests per second from request-line timestamps | Acceptance burst of 100 parallel requests |
| Recovery time objective | Not applicable — recovery is one process start | Operator-observed | [5.4.6](#546-disaster-recovery-procedures) |
| Recovery point objective | Not applicable — no durable state exists | Not applicable | `server.js:13-15`; [3.5](#35-databases--storage) |
| Log retention | None defined | Whatever the host capture holds; the guide treats it as local scratch | Project guide §9.5 |
| Failure notification and response time | None defined | Operator reading the console or the exit status | [6.5.4.1](#6541-alert-routing) |

An SLA could not be enforced against this system as it stands, and not only for want of an agreement: the two fields an SLA is computed from — response status and elapsed time — are absent from the record format. Introducing one would require those fields in `logRequest`, an external collector to aggregate them, and an owner to act on the result, which is the monitoring architecture [6.5.1](#651-applicability-determination) determines to be not applicable.

#### 6.5.3.5 Capacity Tracking

Capacity is tracked by watching four host-level quantities, because the process reports none of them. The figures below are the bounds an operator plans against, and each is either a module constant or a recorded measurement.

| Resource | Growth driver | How it is tracked | Bound or limit |
|---|---|---|---|
| Event-loop capacity | Arrival rate of requests | Not tracked; inferred when latency degrades | One thread, run-to-completion handlers, no queue — capacity is accept rate ([6.1.3.5](#6135-capacity-planning-guidelines)) |
| Memory per instance | Process baseline only; nothing retained per request | `ps -o rss=` | Cold start 11,916 KB; warmed delta 1,860 KB flat to 8,000 requests |
| Ports | One per instance, on loopback only | `PORT` at launch; `EADDRINUSE` if taken | 1024–65535 (`server.js:4-5`); a second bind on a held port exits `1` |
| Connections and sockets | Concurrent and idle clients | Not tracked; no connection accounting exists | No `server.maxConnections` cap; Node bounds idle sockets with `keepAliveTimeout` 5000 ms, `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `maxHeaderSize` 16384 bytes ([5.4.5](#545-performance-requirements-and-service-levels)) |
| Console capture | One line per handled request, target verbatim | File size on the host | Unbounded in-process; rotation is the host's job |
| Disk, network egress, storage | Nothing — the process writes no file and makes no outbound call | Not applicable | None consumed |

Because there is no queue and no admission control, an instance is at capacity only when latency degrades, and nothing sheds load before that point. Scaling is a manual operator action — a new process on a new port with a caller that already knows the port — which is why capacity tracking here is a host inventory question rather than a telemetry question ([6.1.3.1](#6131-horizontal-and-vertical-scaling-approach)).


### 6.5.4 Incident Response

Incident response here is a set of documented operator procedures rather than an automated pipeline. There is no pager, no on-call rotation, no ticket integration and no supervisor; the person who launched the process is the responder, the console is the incident feed, and the repository's own documentation is the runbook.

#### 6.5.4.1 Alert Routing

Routing has exactly one destination: the stdout and stderr of the shell that launched the process, read by whoever owns that terminal. No webhook, email, chat message, SMS, ticket or paging service is configured anywhere in the tree, and no dependency exists through which one could be added.

| Condition | Signal that carries it | Route | Detection latency |
|---|---|---|---|
| `PORT` rejected at startup | One stderr line, exit status `1` | Launching terminal or capture file | Immediate — the process never binds |
| Port already held, or other bind error | One stderr line, exit status `1` | Same | Immediate |
| Handler exception | One stderr line; client receives `500` | Same | Immediate, if anyone is reading |
| Process terminated by a signal | Exit status `143` (`SIGTERM`) and no shutdown line | Shell job status or supervisor | Immediate to the shell; unbounded if unwatched |
| Traffic stops while the process lives | Absence of request lines — a non-event | Nobody; nothing monitors for silence | Unbounded unless an external check probes the endpoint |
| Process exits for any reason | Exit status; no line is printed for a crash the runtime does not report | Shell or supervisor | Unbounded without an external observer |

Two properties make this routing fragile and worth stating plainly. First, an unredirected console is the only copy: once the terminal closes or scrolls, the record is gone, which is why capture at launch is the first recommended practice in [6.5.1](#651-applicability-determination). Second, silence has no route at all — the application emits nothing periodic, so a hung or dead process produces no signal without something outside it noticing ([6.5.3.1](#6531-health-checks)).

#### 6.5.4.2 Escalation Procedures

There is no automatic escalation, no severity ladder, no acknowledgement step and no second responder. What the code provides is a bounded, ordered set of self-handling behaviours, after which remediation passes to the operator and stops there — nothing in the repository supervises the process, so a process that exits `1` on a bind failure stays down until a human acts ([6.1.4.1](#6141-fault-tolerance-mechanisms)).

| Situation | Signal | Escalation step | Time bound |
|---|---|---|---|
| Second `SIGINT` during shutdown | No new line, no second close | None — the `shuttingDown` latch absorbs it; repeated signals are safe | Immediate |
| Client stalls mid-request during shutdown | None until exit | None — the unref'd grace timer calls `closeAllConnections()` | About 1 s, then exit `0` |
| `PORT` value rejected | One stderr line, exit `1` | Operator corrects the value (integer 1024–65535, or unset for 3000) and restarts | Operator-dependent |
| Port already held | One stderr line naming the port, exit `1` | Operator frees the port or starts on another `PORT` | Operator-dependent |
| Handler exception | One stderr line; `500` returned; process keeps serving | None required for availability; the message is read to identify the cause | No escalation needed |
| Stopped by `SIGTERM` | Exit status `143`, no shutdown line | Operator or supervisor changes to `SIGINT` for the graceful path | Operator-dependent |
| Process absent | No signal at all unless a capture is being watched | Escalate to whoever owns the host; restart with `node server.js` or `npm start` | Unbounded — detection depends on an external observer |

The only escalation boundary the code enforces is time: from `SIGINT`, `server.close` stops accepting, `closeIdleConnections()` releases keep-alive sockets, and after `SHUTDOWN_GRACE_MS` (1000 ms) anything still open is destroyed so the exit cannot be held indefinitely (`server.js:7,125-132,147-155`). Everything beyond that boundary is human.

#### 6.5.4.3 Runbooks

The repository ships its runbooks as documentation rather than as automation, and they are complete enough that no incident in the system's failure model requires improvisation. Each entry below is a procedure an operator can follow verbatim.

| Incident | Runbook location | Procedure |
|---|---|---|
| Server will not start; port taken | `README.md:224-230`; project guide §9.10 | Read the `EADDRINUSE` line, stop the holder, or start with another `PORT` (e.g. `PORT=8080 node server.js`) |
| Server will not start; `PORT` rejected | `README.md:200-222`; project guide §9.10 | Compare the quoted value against the rules — digits only after trimming, integer, 1024–65535, empty is an error — then restart |
| Cannot tell whether the server is up | Project guide §9.5 | Capture stdout and stderr, poll for `Server listening on port <PORT>`, then issue the contract requests |
| `Connection refused` from `curl` | Project guide §9.10 | Wait for the startup line; connect to `127.0.0.1`, not a `localhost` that may resolve to `::1` |
| Response is `500 Internal Server Error` | `README.md:159,171`; project guide §9.10 | Expected for an unparsable target; read the `Request handling failed:` line on stderr for the cause |
| `431 Request Header Fields Too Large` | `README.md:129`; project guide §9.10 | Expected — Node answered before the application; no log line is produced |
| Shutdown appears to hang | `README.md:173-198`; project guide §9.10 | Wait: anything still open about a second after shutdown is closed, then the process exits `0` |
| Process id lost for a background run | `README.md:183-198`; project guide §9.8 | `pgrep -f "node server.js"`, or `lsof -ti tcp:<PORT> -sTCP:LISTEN`, then `kill -INT` |
| Which lines can the server print at all? | `README.md:163-171` | The catalogue of seven line families, each with its stream and trigger |
| `npm ci` fails in a pipeline | Project guide §9.10 | Use `node server.js` or `npm start`, which need no install; reconcile the lockfile before adding CI |

#### 6.5.4.4 Post-Mortem Processes

No post-mortem process is defined: there is no incident template, no incident log, no blameless-review document, no `.github` directory and no issue-tracker configuration anywhere in the tree. The repository does, however, show the substance of a post-mortem loop in its version history — a defect is found, fixed in code, and the documentation statement that had drifted is corrected in the same or a following commit.

| Post-mortem artefact a reviewed system carries | Present | What this repository has instead |
|---|---|---|
| Incident record with timeline | No | Git commit messages and the interleaved console capture |
| Root-cause analysis document | No | The project guide's divergence narratives (chapter 5.2), which explain *why* an implementation differs from its plan |
| Corrective action list with owners | Partial | The guide's unresolved-issue table with named owners and hour estimates (chapter 1.4) |
| Documentation correction follow-through | Yes, informally | Paired commits that fix behaviour and then fix the README claims about it |
| Follow-up verification task | Partial | Risk-table statuses such as "Open — verification outstanding" (chapter 6) |

The clearest worked example of the loop is recorded in the history: `7df9457 Qualify the README handler-failure bullet to match the code` and `1fa7702 Correct README statements about the server's observable behaviour` each correct a claim about observable behaviour after the behaviour was settled, while `e198464 Preserve a reported failure status through a completed shutdown` and `6d593a7 Tear down a begun response instead of leaving its exchange open` are behavioural fixes that arrived with their documentation. The guide's divergence note D3 is the closest artefact to a written post-mortem: it records that `process.exitCode` replaced `process.exit()` because a controlled test delivered only 65,536 of 300,001 piped bytes before the process left, and that the console contract is the product's only operator surface — a cause, a measurement and a decision, in one place.

**Recommended practice, not delivered behaviour.** For any future change to `server.js`, a four-line record is sufficient and matches what the repository already does implicitly: the symptom as an operator saw it, the signal that revealed it, the fix commit, and the `README.md` or test claim that had to change with it.

#### 6.5.4.5 Improvement Tracking

Improvement tracking is distributed across version control and one generated document. There is no external tracker, no label scheme, no backlog file and no milestone configuration; the only enumerated backlog is the project guide's remaining-work table.

| Tracking mechanism | What it records | Where it lives |
|---|---|---|
| Commit history | Each change and its stated intent, including the corrective pairs described above | Git log on `main`, ten commits observed including `1b53a21 Merge pull request #5` |
| Pull-request review | Changes enter through merged pull requests rather than direct pushes | Merge commits in the history |
| Unresolved-issue table | Two open items with owners and estimates: N3 (cold-start memory 11,916 KB against a 10,240 KB bar, 1 h, QA lead) and N5 (10 comment blocks against the 5 the plan enumerates, 1 h, code owner) | Project guide chapter 1.4 |
| Risk register | Each risk with category, severity, probability, mitigation and a status of "Open — verification outstanding", "Monitoring" or "Accepted" | Project guide chapter 6 |
| Not-covered list | What acceptance never exercised, with the reason each gap was accepted | Project guide chapter 3, "Not Covered" |
| Remaining-work table | Five items totalling 7.5 hours, which is the whole documented backlog | Project guide chapter 2.2 |
| Pre-release action list | Clean-host walkthrough, SIGINT scenarios on Node 18.0.x, lockfile reconciliation | Project guide chapter 3 closing paragraph |

The improvement loop that these mechanisms support is narrow but real, and it is bounded by the same constraint as the rest of the system: with no test suite and no coverage instrument by design ([3.6.2](#362-developer-tools-in-use-and-deliberately-absent)), an improvement is validated by re-running the README's command set and reading the console — which is also why the tracking artefacts above concentrate on observable behaviour and on the accuracy of the documented line families.


### 6.5.5 Required Diagrams

The three diagrams are rendered against the delivered runtime, not against a hypothetical monitoring stack. Each shows the single process, the console as the only egress for telemetry, and a dashed group for the tiers a detailed monitoring architecture would add — which is the finding the diagrams exist to communicate.

| Required diagram | Figure | What it renders | Primary sections supported |
|---|---|---|---|
| Monitoring architecture | Figure 6.5-1 | Every telemetry path out of the process: three stdout sites, three stderr sites and the exit status, with the absent tiers marked | [6.5.2](#652-monitoring-infrastructure) |
| Alert flow | Figure 6.5-2 | How each emitted signal reaches a responder, and the operator action that clears it | [6.5.2.4](#6524-alert-management), [6.5.4](#654-incident-response) |
| Dashboard layout | Figure 6.5-3 | The four panels a capture-file view can support, the log field behind each, and the metrics no panel can show | [6.5.2.5](#6525-dashboard-design), [6.5.3.3](#6533-business-metrics) |

#### 6.5.5.1 Monitoring Architecture

**Figure 6.5-1 — Monitoring architecture as delivered.** Every arrow that leaves the process is a console line or an exit status. Nothing scrapes, ships, traces or alerts: the dashed group holds the tiers that would be required for that, and no edge reaches them.

```mermaid
flowchart LR
    Client["Loopback HTTP client<br/>curl on 127.0.0.1"]
    Operator["Operator<br/>shell access on the host"]
    Capture["Capture file or terminal<br/>stdout and stderr"]

    subgraph Proc["node server.js - one process, one thread, 127.0.0.1:PORT"]
        Boot["Bootstrap start()<br/>server.js:158-177"]
        Resolve["resolvePort<br/>server.js:17-43"]
        Listen["onListening<br/>server.js:103-105"]
        Dispatch["handleRequest<br/>server.js:70-101"]
        ReqLog["logRequest to stdout<br/>server.js:45-47"]
        ReqFail["catch to stderr<br/>server.js:86"]
        BootFail["bind and config errors to stderr<br/>server.js:113,162"]
        SigHandler["onSigint to stdout<br/>server.js:141"]
        ExitStatus["Exit status<br/>0 clean, 1 config or bind failure, 143 killed"]
    end

    subgraph Absent["Not present in the repository - no edge reaches these"]
        Agent["Metrics agent or exporter"]
        Shipper["Log aggregator or collector"]
        Spans["Tracing SDK or collector"]
        Alerting["Alert engine and paging"]
        Board["Dashboard or APM UI"]
        HealthRoute["Health, readiness or metrics route"]
    end

    Client -->|"GET /hello, or any path"| Dispatch
    Boot -->|"validate PORT"| Resolve
    Resolve -->|"on failure"| BootFail
    Boot -->|"createServer and listen"| Dispatch
    Dispatch -->|"one line, before routing"| ReqLog
    Dispatch -->|"200, 404 or 500"| Client
    Dispatch -->|"throw inside dispatch"| ReqFail
    Boot -->|"after successful bind"| Listen
    SigHandler -->|"stop path"| ExitStatus
    BootFail -->|"sets status 1"| ExitStatus
    Listen --> Capture
    ReqLog --> Capture
    ReqFail --> Capture
    SigHandler --> Capture
    Capture --> Operator
    ExitStatus --> Operator
    HealthRoute -.->|"would need a new ROUTES entry"| Dispatch
    Agent -.->|"would need a metrics instrument"| Dispatch
    Shipper -.->|"would need a log sink"| Capture
    Spans -.->|"would need span creation"| Dispatch
    Alerting -.->|"would need threshold evaluation"| Capture
    Board -.->|"would need a metrics store"| Agent
```

#### 6.5.5.2 Alert Flow

**Figure 6.5-2 — Alert flow.** Detection is whatever the process prints or returns; routing is the terminal or capture file; response is a documented operator action. The two paths that skip the console entirely — exit status and the non-event of a silent process — are the ones an external supervisor has to cover.

```mermaid
flowchart TD
    Launch["Operator launches node server.js<br/>with PORT set or unset"]
    PortBad["stderr: Invalid PORT value ...<br/>server.js:162"]
    BindBad["stderr: Failed to start server ...<br/>server.js:113"]
    Ready["stdout: Server listening on port PORT<br/>server.js:103-105"]
    ReqLine["stdout: ISO timestamp METHOD target<br/>server.js:46"]
    HandlerFail["stderr: Request handling failed: message<br/>server.js:86"]
    Bye["stdout: Server shutting down<br/>server.js:141"]
    ExitCode["Exit status 0, 1 or 143"]
    Silent["No lines appear at all<br/>process absent or hung"]
    FixPort["Correct PORT: digits only, 1024 to 65535"]
    FreePort["Free the port or choose another PORT"]
    Probe["curl -i 127.0.0.1:PORT/hello<br/>expect 200 and an 11-byte body"]
    ReadErr["Read the message and correlate it<br/>with the preceding request line"]
    Stop["kill -INT and confirm exit status 0"]
    Escalate["Escalate to the host owner<br/>restart the process"]

    Launch --> PortBad
    Launch --> BindBad
    Launch --> Ready
    PortBad --> FixPort
    FixPort --> Launch
    BindBad --> FreePort
    FreePort --> Launch
    Ready --> ReqLine
    ReqLine --> HandlerFail
    HandlerFail --> ReadErr
    ReadErr --> Probe
    ReqLine --> Stop
    Stop --> Bye
    Bye --> ExitCode
    Launch --> Silent
    Silent --> Escalate
    Escalate --> Launch
```

#### 6.5.5.3 Dashboard Layouts

**Figure 6.5-3 — Dashboard layout, recommended.** No dashboard exists in the repository; this is the layout a capture-file view would carry, with each panel traceable to a field the process actually emits. The footer names the quantities no panel can show, because they are never recorded.

```mermaid
flowchart TB
    subgraph Row1["Row 1 - lifecycle and liveness"]
        P1["Panel 1: Readiness and uptime<br/>Source: startup line and shutdown line<br/>Shows: serving since, last clean stop"]
        P2["Panel 2: Exit status history<br/>Source: process exit status<br/>Shows: 0 clean, 1 config or bind failure, 143 killed"]
    end

    subgraph Row2["Row 2 - traffic and failures"]
        P3["Panel 3: Requests per target over time<br/>Source: request-line target field<br/>Shows: /hello volume and 404 volume by path"]
        P4["Panel 4: Handler failures<br/>Source: Request handling failed lines<br/>Shows: count per interval and latest message"]
    end

    Gap["No panel can show: per-request latency, status code per request, memory, connection count, client identity"]

    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> Gap
```


### 6.5.6 References

- `server.js` — the entire runtime and the only telemetry source; cited for the constants (`:3-11`), module state (`:13-15`), port resolver including control-character escaping (`:17-43`), request logger (`:45-47`), response funnel and `Content-Length` (`:49-56`), handlers (`:58-64`), router and failure path (`:66-101`), startup line (`:103-105`), bind-failure classification (`:107-115`), exit-status handling (`:117-123`), shutdown ladder and grace timer (`:125-156`), bootstrap and `SIGINT` registration (`:158-177`), and the `HOST` constant at `:6`
- `package.json` — the seven-field manifest with no dependency block and a single `start` script (`:1-13`), establishing that no metrics, logging, tracing or alerting library can be present
- `package-lock.json` — `lockfileVersion` 3 with zero locked packages and the `hello_world`/`nodejs-tutorial-hello-world` name mismatch, the lockfile condition named in the `npm ci` runbook row
- `README.md` — the tutorial-not-production statement (`:16`), copy-only distribution (`:30`), verification command set (`:57-111`), Node-side `400`/`431` rejections (`:129`), the request-line grammar (`:131`), contracted response shapes (`:133-161`), the catalogue of seven line families (`:163-171`), shutdown procedure including background `kill -INT` (`:173-198`), and `PORT` rules with the exact remediation text (`:200-230`)
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — the readiness capture-and-poll procedure and the "local scratch, do not commit" rule (§9.5), the stop-and-verify procedure (§9.8), the example session (§9.9), the seven-row troubleshooting table (§9.10), the acceptance measurements and stream-discipline results (chapters 3, 4), the divergence note D3 on `process.exitCode` versus `process.exit()` (chapter 5.2), the open items N3 and N5 (chapter 1.4), the risk register with its status column (chapter 6), and the remaining-work table (chapter 2.2)
- `blitzy/documentation/` — the only non-source subtree in the repository; it holds generated documentation and no monitoring configuration, dashboard or pipeline definition
- `industry.csv` — the single false positive of the monitoring keyword sweep (`Healthcare`, `:19`), recorded so the sweep's scope is verifiable
- `LoginTest.java`, `test.py.txt`, `test.txt.txt` — inert files included in the repository-wide sweep for monitoring terms; the two `.txt` files are zero bytes and the Java stub contains no logging or telemetry code

Cross-referenced specification sections, whose evidence this section reuses rather than restates:

- [1.3 Scope](#13-scope) — the out-of-scope record for observability backends, log shippers, metrics and tracing exporters, and health, readiness or status endpoints
- [3.4 Third-Party Services](#34-third-party-services) — the absence of any monitoring, APM, analytics or log-shipping service, and the statement that stdout and stderr captured by the launcher are the whole monitoring surface
- [3.5 Databases & Storage](#35-databases--storage) — the absence of durable state, which makes the recovery point objective not applicable
- [3.6 Development & Deployment](#36-development--deployment) — entry points, the absence of CI, container and orchestration artefacts, and the startup line as the readiness signal
- [5.4 Cross-Cutting Concerns](#54-cross-cutting-concerns) — the console-only observability surface and the seven line families (5.4.1), the logging and tracing strategy with its format gaps (5.4.2), the error-handling tiers (5.4.3), the recorded performance figures and the statement that no SLA is contracted (5.4.5), and the restart-only recovery procedure (5.4.6)
- [6.1 Core Services Architecture](#61-core-services-architecture) — the single-process, loopback-only shape, the absence of a health surface, load balancer or metrics exporter, and the capacity-planning inputs reused in [6.5.3.5](#6535-capacity-tracking)

No web sources were consulted; every statement in this section rests on the repository files listed above, on the live process probes recorded in [6.5.1](#651-applicability-determination) and [6.5.3](#653-observability-patterns), or on the acceptance measurements the project guide recorded and [5.4.5](#545-performance-requirements-and-service-levels) reproduces.


## 6.6 Testing Strategy

### 6.6.1 Testing Approach

**Detailed Testing Strategy is not applicable for this system.**

The determination rests on what the repository contains, not on editorial preference. `server.js` is the whole product — 177 lines, one built-in import (`server.js:1`), one route (`server.js:9-11`), two constant bodies and no I/O — and nothing in the tree can execute a test. `package.json` carries seven metadata fields, one `start` script and no dependency or devDependency block (`package.json:1-13`), so `npm test` fails with `npm error Missing script: "test"` (measured). None of the twelve tracked paths is a test file, fixture or pipeline: there is no `.github` workflow, `.gitlab-ci.yml`, Jenkinsfile, CircleCI or Azure configuration, no YAML, TOML, Makefile or Dockerfile, and no test directory. A binary-safe sweep of every tracked file for sixteen runner and assertion-library names — `jest`, `mocha`, `vitest`, `node:test`, `supertest`, `tape`, `chai`, `sinon`, `nock`, `junit`, `testng`, `mockito`, `pytest`, `playwright`, `cypress`, `istanbul`, `nyc`, `c8` — matched only coincidental byte sequences inside `100Pages.pdf`, `demo.jpg` and `sample.doc`, plus prose in the project guide. The absence is also a recorded scope decision rather than an unbuilt feature: `README.md:16` calls the project a tutorial, not a production template, and [1.3.2](#132-out-of-scope) places CI pipelines, container images and cloud infrastructure out of scope.

| Requested testing capability | State in this repository | Evidence |
|---|---|---|
| Unit test framework and runner | Absent. No runner, no configuration file, no `node_modules` | `package.json:1-13`; `npm test` → `Missing script: "test"` |
| Test files, suites and fixtures | Absent. No test directory and no fixture file among the twelve tracked paths | `git ls-files`; binary-safe repository-wide sweep |
| Assertion or mocking library | Absent. Nothing imported beyond Node's `http` | `server.js:1` is the only `require` in the tree |
| Coverage instrumentation | Absent. No `c8`, `nyc` or `istanbul`, and no coverage figure is reported anywhere | `package.json`; project guide ch. 3 records `Coverage: Not applicable — no instrument` on every row |
| `test` script or task entry point | Absent. `scripts` holds only `start` | `package.json:6-8` |
| CI pipeline and automated gate | Absent by scope decision | [1.3.2](#132-out-of-scope); no pipeline file in the tree |
| Test environment provisioning | Absent. No container, no compose file, no orchestration manifest | Repository-wide file sweep |
| Test report artifact | Absent as machine output; the acceptance report exists as a document only | Project guide ch. 3 table and its `Not Covered` list (`:120-128`) |

**Four files in the tree look like test artifacts and are none of them.** A reader who greps for `test` will find them and must be told plainly what they are.

| Path | What it actually is | Why it is not a test of this system |
|---|---|---|
| `LoginTest.java` | 12-line Java stub in package `com.blitzyTest` whose `main` body is the bare token `Web` | Cannot compile, contains no assertion, and targets a Java runtime this Node.js server never uses |
| `test.py.txt` | Empty file, 0 bytes | Holds no code, no fixture and no configuration |
| `test.txt.txt` | Empty file, 0 bytes | Same |
| `industry.csv` | 44-line single-column CSV: header `Industry` plus 43 sector labels | Unreferenced by `server.js`, `package.json` or `README.md`; it is not the server's test data |

**What stands in place of the suite: a five-level manual verification ladder.** Every level is executable by hand with the shell, `curl` and the process exit status, and each is documented in the repository rather than improvised. This ladder is the system's test strategy in full, and it is what the acceptance record in the project guide executed 117 times.

| Level | Mechanism | What it proves | Provenance |
|---|---|---|---|
| L0 — Static | `node --check server.js`; `grep -n "require(" server.js`; `grep -nE "TODO\|FIXME\|XXX"` | The file parses, still imports exactly one built-in, and carries no placeholder | Project guide §9.4 (`:298-304`); measured exit 0 |
| L1 — Contract | `curl -i` against the one route and the catch-all | Status, `Content-Type`, `Content-Length` and body bytes match the contract exactly | `README.md:57-111` |
| L2 — Lifecycle | Launch, poll the startup line, `kill -INT`, `wait`, rebind the port | Readiness, graceful shutdown, exit status and port release | `README.md:173-198`; project guide §9.5, §9.8 |
| L3 — Failure path | Raw-socket requests, the `PORT` value matrix, a second instance on a held port | `500`, Node's own `400`/`431`, validation rejection and `EADDRINUSE`, each with the right exit status | `README.md:159`, `:200-230`; project guide §9.7 |
| L4 — Resource | `curl -w '%{time_total}'`, `xargs -P`, `ps -o rss=` | Latency, concurrency tolerance and memory stability against the acceptance bars | Project guide ch. 3 (`:115`) |

The ladder's authority comes from being identical to what a reader is told to run: `README.md:57-111` documents the same assertions the acceptance record executed, so a maintainer and a reviewer produce the same evidence from the same page ([3.6.2](#362-developer-tools-in-use-and-deliberately-absent) records that no runner, linter or formatter exists).

**Component coverage matrix.** Each in-process component is mapped to the behaviour a test must assert, the ladder level that reaches it, and the gap that remains. Requirement identifiers follow [2.2](#22-functional-requirements-table).

| Component (`server.js`) | Behaviour that must be asserted | Level | Residual gap |
|---|---|---|---|
| `resolvePort` `:17-43` (F-006, F-007) | Default 3000 when unset; trim; digits-only; inclusive 1024–65535; one stderr line and exit 1 on rejection | L3 | No unit seam: the function is closed over and unexported |
| `ROUTES` + `matchRoute` `:9-11`, `:66-68` (F-001, F-003) | Exact method-and-path equality; query ignored; trailing slash and case significant | L1 | Route table is data, so a second route cannot be tested without editing source |
| `sendText` `:49-56` (F-004) | `200`/11 bytes, `404`/9 bytes, `500`/21 bytes with byte-exact `Content-Length` | L1, L3 | The `writableEnded`/`headersSent` guards (`:50-52`) are unreachable from any contracted request |
| `handleHello`, `handleNotFound` `:58-64` (F-001, F-002) | Constant bodies, no reflected input, `text/plain` only | L1 | — |
| `handleRequest` catch `:85-100` (F-005) | `500` with a detail-free body, one stderr line, process keeps serving | L3 | The `headersSent` teardown (`:94-97`) needs an injected throw to reach |
| `logRequest` `:45-47` (F-013) | One line per handled request before routing; raw target preserved; none for parser-rejected requests | L1, L3 | No status code, so `200` and `404` cannot be distinguished in the log |
| `onServerError` `:107-115` (F-010, F-012) | `EADDRINUSE` message naming the port, one stderr line, exit 1 | L3 | The generic non-`EADDRINUSE` branch (`:111`) is unreachable on a loopback-only bind |
| `onSigint`, shutdown ladder `:117-156` (F-011, F-012) | One shutdown line last, exit 0, port released, bounded at ~1 s, repeat signal absorbed | L2 | Node 18.0.x/18.1.x branch untested; the `typeof` guards skip both socket-release calls there |
| `start` `:158-177` (F-009, F-015) | Startup line once, after the bind; `npm start` and `node .` both boot | L2 | Default port 3000 never exercised on a clean host |

**The decisive constraint is architectural, not the dependency policy.** Node 18 ships a runner in core — `node --test` with `node:test` and `node:assert` resolved without any package (verified on v22.23.5) — so an automated suite would not violate the zero-dependency mandate. What blocks one is that `server.js` exports nothing (`grep -c module.exports` = 0) and starts listening on import:

```js
// server.js:177 — importing the file binds a socket, so there is no unit to import
start();
```

Measured: `PORT=3488 node -e "require('./server.js')"` prints `Server listening on port 3488` and keeps listening. Any unit test therefore requires a refactor — an `if (require.main === module)` guard plus `module.exports` — which is a change to the deliverable and a project decision, not a test-side choice. [6.6.1.1](#6611-unit-testing) records the consequence for unit testing and [6.6.2](#662-test-automation) the dependency-free path that would follow such a decision.

**How the remainder is organised.** Because the requested areas describe tiers the system does not have, each is answered on two planes: the manual practice that performs the nearest equivalent function today, and a plain statement of what is absent and what would have to exist before it could be present. [6.6.1.1](#6611-unit-testing) covers unit testing, [6.6.1.2](#6612-integration-testing) integration and API testing, [6.6.1.3](#6613-end-to-end-testing) end-to-end, performance and client compatibility, [6.6.2](#662-test-automation) automation, [6.6.3](#663-quality-metrics) metrics and gates, and [6.6.4](#664-required-diagrams) the three required diagrams. Every recommendation is labelled as one.

#### 6.6.1.1 Unit Testing

**Testing frameworks and tools.** No framework is installed and none is declared. Two built-in options exist without adding a dependency: `node:test` as the runner and `node:assert` as the assertion library, both resolvable on the shipped floor of Node ≥18.0.0 (`package.json:9-11`) and verified here on v22.23.5 via `node --test`. The third-party candidates a conventional Node project would reach for — Jest, Mocha, Vitest, `node-tap`, `supertest` — each require a `devDependencies` entry and a `node_modules` tree the manifest does not have, and the zero-dependency footprint is itself a contracted property (F-014; [3.3](#33-open-source-dependencies)). No runner configuration file exists (`package.json` has no `jest` key, and there is no `.mocharc`, `vitest.config` or `tap` config in the tree).

**Test organization structure.** There is none: no `test/`, `spec/`, `__tests__` or fixture directory. The structure that would host unit tests is dictated by the file itself, because `server.js` is a fixed sequence of concerns — constants and route table (`:3-11`), `resolvePort` (`:17-43`), logger (`:45-47`), response funnel (`:49-56`), handlers (`:58-64`), router (`:66-101`), lifecycle (`:103-156`), bootstrap (`:158-177`). Only one of those units is testable today without any restructuring: `resolvePort` is a pure function of its single argument, deterministic, I/O-free and clock-free, and its ten-value matrix is fully exercisable. Everything else touches `process`, `console`, the `http` server or module state declared at `:13-15`. The recommended layout, if the seam is ever added, is one `test/<unit>.test.js` per exported unit run by `node --test`, with the integration assertions of [6.6.1.2](#6612-integration-testing) kept in a separate process-driving file.

**Mocking strategy.** No mocking library exists and none is needed for the nearest equivalent, because the process boundary is substituted rather than stubbed: `console.log` and `console.error` output is captured by stream redirection, and `process.env.PORT` is set by the launcher. Four boundaries would have to be substituted for true unit tests, and each is listed with the work it implies.

| Boundary | Where it is used | Substitution today | Substitution a unit test would need |
|---|---|---|---|
| `process.env.PORT` | `server.js:159` | Set by the launching shell | Already injectable as `resolvePort(rawValue)`; the argument form exists |
| `console.log` / `console.error` | `:46,104,141` / `:86,113,162` | Redirect stdout/stderr to files and assert their content | Capture or patch the two methods, or assert on the pipe |
| `process.on('SIGINT')`, `process.exitCode` | `:173`, `:114,121,163` | Send a real signal and read `wait`'s status | Not reachable — both are process-global and closed over in `start` |
| `http.createServer`, `server` | `:168`, `:13-15` | A real listener on a free loopback port | Not reachable without extraction; module state is private |

**Code coverage requirements.** No coverage requirement is set, no instrument is installed and no figure is reported; the project guide's acceptance table prints `Coverage: Not applicable — no instrument` on every row (ch. 3, `:110-117`). A line-coverage target would be a poor metric here anyway: the file is 177 lines in which the two handlers are one statement each, so a shallow probe of `GET /hello` already touches most executable lines while leaving the validation matrix, the failure path and the shutdown ladder entirely unexercised. The substitute is a behaviour census — the contracted outcomes enumerated in [6.6.3](#663-quality-metrics) — which counts verified behaviours rather than executed lines and carries an explicit list of what was not covered.

**Test naming conventions.** No automated test name exists, so the convention that governs is the manual one the repository already follows: each check is named by its command and the expectation it asserts, as in `README.md:88-91`, where three one-line `curl` commands are annotated with their expected outcomes (`200` for the query string, `404` for the trailing slash, `404` for the case difference). Recommended if `node:test` is adopted: one `*.test.js` per unit, and one `test()` per documented assertion whose name restates the README sentence so the report reads as the contract.

**Test data management.** No fixture file exists and none is needed: every input is a literal that fits in the command line. The three data sets are the `PORT` value matrix (unset, `3000`, a free high port, `" 3472 "`, `abc`, `""`, `80`, `3000.0`, `3e3`, `0x1F90`, `+3000`, `65536`), the request-target list (`/hello`, `/invalid`, `/hello?x=1`, `/hello/`, `/Hello`, `http://[`, a malformed method token, a 20 KB header block) and the client state used for shutdown timing (idle, keep-alive open, request head half-sent). Two management rules follow from the code. Non-determinism must be pattern-matched rather than recorded literally, because the log line begins with `new Date().toISOString()` (`server.js:46`) — assert `/^\d{4}-\d{2}-\d{2}T.*Z (GET|POST) \/hello$/`, never a fixed timestamp. And scratch capture files must not be committed: the project guide's readiness loop writes a local log and states "The log file is local scratch: do not commit it" (§9.5, `:320`). `industry.csv` must not be repurposed as test data; nothing in the server references it.

#### 6.6.1.2 Integration Testing

**Service integration test approach.** There are no services to integrate. The complete boundary set is HTTP/1.1 on `127.0.0.1`, line-oriented console output on two streams, and the process exit status; there is no database, message broker, remote API or credential ([3.4](#34-third-party-services), [6.3](#63-integration-architecture)). Integration testing therefore means exactly one thing in this repository: driving the real process across its own socket and asserting on what leaves it. That is what the L1–L3 ladder does, and the assertions below were re-measured against the shipped server during this review.

| Integration assertion | Drive | Expected observation |
|---|---|---|
| Contract hit, full body | `curl -i 127.0.0.1:$PORT/hello` | `200`, `Content-Type: text/plain`, `Content-Length: 11`, body `Hello world` |
| Catch-all | `curl -i 127.0.0.1:$PORT/invalid` | `404`, `text/plain`, `9` bytes, body `Not Found` |
| Matching rules | `/hello?x=1`, `/hello/`, `/Hello`, `POST /hello`, `HEAD /hello` | `200`, `404`, `404`, `404`, `404` respectively |
| Request log discipline | Count stdout lines after a known request count | Exactly one `<ISO-8601> <METHOD> <target>` line per handled request, before the response |
| Failure path | Raw socket sending `GET http://[ HTTP/1.1` | `500`, `Content-Length: 21`, body `Internal Server Error`, one `Request handling failed:` stderr line, process still serving |
| Parser rejections | Raw socket with a malformed method token, then a 20,000-byte header block | `400 Bad Request`, then `431 Request Header Fields Too Large`; **no** log line for either |
| Bind collision | Second instance on the held port | Exit `1`, empty stdout, one `EADDRINUSE` stderr line naming the port |
| Lifecycle | `kill -INT`, `wait`, rebind the same port | Exit `0`, `Server shutting down` as the last stdout line, port immediately rebindable |

The last two rows carry the assertions most easily missed: the parser-rejected cases must prove the *absence* of a log line (measured: zero lines for both), and the bind-collision case must prove stdout is empty, not merely that stderr appeared.

**API testing strategy.** The API surface is three contracted responses and a matching rule, and each is assertable to the byte because `sendText` sets `Content-Length` from `Buffer.byteLength` (`server.js:54`).

| Response | Status and headers | Body assertion | Reached by |
|---|---|---|---|
| Route hit | `200`, `Content-Type: text/plain`, `Content-Length: 11` | Exactly `Hello world` (11 bytes) | `handleHello` `:58-60` |
| Catch-all | `404`, `text/plain`, `Content-Length: 9` | Exactly `Not Found` (9 bytes) | `handleNotFound` `:62-64` |
| Handler failure | `500`, `text/plain`, `Content-Length: 21` | Exactly `Internal Server Error`, no detail | `handleRequest` catch `:85-100` |
| Parser rejection | `400` or `431` from Node's parser | No application headers, no body contract | Never reaches the handler |

Two properties deserve explicit tests rather than assumptions: the application sets only status, `Content-Type` and `Content-Length`, while `Date`, `Connection` and `Keep-Alive` come from Node and vary (`README.md:161`), so an assertion on those headers is a false test; and `HEAD /hello` returns `404`, not `200` with suppressed body, because the route matches `GET` only. There is no versioning, no authentication header, no rate-limit header and no CORS response, so none of the usual API-suite dimensions applies ([6.3](#63-integration-architecture)).

**Database integration testing.** Not applicable: no database, no durable store, no ORM and no migration exists, `server.js` imports nothing but `http` (`server.js:1`), and no file is ever opened. There is consequently no schema to seed, no fixture to load and no rollback step in teardown — test teardown cleans up processes and capture files only, never data ([6.2](#62-database-design)).

**External service mocking.** Not applicable: the product makes no outbound connection, reads no remote service and holds no credential ([3.4](#34-third-party-services)); its listener binds the loopback constant `127.0.0.1` (`server.js:6`, `:174`). No `nock`, MSW, WireMock or VCR layer is present or required, and a mocked dependency would have nothing to stand in for.

**Test environment management.** The environment is one host and one process, described completely by the table below; there is no container, no compose file, no orchestration manifest and no provisioning script.

| Requirement | Value in this repository | Consequence for a test run |
|---|---|---|
| Runtime | Node.js `>=18.0.0` (`package.json:9-11`); verified on v22.23.5 | A run must record the runtime, because the shutdown paths differ below 18.2.0 |
| Installation | None. `npm install` is unnecessary and `node_modules` never exists | A run must not begin with an install step that could fail for unrelated reasons |
| Network position | Loopback only; `HOST` is the module constant `127.0.0.1` (`:6`) | Clients must target `127.0.0.1`, not a `localhost` that may resolve to `::1` first |
| Port allocation | One port per instance, 1024–65535, chosen at launch via `PORT` | Every run allocates a free high port; port 3000 may already be held |
| Output capture | stdout and stderr redirected to separate files | A healthy run asserts zero bytes on stderr and an exact request-line count on stdout |
| Readiness | Poll for `Server listening on port <PORT>`, up to 50 × 0.1 s | Never sleep a fixed interval before the first request |
| Teardown | `kill -INT` on the process id captured at launch, then `wait` | Assert exit `0` and that the port rebinds before the next case |
| Secrets and configuration | Only `PORT`; no credentials, no config file, no other variable | Nothing to inject and nothing to redact from a report |

One teardown rule is worth stating because the documented procedure is less precise than the tooling requires: a run must kill the numeric process id captured at launch (`$!`), never a name-based pattern, since `pgrep -f "node server.js"` on a host running several instances can terminate the wrong one.

#### 6.6.1.3 End-to-End Testing

**E2E scenarios.** The end-to-end set is the full operator journey — launch, serve, fail, stop — and each scenario below was executed against the shipped code during this review. Together they are what "end to end" means for a process whose only surface is a socket and a console.

| Scenario | Drive | Expected end state |
|---|---|---|
| Boot through each entry point | `node server.js`, `npm start`, `node .` | Startup line once, nothing on stderr, contract served |
| Serve the contract | `GET /hello` | `200` with an 11-byte `Hello world` |
| Reject unknown traffic | `GET /invalid`, `POST /hello`, `HEAD /hello` | `404` with a 9-byte `Not Found` |
| Apply matching rules | query string, trailing slash, case variant | `200`, `404`, `404` |
| Override the port | `PORT=4000`, then `PORT=" 3472 "` | Startup line names the effective port; trim accepted |
| Reject bad configuration | Ten invalid `PORT` values | Exit `1`, empty stdout, exactly one stderr line each |
| Survive a held port | Second instance on the bound port | Exit `1`, one `EADDRINUSE` line, first instance unaffected |
| Fail one request, keep serving | Unparsable request target | `500` to that client, one stderr line, next request `200` |
| Shut down cleanly | `SIGINT` with idle sockets open | Exit `0`, shutdown line last, port released |
| Bound a stalled shutdown | `SIGINT` with a half-sent request head | Exit `0` at about 1 s (measured 1,011 ms) |

**UI automation approach.** Not applicable, and stated plainly rather than left to inference: the deliverable is headless, every body is `text/plain`, no HTML, CSS, JavaScript bundle or template exists in the tree, and the project guide records under `User interface` that none exists (ch. 4, `:151`). There is no DOM to query, no selector, no screenshot to compare and no browser driver — Playwright, Cypress and Selenium are absent and would have nothing to drive. The operator-facing surface that a UI suite would normally cover is the console contract, asserted as text: the three stdout families and the four stderr families catalogued in `README.md:163-171`.

**Test data setup and teardown.** Each scenario owns one process, and the recipe is uniform: allocate a free high port, launch with `PORT` set and both streams redirected, poll the startup line, exercise the scenario, then send `SIGINT`, `wait` for the status, assert the exit code and assert the port rebinds. Three scenarios need a deliberate fixture beyond that pattern.

| Fixture | Purpose | Setup and teardown rule |
|---|---|---|
| A first instance holding the port | Force `EADDRINUSE` for the bind-collision case | Start it, keep it running, start the second instance, assert its exit `1`, then stop the holder last |
| A raw-socket client | Reach the `500`, `400` and `431` paths that `curl` cannot produce | Send a hand-built request line or an oversized header block; close the socket and keep the server running to prove recovery |
| A client that never completes its request head | Prove the shutdown is bounded rather than indefinite | Open the socket, send a partial head, send `SIGINT`, assert exit `0` within about 1 s, then close the client |

Every capture file written during a run is local scratch and must not be committed (project guide §9.5, `:320`). Teardown has no data component — no rows to delete, no schema to drop — so process and file hygiene is the whole of it.

**Performance testing requirements.** Five measurements constitute the performance suite, each reproducible with a tool the repository already requires and each carrying the acceptance bar recorded in [5.4.5](#545-performance-requirements-and-service-levels).

| Measurement | Bar | Recorded result | How it is produced |
|---|---|---|---|
| Request latency for `GET /hello` | Median ≤ 0.010 s | 0.000472 s (guide ch. 3); 0.000586 s over 20 samples here | `curl -s -o /dev/null -w '%{time_total}'`, sorted, median taken |
| Concurrency tolerance | All requests answered `200` | 100 of 100 `200` | `seq 100 \| xargs -P 20 -I{} curl -s -o /dev/null` |
| Memory under load | RSS delta ≤ 10,240 KB on a warmed process | 1,860 KB, flat to 8,000 requests | `ps -o rss=` before and after the load phase |
| Shutdown duration | Exit `0` within about 1 s | 6–8 ms idle; ~1,030 ms with a half-sent head; 1,011 ms measured here | `date +%s%N` around `kill -INT` and `wait` |
| Stream discipline | Zero bytes on stderr for a healthy run | 0 bytes | `wc -c` on the captured stderr file |

One protocol rule must travel with these bars: memory is measured on a warmed process, not from a cold start. A cold-start reading on the shipped runtime reaches 11,916 KB and exceeds the 10,240 KB bar even though nothing is retained per request — a control server with no application code grows the same 11.3–11.5 MB. The divergence is recorded as D7 in the project guide (`:184`) and remains an open item; a test run that ignores the protocol reports a failure that is not there.

**Cross-browser testing strategy.** Not applicable in its literal form — there is no browser, so there is no browser matrix, no headless-Chrome lane and no device matrix. Two other compatibility matrices do apply and are the real compatibility risk.

| Matrix | Covered | Not covered |
|---|---|---|
| HTTP client | `curl` 8.x (all assertions above); any HTTP/1.1 client by construction | `HEAD` semantics beyond the `404` case, keep-alive reuse across turns, HTTP/1.0 clients |
| Node runtime | v22.23.5, the only runtime any measurement was taken on | Node 18.0.0–18.1.0, where neither `closeIdleConnections` nor `closeAllConnections` exists, so the `typeof` guards at `:129-131` and `:147-149` are skipped |

The runtime row is the gap that matters: `package.json:9-11` declares `>=18.0.0`, the two socket-release calls arrived in Node 18.2.0, and the project guide lists the 18.0.x shutdown scenarios as `Not Covered` (`:122`) and as an open risk (`:202`). Until they are run on an actual 18.0.x release, the engine floor is an untested claim.


### 6.6.2 Test Automation

Nothing is automated. There is no pipeline, no hook, no scheduled job and no runner process; verification is an operator action that leaves behind console output and an exit status, and the two are read by a person. Each of the six requested aspects is therefore stated as the practice that exists, the signal it produces, and the tier that is missing.

| Automation aspect | State in this repository | Consequence |
|---|---|---|
| CI/CD pipeline | Absent. No `.github` workflow, no `.gitlab-ci.yml`, Jenkinsfile, CircleCI or Azure pipeline, and no container image to run one in | Every check is manual and none can block a merge mechanically |
| Trigger mechanism | Absent. Verification follows a change by convention, not by event | The gap between a regression and its detection is a human's attention |
| Parallel execution | No runner to parallelize; parallelism is a property of the assertions themselves | Ports must be partitioned by hand across concurrent runs |
| Reporting artifact | Absent. The report of record is a document, not a generated file | Comparison between runs depends on the operator following one format |
| Failure handling | Absent. A failed assertion is a byte mismatch a person reads | A wrong body leaves exit status `0`, so nothing fails a build |
| Flake management | Not applicable yet; six timing- and state-sensitive checks in the manual set need explicit controls | A careless run reports false failures |

#### 6.6.2.1 CI/CD Integration

No CI/CD integration exists: no pipeline definition, no build artifact, no deployment job, and no `npm ci` step to fail. The absence is a recorded scope decision — [1.3.2](#132-out-of-scope) places a CI pipeline, container images and cloud infrastructure out of scope, and [3.6.4](#364-containerization-infrastructure-as-code-and-cicd) records that no containerization, infrastructure-as-code or pipeline file exists. What such a pipeline would have to contain is nonetheless determined by the code, and the requirements are small: no install step, a static parse gate, a launch-and-poll step, the contract assertions, exit-status assertions for the four failure modes, and the captured streams retained as artifacts.

**An evidence conflict governs the install step, and it must be resolved before any pipeline is written.** The project guide states three times that `npm ci` cannot succeed because the tracked lockfile carries the pre-existing `hello_world` identity and lists no packages (§9.3 `:296`; divergence D9 `:186`; the risk table `:203`). Measured against the shipped tree on npm 11.21.3, `npm ci` exits `0`, prints `up to date, audited 1 package in 183ms`, writes nothing to stderr, creates no `node_modules` and leaves the worktree clean. Both observations belong in the record.

| Source | Claim about `npm ci` | Evidence it rests on |
|---|---|---|
| Project guide §9.3, D9, ch. 6 | Cannot succeed; the lockfile's `hello_world` name and empty package set cannot be reconciled with the manifest | `package-lock.json:2,8` against `package.json:2` |
| This review, npm 11.21.3 | Succeeds with exit `0`; no install is performed because no package is declared | Measured `npm ci`, empty stderr, no `node_modules` created |

The practical conclusion survives either reading: a pipeline must not depend on installation, because the server needs none — `node server.js`, `npm start` and `node .` all boot against the copied tree, and `README.md:30` states that copying the files is the whole setup. The open item is the lockfile's name mismatch (gap G-1), which should be reconciled or the file removed before a first pipeline run so that the same pipeline is not later blocked by an npm release that tightens the check.

#### 6.6.2.2 Automated Test Triggers

No trigger exists. Nothing runs on push, on pull request, on merge or on a schedule: no tracked file declares a hook, and the repository holds no `.husky`, `.pre-commit-config.yaml` or equivalent. The de facto trigger is a maintainer deciding that a change is complete, and the version history shows that loop operating without automation — `1fa7702 Correct README statements about the server's observable behaviour` and `7df9457 Qualify the README handler-failure bullet to match the code` each correct a claim about observable behaviour after the behaviour was settled, and `e198464` and `6d593a7` are behavioural fixes that arrived with their documentation.

| Event | Trigger today | What a triggered check would have caught |
|---|---|---|
| A change to `server.js` | Maintainer re-runs the ladder by hand | Any deviation in status, body bytes or line counts, before merge |
| A change to `README.md` | Reviewer reads the diff against the code | Documentation drift, which is the defect class the history actually contains |
| A change to `package.json` | None | The dependency footprint and engine floor are contract properties (F-014) |
| A change to `package-lock.json` | None | The manifest/lockfile name mismatch that blocks a future pipeline |

One further gap belongs here: the process prints no version. The startup line is `Server listening on port <PORT>` (`server.js:104`) with no build identifier, so a report cannot name the revision under test unless the operator records the commit hash alongside the run. Any automated trigger should capture that hash itself.

#### 6.6.2.3 Parallel Test Execution

There is no runner, so there is nothing to parallelize at the framework level; the constraint on any future parallelism is already fixed by the code. A process binds one port, chosen at launch, and `HOST` is the module constant `127.0.0.1` (`server.js:6`, `:174`), so the port is the only exclusive resource and it is also the only thing an instance can collide on. Request-level concurrency is proven safe — 100 parallel requests across 20 workers were all answered `200` — but process-level parallelism requires one `PORT` per worker, one capture pair per worker, and the exclusion of two scenarios from any parallel lane.

| Constraint | Rule for a parallel run | Source of the constraint |
|---|---|---|
| Port exclusivity | Allocate a distinct free port per worker; never default to 3000 | `server.js:174`; `EADDRINUSE` handling `:107-115` |
| Capture isolation | Separate stdout and stderr files per worker, since request-line counts are asserted per instance | `server.js:46` |
| Bind-collision case | Runs in its own lane; it needs a deliberately held port, so it cannot share a port with another case | Measured exit `1` with one stderr line |
| Performance measurement | Serialized. Latency, concurrency and memory figures are invalid under competing load from other workers | Bars in [5.4.5](#545-performance-requirements-and-service-levels) |
| Shutdown timing | Exclusive lane, because the ~1 s grace bound is measured, not merely asserted | `server.js:154-155`; measured 1,011 ms |

#### 6.6.2.4 Test Reporting Requirements

No machine-generated report exists. The report of record is the acceptance table in the project guide (ch. 3, `:108-118`), which carries one row per verification area with the check count, the pass and fail counts, an explicit `Coverage: Not applicable — no instrument` entry, and a `What This Proves` column — followed by the `Not Covered` section (`:120-128`) that names what the run did not exercise. That shape is the requirement, because it is the only form in which this system's verification has ever been written down and it makes both the evidence and its limits legible.

| Required field | Content | Why it is required |
|---|---|---|
| Run identity | Node version, npm version, commit hash, host, date | No version is printed by the process, so the report is the only place a run can be attributed |
| Area and check count | Verification area, number of checks, passed and failed counts | The 117-check record is the benchmark a later run is compared against |
| Observation per check | The command, the expected observation and the measured one | A byte count is the assertion; a bare pass mark hides which byte changed |
| Not-covered list | Every scenario the run did not exercise, with the reason | Prevents three known gaps from silently becoming claims: Node 18.0.x shutdown, the begun-response branches, the default port on a clean host |

#### 6.6.2.5 Failed Test Handling

No harness handles a failure; a person does. Failures surface in three forms, and only one of them is machine-detectable.

| Failure class | How it surfaces | Operator action |
|---|---|---|
| Configuration or bind failure | Exit status `1` with one stderr line and empty stdout | Read the line; correct the value or free the port; re-run |
| Contract mismatch | A status, header or body that differs from the documented shape; **exit status stays `0`** | Compare the observed bytes against `README.md:133-161` and treat the mismatch as the defect |
| Process-level fault | Exit status `143` after `SIGTERM`, or a missing shutdown line | Use `SIGINT`; a missing `Server shutting down` line means the graceful path did not run |

The second row is the important one for anyone who automates this system later: exit status alone cannot fail a build here, because a wrong body, a wrong status or a stray log line all leave the process healthy and exit `0`. A wrapper must therefore assert response bytes and line counts, not just the status of the launcher.

```bash
body=$(curl -s "http://127.0.0.1:$PORT/hello")
[ "$body" = "Hello world" ] || exit 1     # exit status alone would have said 0
```

A second failure-handling rule comes from direct experience during this review: a run that captured a server's output through command substitution blocked on a valid `PORT` value and left two instances holding ports, and the next rebind attempt failed with `EADDRINUSE` until those instances were signalled. A failed case must therefore always stop its own instance by the process id captured at launch, or the next case's result is corrupted by the previous failure.

#### 6.6.2.6 Flaky Test Management

No flake history exists, because no suite exists. The manual set does, however, contain six checks whose result depends on timing or on host state, and each needs an explicit control or it produces a false verdict. The controls below are what the acceptance record actually applied, and they are the requirement for any future automation.

| Flake source | Symptom without a control | Determinism control |
|---|---|---|
| Readiness race | First request refused because the bind had not completed; looks like a server fault | Poll the capture for `Server listening on port <PORT>` (50 × 0.1 s), never sleep a fixed interval |
| Port collision | `EADDRINUSE` from an unrelated holder; looks like a regression | Allocate a free high port per run; never assert against 3000 on a shared host |
| Timing threshold | Latency bar missed under competing load from another check | Take the median of at least 20 sequential samples and run the measurement in an exclusive lane |
| Shutdown duration | Sub-millisecond assertion fails intermittently | Assert exit `0` within about 1.5 s, not an exact millisecond figure; the code's own bound is 1 s |
| Cold-start memory | 11,916 KB exceeds the 10,240 KB bar on a correct build | Measure on a warmed process and record the protocol with the figure (divergence D7, `:184`) |
| Log timestamp | A literal timestamp comparison never matches | Match the shape `/^\d{4}-\d{2}-\d{2}T.*Z (GET\|POST) \S+$/` instead |

**Recommended dependency-free automation path, labelled as a recommendation.** The three changes below would let the L0–L3 ladder run as code without adding a single package, because `node:test` and `node:assert` ship with Node 18 and were verified available here. None of them is implemented, and the first two alter the deliverable, so they are a project decision rather than a test-side choice.

| Change | Location | What it unlocks |
|---|---|---|
| Guard the bootstrap: `if (require.main === module) { start(); }` | `server.js:177` | Importing the file for a test stops binding a socket |
| Export the pure and near-pure units | `server.js:17-68` | Unit-level coverage of `resolvePort`, `matchRoute`, `sendText` and the handlers |
| Add `"test": "node --test"` and one `test/*.test.js` per unit | `package.json:6-8` | A triggerable, reportable suite that still declares zero dependencies |


### 6.6.3 Quality Metrics

No quality metric is computed automatically, and one of the five requested metrics is not computable at all. What exists is a set of thresholds fixed by the acceptance record, a behaviour census that stands in for coverage, and a gate that a person applies. Each is grounded in a measurement taken from the shipped code rather than in a target chosen for the document.

#### 6.6.3.1 Code Coverage Targets

No coverage target is set, no instrument is installed and no percentage is reported. `c8`, `nyc` and `istanbul` are absent from the manifest and would each require a `devDependencies` entry; the project guide's acceptance table prints `Coverage: Not applicable — no instrument` on all eight of its rows (ch. 3, `:110-117`); and the project guide's `Not Covered` section states that "No coverage percentage … may be added, so no coverage figure is reported" (`:127`). A line-coverage target would mislead here in any case: the file is 177 lines whose two handlers are one statement each, so a single probe of `GET /hello` executes most of the request path while leaving the ten-value validation matrix, the parser-rejection cases and the entire shutdown ladder untouched.

The substitute is a behaviour census. It counts the contracted behaviours that must be observed rather than the lines that must be executed, and it names the behaviours no request can reach.

| Behaviour group | Contracted behaviours | Verified in this review | Residual note |
|---|---|---|---|
| Response contract | 3 shapes: `200`/11 bytes, `404`/9 bytes, `500`/21 bytes | 3 of 3, byte-exact | Neither body reflects request data |
| Route matching | 4 rules: exact method+path, query ignored, trailing slash significant, case-sensitive | 4 of 4 | `HEAD /hello` returns `404`, not a bodiless `200` |
| Port resolution | Default 3000, override, trimmed value, 10 rejected forms | 3 accepted forms and 8 rejections re-measured here; the full matrix of 10 rejections is on record | Default 3000 never confirmed on a clean host |
| Startup failure | Invalid `PORT`, `EADDRINUSE`, generic bind error | 2 of 3; the generic branch (`server.js:111`) is unreachable on a loopback-only bind | Documented from code, not from a run |
| Lifecycle | Exit `0` on `SIGINT`, exit `1` on the two startup failures, `143` on `SIGTERM`; port released; bounded shutdown | All, including a 1,011 ms bounded shutdown with a half-sent request head | Node 18.0.x branch unreachable on the runtime in use |
| Observability | 3 stdout families, 4 stderr families, Node's `400`/`431` | All 7 line families plus both parser rejections, and the absence of a log line for rejected requests | — |
| Failure-path branches | `writableEnded` return (`:50-52`), `headersSent` teardown (`:94-97`) | 0 of 2 through HTTP; both are unreachable because every handler is synchronous and total | Requires an injected throw against the functions |

#### 6.6.3.2 Test Success Rate Requirements

The requirement is absolute: every check in the documented set must pass before a change is considered verified, because no automated gate exists to catch what a partial pass would leave behind. The record of one complete run is 117 checks, 117 passed, 0 failed, about 104 seconds of wall time including 1,500 load requests, on Node v22.23.5 (project guide ch. 3, `:106`, `:118`).

| Property of the requirement | Value | Basis |
|---|---|---|
| Pass threshold | 100% of the documented set; a single failure blocks the change | No regression harness exists, so an accepted failure is an unnoted regression |
| Benchmark run | 117 checks, 117 passed, ~104 s | Project guide ch. 3, `:106` |
| Scope of the pass | Functional, lifecycle, configuration, failure-path, performance and static areas | The eight-row area breakdown at `:110-117` |
| Trend information | None. A single run is a snapshot, not a history; nothing stores successive results | No reporting artifact and no CI job |

Two caveats belong with any success figure. A pass is only as broad as the run: the same record lists seven gaps it did not exercise (`:122-128`), including the Node 18.0.x shutdown paths, so "117 of 117" does not mean "every branch". And the figure is not reproducible by a pipeline — it is reproducible only by a person following `README.md:57-111` and the project guide's chapters 3 and 4.

#### 6.6.3.3 Performance Test Thresholds

Five thresholds define acceptable performance, and each carries the measured result of record plus the action a breach calls for. The measurement procedure for each is in [6.6.1.3](#6613-end-to-end-testing); the table below is the pass criterion and the response.

| Threshold | Value | Result of record | Action on breach |
|---|---|---|---|
| `GET /hello` latency median | ≤ 0.010 s | 0.000472 s (guide ch. 3, `:115`); 0.000586 s over 20 samples here | Re-measure in an exclusive lane before concluding; a handler that blocks stalls every connection |
| Concurrency tolerance | 100 of 100 parallel requests answered `200` | 100 of 100 (guide `:115`; re-measured here) | Check for an accidental synchronous I/O call in the request path |
| Memory on a warmed process | RSS delta ≤ 10,240 KB | 1,860 KB, flat to 8,000 requests (guide `:115`) | Investigate retained per-request state; none exists today |
| Bounded shutdown | Exit `0` within about 1 s of `SIGINT` | 6–8 ms idle; ~1,030 ms with a half-sent request head; 1,011 ms here | A longer stall means the grace timer or `closeAllConnections` is not running (`server.js:125-132`) |
| Stream discipline on a healthy run | Zero bytes on stderr | 0 bytes (measured on every healthy start) | Any stderr content is a configuration fault or a handler failure, never noise |

The warmed-process qualification on the memory row is not a formality: a cold-start reading reaches 11,916 KB and exceeds the bar for an implementation that retains nothing, and a control server with no application code grows the same 11.3–11.5 MB. The divergence is recorded as D7 (`:184`) and remains open, so a run that measures memory from a cold start reports a failure that is not there.

#### 6.6.3.4 Quality Gates

No quality gate is enforced by machinery — there is no pipeline to fail and no branch protection recorded in the repository. The gate that exists is the checklist below, applied by the person making the change, and it is deliberately short because every item is executable with the tools the project already requires. Nine of the eleven items are scriptable today without adding a dependency; the two that are not are marked.

| Gate | Check | State of the record |
|---|---|---|
| Parses | `node --check server.js` exits 0 with no output | Passes; measured |
| Dependency footprint | `grep -n "require(" server.js` returns exactly one line, `http` | Passes; measured |
| No placeholders | `grep -nE "TODO\|FIXME\|XXX" server.js package.json README.md` returns nothing | Passes (project guide §9.4) |
| Log surface unchanged | Exactly 3 `console.log` and 3 `console.error` sites | Passes at `:46,104,141` and `:86,113,162` |
| No forbidden API | No `eval`, `new Function`, `vm`, `fs`, `path`, `os` or outbound client | Passes ([5.4.4](#544-authentication-and-authorization-framework)) |
| Contract | All three response shapes match status, headers and body bytes | Passes; re-measured |
| Matching rules | Query ignored, trailing slash and case significant, method must match | Passes; re-measured |
| Configuration | Ten rejected `PORT` forms exit 1 with one stderr line; override and trim accepted | Passes; re-measured |
| Lifecycle | `SIGINT` → exit 0, shutdown line last, port rebindable; `EADDRINUSE` → exit 1 | Passes; re-measured |
| Streams | Healthy start writes 0 bytes to stderr | Passes; measured |
| Documentation parity | `README.md:57-111` still describes the checks that were run | **Manual** — no automation compares prose to behaviour |
| Engine floor | Shutdown scenarios run on Node 18.0.x | **Not met** — open item (`:122`, `:202`) |

Two release blockers sit outside the per-change gate and must be closed before any first pipeline run: the lockfile's `hello_world` identity (gap G-1, divergence D9) and the unverified Node 18.0.0–18.1.0 shutdown behaviour. Neither is a defect in observed behaviour; both are conditions under which a recorded pass could not be reproduced.

#### 6.6.3.5 Documentation Requirements

Documentation is the test evidence in this system, so its requirements are quality requirements. Five rules govern it, and the version history shows three of them being applied in practice.

| Requirement | What it means | Evidence it is followed |
|---|---|---|
| Parity between documentation and execution | `README.md:57-111` must name the same checks the run executed, so reader and reviewer produce identical evidence | The guide's acceptance table and the README's three `curl` blocks assert the same statuses and bodies |
| Behaviour change forces documentation change | A change to observable behaviour must arrive with the README statement that described the old behaviour | `1fa7702`, `7df9457` correct README claims; `e198464`, `6d593a7` change behaviour |
| Every report carries its limits | A result is reported with the `Not Covered` list that qualifies it | Project guide `:120-128` |
| Every figure carries its protocol | A measurement is stated with how it was taken, especially the memory figure (D7) | Divergence note D7 (`:184`) states cold versus warmed sequencing |
| No unsupported claims | No coverage percentage, no SLA, no "all paths tested"; unreachable branches are named as unreachable | Coverage row and `:123-127` |

The measured claim that a reader can act on is therefore narrow and reliable: three response shapes, four matching rules, one configuration surface with ten rejected forms, one lifecycle with three exit statuses, seven console line families, five performance thresholds — with three named behaviours that no request can reach and two runtime conditions not yet exercised.


### 6.6.4 Required Diagrams

The three diagrams render the verification that exists, not a hypothetical pipeline. Each shows the single process, the operator shell that drives it, and — where relevant — a dashed group holding the tiers a conventional test architecture would add, which no edge in the delivered system reaches.

| Required diagram | Figure | What it renders | Sections it supports |
|---|---|---|---|
| Test execution flow | Figure 6.6-1 | The five-level ladder from static gate to report, with the decision at each level and the branch a failure takes | [6.6.1](#661-testing-approach), [6.6.2](#662-test-automation), [6.6.3](#663-quality-metrics) |
| Test environment architecture | Figure 6.6-2 | The host, the process under test, the capture files and the holder fixture, with the absent tiers grouped and unreachable | [6.6.1.2](#6612-integration-testing), [6.6.2.3](#6623-parallel-test-execution) |
| Test data flow | Figure 6.6-3 | How three literal input sets pass through the port gate, the parser and the route table to become four assertable observables | [6.6.1.1](#6611-unit-testing), [6.6.1.3](#6613-end-to-end-testing), [6.6.3.1](#6631-code-coverage-targets) |

#### 6.6.4.1 Test Execution Flow

**Figure 6.6-1 — Test execution flow as delivered.** Every level ends in a named check rather than a pass mark, because the report of record states what was observed. Note the asymmetry: a contract mismatch reaches the report with the process exit status still `0`, which is why the flow asserts bytes at L1 rather than relying on the launcher's status.

```mermaid
flowchart TD
    Start["Begin run<br/>record node version and commit hash"] --> L0["L0 static gate<br/>node --check, single require, no placeholder"]
    L0 --> L0Q{"parse and footprint unchanged?"}
    L0Q -->|no| FailStatic["Record observed output<br/>against the failing static check"]
    L0Q -->|yes| Launch["Launch on a free port<br/>stdout and stderr to separate files"]
    Launch --> ReadyQ{"startup line within 5 s?"}
    ReadyQ -->|no| FailStart["Read stderr<br/>invalid PORT or bind failure, with exit status"]
    ReadyQ -->|yes| L1["L1 contract probes<br/>hello, invalid, POST hello, query, slash, case"]
    L1 --> L1Q{"status, Content-Type,<br/>Content-Length and body exact?"}
    L1Q -->|no| FailContract["Record the differing bytes<br/>exit status will still be 0"]
    L1Q -->|yes| L3["L3 failure path<br/>unparsable target, bad method token, 20 KB header"]
    L3 --> L3Q{"500, 400 and 431 seen<br/>with no added log line?"}
    L3Q -->|no| FailPath["Record the handler-failure line<br/>and the log-line delta"]
    L3Q -->|yes| L2["L2 lifecycle<br/>SIGINT, wait, rebind the same port"]
    L2 --> L2Q{"exit 0, shutdown line last,<br/>port rebindable?"}
    L2Q -->|no| FailLife["Record exit status<br/>and the last stdout line"]
    L2Q -->|yes| L4["L4 resource<br/>curl timing, parallel burst, RSS"]
    L4 --> L4Q{"five thresholds met?"}
    L4Q -->|no| FailPerf["Re-measure in an exclusive lane<br/>before recording a breach"]
    L4Q -->|yes| Pass["Record area, checks,<br/>passed and failed counts"]
    FailStatic --> Report["Report of record<br/>counts plus not-covered list"]
    FailStart --> Report
    FailContract --> Report
    FailPath --> Report
    FailLife --> Report
    FailPerf --> Report
    Pass --> Report
```

#### 6.6.4.2 Test Environment Architecture

**Figure 6.6-2 — Test environment architecture as delivered.** One host, one process, two capture files and one deliberate holder instance. The absent group is drawn so that the four tiers a test architecture would normally contribute are visible as unreachable rather than merely unmentioned.

```mermaid
flowchart LR
    subgraph HostEnv["Test host - one machine, no container, no CI runner"]
        Driver["Operator shell<br/>curl, xargs -P, ps, kill -INT, wait"]
        Capture["Capture files<br/>stdout.log and stderr.log, local scratch, never committed"]
        Holder["Holder fixture<br/>one instance kept on the port"]
    end

    subgraph Sut["System under test - node server.js on 127.0.0.1 PORT"]
        Resolver["resolvePort<br/>server.js 17-43"]
        Router["matchRoute and handleRequest<br/>server.js 66-101"]
        Funnel["sendText<br/>server.js 49-56"]
        Life["Shutdown ladder<br/>server.js 125-156"]
    end

    subgraph NotPresent["Absent - no edge reaches these without a dependency or a pipeline file"]
        Runner["Test runner and config"]
        Coverage["Coverage instrument"]
        Pipeline["CI pipeline and container image"]
        Mock["External service mock"]
    end

    Driver -->|"HTTP request on a free port"| Router
    Resolver -->|"validated port"| Router
    Router -->|"status, headers and body"| Funnel
    Funnel -->|"response bytes"| Driver
    Router -->|"request line on stdout"| Capture
    Router -->|"handler-failure line on stderr"| Capture
    Driver -->|"SIGINT"| Life
    Life -->|"shutdown line on stdout"| Capture
    Life -->|"exit status 0"| Driver
    Holder -->|"port held so a second bind fails"| Resolver
    Capture -->|"asserted text and line counts"| Driver
    Runner -.->|"needs module.exports and a non-binding import"| Router
    Coverage -.->|"needs a devDependency"| Router
    Pipeline -.->|"needs a workflow file"| Driver
    Mock -.->|"nothing exists to stand in for"| Router
```

#### 6.6.4.3 Test Data Flow

**Figure 6.6-3 — Test data flow.** Three literal input sets enter the process and only four kinds of observable leave it; every assertion in this section reads one of those four. The route table and the `PORT` rules are themselves the transformation, which is why the same literals serve as both unit-level and end-to-end data.

```mermaid
flowchart LR
    subgraph InData["Input data - literals only, no fixture files"]
        PortVals["PORT value set<br/>unset, free port, trimmed value, ten rejected forms"]
        Targets["Request target set<br/>hello, invalid, query, trailing slash, case variant, unparsable form"]
        Heads["Raw request shapes<br/>malformed method token, 20 KB header block, half-sent head"]
    end

    subgraph Transform["Transformations inside the process"]
        PortGate{"resolvePort accepts?"}
        ParseGate{"new URL parses the target?"}
        MatchGate{"method and pathname match a route?"}
    end

    subgraph Observed["Observable output - the only evidence a check can assert"]
        Response["Response bytes<br/>status, Content-Type, Content-Length, body"]
        OutLines["stdout lines<br/>startup, request record, shutdown"]
        ErrLines["stderr lines<br/>invalid PORT, bind failure, handler failure"]
        Code["Exit status<br/>0, 1 or 143"]
    end

    Asserts["Assertions<br/>byte-exact bodies, line counts, pattern-matched timestamps"]

    PortVals --> PortGate
    PortGate -->|"rejected"| ErrLines
    PortGate -->|"rejected"| Code
    PortGate -->|"accepted"| MatchGate
    Targets --> ParseGate
    Heads --> ParseGate
    ParseGate -->|"throws, answered 500"| Response
    ParseGate -->|"throws"| ErrLines
    ParseGate -->|"parsed"| MatchGate
    MatchGate -->|"route hit or catch-all"| Response
    MatchGate -->|"every handled request"| OutLines
    Response --> Asserts
    OutLines --> Asserts
    ErrLines --> Asserts
    Code --> Asserts
```


### 6.6.5 Security Testing

Security testing in this system is the discipline of proving that absences stay absent. There is no authentication, authorization, session, token or TLS surface to test, as [6.4](#64-security-architecture) determines; what can be tested is the boundary the listener holds, the disclosure behaviour of the failure path, the two mitigations the code does implement, and the one exposure it knowingly accepts. Every observation below was measured against the shipped server during this review.

| Security property | Test that proves it | Observed result |
|---|---|---|
| Listener is unreachable off-host | Read the bound address, then request it over the host's own non-loopback address | Listener address `127.0.0.1`; request to `10.11.0.52:3491` refused (`curl` exit `7`, code `000`) |
| No credential is required or consulted | Same request with and without `Authorization: Bearer …` and `Cookie: sid=1` | Both `200` — headers are never read |
| No secret, key or credential in the tree | Binary-safe sweep of every tracked file for token, key and certificate material | Zero matches; the only configuration input is `PORT` (`server.js:159`) |
| No internal detail disclosed to a client | Send a target the URL parser rejects | `500` with the constant 21-byte `Internal Server Error`; the reason appears only on stderr |
| Configuration errors cannot forge log lines | Send a `PORT` value containing a line break | Exactly one stderr line, with the break rendered as `\u000a` (`server.js:22-26`) |
| Malformed input is rejected before the handler | Malformed method token; 20,000-byte header block | `400 Bad Request` and `431 Request Header Fields Too Large`, with no handler log line either time |
| No injection or file surface | Static scan for `eval`, `new Function`, `vm`, `fs`, `path`, `os` and child processes | Zero matches; the single import is `http` (`server.js:1`) |
| Request data is never reflected | Request a script-shaped path and query string | Constant bodies returned; the payload appears only in the stdout log line |

**One exposure is accepted, and the tests must assert it rather than hide it.** `logRequest` writes the request target verbatim (`server.js:46`), while the control-character escaper is applied only to a rejected `PORT` value (`server.js:22-26`). A target carrying control characters therefore reaches the operator's console unescaped. The risk is accepted because the listener is loopback-only and the output is confined to the operator's terminal, and the project guide records it in the risk register; the regression check a maintainer should keep is that the escaping gap remains limited to the log line and does not reach a response body.

**What a security test must not assert.** Asserting any of the following would fail against correct code, because the guarantees do not exist by design: a `401`, `403` or `429` from any request; a `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options` or CORS header — the measured response header set is exactly `Content-Type`, `Content-Length` and Node's `Date`, `Connection` and `Keep-Alive`; a TLS handshake on the listening port; session expiry or token rotation; and request-body validation, since no body is ever read. Rate limiting is likewise absent: 100 parallel requests were answered `100 × 200`.

Two conditions end this sub-section's premise and must trigger a re-test rather than an assumption. If any handler starts reading a header, the credential and reflection rows above no longer prove anything. And if a handler ever performs I/O or writes before throwing, the two begun-response branches (`server.js:50-52`, `:94-97`) become reachable and must be added to the set — today they are the only security-relevant paths that no request can drive.


### 6.6.6 References

- `server.js` — the entire system under test; cited for the sole import (`:1`), the constants that fix the port range, host and shutdown bound (`:3-7`), the frozen single-entry route table (`:9-11`), module state (`:13-15`), `resolvePort` including the control-character escaper (`:17-43`), `logRequest` (`:45-47`), the `sendText` funnel with its `writableEnded`/`headersSent` guards and byte-exact `Content-Length` (`:49-56`), both handlers (`:58-64`), `matchRoute` (`:66-68`), `handleRequest` and its three-way catch (`:70-101`), the four lifecycle functions and the unref'd grace timer (`:103-156`), `start` with listener registration before `listen` (`:158-175`), and the unconditional `start()` at module load (`:177`) that leaves the file without a test seam
- `package.json` — the seven-field manifest with one `start` script, no `test` script, no dependency block and `engines.node >=18.0.0` (`:1-13`), the basis of the not-applicable determination, the dependency-footprint gate and the runtime-matrix gap
- `package-lock.json` — `lockfileVersion` 3 with the `hello_world` name at `:2` and `:8` and zero locked packages, the file at the centre of the recorded `npm ci` evidence conflict
- `README.md` — the tutorial-not-production statement (`:16`), the copy-only installation claim (`:30`), the manual verification command set (`:57-111`), the matching-rule cases (`:88-91`), Node's own `400`/`431` rejections (`:129`), the header-ownership boundary (`:161`), the contracted response shapes (`:133-161`), the catalogue of seven printable line families (`:163-171`), the shutdown procedure (`:173-198`) and the `PORT` rules with their exact rejection text (`:200-230`)
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — the 117-check acceptance table with the `Coverage: Not applicable — no instrument` entries (`:106-118`), the `Not Covered` list (`:120-128`), the runtime validation flows and the no-UI and no-integration statements (`:132-151`), divergence D7 on cold-start memory (`:184`), divergence D9 on the lockfile (`:186`), the risk register with the `npm ci` and no-test-suite rows (`:200-209`), the static-check commands (§9.4, `:298-304`), the readiness capture-and-poll procedure with the local-scratch rule (§9.5, `:320-326`), the verification steps (§9.6), the failure paths (§9.7) and the `npm ci` note at `:296`
- `LoginTest.java` — the 12-line `com.blitzyTest` stub whose `main` body is the bare token `Web`; recorded because its name implies a suite and it is neither compilable nor connected to this server
- `test.py.txt`, `test.txt.txt` — both 0 bytes; recorded so the repository-wide test-artifact sweep is verifiable
- `industry.csv` — header `Industry` plus 43 sector labels, unreferenced by the server and explicitly not the system's test data
- `100Pages.pdf`, `demo.jpg`, `sample.doc` — the three binary files that produced the only matches in the test-framework keyword sweep, recorded so the sweep's false positives are accounted for
- `blitzy/documentation/` — the only non-source subtree in the repository; it holds generated documentation and no test file, fixture or pipeline definition
- Version-control history on `main` — commits `1fa7702`, `7df9457`, `e198464`, `6d593a7` and `c2b3791`, cited as the evidence that behaviour changes and documentation corrections arrive together in the absence of an automated gate
- Live process measurements taken during this review on Node.js v22.23.5 and npm 11.21.3 — the response shapes and byte counts, 20-sample latency figures, the 100-request parallel burst, the ten-value `PORT` matrix including the control-character case, the `EADDRINUSE` and `SIGINT` exit statuses with port release, the 1,011 ms bounded shutdown, the `400`/`431` parser rejections with no log line, the `500` body with its stderr line, `npm start`/`node .`/`npm test`/`npm ci` outcomes, the `require('./server.js')` side effect, and the header, bind-address and credential probes

Cross-referenced specification sections, whose evidence this section reuses rather than restates:

- [1.3 Scope](#13-scope) — the out-of-scope record that places CI pipelines, container images and cloud infrastructure outside this project (`1.3.2`)
- [2.2 Functional Requirements Table](#22-functional-requirements-table) — the requirement identifiers `F-001` to `F-016` used in the component coverage matrix
- [3.3 Open Source Dependencies](#33-open-source-dependencies) — the zero-package dependency footprint that makes a third-party runner a manifest change
- [3.4 Third-Party Services](#34-third-party-services) — the absence of any external service to integrate or mock
- [3.6 Development & Deployment](#36-development--deployment) — the absent developer tools (`3.6.2`) and the absent containerization, infrastructure-as-code and CI/CD (`3.6.4`)
- [5.4 Cross-Cutting Concerns](#54-cross-cutting-concerns) — the authentication and authorization position (`5.4.4`) and the recorded performance figures and acceptance bars (`5.4.5`)
- [6.2 Database Design](#62-database-design) — the absence of any store, which removes database integration testing from scope
- [6.3 Integration Architecture](#63-integration-architecture) — the absence of API versioning, authentication, rate limiting and external contracts
- [6.4 Security Architecture](#64-security-architecture) — the security posture this sub-section's negative tests verify, and the accepted log-target exposure
- [6.5 Monitoring and Observability](#65-monitoring-and-observability) — the console-only observability surface, the seven line families and the console capture practices the verification ladder depends on

No web sources were consulted; every statement rests on the repository files above, on the live probes recorded here, or on the acceptance measurements the project guide recorded.


# 7. User Interface Design

## 7.1 UI Determination and Scope

**No user interface required.**

The repository delivers a headless HTTP server. There is no browser application, no screen, no view layer and no graphical artefact of any kind, so this section records the absence with the evidence for it, and then specifies the two text-only surfaces that stand where a UI would otherwise sit: the HTTP response envelope and the line-oriented console contract. Every claim below was checked against the tracked files and, where behaviour is involved, against a live process.

**Determination evidence.**

| Test for a user interface | Result | Evidence |
|---|---|---|
| Markup, stylesheet or client-side script tracked in the repository | None. The index holds twelve files and not one `.html`, `.css`, `.js` client bundle, `.jsx`, `.ts`, `.vue` or template file | `git ls-files`; a text search of every tracked file for `<!doctype`, `<html`, `<body`, `<div`, `react`, `vue`, `svelte`, `angular`, `stylesheet`, `fetch(` and `document.` returns zero matches |
| Static-asset serving, templating or a filesystem read in the server | None. The sole import is Node's built-in `http`; there is no `fs`, no `path` and no static handler | `server.js:1` (`grep -n "require("` returns only that line) |
| A route that could deliver a document to a browser | None. The frozen route table contains exactly one entry, `GET /hello` | `server.js:9-11` |
| A response type other than plain text | None. The single header-writing site in the entire program hardcodes `Content-Type: text/plain` | `server.js:54` is the only `writeHead`/`setHeader` call in the file |
| A component framework, template engine, bundler or CSS toolchain in the manifest | None. `package.json` has seven fields, no dependency or devDependency block, one `start` script (`node server.js`) and no build, watch or lint script | `package.json` |
| UI documentation, wireframe or screen capture wired into the product | None. `README.md` documents a shell-and-`curl` workflow only, and the repository's image and document artefacts are unlinked | `README.md:57-99`; `demo.jpg`, `100Pages.pdf` and `sample.doc` are named by no tracked file |
| Prior verification of the delivered product | Recorded as absent | `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md:151` — "User interface: none exists. The deliverable is headless and returns `text/plain`, so no screen, browser console, network panel or performance audit applies"; the same guide lists "No user interface" as a not-covered item at line 128 |

`README.md:16` states the product's own boundary — "It is a tutorial, not a production template: it has no database, no authentication and no external services" — and nothing in `server.js` departs from it.

**Surfaces that substitute for a UI.** Three surfaces constitute everything a human or machine can observe; each is specified in this document's sibling sections and is summarised here because a UI section is where a reader would look for them.

| Surface | Audience | Contract | Specification site |
|---|---|---|---|
| HTTP response body | Any HTTP/1.1 client on the same host | `200` / `text/plain` / 11 bytes `Hello world`; `404` / `text/plain` / 9 bytes `Not Found`; `500` / `text/plain` / 21 bytes `Internal Server Error` | `server.js:49-64,99`; verified live |
| Per-request stdout line | Operator at the terminal | `<ISO-8601 UTC timestamp with ms> <METHOD> <target exactly as sent>`, one line per handled request, written before the response | `server.js:45-47,71`; `README.md:121-131` |
| Diagnostics, exit status and lifecycle | Operator, shell script or CI step | One stderr line per rejected `PORT`, bind failure or handler exception; exit `1` on failure, `0` on clean shutdown; `SIGINT` prints one `Server shutting down` line | `server.js:86,113,141,162-163`; `README.md:163-171` |

**Scope of the remainder of this section.** Because no UI exists, sub-sections 7.2 through 7.8 each state the negative finding for their assigned topic and give the check that produced it, then describe the property of the real system that a reader would otherwise have expected the UI to supply. Sub-sections 7.4, 7.7 and 7.8 carry the substantive content: the request/response boundary a future presentation layer would attach to, the terminal interactions that are the only user actions the system supports, and the typographic conventions that are its entire visual vocabulary.


## 7.2 Core UI Technologies Involved

**No UI technology is involved.** The system contains no presentation framework, no rendering engine, no stylesheet language, no design system and no client-side runtime. The only technologies that carry anything to a human are the HTTP/1.1 text media type and the process's standard output and standard error streams, both delivered by Node.js core.

| Technology class | Present | Evidence |
|---|---|---|
| Markup language (HTML, XML template, JSX) | No | No such file is tracked; `server.js` emits string literals only (`server.js:59,63,99`) |
| Stylesheet language (CSS, SCSS, Less, Tailwind) | No | No stylesheet file, no CSS import, no build step in `package.json` |
| Component or view framework (React, Vue, Svelte, Angular) | No | Zero dependencies: `package.json` has no `dependencies`, `devDependencies` or `peerDependencies` block |
| Template engine (EJS, Handlebars, Pug) | No | Single `require('http')` (`server.js:1`); response bodies are constants, never interpolated with request data |
| Bundler, transpiler or dev server (webpack, Vite, Babel, ts-node) | No | The only script is `start` → `node server.js`; no `build`, `dev` or `watch` script exists |
| Browser-side state or fetch layer | No | No client script exists to hold state; `server.js` keeps no per-request state at module scope (`server.js:13-15`) |
| HTTP delivery of text | Yes | Node core `http`; `http.createServer(handleRequest)` at `server.js:168`, bound to `127.0.0.1:<PORT>` at `server.js:174` |
| Terminal presentation | Yes | Four `console.log`/`console.error` families cover startup, per-request logging, shutdown and diagnostics (`server.js:46,86,104,113,141,162`) |

**What a browser actually receives.** A browser pointed at `http://127.0.0.1:3000/hello` on the same host performs no application rendering at all: the response carries `Content-Type: text/plain` with no `charset` parameter (`server.js:54`), so the browser applies its built-in plain-text viewer and displays the eleven bytes `Hello world`. There is no capability negotiation to influence that outcome — the code sends no `Vary`, does not read `Accept`, and sets no `Content-Encoding`, `Set-Cookie`, `Location`, `WWW-Authenticate` or `Access-Control-*` header (`server.js:54` is the only header-writing site).

**Two constraints a future UI would meet.** Both follow directly from the delivered code rather than from preference:

- **The route table is the only extension point.** Dispatch matches the method and the parsed pathname for exact equality against a frozen array (`server.js:9-11,66-68`), so a page or asset would have to be added as an entry in `ROUTES`. Any path not in the table, including `/` itself, is answered `404 Not Found` (`server.js:62-64,84`).
- **The response funnel has one content type.** `sendText` hardcodes `Content-Type: text/plain` and derives `Content-Length` from `Buffer.byteLength` (`server.js:49-56`), so serving HTML, JSON or an image would require parameterising that single function or adding a second write path — and serving a file at all would require a filesystem import the program does not have.


## 7.3 UI Use Cases

**No UI use case exists.** No page view, form submission, navigation path, dashboard, report, notification, settings screen or wizard is defined anywhere in the repository. The use cases the product actually supports are machine-to-machine requests and operator commands issued from a terminal; they are listed here because they are what a reader would otherwise expect the UI use cases to describe.

| ID | Use case | Actor | Delivered through | Evidence |
|---|---|---|---|---|
| UC-1 | Confirm the service is up and answering its one route | Developer, CI smoke check, any HTTP client | `curl -i http://localhost:3000/hello` → `200`, body `Hello world` | `README.md:61-67`; verified live |
| UC-2 | Confirm an unknown path is rejected | Same | `curl -i http://localhost:3000/invalid` → `404`, body `Not Found` | `README.md:69-75`; verified live |
| UC-3 | Confirm the method participates in matching | Same | `curl -i -X POST http://localhost:3000/hello` → `404`, body `Not Found` | `README.md:77-83`; verified live |
| UC-4 | Confirm the routing edge rules (query string ignored, trailing slash and case significant) | Same | `curl -i '…/hello?x=1'` → `200`; `…/hello/` and `…/Hello` → `404` | `README.md:85-91`; `server.js:66-77`; verified live for the query case |
| UC-5 | Watch what the server is doing | Operator at the terminal | One stdout line per handled request, written before the response | `README.md:113-131`; `server.js:45-47,71` |
| UC-6 | Run the server on a chosen port | Operator | `PORT=4000 node server.js` → `Server listening on port 4000` | `README.md:93-99,200-207`; `server.js:17-43` |
| UC-7 | Stop the server without cutting off in-flight work | Operator | CTRL+C, or `kill -INT <pid>` when backgrounded → one `Server shutting down` line, exit `0` | `README.md:173-198`; `server.js:134-156` |
| UC-8 | Diagnose a startup failure | Operator | One stderr line and exit `1` for a held port or a rejected `PORT` value | `README.md:101-111,216-222`; `server.js:107-115,161-165` |

**The product's primary human use case is reading the source.** `README.md:6` states the intent directly — "This project is a small Node.js HTTP server you can read from top to bottom in a few minutes. The whole application is `server.js`" — and `README.md:1-2` frames the repository as an integration test fixture ("test project for backprop integration"). Its audience is therefore an engineer reading one 177-line file or a harness exercising it over HTTP, not a person operating a screen.

**Consequences of the absence.** There is no session, no authentication prompt, no form validation, no client-side error display, no loading or empty state and no localisation surface to specify, because no presentation layer exists to host them. Where a UI would raise a message, the system writes a line to stdout or stderr: request feedback goes to stdout (`server.js:46`), failure detail goes to stderr while the client receives a detail-free body (`server.js:86,99`), and the client-visible text is limited to the three fixed strings `Hello world`, `Not Found` and `Internal Server Error`.


## 7.4 UI / Backend Interaction Boundaries

**No client/server UI boundary exists; the boundary is raw HTTP/1.1.** With no presentation layer, the only interaction boundary in the system is the socket between an HTTP client and `handleRequest` (`server.js:70-101`), plus the separate outbound boundary to the terminal. A browser is simply one more HTTP client here, distinguished only by rendering `text/plain` as preformatted text.

```mermaid
sequenceDiagram
    participant C as HTTP client (curl, browser, harness)
    participant N as Node http server 127.0.0.1:PORT
    participant H as handleRequest (server.js:70)
    participant F as sendText (server.js:49)
    participant T as stdout / stderr
    C->>N: request line, headers
    N->>H: req, res (parser-rejected requests never arrive)
    H->>T: ISO-8601 timestamp, METHOD, raw target
    H->>H: new URL(req.url, base) then matchRoute(METHOD, pathname)
    alt method and pathname match a frozen route
        H->>F: 200, "Hello world"
    else no route matches
        H->>F: 404, "Not Found"
    else target cannot be parsed as a URL
        H->>T: "Request handling failed: <message>"
        H->>F: 500, "Internal Server Error"
    end
    F-->>C: status, Content-Type text/plain, Content-Length, body
    N-->>C: Date, Connection, Keep-Alive (added by Node, not the application)
```

**Contracted request/response pairs.** Each row was exercised against a live process on Node.js v22.23.5 in this environment.

| Request | Status | `Content-Type` | `Content-Length` | Body |
|---|---|---|---|---|
| `GET /hello` | `200 OK` | `text/plain` | `11` | `Hello world` |
| `GET /hello?x=1` | `200 OK` | `text/plain` | `11` | `Hello world` (query string ignored in matching) |
| `GET /invalid`, `GET /hello/`, `GET /Hello` | `404 Not Found` | `text/plain` | `9` | `Not Found` |
| `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS` to `/hello` | `404 Not Found` | `text/plain` | `9` | `Not Found` |
| `HEAD /hello` | `404 Not Found` | `text/plain` | `9` | none transmitted (headers only) |
| Request target the URL parser rejects | `500 Internal Server Error` | `text/plain` | `21` | `Internal Server Error`, no detail |

**Header ownership.** The split is explicit and is the closest thing to a boundary contract the project documents: the application owns the status line, `Content-Type` and `Content-Length`; Node.js adds `Date`, `Connection` and `Keep-Alive`, which may differ between responses (`README.md:161`; the single application header site is `server.js:54`).

**Boundary rules the client must honour.**

| Rule | Behaviour | Evidence |
|---|---|---|
| Matching compares the method and the *parsed pathname* for exact equality | Query strings and absolute-form targets are normalised away; case and trailing slashes remain significant | `server.js:66-68,74-77`; `README.md:85-91` |
| Anything unmatched is a `404`, never a redirect, index page or directory listing | No fallback document, no `/` handler, no `favicon.ico` route exists | `server.js:9-11,84` |
| Requests Node's parser rejects never reach the application | Unrecognised method token, malformed request line or a header block over 16 KB answered by Node itself with `400` or `431`; no log line is written | `README.md:129` |
| Logging precedes the response | The stdout line is written before routing, so a handler exception cannot suppress it | `server.js:71` |
| Failure detail stays on the server | The client receives `Internal Server Error` with no message; the operator gets the message on stderr | `server.js:86,99`; `README.md:171` |
| One response per request, written once | The funnel returns early when the response has ended or headers were sent, so no double write is possible | `server.js:49-56` |

**What the boundary excludes.** The response path sets no `charset`, no `Vary`, no `Set-Cookie`, no `Location`, no `WWW-Authenticate` and no `Access-Control-*` header, and does not read `Accept` or `Accept-Encoding`; `server.js:54` is the only header-writing statement in the program. There is consequently no content negotiation, no compression, no redirect, no cookie or session exchange, no authentication challenge and no CORS preflight handling to document. Binding is fixed to loopback (`HOST = '127.0.0.1'`, `server.js:6,174`), so no remote browser can reach the service at all.

**The operator boundary.** The second outbound boundary is line-oriented: exactly six diagnostic families exist — three on stdout (startup, per request, shutdown) and three on stderr (invalid `PORT`, bind failure, handler exception) — catalogued verbatim in `README.md:163-171` and implemented at `server.js:46,104,141,86,113,162`. Exit status is the machine-readable verdict: `1` for a rejected `PORT` or a bind failure, `0` for a clean shutdown unless a failure was already recorded (`server.js:114,120-123,163`).


## 7.5 UI Schemas

**No UI schema exists.** There is no view model, component prop schema, form schema, client-side validation schema, route table for a single-page application, or design-token schema — and no API description file either: the repository tracks no OpenAPI, Swagger, JSON Schema or GraphQL document, and `server.js` contains no JSON serialisation.

| Schema class | Present | Evidence |
|---|---|---|
| View model / presentation model | No | Responses are string constants with no request-derived fields (`server.js:59,63,99`) |
| Form, input or validation schema | No | No form exists; the only input the system validates is the `PORT` environment variable (`server.js:17-43`) |
| Client-side routing schema | No | Routing is a frozen server-side array of two fields `{ method, path, handler }` (`server.js:9-11`) |
| API description (OpenAPI / Swagger / JSON Schema) | No | Not tracked; no such content referenced from `README.md` |
| Serialisation format beyond plain text | No | No `JSON.stringify` and no `Content-Type` other than `text/plain` (`server.js:54`) |

**The two schemas the system does publish**, both minimal and both part of the observable contract:

```text
HTTP response envelope (application-owned fields, server.js:54)
  status        integer   200 | 404 | 500
  Content-Type  string    "text/plain"   (fixed, no charset parameter)
  Content-Length integer  Buffer.byteLength(body)  -> 11 | 9 | 21
  body          bytes     "Hello world" | "Not Found" | "Internal Server Error"

Request log line (stdout, server.js:46)
  <ISO-8601 UTC timestamp with milliseconds> <SP> <METHOD> <SP> <target exactly as sent>
  example: 2026-11-24T13:44:44.893Z GET /hello
```

| Schema detail | Constraint | Evidence |
|---|---|---|
| Body strings are byte-fixed | `11` / `9` / `21` bytes, always plain ASCII; any copy change is a contract change | `server.js:54,59,63,99`; live responses |
| Status set is closed | Only `200`, `404` and `500` are produced; Node may additionally emit `400`/`431` before the handler runs | `server.js:59,63,99`; `README.md:129` |
| Log timestamp format | `new Date().toISOString()` — UTC, milliseconds, trailing `Z` | `server.js:46`; sample lines `README.md:124-126` |
| Log target fidelity | The raw `req.url` is logged, not the parsed pathname, so query strings survive verbatim | `server.js:46,76`; live line `2026-11-24T13:44:44.915Z GET /hello?x=1` |
| No request-derived content in the response | Nothing from the request reaches the body, so there is no injection or escaping surface | `server.js:58-64` |

Because the response envelope is the whole presentation schema, a future UI or client SDK would be written against these six rows; there is nothing else to model.


## 7.6 Screens Required

**Zero screens are required, and zero exist.** The system renders no document, so there is no screen inventory to enumerate — no landing page, no index, no dashboard, no error page, no settings screen and no help view. Every URL a person might try is answered with a plain-text body, including the conventional entry points:

| URL a user might try | What is served | Why |
|---|---|---|
| `/` | `404` / `text/plain` / `Not Found` | The route table has one entry, `GET /hello`; unmatched paths fall through to `handleNotFound` (`server.js:9-11,84`) |
| `/index.html`, `/favicon.ico`, any asset path | `404` / `text/plain` / `Not Found` | No static handler and no filesystem access exist (`server.js:1`) |
| `/hello` | `200` / `text/plain` / `Hello world` | The single contracted screen-less response (`server.js:58-60`) |

**Repository artefacts that are not screens.** Three binary artefacts sit beside the code and could be mistaken for UI references; none is linked from the code, the manifest or the documentation, so none is a screen definition, wireframe or style guide.

| Artefact | Nature | Status |
|---|---|---|
| `demo.jpg` | 3,840 × 2,160 JPEG, 2.1 MB — the only raster image in the repository | Unreferenced by any tracked file; not served by the application, which cannot read files |
| `100Pages.pdf` | 9.4 MB PDF | Unreferenced; no document endpoint exists |
| `sample.doc` | OLE compound (legacy Word) document | Unreferenced; no document endpoint exists |

**Verification precedent.** The project guide records the same conclusion for the delivered build: "**No user interface.** The product is a headless server, so there is no screen, browser console or performance audit to run" (`blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md:128`), and its "Runtime Validation & UI Verification" chapter closes with "**User interface:** none exists" (line 151). Its eight verified flows and two warnings are all HTTP, console and signal flows; no screen was exercised because none exists.


## 7.7 User Interactions

**No graphical interaction exists.** There is no pointer, gesture, focus, hover, drag, keyboard shortcut, tab order, modal, notification or in-place validation behaviour to specify. The complete interaction set is commands typed into a shell and keystrokes that control the process; each is reproduced below with the exact command and the observed result.

| Interaction | Command | What the user sees | Evidence |
|---|---|---|---|
| Start on the default port | `node server.js` or `npm start` | `Server listening on port 3000` on stdout; the process stays in the foreground | `README.md:34-53`; `server.js:103-105` |
| Start on a chosen port | `PORT=4000 node server.js` | `Server listening on port 4000` | `README.md:93-99,204-207` |
| Request the one route | `curl -i http://localhost:3000/hello` | `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Content-Length: 11`, blank line, `Hello world` | `README.md:61-67`; verified live |
| Request an unknown path | `curl -i http://localhost:3000/invalid` | `404 Not Found`, `Content-Length: 9`, `Not Found` | `README.md:69-75`; verified live |
| Use another method | `curl -i -X POST http://localhost:3000/hello` | `404 Not Found`, `Not Found` — method is part of the match | `README.md:77-83`; verified live |
| Probe the routing rules | `curl -i '…/hello?x=1'`, `…/hello/`, `…/Hello` | `200`; `404`; `404` — query ignored, slash and case significant | `README.md:85-91`; verified live for the query case |
| Watch traffic while requests run | read the server's terminal | One line per request: `2026-11-24T13:44:44.893Z GET /hello`, query string preserved | `README.md:113-131`; `server.js:45-47` |
| Provoke a startup failure | start a second instance on a held port | `Failed to start server: port 3000 is already in use (EADDRINUSE).` on stderr, exit `1` | `README.md:101-111`; `server.js:107-115` |
| Supply a bad port | `PORT=abc node server.js` | `Invalid PORT value "abc". PORT must be an integer between 1024 and 65535.` on stderr, exit `1` | `README.md:216-222`; `server.js:17-43,161-165` |
| Stop in the foreground | CTRL+C | `Server shutting down`, then exit `0` | `README.md:175-181`; `server.js:134-156` |
| Stop a background instance | `node server.js &` … `kill -INT "$SERVER_PID"` | Same single line and exit `0`; `pgrep -f "node server.js"` recovers a lost pid | `README.md:183-198` |

**Interaction model and feedback.** The loop a user works in is request → contract response → log line. Feedback is entirely textual and arrives in two places: the HTTP client shows the status, headers and body, and the server's terminal shows one line per handled request written before the response is produced (`server.js:71`). There is no progress indicator, spinner, toast or state transition to design, because no request has latency to conceal — the handlers are synchronous and perform no I/O (`server.js:58-64`).

**Interaction edge cases a user will meet.**

- A repeated CTRL+C during shutdown is absorbed by the `shuttingDown` latch, so no second line is printed and the server is not closed twice (`server.js:134-143`).
- A client that never completes a request head cannot hold the exit: anything still open about one second after shutdown begins is closed (`server.js:154-155,125-132`; `README.md:181`).
- Requests Node.js rejects while parsing — an unrecognised method token, a malformed request line, or headers over 16 KB — produce `400`/`431` from Node itself, never reach the handler, and add no log line (`README.md:129`).
- A request whose target cannot be parsed returns `500 Internal Server Error` with no detail, while the reason reaches the operator as a `Request handling failed:` stderr line — verified live with the request line `GET http:// HTTP/1.1`, which produced `Request handling failed: Invalid URL` (`server.js:85-100`; `README.md:159,171`).

**Accessibility surface.** The system presents nothing that requires an accessibility treatment of its own: responses are plain text rendered by the client's default text viewer, and operator output is line-oriented terminal text. No image, form control, colour-dependent state, animation or timed interaction exists, and the fixed body strings are ordinary ASCII sentences.


## 7.8 Visual Design Considerations

**No visual design system exists.** There is no colour palette, type scale, spacing grid, layout, iconography, illustration, logo, brand mark, responsive breakpoint, dark-mode variant or design-token file in the repository — and no stylesheet of any kind, so no visual property is authored anywhere in the project. Colour and type are supplied entirely by whatever the HTTP client or the terminal theme applies.

| Design dimension | Present | Evidence |
|---|---|---|
| Colour palette, contrast rules, theming | No | No stylesheet or token file is tracked; the server sends no styling directive |
| Typography scale, font assets | No | Only ASCII body strings; the display face is the client's default text or the terminal's monospace (`server.js:59,63,99`) |
| Layout, grid, spacing, responsiveness | No | No document structure exists to lay out |
| Iconography, imagery, logo, branding | No | The only image, `demo.jpg`, is referenced by nothing and cannot be served (`server.js:1`) |
| Motion, transitions, loading states | No | Handlers are synchronous and total; nothing has latency to animate (`server.js:58-64`) |

**The visual vocabulary that does exist is copy.** Because the rendered pixels are the client's defaults, the design decisions that remain in the project are textual, and each is a byte-level contract.

| Visible copy | Bytes | Where | Design intent |
|---|---|---|---|
| `Hello world` | 11 | `server.js:59` | The one success state: a fixed, human-readable sentence, capitalised as a sentence, no punctuation, no trailing newline |
| `Not Found` | 9 | `server.js:63` | Title-cased rejection that deliberately does not echo the requested path or method |
| `Internal Server Error` | 21 | `server.js:99` | Failure copy carrying no detail — the diagnostic text goes to stderr instead (`server.js:86`), so an operator learns the cause while a client learns nothing |
| `Server listening on port <PORT>` | variable | `server.js:104` | Startup line naming the bound port, so the operator can confirm the resolved configuration without inspecting the process |
| `<ISO-8601 UTC timestamp> <METHOD> <target>` | variable | `server.js:46` | Log line: fixed width up to the method, millisecond timing, and the target preserved verbatim — including its query string — for faithful reproduction of a request |

Three deliberate presentation choices are visible in that table and are worth treating as requirements rather than accidents: the 404 body never reflects input, the 500 body never carries a message, and the log line never normalises the target. A change to any of the three alters what a user or an operator sees, and a change to any body string alters `Content-Length` and therefore the contract in sub-section 7.5.

**Consequences for any future visual layer.** Adding one would require a route in the frozen `ROUTES` table, a parameterised `Content-Type` in the single response funnel, and a filesystem import the program does not have — the constraints recorded in sub-section 7.2. Until then, the closest the project comes to a visual identity is a monospace sentence on a default background.


## 7.9 References

- `server.js` — the entire application (177 lines); established the absence of any UI mechanism (`require('http')` as the only import, line 1), the fixed loopback bind (`HOST`, lines 6 and 174), the single-entry frozen `ROUTES` table (lines 9-11), the per-request log line (lines 45-47, 71), the single header-writing response funnel with hardcoded `Content-Type: text/plain` (lines 49-56), the three response bodies (lines 59, 63, 99), method-and-pathname matching (lines 66-68, 74-77), the failure path (lines 85-100), the startup line (lines 103-105), the `SIGINT` shutdown contract (lines 134-156) and exit-status ownership (lines 114, 120-123, 163)
- `README.md` — the operator and client contract: product boundary statement (line 16), one-file reading intent (line 6), start commands (lines 34-53), `curl` interaction set (lines 57-99), matching rules (lines 85-91), bind-failure case (lines 101-111), log and response examples (lines 113-131), Node-owned `400`/`431` rejections (line 129), the `500` no-detail rule (lines 159, 171), header ownership (line 161), the complete printable-line catalogue (lines 163-171), shutdown (lines 173-198) and `PORT` rules (lines 200-231)
- `package.json` — the seven-field manifest with no dependency block, a single `start` script and the `>=18.0.0` engine floor, establishing that no UI framework, bundler or build step exists
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — prior verification of the absence: "No user interface. The product is a headless server, so there is no screen, browser console or performance audit to run" (line 128) and "User interface: none exists. The deliverable is headless and returns `text/plain`" (line 151), plus chapter 4's eight verified HTTP/console/signal flows
- `demo.jpg` — the repository's only raster image (3,840 × 2,160 JPEG, 2.1 MB), referenced by no tracked file and unservable by the application; established that no screen capture or wireframe is wired into the product
- `100Pages.pdf` — 9.4 MB PDF, unreferenced by any tracked file; established as a non-UI artefact
- `sample.doc` — OLE compound document, unreferenced by any tracked file; established as a non-UI artefact
- `` (repository root) — the flat twelve-file index (`git ls-files`) that contains no `.html`, `.css` or client script, and the history (`git log --all --diff-filter=D`) that records no deleted UI file
- No web source was consulted: every statement in this section derives from the tracked files and from live requests issued against the server in this environment.


# 8. Infrastructure

## 8.1 Infrastructure Applicability Statement

**Detailed Infrastructure Architecture is not applicable for this system.**

The deployable unit is one operating-system process running a single 177-line CommonJS file. `server.js` requires only Node's built-in `http` module, binds one socket to the constant `127.0.0.1`, and answers exactly one route (`server.js:1-11,158-177`). `package.json` declares seven fields, one script (`start`) and no dependency block (`package.json:1-13`), so there is no package tree to install, no compiler, bundler or artifact repository in the path, and no service, queue, cache or database to provision. A repository-wide scan for `Dockerfile*`, `docker-compose*`, `*.tf`, `*.yaml`, `*.yml`, `Makefile`, `Procfile`, `*.service`, `.nvmrc` and `.gitignore`, plus a content sweep of every tracked code and configuration file for `docker`, `kubernetes`, `terraform`, `aws`, `gcp`, `azure`, `pm2`, `webpack`, `babel`, `jest` and `typescript`, returns no match. The only deployment-relevant artifacts in the tree are `server.js`, `package.json` and the operator documentation in `README.md`.

| Requested area | State in this repository | Evidence |
|---|---|---|
| Deployment environment assessment | Present but minimal: one host, one loopback socket, one `PORT` variable | `server.js:3-7,158-177`; `README.md:200-230` |
| Cloud services | Absent. No provider, SDK, managed service or billing surface | Zero cloud tokens in any tracked file; `package.json` has no dependencies |
| Containerization | Absent. No `Dockerfile`, `.dockerignore` or image build anywhere | Repository-wide `find` for image files returns nothing |
| Orchestration | Absent. No manifest, no replica concept, no supervisor unit | No YAML in the tree; one `listen()` call at module scope |
| CI/CD pipeline | Absent. No workflow directory, no runner configuration, no tags | No `.github`, no `*.yml`; `git tag -l` is empty |
| Infrastructure monitoring | Absent as a tier; satisfied by six console call sites and the exit status | `server.js:46,104,141,86,113,162`; `README.md:163-171` |

**What the infrastructure section therefore documents.** Three things, each grounded in a file the repository actually contains: the runtime environment the process needs (8.2), the delivery path from commit to running process (8.6), and the operational practices that replace monitoring, sizing and recovery automation (8.7 through 8.10). Where a requested capability has no counterpart at all — cloud services (8.3), containerization (8.4), orchestration (8.5), environment promotion — the section states the absence, gives the evidence, and names the specific repository constraint that would have to change before the capability could be added. The most consequential constraint is that the bind address is a module constant, `HOST = '127.0.0.1'` (`server.js:6`), so no image, manifest, load balancer or second host can reach an instance without a source change.

**What is genuinely infrastructural.** The delivered system does have a real infrastructure contract, narrow but complete, and the remainder of this section treats it as the subject:

| Element | Delivered contract | Evidence |
|---|---|---|
| Runtime | Node.js 18.0.0 or newer, CommonJS, no third-party packages | `package.json:9-11`; `README.md:18-30` |
| Network position | One TCP listener on `127.0.0.1:<PORT>`, plaintext HTTP/1.1, unreachable from other hosts | `server.js:6,174`; verified: a request to the host's non-loopback address was refused |
| Configuration | One environment variable, `PORT`, validated to the inclusive range 1024-65535 | `server.js:4-5,17-43,159` |
| Process lifecycle | `SIGINT`-driven graceful stop with a 1000 ms bound; exit status 0, 1 or 143 | `server.js:7,117-156,173` |
| Output | Line-oriented stdout for lifecycle, stderr for failures; no file, socket or agent | `server.js:46,104,141,86,113,162` |
| Distribution | Copy three files onto a host with a Node runtime; no install step | `README.md:30,34-44` |


## 8.2 Deployment Environment

The deployment environment is one host running one foreground Node.js process. Nothing in the repository distributes the runtime across machines, and nothing declares a host, a region or a provider: the environment is defined entirely by the code's five module constants, one environment variable and the Node version floor in `package.json:9-11`.

### 8.2.1 Target Environment Assessment

**Environment type.** The system executes in a single-host local context — a developer workstation, a QA machine or a CI runner — not in a cloud tenancy, an on-premises data centre, a hybrid estate or a multi-cloud topology.

| Dimension | Assessment | Evidence |
|---|---|---|
| Environment type | Single local host executing one foreground process; no cloud runtime, no virtual network, no managed platform | `server.js:6,174` binds loopback; zero cloud, IaC, container or orchestration tokens in any tracked file |
| Geographic distribution | None. No region, replica, DNS name, TLS endpoint or failover site; only processes on the same host can reach the listener | `server.js:6`; a request to the host's non-loopback IPv4 address was refused while `127.0.0.1:<PORT>` answered `200` |
| Multi-instance | Possible only as more processes on more loopback ports of the same host, each with its own `PORT`; a second bind of a held port exits 1 with `EADDRINUSE` | `server.js:6,107-115`; measured exit 1 and the `EADDRINUSE` line |
| Host OS | Any host with Node.js 18.0.0 or newer for the server itself; the documented background-stop recipes are Linux and macOS oriented | `package.json:9-11`; `README.md:183-198` |
| Privilege model | Unprivileged. Ports below 1024 are rejected before a socket exists, so the process never requests a privileged bind | `server.js:4-5,38-40`; `README.md:211` |

**Resource requirements.** Measured on this machine (Linux x86_64, Node.js v22.23.5) against `server.js`, with the acceptance figures the specification records elsewhere shown for comparison where they differ.

| Resource | Requirement | Basis |
|---|---|---|
| Compute | One OS process, one event-loop thread, no worker threads, cluster or child processes; per-request work is a URL parse, an array lookup and a string write | `server.js:70-101`; `NLWP` measured at 7 (JavaScript thread plus libuv pool) |
| Memory | 47,832 KB RSS at the first second of runtime, 50,216 KB after three requests, flat thereafter because no request-derived value is retained; the acceptance record in [5.4.5](#545-performance-requirements-and-service-levels) reports 11,916 KB cold start on its own host | Measured with `ps -o rss=`; `server.js:13-15` holds only the server handle, port and shutdown latch |
| Storage | 5,846 bytes of application files (`server.js` 5,247 B, `package.json` 352 B, `package-lock.json` 247 B) plus the Node runtime; the process writes no file | `wc -c`; `server.js` imports only `http`, never `fs` |
| Network | One loopback TCP port in 1024-65535; no outbound connection, DNS resolution, proxy, certificate store or public ingress in any code path | `server.js:6,17-43,174` |
| Ports | Exactly one per instance; the port is the only configurable network parameter | `server.js:167-168` |
| Disk I/O | None at runtime; the only output channel is the console, so a capture file is the sole optional disk consumer | `server.js:46,86,104,113,141,162` |

Sizing guidance follows from those figures: reserve one process slot per instance, 128 MB of memory per instance to cover runtime overhead with headroom over the measured 50 MB, no dedicated data volume, and one free loopback port per instance. The repository checkout itself is roughly 12 MB excluding `.git`, of which about 11.6 MB is inert binary assets (`100Pages.pdf` 9.4 MB, `demo.jpg` 2.1 MB, `sample.doc` 98 KB) unrelated to the server; only the 5.8 KB of application files need to accompany a deployment.

**Compliance and regulatory requirements.** None apply, and the determination rests on what the process touches rather than on an assertion: it reads one environment variable, keeps no durable state, makes no outbound call, holds no credential or identity concept, and returns two fixed ASCII strings.

| Regulatory dimension | Position | Evidence |
|---|---|---|
| Personal data processed | None stored or transmitted. The only inputs are `PORT` and per-request method and target, used transiently | `server.js:46,71,76-77,159` |
| Data residency and sovereignty | Not applicable — no data leaves the host, and no cloud region exists to choose | Zero outbound network calls in `server.js` |
| Audit retention obligation | None contracted; the console record is operational convenience, not an audit log, and carries no client identity | `server.js:46` records timestamp, method and target only |
| Payment, health or identity scope | Out of scope — no authentication, no session, no protected data class is handled | No `auth`, `token`, `cookie` or session code in the tree |
| Residual privacy exposure | The request line logs the client-supplied target verbatim and unescaped, so a local client controls part of the log content | `server.js:23-26,46`; escaping applies only to the rejected `PORT` value |

### 8.2.2 Environment Management

**Infrastructure as Code.** No declarative infrastructure exists at any layer. The environment is defined implicitly by the tracked source: five module constants (`DEFAULT_PORT` 3000, `MIN_PORT` 1024, `MAX_PORT` 65535, `HOST` `127.0.0.1`, `SHUTDOWN_GRACE_MS` 1000 — `server.js:3-7`), the frozen route table (`server.js:9-11`) and the `PORT` variable read at startup (`server.js:159`).

| IaC concern | State | Evidence |
|---|---|---|
| Declarative provisioning (Terraform, CloudFormation, Pulumi, Ansible) | Absent — no `*.tf`, `*.tfvars`, template or playbook in the tree | Repository-wide file scan |
| Host image, VM template or bootstrap script | Absent — setup is "copy the files" | `README.md:30` |
| Container or compose definitions | Absent | No `Dockerfile`, `.dockerignore` or compose file |
| Service supervisor unit (systemd, launchd, `Procfile`) | Absent — the process is started by hand or by the launching shell | No such file anywhere in the tree |
| Environment parity guarantee | The three application files plus the Node runtime version; nothing else participates | `package.json:1-13`; `README.md:18-30` |
| Reproducible install | `npm ci` succeeds as a no-op because there are zero dependencies; it creates no `node_modules` | Verified in a clean directory: exit 0, "audited 1 package" |

**Configuration management strategy.** Configuration is one validated environment variable plus compile-time constants; there is no configuration file, no `.env`, no command-line flag and no secret store.

| Configuration input | Mechanism | Validation and failure behaviour |
|---|---|---|
| `PORT` | `process.env.PORT`, read once in `start()` | Trimmed, digits-only, integer, inclusive 1024-65535; an empty value is rejected rather than defaulted; failure prints one stderr line and exits 1 before any socket is created (`server.js:17-43,159-165`) |
| Bind address | Module constant `HOST = '127.0.0.1'` | Not configurable without a source change (`server.js:6`) |
| Shutdown grace window | Module constant `SHUTDOWN_GRACE_MS = 1000` | Not configurable (`server.js:7,154-155`) |
| Route table | Frozen `ROUTES` array with one entry | Not configurable; every other path is a contract `404` (`server.js:9-11,84`) |
| Secrets, feature flags, TLS material, connection strings | None exist | No `dotenv` dependency, no `process.argv` read, no credential in any tracked file |

The consequence runs both ways: configuration drift between environments is impossible because there is almost no configuration, and per-environment differentiation is limited to which port each process binds.

**Environment promotion strategy.** There is no dev, staging or production tier, and no mechanism that promotes a change between them. The repository has one local branch (`main`), one `origin` remote, no tags, and 11 commits; its remote branches include `12-june`, `15-june`, `QA-16-july-branch` and six `blitzy-*` branches, but these are branch names only — nothing in the tree maps a branch to an environment, gates a merge on a check, or triggers a deployment on merge.

| Promotion stage | Mechanism today | Automation |
|---|---|---|
| Build | None — the committed `server.js` is what runs | No build step exists |
| Test gate | Manual execution of the `README.md:57-111` command set | None automated |
| Staging | Does not exist; a second local instance on another `PORT` is the nearest equivalent | None |
| Production | Does not exist; a long-running local process is the nearest equivalent | None |
| Promotion action | Merge to `main`, then copy the files and restart the process | Manual, per [8.6.2](#862-deployment-pipeline) |

**Backup and disaster recovery.** There is nothing to restore and nothing to fail over. The process holds no state beyond the server handle, the resolved port and a shutdown latch (`server.js:13-15`), so recovery is a process start and the recovery point objective is not applicable.

| Concern | Position | Basis |
|---|---|---|
| Durable state to back up | None — no database, file, cache or session | `server.js` imports only `http`; [3.5](#35-databases--storage) |
| Recovery time objective | One process start; the startup line appeared within about a second in this environment | `server.js:103-105,158-177` |
| Recovery point objective | Not applicable — no state is lost or restored | `server.js:13-15` |
| Source-of-truth backup | Git history on the `origin` GitHub remote; 11 commits, no tags, no release artifact to recover | `git remote -v`, `git log` |
| Configuration recovery | Documented in `README.md:200-230`; no secret material to escrow | `server.js:159` |
| Operational record durability | The console capture only; the process writes no file, and the repository has no `.gitignore`, so any capture written into the working tree must be kept out of commits by hand | `README.md:163-171`; absence of `.gitignore` verified |


## 8.3 Cloud Services

**The system does not use cloud services, and no cloud service could be added without changing the code.** `package.json` declares no dependency block, so no provider SDK, managed-service client or agent is present even in principle (`package.json:1-13`); a case-insensitive sweep of every tracked file for `aws`, `gcp`, `azure`, `s3`, `lambda`, `dynamodb`, `sns`, `sqs`, `cloud` and `serverless` returns no match. The listener is fixed to loopback (`server.js:6,174`), so no managed load balancer, CDN, ingress controller or API gateway could front it without a source change, and no code path makes an outbound request, so no managed data store, queue or identity provider participates at runtime.

| Cloud capability | State | Evidence |
|---|---|---|
| Compute (VM, container service, serverless) | None. The process runs on a host chosen and administered outside the repository | No IaC, no provider descriptor, no runtime metadata lookup in `server.js` |
| Managed ingress, load balancing, CDN, DNS, TLS termination | None, and not reachable as configured: the bind address is a constant loopback address | `server.js:6,174`; a non-loopback request was refused |
| Managed database, cache, object storage, queue | None. The process persists nothing and calls nothing | One `require`, of `http` (`server.js:1`) |
| Secrets manager or identity provider | None. The only configuration input is a numeric `PORT` | `server.js:159` |
| Observability or APM SaaS | None. Telemetry is console lines plus exit status | `server.js:46,104,141,86,113,162` |
| Hosted CI service | None configured; no `.github` directory or any other runner configuration exists | Repository-wide file scan |
| Source hosting (development-time only) | Present: the `origin` remote is `https://github.com/Sandeep01Kumar/09-dec-Existing-product-repo-01.git` | `git remote -v` |

**Why the absence is a consequence of the design, not an unfinished area.**

| Design property | Cloud capability it removes the need for |
|---|---|
| Zero dependencies and a single runtime module (`server.js:1`; `package.json:1-13`) | No registry, no external artifact service, no managed build service |
| Loopback-only listener and plaintext HTTP/1.1 (`server.js:6,174`) | No load balancer, TLS termination, DNS, certificate management or WAF |
| No durable state and no outbound call (`server.js:13-15`) | No managed database, cache, object store, queue or backup service |
| Fixed route table with two constant ASCII bodies (`server.js:9-11,58-64`) | No CDN, autoscaler, traffic-shaping service or per-tenant isolation |
| Console-only telemetry (`server.js:46,86,104,113,141,162`) | No log-shipping, metrics, tracing or alerting service |
| One developer-scale process with a single `PORT` input (`server.js:159`) | No orchestration, service mesh, secrets manager or configuration service |

**What a cloud deployment would require.** The gaps are structural, not configuration: a replaceable bind address (today a module constant, so `server.js:6` must change or a same-host reverse proxy must forward to loopback), TLS termination, an authentication and rate-limiting layer, a health or readiness route (every path except `/hello` is a contract `404`, `server.js:84`), a supervisor with a `SIGTERM` path (`SIGINT` is the only signal handled, `server.js:173`), and a packaging and registry workflow (8.4). [1.3.2](#132-out-of-scope) classifies all of them as out of scope, and the specification's conclusion is that a network-facing deployment is a new design exercise rather than a configuration change. Until then the only cloud-shaped cost the project carries is the GitHub repository that holds its source.


## 8.4 Containerization

**The system is not containerized, and the repository contains no container artifact.** There is no `Dockerfile`, no `.dockerignore`, no compose file, no image reference in any tracked file, and no registry or packaging metadata in the manifest — `package.json` declares no `files`, `bin`, `private` or `publishConfig` field, so nothing is even packaged for distribution beyond copying files (`package.json:1-13`; `README.md:30`). Packaging is not needed for the delivered use: the application is one CommonJS file with zero dependencies, so there is no install step, no native module and no build stage for an image to capture.

| Containerization area | State | Evidence |
|---|---|---|
| Container platform and image build | Absent — nothing builds an image | No `Dockerfile`/`.dockerignore` anywhere in the tree |
| Base image strategy | Not defined — the only declared runtime requirement is `engines.node >= 18.0.0` | `package.json:9-11` |
| Image versioning | Not defined — no tags exist in the repository, and `package.json` version stays `1.0.0` | `git tag -l` empty; `package.json:3` |
| Build optimization | Not applicable — there is nothing to cache, compile or prune | `server.js` is executed directly; `npm ci` installs nothing |
| Image security scanning | None configured — no scanner, SBOM step or policy file | No CI configuration at all (8.6) |

**Three properties of the code, not of the repository, would obstruct a naive image build.**

| Obstruction | Effect inside a container | Remedy that would be required |
|---|---|---|
| Bind address is the constant `127.0.0.1` (`server.js:6`) | A published port would not reach the process; the listener is reachable only from inside the container's network namespace | Change `HOST` to `0.0.0.0` (a source change), or run a same-container reverse proxy that connects to loopback |
| Only `SIGINT` is trapped (`server.js:173`) | Container runtimes stop a container with `SIGTERM` by default, which terminates the process with exit 143 and no `Server shutting down` line, skipping the graceful path | Set the image stop signal to `SIGINT`, or register `SIGTERM` alongside it |
| No health or readiness endpoint (`server.js:84`) | Every path other than `/hello` returns the contract `404`, so a probe cannot distinguish healthy from unhealthy | Use `GET /hello` expecting `200` with an 11-byte body as the functional probe, or add a route |

**Minimal containerization outline, if one is ever required.** This is guidance derived from the code's contract, not a description of repository content: a single-stage image from an official Node base image at or above 18.0.0 (`node:18-alpine` satisfies the declared floor; pin a digest or an explicit minor tag because nothing in the repository pins one), `COPY` of `server.js` and `package.json` — `package-lock.json` adds nothing since it locks zero packages — `ENV PORT=3000`, `EXPOSE 3000`, `STOPSIGNAL SIGINT`, and `CMD ["node", "server.js"]`. Image versioning would have to come from the git commit SHA, since the repository carries no tags and the manifest version is static; vulnerability scanning would have to be introduced from outside, since the only packages in the image are the base image's own. Sizing inside the image is the same as on a host: one process, no data volume, roughly 50 MB RSS observed on Node v22 in this environment.


## 8.5 Orchestration

**Orchestration is not applicable: the system runs as a single manually started process with no replica, scheduler or service-discovery concept.** The repository contains no Kubernetes, Helm, Nomad, Swarm or ECS artifact — there is no YAML file of any kind in the tree — and the code issues exactly one `listen()` call at module scope, so one process serves one loopback port for its whole lifetime (`server.js:168-174`). The nearest equivalent of a scheduler is the operator's shell: start the process, poll stdout for `Server listening on port <PORT>`, stop it with `SIGINT` (`README.md:173-198`).

| Orchestration area | State | Evidence |
|---|---|---|
| Platform selection | None. No cluster, manifest or scheduler configuration exists | No YAML, Helm chart or ECS task definition in the tree |
| Cluster architecture | Not applicable. One process on one host; no node pool, namespace, control plane or ingress controller | `server.js:6,174` binds loopback; no service discovery client |
| Service deployment strategy | Manual start and manual stop; no rolling, blue-green or canary mechanism | `README.md:34-44,173-198` |
| Auto-scaling | Absent. Concurrency is bounded by one event-loop thread and there is no metric, probe or queue a scaler could read | `server.js:70-101` is synchronous and instrument-free |
| Resource allocation policies | Absent. No request/limit declaration exists; the process sets none of its own limits | No manifest; `server.js` reads no resource-related variable |
| Health and lifecycle integration | Absent. No readiness or liveness endpoint, and only `SIGINT` triggers the graceful path, whereas orchestrators send `SIGTERM` | `server.js:84,173` |

**What an orchestrator would break or need.** Four requirements are unmet by the code as written, and each is a source change rather than a manifest change:

| Requirement | Current behaviour | Consequence under an orchestrator |
|---|---|---|
| Reachable pod/host address | Listener bound to `127.0.0.1` (`server.js:6`) | Probes, service VIPs and ingress cannot reach the container |
| Probe endpoint | Every path except `/hello` is a contract `404` (`server.js:84`) | Liveness and readiness probes fail unless configured against `/hello` with a `200`/11-byte assertion |
| Graceful termination | `SIGTERM` is untrapped, so it terminates with exit 143 and no shutdown line; `SIGINT` performs the bounded graceful stop | Rolling restarts truncate in-flight requests instead of draining them within the 1000 ms window (`server.js:7,117-156`) |
| Replica coordination | Nothing coordinates instances; each needs its own `PORT`, and a second bind of a held port exits 1 | Horizontal scaling is limited to distinct ports on one host with callers that already know each port |

Scaling the system today is a manual operator action rather than an orchestrated one: another process on another port, on the same host, for a locally connected client. That ceiling is a property of the loopback bind and the single-threaded, stateless design, and [1.3.2](#132-out-of-scope) records horizontal scaling, high availability and zero-downtime deployment as out of scope.


## 8.6 CI/CD Pipeline

No pipeline exists in either direction. The repository holds no `.github` directory, no `*.yml`/`*.yaml` workflow file, no runner configuration and no release tags, and `package.json` declares one script, `start`, with no `test`, `lint`, `build` or `prepublish` entry (`package.json:5-8`; `git tag -l` empty). Delivery today is the workflow Git itself provides: change, commit, merge a pull request, then copy the files to a host and start the process. The four GitHub Actions-style references below to a "pipeline" therefore describe what would have to be built, and each is labelled as such.

### 8.6.1 Build Pipeline

There is no build. The file committed to Git is the file the runtime executes, so the pipeline's only legitimate output is the source itself.

| Build concern | State | Evidence |
|---|---|---|
| Source control and triggers | Git on `main` with one `origin` remote (GitHub); merges arrive through pull requests (`1b53a21 Merge pull request #5`). No push, pull-request, tag or schedule trigger exists because no workflow file exists | `git log`, `git remote -v`, `git tag -l` |
| Build environment | Node.js 18.0.0 or newer is the only requirement; no compiler, native toolchain, container runtime or build cache is needed | `package.json:9-11`; `server.js:1` requires only `http` |
| Dependency management | None. Zero packages, so `npm ci` succeeds as a no-op and creates no `node_modules` — verified in a clean directory (exit 0, "audited 1 package") | `package.json:1-13`; `package-lock.json:1-12` |
| Lockfile condition | The tracked lockfile names `hello_world` while the manifest names `nodejs-tutorial-hello-world`, and locks zero packages. The record on whether this breaks `npm ci` is split: [3.6.4](#364-containerization-infrastructure-as-code-and-cicd) notes the project guide reports a failure while a run on npm 11.21.3 exited 0, and the clean-directory run behind this section also exited 0 | `package-lock.json:2,8`; `package.json:2` |
| Artifact generation and storage | None. No build output, no package tarball, no image, no release asset; distribution is copying `server.js` and `package.json` onto a host | `README.md:30`; no `files`/`bin` field in `package.json` |
| Quality gates | None automated. Two gates are available and cheap: `node --check server.js` (verified passing) for syntax, and the documented request set in `README.md:57-111` for behaviour | `node --check` run; `README.md:57-111` |

**Recommended minimal pipeline, not present in the repository.** Because the application is dependency-free and instrument-free, a useful pipeline fits in five stages and needs no cache, artifact store or container build:

| Stage | Action | Pass condition |
|---|---|---|
| Static check | `node --check server.js` on Node 18 and Node 22 | Exit 0 |
| Unit-level check | None exists by design; the substitute is starting the process with a fixed `PORT` in the job | Startup line appears within a few seconds |
| Contract check | `curl -s -o /dev/null -w '%{http_code} %{size_download}'` against `/hello` and `/invalid` | `200 11` and `404 9` |
| Failure-path check | Start with `PORT=abc`, then bind a held port twice | Exit status 1 and one stderr line for each |
| Lifecycle check | Send `SIGINT` and wait | `Server shutting down` printed, exit status 0 |

### 8.6.2 Deployment Pipeline

Deployment is a manual stop-and-replace of files on one host, followed by a manual contract check. No strategy beyond replacement is possible: there is no second port to run two versions side by side under a common caller, no health endpoint for a rolling gate, and no proxy to drain traffic from.

| Deployment concern | State | Evidence |
|---|---|---|
| Deployment strategy | Stop-and-replace: stop the process, copy the files, start it again. Blue-green, canary and rolling are not available — one loopback port per instance and no health surface | `server.js:6,84,174`; `README.md:34-44` |
| Environment promotion workflow | Absent — no dev, staging or production tier, no gated merge, and no branch mapped to an environment | 8.2.2; remote branches are `main`, `12-june`, `15-june`, `QA-16-july-branch` and six `blitzy-*` branches with no deployment wiring |
| Rollback procedure | Restore the previous `server.js` from Git (`git checkout <commit> -- server.js`) and restart. Rollback time is one process start because there is no artifact, migration or state to revert | No tags and no release artifacts to promote; `server.js:13-15` holds no state |
| Post-deployment validation | Poll the capture for `Server listening on port <PORT>`, then `GET /hello` expecting `200` with 11 bytes, an unknown path expecting `404` with 9 bytes, and `SIGINT` expecting exit 0 with an empty stderr on a healthy run | `server.js:103-105`; `README.md:133-171` |
| Release management | Commit history on `main`; no tags, no changelog file, and `package.json` version fixed at `1.0.0`, so a deployed revision is identified only by commit SHA | `git tag -l`; `package.json:3` |
| Automated trigger on merge | None | No workflow file exists |

The deployment workflow as it actually operates, and as it would operate with an added pipeline, is rendered as Figure 8.8-2 in [8.8](#88-required-diagrams).


## 8.7 Infrastructure Monitoring

No infrastructure monitoring tier exists. The process emits six call sites of telemetry — three `console.log` for lifecycle (`server.js:46,104,141`) and three `console.error` for failures (`server.js:86,113,162`) — plus its exit status, and it holds no health endpoint, metric, gauge or trace. [6.5](#65-monitoring-and-observability) establishes the application-level detail and the seven line families; this sub-section records the infrastructure-facing position: what an operator can observe about the process and its host, what it costs to observe, and what remains unobservable.

| Monitoring area | Infrastructure reality | Operator substitute |
|---|---|---|
| Resource monitoring (CPU, memory, threads, connections) | The application measures nothing about itself and sets no `maxConnections` cap; nothing samples the host | Inspect from outside the process: `ps -o rss,%cpu,nlwp -p <pid>`, which returned 47,832 KB RSS and 7 threads at startup and 50,216 KB after three requests in this environment |
| Performance metrics collection | No counter, timer or histogram; no route, exporter or scrape endpoint; the log line carries no status code and no duration | Measure per request with `curl -w '%{time_total}'`, bursts with `xargs -P`, and read the baselines the specification records in [5.4.5](#545-performance-requirements-and-service-levels) |
| Cost monitoring and optimization | No metered service, no cloud billing surface and no per-request cost; the only recurring cost is the host the operator already owns and the GitHub repository that holds the source | Nothing to meter. Cost optimization is inherent: zero dependencies, a 5.8 KB footprint, no data volume and no egress |
| Security monitoring | No audit log, no authentication events, no WAF or IDS integration; the listener is loopback-only and requests carry no identity | Treat any stderr output as a finding; use exit status as the machine-readable signal; inspect the request lines for unexpected targets. The known gap is that the logged target is client-controlled and unescaped (`server.js:46`), while only the rejected `PORT` value is escaped (`server.js:23-26`) |
| Compliance auditing | No audit trail, no immutable log, no retention policy and no access log of who connected; the repository has no `.gitignore`, so captured output must be kept out of commits by hand | Git history is the change audit; a redirect of both streams at launch is the only operational record, and it is as durable as the host makes it |

**Readiness and liveness, infrastructure-side.** There is no probe to configure, in either direction: every path other than `/hello` answers the contract `404` (`server.js:84`), so an infrastructure health check must assert `200` with an 11-byte body on `/hello` rather than a status code alone. Readiness is the startup line, written from the `listen` callback only after a successful bind (`server.js:103-105`); liveness is process presence plus recent request lines. Any supervision external to the shell must therefore watch stdout or the socket, because nothing is emitted periodically.

| Signal to watch | What it proves | Where it comes from |
|---|---|---|
| `Server listening on port <PORT>` | `PORT` was valid and the socket bound | `server.js:103-105` |
| Absence of the startup line plus exit status 1 | Configuration rejection or bind collision, with the reason on stderr | `server.js:107-115,159-165` |
| One `<ISO-8601> <METHOD> <target>` line per request | The handler is receiving and answering traffic | `server.js:45-47,71` |
| `Request handling failed: <message>` | A client received `500`; the process continued serving | `server.js:85-100` |
| Exit status 0 after `SIGINT` | The bounded graceful stop completed | `server.js:117-156` |
| Exit status 143 with no shutdown line | The process was stopped with an untrapped signal | `server.js:173`; measured with `SIGTERM` |

**Thresholds and alerting.** None are implemented — nothing evaluates a condition — and [6.5.2.4](#6524-alert-management) holds the operator threshold matrix for the conditions the process can actually produce (missing startup line, non-zero exit, unexpected stderr, handler failures, silent traffic, capture growth). At the infrastructure level the only two hard limits the code enforces are the `PORT` range 1024-65535 (`server.js:4-5,38-40`) and the 1000 ms shutdown grace window (`server.js:7,154-155`); everything else that would be a limit — memory, connections, requests per second — is whatever the host and Node's defaults impose.

**Capture requirement.** The single realistic infrastructure obligation is to redirect both streams to a durable location at launch, because an unredirected console is the only copy and the process writes no file. Combined capture (`> server.log 2>&1`) gives one ordered timeline; separate streams preserve the ability to assert that a healthy run wrote nothing to stderr. Rotation is entirely the host's responsibility, since one line is written per handled request and nothing bounds the file's growth.


## 8.8 Required Diagrams

Each of the four required diagrams is rendered against what the repository delivers: one process on one host, a loopback listener, a console and an exit status, with the absent tiers drawn as unreachable groups. The dashed edges state what a capability would need, not what exists.

| Required diagram | Figure | What it renders | Primary sections supported |
|---|---|---|---|
| Infrastructure architecture | Figure 8.8-1 | The host, the single process and its four internal parts, the console, the operator, and the absent cloud, image, orchestrator, pipeline, data-store and monitoring tiers | 8.1, 8.2, 8.3 |
| Deployment workflow | Figure 8.8-2 | The manual path from edit to a validated running process, including both start-failure branches, rollback and the absence of any artifact | 8.6.2, 8.10 |
| Environment promotion flow | Figure 8.8-3 | That only one environment exists, and the gates and tiers a promotion flow would require | 8.2.2, 8.6 |
| Network architecture | Figure 8.8-4 | A loopback-only listener: the reachable local path, the refused external path, and the absent load balancer, DNS, TLS and egress | 8.2.1, 8.5 |

### Figure 8.8-1 Infrastructure architecture

```mermaid
flowchart TB
    Operator["Operator shell<br/>starts process, sends SIGINT"]
    Client["Local HTTP client<br/>curl or any HTTP/1.1 client"]
    Capture["Console capture<br/>only if redirected at launch"]

    subgraph Host["Single host - developer, QA or CI machine"]
        subgraph Proc["node server.js - one OS process, one event-loop thread"]
            Config["resolvePort<br/>PORT 1024-65535, default 3000"]
            Listener["HTTP listener<br/>127.0.0.1:PORT"]
            Router["handleRequest<br/>GET /hello, catch-all 404, 500 on throw"]
            Console["stdout and stderr<br/>six print sites, seven line families"]
        end
    end

    subgraph Absent["Not present in the repository - no edge reaches these"]
        Cloud["Cloud platform and IaC"]
        Image["Container image and registry"]
        Orchestrator["Orchestrator and autoscaler"]
        Pipeline["CI/CD workflow"]
        Store["Database, cache or object storage"]
        Monitor["Metrics, tracing and alerting tier"]
        Supervisor["Service supervisor unit"]
    end

    Config -->|"resolved port or exit 1"| Listener
    Listener --> Router
    Client -->|"HTTP/1.1 on 127.0.0.1"| Router
    Router -->|"200, 404 or 500"| Client
    Router -->|"request, failure and startup lines"| Console
    Console --> Capture
    Console --> Operator
    Operator -->|"SIGINT, bounded by 1000 ms grace"| Listener
    Image -.->|"would need a Dockerfile and registry"| Proc
    Cloud -.->|"would need a provider and declarative infrastructure"| Host
    Orchestrator -.->|"would need a manifest and a probe route"| Router
    Pipeline -.->|"would need a workflow file"| Host
    Store -.->|"would need persistence code, which does not exist"| Router
    Monitor -.->|"would need an instrument and an exporter"| Console
    Supervisor -.->|"would need a unit file and SIGTERM handling"| Proc
```

### Figure 8.8-2 Deployment workflow

```mermaid
flowchart TD
    Edit["Edit server.js, package.json or README.md"] --> Commit["Commit on a branch"]
    Commit --> PR["Open pull request"]
    PR --> Review{"Manual review<br/>no automated check runs"}
    Review -->|"changes requested"| Edit
    Review -->|"approved"| Merge["Merge to main<br/>history shows PR merges"]
    Merge --> Static["Manual static gate<br/>node --check server.js"]
    Static --> Copy["Copy server.js and package.json<br/>to the target host"]
    Copy --> Start["Start process<br/>node server.js or npm start"]
    Start --> Ready{"Startup line printed?"}
    Ready -->|"no"| Fail["One stderr line<br/>invalid PORT or bind failure<br/>exit status 1"]
    Fail --> Fix["Correct PORT or free the port"]
    Fix --> Start
    Ready -->|"yes"| Validate["Validate contract<br/>/hello 200 with 11 bytes<br/>/invalid 404 with 9 bytes"]
    Validate --> Held{"Contract held?"}
    Held -->|"no"| Rollback["Rollback: restore previous commit<br/>and restart; no artifact to promote"]
    Rollback --> Start
    Held -->|"yes"| Done["Release complete<br/>identified by commit SHA, no tag"]
    Done --> Stop["Stop with SIGINT<br/>exit status 0"]
```

### Figure 8.8-3 Environment promotion flow

```mermaid
flowchart LR
    subgraph Existing["The only environment that exists today"]
        Main["main branch<br/>11 commits, no tags"]
        Host["Single host<br/>files copied, PORT set, process started"]
    end

    subgraph AbsentTiers["Absent - no gate, no tier, no automation"]
        Gate["Automated quality gate"]
        DevTier["Development tier"]
        StageTier["Staging tier"]
        ProdTier["Production tier"]
        DeployJob["Deployment job and rollback automation"]
    end

    Main -->|"manual merge, no trigger fires"| Host
    Main -.->|"would need a workflow file"| Gate
    Gate -.->|"would need a separate host or namespace"| DevTier
    DevTier -.->|"would need an automated promotion step"| StageTier
    StageTier -.->|"would need approval and a deploy job"| ProdTier
    ProdTier -.->|"would need an artifact to promote"| DeployJob
```

### Figure 8.8-4 Network architecture

```mermaid
flowchart LR
    subgraph Loopback["Loopback interface 127.0.0.1 - the only reachable path"]
        LocalClient["Local client process<br/>curl, integration harness"]
        App["node server.js listener<br/>plaintext HTTP/1.1 on PORT"]
    end

    Remote["Any other host, or this host's own external address"]

    subgraph NotConfigured["Not configured anywhere in the repository"]
        LB["Load balancer or reverse proxy"]
        Name["DNS name"]
        TLS["TLS certificate and termination"]
        Egress["Outbound egress and firewall rules"]
    end

    LocalClient -->|"request on 127.0.0.1:PORT"| App
    App -->|"response, application keep-alive"| LocalClient
    Remote -->|"connection refused; measured"| App
    LB -.->|"cannot reach a loopback bind"| App
    Name -.->|"no listener would answer"| Remote
    TLS -.->|"no https or tls code path"| App
    Egress -.->|"no outbound call exists"| App
```

The network diagram is applicable only in this narrow sense: the system has a network position, but it is a loopback socket with no ingress path, no egress path and no name. The only network facts the code establishes are the bind address (`server.js:6`), the accepted port range (`server.js:4-5,38-40`) and the plaintext HTTP/1.1 protocol Node's `http` module speaks.


## 8.9 Resource Sizing, Cost, and External Dependencies

The system's sizing is fixed by its architecture rather than by projected load: one process, one event-loop thread, no data volume, no egress, and handlers that do a URL parse and a string write. The figures below are the guidelines an operator needs, followed by what hosting would cost and every external dependency the runtime and the documented workflow rely on.

**Resource sizing guidelines.**

| Scale scenario | Instances | Recommended allocation per instance | Basis |
|---|---|---|---|
| Tutorial use, single operator, manual testing | 1 | 1 vCPU, 128 MB memory, no data volume, 1 loopback port | Measured 47,832-50,216 KB RSS on Node v22.23.5; the acceptance host recorded 11,916 KB ([5.4.5](#545-performance-requirements-and-service-levels)) |
| Local integration target driven by a harness | 1 | 1 vCPU, 256 MB memory, ~1 MB capture space per 10,000 requests | One stdout line per handled request; median latency 0.000472 s and 100 of 100 parallel requests served per [5.4.5](#545-performance-requirements-and-service-levels) |
| Several independent targets on one host | 2 or more | One loopback port per instance, same per-instance memory | `PORT` is the only per-instance parameter; a second bind of a held port exits 1 (`server.js:107-115`) |
| Network-facing or multi-tenant use | Not supported | Not applicable | Loopback bind (`server.js:6`) and no authentication ([1.3.2](#132-out-of-scope)) |

**Infrastructure cost estimates.** The delivered system incurs no infrastructure cost: it runs on a host the operator already has, writes no storage, makes no outbound call and publishes no artifact. The table prices the smallest always-on host for each common option, so a stakeholder can see what hosting would add if the listener were ever made reachable; prices are list prices read from the vendor pages cited in [8.11](#811-references), excluding tax and any usage beyond the listed allowance.

| Hosting option | List price | What the price covers | Note |
|---|---|---|---|
| Current model: local workstation | $0 incremental | Host already owned; no metered resource exists | Nothing in the repository provisions or bills anything |
| AWS Lightsail, smallest Linux bundle | $5.00/month | 512 MB RAM, 2 vCPU, 20 GB SSD, 1 TB transfer, public IPv4 | The IPv6-only variant of the same bundle is $3.50/month; the 1 GB bundle is $7.00/month |
| DigitalOcean basic Droplet | $4.00-$6.00/month | 512 MiB or 1 GiB RAM, 1 vCPU, 10-25 GiB SSD, 500-1,000 GiB transfer, IPv4 included | Billed per second, capped at 672 hours per month |
| Fly.io shared-cpu-1x, 256 MB | ≈$2.19 per 30 days of continuous runtime | Shared vCPU Machine, root filesystem billed separately when stopped | Dedicated IPv4 adds $2.00/month; egress from $0.02/GB |
| Hetzner Cloud CX23 | €5.99/month excluding VAT (≈$7.09) | 2 vCPU, 4 GB RAM, 40 GB NVMe, 20 TB EU traffic | IPv4 primary address adds €0.50/month; the vendor listed this family as not currently orderable |
| CI minutes, if a pipeline is added | $0 for public repositories | Hosted runner minutes | Private repositories draw on included minutes, then $0.006/minute for 2-core Linux x64 |
| Object storage, egress, registry, managed database | $0 | Not used: no file is written, no request leaves the host, no image or package is published | Matches the absence documented in 8.3 and 8.4 |

Every hosting option above is oversized for the measured footprint, and none of them makes the listener reachable: the bind address is a module constant, so the metered part of any migration would be the source change described in [8.3](#83-cloud-services), not the compute.

**External dependencies.**

| Dependency | Role | Requirement | If absent |
|---|---|---|---|
| Node.js runtime | Executes `server.js`; supplies `http`, `URL`, `Buffer`, `process`, timers | 18.0.0 or newer (`package.json:9-11`); 18.2.0 for `closeIdleConnections`/`closeAllConnections`, both feature-detected (`server.js:129-131,147-149`) | The process cannot start; nothing else can serve the contract |
| npm CLI | Optional launcher for `npm start`; also used for `npm ci` dependency inspection | Not declared — no `packageManager` field | `node server.js` and `node .` still work (`package.json:5-8`) |
| curl or an equivalent HTTP client | Issues the documented verification requests | Not a project dependency (`README.md:59`) | Verification steps are unavailable; the server is unaffected |
| Git and the `origin` remote | Source control, review history and the only backup of the code | Not declared; remote is GitHub | An existing copy still runs; there is no recoverable history |
| POSIX shell utilities (`ps`, `grep`, `xargs`, `pgrep`, `kill`) | Documented background stop and external measurement | Linux/macOS oriented (`README.md:183-198`) | Windows-native background process management is unsupported |
| Host loopback interface | The only network path to the listener | Always present on a normal host | The bind fails and the process exits 1 through the bind-error path (`server.js:107-115`) |
| Database, broker, cache, identity provider, DNS, TLS CA, container runtime, orchestrator, cloud SDK | Not used by any code path | Not applicable | No functionality is lost, because no code path reaches them |


## 8.10 Operational Maintenance and Recovery

Maintenance of this system is maintenance of one source file, one manifest and one running process. There is no window to schedule, no state to migrate and no dependency to patch, so every procedure below is either a version-control action or a process restart. The repository's own history shows the pattern that keeps it consistent: a behavioural fix and the documentation claim about it arrive together or in adjacent commits (`e198464`, `6d593a7` for behaviour; `7fa9457`-class corrections such as `1df7702` and `7df9457` for the README claims those changes invalidated).

| Maintenance task | Trigger | Procedure |
|---|---|---|
| Routine health check | Any change, or on a schedule the operator chooses | Poll the capture for `Server listening on port <PORT>`, assert stderr is empty, check `/hello` returns `200` with 11 bytes and `/invalid` returns `404` with 9 bytes, then stop with `SIGINT` and assert exit status 0 (`README.md:57-171`) |
| Capture rotation | Capture file growth, or before each long run | Truncate or rotate the capture from the host; the process never bounds its own output, and the repository has no `.gitignore`, so a capture inside the working tree must be kept out of commits by hand |
| Port hygiene | Startup fails with `EADDRINUSE` | Identify the holder, stop it or start with another `PORT`; the port range is 1024-65535 (`server.js:107-115`; `README.md:224-230`) |
| Node.js runtime upgrade | Host runtime change, or the declared floor moves | Re-run the documented command set on the new major; confirm `closeIdleConnections` and `closeAllConnections` are still present, since both calls are feature-detected and the graceful stop degrades without them (`server.js:129-131,147-149`) |
| Engine floor verification | Before claiming a floor other than the verified one | Start the process on the lowest supported release and confirm the startup line, the contract responses and the `SIGINT` exit status; the floor is currently declared as `>=18.0.0` with runtime verification recorded on v22.23.5 (`package.json:9-11`) |
| Lockfile reconciliation | Before adopting any pipeline, or when auditing the manifest | Regenerate or remove `package-lock.json`: its root package is named `hello_world` while the manifest names `nodejs-tutorial-hello-world` and it locks zero packages (`package-lock.json:2,8`; `package.json:2`) |
| Dependency-free review rule | Every change | Confirm the single `require` is still the built-in `http` module and that no dependency block has appeared; both properties are what make the zero-install distribution and the 5.8 KB footprint hold (`server.js:1`) |
| Route or behaviour extension | New feature request | Treat it as a design change rather than maintenance: it requires editing the frozen `ROUTES` table (`server.js:9-11`), re-running the contract checks, and updating the line catalogue in `README.md:163-171` if any new output appears |
| Process restart policy | After any change, or after an unexpected exit | Stop with `SIGINT`, start with `node server.js` or `npm start`; readiness is the startup line, not a fixed sleep (`server.js:103-105`) |

**Disaster recovery position.** Recovery is a restart. No durable state exists — the process holds only the server handle, the resolved port and the shutdown latch (`server.js:13-15`) — so the recovery point objective is not applicable and the recovery time objective is one process start, observed in about a second in this environment.

| Failure | Detection | Recovery action | Data loss |
|---|---|---|---|
| Process killed or crashed | No request lines, process absent from `pgrep -f "node server.js"` | Start again with `node server.js`, `npm start` or `node .`; behaviour is identical because it derives from the same constants and route table | None from any store; uncaptured console output is gone because the console is the only record |
| Invalid `PORT` value | One stderr line, exit status 1, empty stdout (`server.js:159-165`) | Correct the value — digits only after trimming, 1024-65535, empty is an error — and restart | None |
| Port already in use | One stderr line naming the port, exit status 1 (`server.js:107-115`) | Free the port or choose another, for example `PORT=8080 node server.js` | None |
| Stopped by `SIGTERM` | Exit status 143 with no `Server shutting down` line | Stop with `SIGINT` instead; or, if the supervisor only sends `SIGTERM`, accept the truncated in-flight requests recorded as an open design gap in 8.5 | Unfinished responses are cut |
| Shutdown appears to hang | No exit within about a second of `SIGINT` | None required: the unref'd grace timer calls `closeAllConnections()` and the process exits 0; a second `SIGINT` is absorbed by the `shuttingDown` latch (`server.js:125-156`) | In-flight work beyond 1000 ms is abandoned, which the I/O-free handlers make acceptable |
| Handler exception | `Request handling failed:` on stderr; the client received a detail-free `500` | No recovery needed; the process keeps serving. Read the message to identify the cause (`server.js:85-100`) | None |
| Host lost or working copy corrupted | No running process; files unavailable | Recover from Git: `git clone` the `origin` remote or `git checkout` the last known-good commit, then start the process | The console record is lost with the host unless it was captured off-host |
| Bad change deployed | Contract check fails after restart | Roll back with `git checkout <previous-commit> -- server.js` and restart; no artifact, migration or state must be reverted | None; the previous file is the previous behaviour |

**Backup scope.** The only asset worth backing up is the source, and Git already holds it: 11 commits on `main` at one `origin` remote, with no tags and no release artifacts, so the commit SHA is the unit of recovery. No configuration escrow is needed — `PORT` is documented in `README.md:200-230` and is not secret — and no runtime state exists to snapshot. There is no replica to promote and no secondary site, because a loopback listener cannot be failed over in any meaningful sense.


## 8.11 References

- `server.js` — the whole runtime and the only deployment artifact: module constants including `HOST` '127.0.0.1' and `SHUTDOWN_GRACE_MS` 1000 (`:3-7`), the frozen single-route table (`:9-11`), module state (`:13-15`), `PORT` resolution and range validation (`:17-43`), request logging and target escaping gap (`:45-47`), response funnel and `Content-Length` (`:49-56`), handlers (`:58-64`), dispatch, routing and the `500`/teardown paths (`:66-101`), startup line (`:103-105`), bind-failure classification (`:107-115`), exit-status handling (`:117-123`), shutdown ladder with feature-detected connection release (`:125-156`), and bootstrap with `SIGINT` registration (`:158-177`)
- `package.json` — the seven-field manifest establishing the zero-dependency, zero-build delivery model: `main: server.js` and the single `start` script (`:5-8`), `engines.node >= 18.0.0` (`:9-11`), version `1.0.0` (`:3`) and package name (`:2`)
- `package-lock.json` — `lockfileVersion` 3 locking zero packages, with a root package named `hello_world` that disagrees with the manifest (`:2,8`)
- `README.md` — tutorial-not-production statement (`:16`), prerequisites and Node version check (`:18-26`), copy-only installation with no `npm install` step (`:30`), execution and `npm start` (`:34-44`), verification command set (`:57-111`), Node's own `400`/`431` rejections (`:129`), the catalogue of printable lines (`:163-171`), shutdown including background `kill -INT` (`:173-198`), and `PORT` rules with remediation text (`:200-230`)
- `blitzy/documentation/` — documentation subtree only; contains the Project Guide whose `npm ci` finding is reported through [3.6.4](#364-containerization-infrastructure-as-code-and-cicd), and no infrastructure, pipeline, container or IaC definition
- `100Pages.pdf`, `demo.jpg`, `sample.doc` — inert binary assets that account for about 11.6 MB of the roughly 12 MB working tree while the deployable application is 5.8 KB (cited in 8.2.1)
- `industry.csv`, `LoginTest.java`, `test.py.txt`, `test.txt.txt` — tracked files included in the repository-wide sweeps for infrastructure, cloud, container and CI tokens; none contains such a token, and the two `.txt` files are zero bytes
- Git repository metadata (`git log`, `git branch -a`, `git remote -v`, `git tag -l`) — one `origin` remote on GitHub, `main` plus six `blitzy-*` and three dated/QA remote branches, zero tags, 11 commits, pull-request merges such as `1b53a21 Merge pull request #5`. Behaviour and documentation were corrected in paired commits: `8bb2e3a`, `6d593a7` and `e198464` changed behaviour, and `1fa7702` and `7df9457` corrected the README statements about it. Two hashes mis-transcribed in [8.10](#810-operational-maintenance-and-recovery) as `7fa9457` and `1df7702` are superseded by this list; the only README-correction commits are `1fa7702` and `7df9457`.

Web sources consulted for external pricing only, none for repository behaviour:

- [web] Amazon Lightsail Pricing — smallest Linux bundle list prices ($3.50/month IPv6-only, $5.00/month with IPv4, $7.00/month for 1 GB) and outbound overage from $0.09/GB
- [web] AWS Compute Blog, "Announcing IPv6 instance bundles and pricing update on Amazon Lightsail" — the public-IPv4 charge that separates the IPv6-only and dual-stack bundle prices
- [web] DigitalOcean Droplet Pricing — 512 MiB at $4.00/month and 1 GiB at $6.00/month, with IPv4 included and per-second billing capped at 672 hours
- [web] Fly.io Pricing and Fly.io Resource Pricing — shared-cpu-1x 256 MB at $0.0030/hour (≈$2.19 per 30 days), dedicated IPv4 at $2.00/month, egress from $0.02/GB
- [web] Hetzner Cloud cost-optimized pricing and Primary IPs documentation — CX23 at €5.99/month excluding VAT with IPv4 billed separately at €0.50/month, and the unused-availability caveat
- [web] GitHub Actions billing documentation and Actions minute multipliers — included minutes by plan and $0.006/minute for 2-core Linux x64 runners after the allowance
- [web] GitHub Plans & pricing — included compute for Free, Pro, Team and Enterprise Cloud plans

Cross-referenced specification sections, whose evidence this section reuses rather than restates:

- [1.3 Scope](#13-scope) — the out-of-scope record for cloud, containers, IaC, pipelines, orchestration, TLS, authentication and horizontal scaling
- [3.5 Databases & Storage](#35-databases--storage) — the absence of durable state behind the recovery point position
- [3.6 Development & Deployment](#36-development--deployment) — toolchain matrix, absence of build and CI artifacts, deployment topology and host requirements, and the split record on `npm ci`
- [5.4 Cross-Cutting Concerns](#54-cross-cutting-concerns) — console-only observability, the logging and tracing gaps, and the recorded performance and memory baselines reused in 8.9
- [6.5 Monitoring and Observability](#65-monitoring-and-observability) — the application-level determination, the seven line families and the operator threshold matrix referenced in 8.7


# 9. Appendices

## 9.1 Supplementary Technical Information

This subsection gathers the reference material that earlier sections present in narrative form and adds detail they do not carry: a complete artefact inventory, a line-level map of the single source file, the constant and configuration surface, the observable contract as lookup tables, the version-control provenance of the delivered tree, and an index of the identifier schemes used across the document. Where a topic already has a full treatment, the entry names that section rather than restating it.

### 9.1.1 Repository Artefact Inventory

Twelve paths are tracked by Git (`git ls-files`): eleven files at the repository root and one file under `blitzy/documentation/`. Table 9.1-1 gives each path, its tracked size, and the part it plays.

**Table 9.1-1 — Every tracked artefact**

| Path | Size · lines | Role in the system |
|---|---|---|
| `server.js` | 5,247 B · 177 | The entire product: a CommonJS entry point that binds a loopback HTTP listener on module load (`:168-177`) |
| `package.json` | 352 B · 13 | npm manifest: seven fields, one `start` script, `engines.node >=18.0.0`, no dependency block |
| `package-lock.json` | 247 B · 13 | `lockfileVersion` 3 lockfile that names `hello_world` and locks zero packages — residue of an earlier manifest (gap G-1, [2.6.2](#262-constraints-and-known-gaps)) |
| `README.md` | 9,231 B · 230 | The sole user documentation: two preserved original header lines (`# hao-backprop-test`, `test project for backprop integration. Do not touch!`) above eight sections — Purpose, Prerequisites, Installation, Execution, Testing, Expected Output, Shutdown, PORT Configuration |
| `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` | 48,480 B · 563 | Generated project guide: acceptance record, hours breakdown, compliance matrix, risks, development guide |
| `industry.csv` | 749 B · 44 | Inert data fixture: header `Industry` plus 43 sector labels; no code reads it |
| `LoginTest.java` | 128 B · 12 | Inert stub in package `com.blitzyTest`; `main` body is the bare, undefined token `Web`, so it cannot compile |
| `test.py.txt` | 0 B · 0 | Empty placeholder; not a Python module (the `.txt` suffix makes it text) |
| `test.txt.txt` | 0 B · 0 | Empty placeholder; same |
| `100Pages.pdf` | 9,456,545 B | Binary cargo; file header `%PDF-1.7`; referenced by nothing |
| `demo.jpg` | 2,123,398 B | Binary cargo; JPEG with an APP1/Exif segment; referenced by nothing |
| `sample.doc` | 98,304 B | Binary cargo; OLE2 compound-document magic `D0 CF 11 E0 A1 B1 1A E1`; referenced by nothing |

```mermaid
flowchart LR
    subgraph Tracked["Tracked by Git - twelve paths"]
        S["server.js<br/>5,247 B, 177 lines"]
        P["package.json<br/>13 lines"]
        L["package-lock.json<br/>13 lines"]
        D["README.md and<br/>Project Guide"]
    end

    subgraph Inert["Tracked but inert - referenced by nothing"]
        C["industry.csv<br/>43 sector labels"]
        J["LoginTest.java<br/>cannot compile"]
        Z["test.py.txt, test.txt.txt<br/>0 bytes each"]
        B["100Pages.pdf, demo.jpg, sample.doc<br/>binary assets"]
    end

    Runtime["Node.js runtime<br/>executes the file"]
    NpmCli["npm CLI<br/>reads the manifest"]
    Reader["Human reader"]

    S -->|"single entry point"| Runtime
    P -->|"start script, engines"| NpmCli
    L -->|"install commands only"| NpmCli
    D -->|"rendered as Markdown"| Reader
```

Three artefacts execute or are consumed by the toolchain (`server.js`, `package.json`, `package-lock.json`), two are documentation, and seven are inert. The inert set is not incidental: `LoginTest.java` and the two `test*.txt` files are the reason a reader grepping for `test` finds four false positives, and `industry.csv` must not be mistaken for the server's data ([6.6.1](#661-testing-approach)).

### 9.1.2 Source Map of `server.js`

The file is a fixed sequence of concerns — constants, route table, module state, validation, logging, response funnel, handlers, dispatch, lifecycle, bootstrap. Table 9.1-2 is the line-level index; [3.2.1](#321-core-framework-and-runtime) describes what the responsibilities replace in framework terms.

**Table 9.1-2 — Symbol index for `server.js`**

| Symbol | Lines | Responsibility |
|---|---|---|
| `require('http')` | 1 | The file's single import and only dependency |
| `DEFAULT_PORT`, `MIN_PORT`, `MAX_PORT`, `HOST`, `SHUTDOWN_GRACE_MS` | 3-7 | 3000, 1024, 65535, `127.0.0.1`, 1000 ms |
| `ROUTES` | 9-11 | `Object.freeze`d array holding the one route, `GET /hello` → `handleHello` |
| `server`, `port`, `shuttingDown` | 13-15 | Listener handle, resolved port, idempotency latch for repeat `SIGINT` |
| `resolvePort(rawValue)` | 17-43 | Undefined → 3000; escape control characters for the message; trim; digits-only test before `Number()`; integer and 1024–65535 range checks |
| `logRequest(req)` | 45-47 | One stdout line, `<ISO-8601> <METHOD> <raw target>`, before routing |
| `sendText(res, statusCode, body)` | 49-56 | The only `writeHead`/`end` site; guards `writableEnded`/`headersSent`; `Content-Length` from `Buffer.byteLength` |
| `handleHello(req, res)` | 58-60 | `200`, `Hello world` |
| `handleNotFound(req, res)` | 62-64 | `404`, `Not Found` |
| `matchRoute(method, pathname)` | 66-68 | Exact method-and-path equality over `ROUTES` |
| `handleRequest(req, res)` | 70-101 | Log, parse the target with `new URL`, match, dispatch, and catch into a three-way failure branch (`500`, or `destroy` when headers are already sent) |
| `onListening()` | 103-105 | Startup line, `Server listening on port <PORT>` |
| `onServerError(error)` | 107-115 | `EADDRINUSE`-specific message, otherwise generic; sets exit code 1 |
| `onShutdownComplete()` | 117-123 | Sets exit code 0 only when no earlier failure wrote one |
| `onShutdownGraceExpired()` | 125-132 | `closeAllConnections()` when the runtime provides it |
| `onSigint()` | 134-156 | Shutdown ladder: latch, log line, `server.close`, `closeIdleConnections`, unref'd 1000 ms grace timer |
| `start()` | 158-175 | Resolve `PORT`, create the server, register `'error'` and `SIGINT` listeners before `listen(port, HOST, onListening)` |
| `start()` call | 177 | Unconditional bootstrap at module load — the file exports nothing and has no `require.main` guard |

Table 9.1-2 has a consequence worth stating separately: there is no `module.exports`, no `require.main === module` guard, and no exported unit, so importing the file binds a socket. That single fact is what makes an in-process test suite impossible without changing the deliverable ([6.6.1.1](#6611-unit-testing)).

### 9.1.3 Constants, Imports and Configuration Reference

**Table 9.1-3 — Module constants and their effect**

| Name | Value | Effect |
|---|---|---|
| `DEFAULT_PORT` | `3000` | Applied only when `process.env.PORT` is `undefined` (`server.js:18-20`) |
| `MIN_PORT` / `MAX_PORT` | `1024` / `65535` | Inclusive bounds; the floor guarantees the process never requests a privileged port |
| `HOST` | `'127.0.0.1'` | Bind address; a module constant, so exposure on another interface is a source change |
| `SHUTDOWN_GRACE_MS` | `1000` | Bound on how long a stalled connection may hold shutdown |

**Table 9.1-4 — `PORT` value matrix**

| Input | Outcome | Basis |
|---|---|---|
| Unset | Listens on `3000` | `server.js:18-20`; documented at `README.md:202` |
| `4000`, `8080`, `65535`, `1024` | Accepted as given | Range check `server.js:38-40` |
| `" 3000 "` | Accepted after trimming | `server.js:29,33` |
| `abc`, `3000.0`, `3e3`, `0x1F90`, `+3000` | Rejected: not digits-only | `server.js:33-35`; `README.md:213` |
| `""` (set but empty) | Rejected, never defaulted | `server.js:31-35`; measured exit 1 |
| `80`, `65536`, `-1` | Rejected: outside 1024–65535 | `server.js:38-40` |

Every rejection prints exactly one stderr line of the form `Invalid PORT value "<value>". PORT must be an integer between 1024 and 65535.` — control characters in `<value>` rendered as `\uXXXX` escapes — and exits with status 1 before any listener is created (`server.js:22-35,161-165`).

`PORT` is the entire configuration surface. There is no configuration file, flag, secret store, `.env`, `.nvmrc`, `Makefile` or tool configuration anywhere in the tree ([3.6.2](#362-developer-tools-in-use-and-deliberately-absent)), and the complete runtime API surface is Node's own: `http`, the WHATWG `URL` global, `Buffer`, `process`, `console`, `setTimeout` and `Date` (`server.js:1,46,54,76,114,154,159`).

Verified in the environment used for this document: Node.js v22.23.5, npm 11.21.3, curl 8.5.0, with `node --check server.js` passing. The declared floor is `>=18.0.0` (`package.json:9-11`) and is unverified on 18.0.x/18.1.x (gap G-2, [2.6.2](#262-constraints-and-known-gaps)).

### 9.1.4 Observable Contract Quick Reference

Every assertion a maintainer can make about this system is one of the four tables below. All values were re-measured against the shipped code; the narrative treatment is in [4.3](#43-technical-implementation), [6.3](#63-integration-architecture) and [6.5](#65-monitoring-and-observability).

**Table 9.1-5 — Response contract**

| Trigger | Status and application-owned headers | Body |
|---|---|---|
| `GET /hello` | `200`, `Content-Type: text/plain`, `Content-Length: 11` | `Hello world` (11 bytes) |
| Any other method or path | `404`, `text/plain`, `Content-Length: 9` | `Not Found` (9 bytes) |
| Request target the URL parser rejects | `500`, `text/plain`, `Content-Length: 21` | `Internal Server Error` (21 bytes), no detail |
| Unparsable method token, or a header block beyond Node's limit | `400` or `431`, answered by Node itself | No application headers and no application body |

`Date`, `Connection` and `Keep-Alive` are emitted by Node on every response and belong to no contract (`README.md:161`). The application sets no `Server` banner, no security header and no CORS header.

**Table 9.1-6 — Matching rules**

| Request | Result | Rule it demonstrates |
|---|---|---|
| `GET /hello` | `200` | Method and parsed pathname both match a route entry |
| `POST /hello`, `HEAD /hello` | `404` | The method must match; `HEAD` is not implicitly served |
| `GET /hello?x=1` | `200` | Query strings are ignored because matching reads `url.pathname` (`server.js:76-77`) |
| `GET /hello/` | `404` | The trailing slash is significant |
| `GET /Hello` | `404` | Path matching is case-sensitive |

**Table 9.1-7 — Exit statuses**

| Status | Condition | How it is produced |
|---|---|---|
| `0` | `SIGINT` after a clean shutdown | `onShutdownComplete` writes it only when nothing earlier did (`server.js:117-123`) |
| `1` | Invalid `PORT`, or a bind failure such as `EADDRINUSE` | `process.exitCode = 1` at `server.js:114,163` |
| `143` | `SIGTERM` | No handler is registered, so the OS default terminates the process ([2.4.1](#241-technical-constraints) F-012) |

**Table 9.1-8 — Console line catalogue**

| Stream | Line template | Emitted when |
|---|---|---|
| stdout | `Server listening on port <PORT>` | Once, from the `listen` callback |
| stdout | `<ISO-8601 UTC> <METHOD> <raw request target>` | Once per request the handler receives, before the response |
| stdout | `Server shutting down` | Once, on the first `SIGINT` |
| stderr | `Invalid PORT value "<value>". PORT must be an integer between 1024 and 65535.` | A rejected `PORT`; the process then exits 1 |
| stderr | `Failed to start server: port <PORT> is already in use (EADDRINUSE).` | The port is taken; the process then exits 1 |
| stderr | `Failed to start server: <error message>` | Any other bind failure; the process then exits 1 |
| stderr | `Request handling failed: <error message>` | A handler throw; the client gets a detail-free `500` and the server keeps serving |

A healthy start writes zero bytes to stderr, and a request Node's parser rejects writes no stdout line at all ([6.6.1.2](#6612-integration-testing)).

### 9.1.5 Version-Control Provenance

`main` is at commit `1b53a21` with a clean worktree, no tags, and eleven commits, listed in Table 9.1-9 in reverse-chronological order.

**Table 9.1-9 — Commit history of `main`**

| Commit | Subject | What it changed |
|---|---|---|
| `1b53a21` | Merge pull request #5 | Merged the guide commit into `main` |
| `c44fb7b` | Adding Blitzy Project Guide: Project Status and Human Tasks Remaining | Added the generated guide, the only file under `blitzy/` |
| `7df9457` | Qualify the README handler-failure bullet to match the code | Documentation parity for the `500` path |
| `e198464` | Preserve a reported failure status through a completed shutdown | Added the guard in `onShutdownComplete` |
| `6d593a7` | Tear down a begun response instead of leaving its exchange open | Added the `headersSent` → `res.destroy()` branch |
| `8bb2e3a` | Return exact Content-Length headers and a bounded shutdown | Added `Buffer.byteLength` and the grace timer |
| `1fa7702` | Correct README statements about the server's observable behaviour | Documentation parity |
| `3c9fd32` | Document the tutorial server in README.md | Added the eight README sections |
| `c2b3791` | Rewrite server.js as the framework-free tutorial HTTP server | Replaced the prototype server with the delivered file |
| `e2401fb` | Rewrite npm manifest as the tutorial server's seven-field metadata | Replaced the prototype manifest |
| `83cf6ab` | Add files via upload | Root commit: the prototype and the inert cargo files |

**Table 9.1-10 — Remote branch inventory**

| Ref | Tip · position against `main` | Content |
|---|---|---|
| `origin/main` | `1b53a21` · identical | The delivered tree |
| `origin/blitzy-1d3b2906-bf5d-4e5e-9c72-788510721b58` | `c44fb7b` · 1 behind | The guide commit before merge |
| `origin/12-june`, `origin/15-june`, `origin/blitzy-9e59b721-…`, `origin/blitzy-ac6f86f9-…` | `83cf6ab` · 10 behind, 0 ahead | The root-commit snapshot only; no deliverable work |
| `origin/QA-16-july-branch`, `origin/blitzy-cfabd31b-…` | `2220e02` / `8da0d85` · 8 ahead, 10 behind | Express variant, plus `.gitignore` and a generated `Technical Specifications.md` |
| `origin/blitzy-4b0953cf-…` | `1ed09e7` · 3 ahead, 10 behind | Express variant with `GET /` and `GET /evening` returning `Good evening`, plus a project guide |
| `origin/blitzy-4d0bae1a-…` | `084153b` · 6 ahead, 10 behind | Express variant with Express API documentation in `README.md` (Node 18.x tested on v20.19.6, npm 7.x, Express v5.2.1) |

The divergent branches are the repository's prototype line, and the appendix records it because it explains two artefacts in the delivered tree. Their manifest declares `name: "hello_world"`, `version: "1.0.0"`, `license: "MIT"`, `author: "hxu"`, `dependencies: { "express": "^5.2.1" }` and a `test` script that is the npm stub `echo "Error: no test specified" && exit 1`; their lockfile is `lockfileVersion` 3 with 65 packages, and their only ignore rule is `node_modules/`. The delivered `package-lock.json` carries exactly that prototype identity — `hello_world`, `1.0.0`, MIT — while the delivered manifest declares `nodejs-tutorial-hello-world` and no licence field, which is the origin of the name mismatch tracked as gap G-1. None of these branches is an ancestor of `main`; the framework line was superseded by `e2401fb` and `c2b3791`, and [3.2.4](#324-framework-choice-and-alternatives-considered) records why it was not adopted.

### 9.1.6 Identifier Index

Identifiers are used across sections without a single glossary of the schemes themselves; Table 9.1-11 is that glossary.

**Table 9.1-11 — Identifier schemes used in this document**

| Scheme | Range | Meaning | Defined in |
|---|---|---|---|
| `F-nnn` | `F-001`–`F-016` | Functional requirements; sub-items take the form `F-nnn-RQ-nnn` | [2.2](#22-functional-requirements-table) |
| `G-n` | `G-1`–`G-4` | Recorded gaps: stale lockfile, unverified engine floor, cold-start memory protocol, unreachable failure branches | [2.6.2](#262-constraints-and-known-gaps) |
| `D-n` | `D-1`–`D-9` | Divergences between the plan of record and the delivered code, tabulated in the project guide's chapter 5 | Project guide, ch. 5 |
| `L0`–`L4` | five levels | The manual verification ladder: static, contract, lifecycle, failure path, resource | [6.6.1](#661-testing-approach) |
| `N-n` | `N3`, `N5` | Unresolved observations carried in the project guide's chapter 1 (cold-start memory figure, comment-block count) | Project guide, ch. 1 |


## 9.2 Glossary

The terms below are defined as this document uses them, and each definition is anchored in the code or file that implements the concept rather than in general usage. Terms already named in a section heading are not repeated.

### 9.2.1 Runtime, HTTP and Code-Level Terms

**Table 9.2-1 — Protocol and code terms**

| Term | Definition | Anchor |
|---|---|---|
| Absolute-form request target | A request line whose target is a complete URI rather than a bare path; routing reads the parsed `pathname`, so such a target dispatches like an origin-form one, and a target the parser rejects becomes a `500` | `server.js:74-77` |
| Bind | Attaching the listener to `127.0.0.1:<PORT>`; a failure arrives asynchronously as an `'error'` event, which is why the listener is registered before `listen()` | `server.js:170-174` |
| Byte-exact `Content-Length` | The declared length is computed from the body itself with `Buffer.byteLength`, so header and body can never disagree | `server.js:54` |
| Catch-all | The branch taken for every request no route matches; it is the fall-through in `handleRequest`, not an entry in the route table | `server.js:84` |
| CommonJS | Node's synchronous `require()` module format; the delivered file uses it because the manifest declares no `type` field | `server.js:1`; `package.json:1-13` |
| Control-character escaping | Replacement of U+0000–U+001F, U+007F–U+009F, U+2028 and U+2029 with `\uXXXX` in the rejected-`PORT` message, so one bad value prints one line instead of forging more | `server.js:22-26` |
| `EADDRINUSE` | The operating-system error code for "address already in use", detected through `error.code` and given its own operator message | `server.js:109-110` |
| Grace timer | The unref'd 1000 ms timer started at shutdown; on expiry it closes connections still open, which bounds the exit | `server.js:125-132,154-155` |
| Half-sent request head | A client that opens a socket and never completes its request line and headers; without the grace timer it could hold the exit indefinitely | `server.js:125-128` |
| Keep-alive | A connection reused for later requests; Node holds idle ones until `keepAliveTimeout`, which is why shutdown releases them explicitly | `server.js:145-149` |
| Module-load side effect | `start()` executes on import, so the file binds a socket when required and exports no testable unit | `server.js:177` |
| Pathname | The path component of the parsed request URL, used as the routing key so query strings cannot affect matching | `server.js:76-77` |
| Raw request target | `req.url` exactly as the client sent it, query string included, written verbatim to the request log | `server.js:45-47` |
| Readiness signal | The startup line `Server listening on port <PORT>`, written from the `listen` callback; the only indication that the port is bound | `server.js:103-105` |
| Route table | The frozen array binding method and path to a handler; both the array and its entries are frozen, so routes change only by editing source | `server.js:9-11` |
| `sendText` funnel | The single function through which every response is written; it owns header discipline and the duplicate-write guards | `server.js:49-56` |
| `text/plain` | The only media type the application sends, with no `charset` parameter and no content negotiation | `server.js:54` |
| Unref'd timer | A timer whose handle is `unref()`ed so it cannot by itself keep the event loop, and therefore the process, alive | `server.js:154-155` |
| `writableEnded` / `headersSent` | Response state flags: the first stops a second write, the second triggers socket teardown because a begun response cannot carry a `500` | `server.js:50-52,94-97` |
| WHATWG `URL` | The standards-based URL constructor available as a Node global; its parser is what converts a malformed target into the `500` path | `server.js:76` |

### 9.2.2 Process, Configuration and Operations Terms

**Table 9.2-2 — Process and operations terms**

| Term | Definition | Anchor |
|---|---|---|
| Exit-status ownership | The pattern of assigning `process.exitCode` instead of calling `process.exit()`, so buffered console output drains and an earlier failure status is not overwritten | `server.js:114,120-122,163` |
| Idempotency latch | The `shuttingDown` flag that makes a second `SIGINT` a no-op, so shutdown runs once and prints one line | `server.js:15,137-142` |
| Foreground process | The single OS process the product ships; no daemon mode, service unit, supervisor or container exists | `package.json:5-8` |
| Loopback | The `127.0.0.1` address constant, which confines every listener to the local host and removes remote attack surface | `server.js:6` |
| npm | Node's package manager CLI; conventionally written lowercase and not treated as an acronym. It supplies the `start` entry point and the install commands | `package.json:5-8` |
| Operator surface | The complete set of signals a human or supervisor can observe: three stdout line families, four stderr families, and the exit status | [9.1.4](#914-observable-contract-quick-reference) |
| Port range | The inclusive 1024–65535 window; the floor guarantees the process never needs elevation, the ceiling is the protocol maximum | `server.js:4-5,38-40` |
| Privileged port | A port below 1024, which the server refuses so it never competes for or requires elevated privilege | `server.js:4`; `README.md:211` |
| Readiness poll | Repeatedly reading the captured output for the startup line instead of sleeping a fixed interval or probing the socket | [6.6.2.6](#6626-flaky-test-management) |
| Stream discipline | The rule that a healthy run writes nothing to stderr, so any stderr content is a configuration fault or a handler failure | [9.1.4](#914-observable-contract-quick-reference) |

### 9.2.3 Verification, Repository and Documentation Terms

**Table 9.2-3 — Verification and repository terms**

| Term | Definition | Anchor |
|---|---|---|
| Acceptance run | One complete pass of the documented check set with its counts recorded; the run of record is 117 checks, 117 passed, about 104 seconds on Node v22.23.5 | Project guide, ch. 3 |
| Behaviour census | The substitute for coverage in this project: a count of contracted behaviours observed, with the behaviours no request can reach named explicitly | [6.6.3.1](#6631-code-coverage-targets) |
| Cold start vs warmed process | Memory measured immediately after launch versus after traffic has warmed the runtime; only the warmed delta is meaningful here, because a cold reading overshoots the bar with nothing retained | Gap G-3, [2.6.2](#262-constraints-and-known-gaps) |
| Divergence (`D-n`) | A recorded difference between the plan of record and the delivered code, each with a rationale or an open action | Project guide, ch. 5 |
| Gap (`G-n`) | A recorded shortfall that does not change a contracted response, tracked with effort and an owner decision | [2.6.2](#262-constraints-and-known-gaps) |
| Inert artefact | A tracked file that no code path reads, builds or serves — the seven non-participating files in Table 9.1-1 | [9.1.1](#911-repository-artefact-inventory) |
| Prototype line | The divergent remote branches carrying an Express-based variant of the server that is not an ancestor of `main` | [9.1.5](#915-version-control-provenance) |
| Verification ladder (`L0`–`L4`) | The five-level manual check sequence — static, contract, lifecycle, failure path, resource — that stands in for an automated suite | [6.6.1](#661-testing-approach) |


## 9.3 Acronyms

Expansions are given as each acronym appears in this document, including the ones that appear only in a negative finding — recording that a facility is absent is as much a part of the reference as recording one that is present.

**Table 9.3-1 — Acronyms**

| Acronym | Expansion | Context in this document |
|---|---|---|
| AAP | Agent Action Plan | The delivery plan whose requirements the project guide scores as the basis of the completeness figure ([9.1.5](#915-version-control-provenance)) |
| API | Application Programming Interface | Named only to record that no versioning, authentication, rate-limiting or CORS dimension exists on the HTTP surface ([6.3](#63-integration-architecture)) |
| ASCII | American Standard Code for Information Interchange | The three response bodies are ASCII literals, which is why `Buffer.byteLength` equals the character count (`server.js:54,59,63,99`) |
| CI/CD | Continuous Integration / Continuous Delivery | Absent by scope decision; no workflow file exists ([3.6.4](#364-containerization-infrastructure-as-code-and-cicd)) |
| CLI | Command-Line Interface | The `node`, `npm` and `curl` commands a reader runs |
| CORS | Cross-Origin Resource Sharing | No CORS header is ever sent; the listener is loopback-only ([6.4](#64-security-architecture)) |
| CSV | Comma-Separated Values | `industry.csv`, the inert 43-label sector fixture ([9.1.1](#911-repository-artefact-inventory)) |
| CWE | Common Weakness Enumeration | CWE-117, improper output neutralisation for logs, mitigated by the control-character escaper (`server.js:22-26`) |
| DNS | Domain Name System | No name resolution or outbound egress is performed ([3.6.5](#365-deployment-topology-and-runtime-requirements)) |
| EOL | End of Life | Node.js 18 reached EOL on 30 April 2025, which is why the declared engine floor is a currency risk ([3.1.3](#313-language-constraints-and-dependencies)) |
| EXIF | Exchangeable Image File Format | Metadata format present in the APP1 segment of `demo.jpg` |
| HTTP | Hypertext Transfer Protocol | Plaintext HTTP/1.1 over loopback is the entire protocol surface ([3.2.1](#321-core-framework-and-runtime)) |
| IaC | Infrastructure as Code | Absent; no Terraform, CloudFormation, Pulumi or Ansible file exists ([3.6.4](#364-containerization-infrastructure-as-code-and-cicd)) |
| ISO-8601 | International Organization for Standardization standard 8601 | The timestamp format of the request log line, produced by `Date.prototype.toISOString()` (`server.js:46`) |
| JDK / JRE / JVM | Java Development Kit / Java Runtime Environment / Java Virtual Machine | None is installed or required; `LoginTest.java` cannot compile or run ([3.1.1](#311-languages-by-platform-and-component)) |
| JPEG | Joint Photographic Experts Group | The image format of `demo.jpg` |
| JSON | JavaScript Object Notation | The format of `package.json` and `package-lock.json`; no JSON is served or parsed at runtime |
| KB | Kilobyte, as used for resident memory figures | The 10,240 KB memory bar and the 1,860 KB warmed delta ([6.6.3.3](#6633-performance-test-thresholds)) |
| LTS | Long-Term Support | Node release lines: 22 and 24 in Maintenance, 26 Active as of 24 November 2026 ([3.1.3](#313-language-constraints-and-dependencies)) |
| MSW | Mock Service Worker | Cited as an absent request-mocking layer alongside `nock` and WireMock ([6.6.1.2](#6612-integration-testing)) |
| OLE2 | Object Linking and Embedding, version 2 | The compound-document container format of `sample.doc` |
| PDF | Portable Document Format | The format of `100Pages.pdf` (header `%PDF-1.7`) |
| POSIX | Portable Operating System Interface | The documented operator commands — `PORT=… node server.js`, `kill -INT`, `pgrep` — assume a POSIX shell (`README.md:183-198`) |
| RSS | Resident Set Size | The process-memory measure sampled with `ps -o rss=` ([6.6.3.3](#6633-performance-test-thresholds)) |
| SIGINT | Signal: Interrupt | The trapped shutdown signal, sent by CTRL+C or `kill -INT`; yields exit status 0 (`server.js:134-156,173`) |
| SIGTERM | Signal: Terminate | Untrapped, so the operating system terminates the process with status 143 ([9.1.4](#914-observable-contract-quick-reference)) |
| TCP | Transmission Control Protocol | The transport under the listener; each instance claims one TCP port, and port-release checks use `lsof -ti tcp:<port>` ([3.6.2](#362-developer-tools-in-use-and-deliberately-absent)) |
| TLS | Transport Layer Security | Absent: the listener speaks plaintext HTTP with no certificate or handshake ([2.4.4](#244-security-implications)) |
| URI | Uniform Resource Identifier | Used in defining an absolute-form request target ([9.2.1](#921-runtime-http-and-code-level-terms)) |
| URL | Uniform Resource Locator | The WHATWG `URL` constructor parses the request target before routing (`server.js:76`) |
| UTC | Coordinated Universal Time | The time zone of the log timestamp and of Node's `Date` header |
| UUID | Universally Unique Identifier | The identifier in the project guide's file name and in the `blitzy-…` remote branch names ([9.1.5](#915-version-control-provenance)) |
| WHATWG | Web Hypertext Application Technology Working Group | The standards body whose `URL` parsing behaviour determines when a request becomes a `500` (`server.js:76`) |
| YAML | YAML Ain't Markup Language | Searched for during the pipeline and orchestration sweeps; no such file exists ([3.6.4](#364-containerization-infrastructure-as-code-and-cicd)) |


## 9.4 References

- `server.js` — the entire product, cited throughout: the single `http` import (`:1`), the five constants (`:3-7`), the frozen route table (`:9-11`), module state (`:13-15`), `resolvePort` with its control-character escaper and digits-only ordering (`:17-43`), `logRequest` (`:45-47`), the `sendText` funnel with `Buffer.byteLength` and its two guards (`:49-56`), both handlers (`:58-64`), `matchRoute` (`:66-68`), `handleRequest` and its three-way catch (`:70-101`), the lifecycle functions and the unref'd grace timer (`:103-156`), `start` with listeners registered before `listen()` (`:158-175`), and the unconditional bootstrap at `:177` that leaves the file without an export
- `package.json` — the seven-field manifest: `nodejs-tutorial-hello-world` 1.0.0, `main` `server.js`, the single `start` script, `engines.node >=18.0.0`, and the absence of any dependency, `type`, licence or `test` field (`:1-13`)
- `package-lock.json` — `lockfileVersion` 3 with the prototype identity `hello_world` / `1.0.0` / MIT at `:2` and `:8` and zero locked packages; the artefact behind gap G-1
- `README.md` — the preserved original header (`:1-2`), the tutorial-not-production statement (`:16`), prerequisites (`:18-26`), the copy-only install (`:30`), entry points (`:32-55`), the verification command set and matching-rule cases (`:57-111`), the log format (`:121-131`), the response blocks and header-ownership boundary (`:133-161`), the seven console line families (`:163-171`), shutdown including the background recipe (`:173-198`), and the `PORT` rules with exact rejection text (`:200-230`)
- `industry.csv` — header `Industry` plus 43 sector labels; the inert fixture recorded in Table 9.1-1
- `LoginTest.java` — the 12-line `com.blitzyTest` stub whose `main` body is the bare token `Web`; recorded as an inert, non-compiling artefact
- `test.py.txt`, `test.txt.txt` — both zero bytes; recorded as empty placeholders
- `100Pages.pdf` — 9,456,545-byte PDF with header `%PDF-1.7`; binary cargo
- `demo.jpg` — 2,123,398-byte JPEG with an APP1/Exif segment; binary cargo
- `sample.doc` — 98,304-byte OLE2 compound document; binary cargo
- `blitzy/documentation/Project Guide - 1d3b2906-bf5d-4e5e-9c72-788510721b58.md` — the generated guide: the acceptance run of 117 checks on Node v22.23.5 (ch. 3), the divergence table D-1 to D-9 (ch. 5), the risks and open items (ch. 6), and the identifier sources for the `N-n` and `D-n` schemes
- `blitzy/documentation/` — the only non-source subtree; it holds that single generated guide and no code, fixture, manifest or pipeline file
- Git repository history and refs — `git ls-files` for the twelve tracked paths, `git log` for the eleven commits of `main`, `git branch -a` and `git rev-list --left-right --count` for the ten remote refs and their positions, and `git show <ref>:<path>` for the prototype line's `package.json`, `package-lock.json`, `.gitignore`, `server.js` and `README.md`
- Live measurements taken on Node.js v22.23.5, npm 11.21.3 and curl 8.5.0 during the preparation of this document — `node --check server.js` exit 0; a run on port 3492 returning `200` with `Content-Type: text/plain`, `Content-Length: 11` and body `Hello world`, `404` with 9 bytes for `/invalid`, `404` for `POST /hello`, `200` for `/hello?x=1`, `404` for `/hello/` and `/Hello`; six request log lines plus the startup and shutdown lines on stdout; zero bytes on stderr; exit status 0 after `SIGINT`; exit status 1 with one stderr line each for `PORT=abc` and `PORT=`

Cross-referenced specification sections, whose content this appendix indexes rather than restates: [1.3 Scope](#13-scope), [2.2 Functional Requirements Table](#22-functional-requirements-table), [2.4 Implementation Considerations](#24-implementation-considerations), [2.6 Assumptions and Constraints](#26-assumptions-and-constraints), [3.1 Programming Languages](#31-programming-languages), [3.2 Frameworks & Libraries](#32-frameworks--libraries), [3.6 Development & Deployment](#36-development--deployment), [4.3 Technical Implementation](#43-technical-implementation), [6.3 Integration Architecture](#63-integration-architecture), [6.4 Security Architecture](#64-security-architecture), [6.5 Monitoring and Observability](#65-monitoring-and-observability) and [6.6 Testing Strategy](#66-testing-strategy).

No web sources were consulted. Every statement rests on the repository files above, on the Git history they belong to, or on the live measurements recorded here.



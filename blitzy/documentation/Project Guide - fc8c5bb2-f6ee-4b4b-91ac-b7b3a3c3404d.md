# 1. Executive Summary

## 1.1 Project Overview

This project adds a second route to an existing single-file Node.js HTTP server and introduces Express to serve it. `server.js` already answers `GET /hello` with `Hello world`; it now also answers `GET /good-evening` with `Good evening` — status 200, `text/plain`, 13 bytes including the trailing newline — while every other method, path and malformed target keeps the plain-text response it produced before. The program binds `127.0.0.1`, starts through `npm start`, `node .` or `node server.js`, logs one line per request and shuts down cleanly on SIGINT. Two files changed: `server.js` and `package.json`.

## 1.2 Completion Status

Completed 16 h of 29 h total; 13 h remain. **55% complete** — (16 ÷ 29) × 100 = 55.17%, rounded to 55%.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 55% Complete
    "Completed Work (16h)" : 16
    "Remaining Work (13h)" : 13
```

| Metric | Hours |
|---|---|
| Total Hours | 29 |
| Completed Hours (Baseline: Human with agentic-assist) | 16 |
| Remaining Hours | 13 |

## 1.3 Key Accomplishments

- `GET /good-evening` answers 200, `text/plain` and exactly 13 bytes `Good evening\n`, through Express registered in the existing frozen route table (`server.js:10-16`).
- `GET /hello` is unchanged: 200, `text/plain` without a charset, `Content-Length: 11`, `Hello world`, no `ETag` (`server.js:54-65`).
- Every unmatched path, trailing-slash variant and non-GET method still gets the server's own plain-text `404 Not Found`.
- A failure inside the Express route reaches the file's plain-text `500 Internal Server Error`, not a framework page publishing a stack trace (`server.js:71-86, 102-112`).
- Exactly one ISO-8601 access line per handled request, written before routing (`server.js:50-52, 93`).
- `express` is the sole dependency at `^5.0.0`, resolving to 5.3.0 with a clean advisory audit.
- Startup, loopback binding, `EADDRINUSE`, invalid-`PORT` rejection and bounded SIGINT shutdown are unchanged.
- An 83-assertion HTTP gate against the live process passes with zero failures.

## 1.4 Critical Unresolved Issues

Five open items of five tracked; all three requested work items are delivered and verified.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| `package-lock.json` describes no packages, so `npm ci` exits 1 while `package.json` declares `express` | A lockfile-strict pipeline cannot install or start the service | Repository owner | 1 h |
| `README.md:6` and `:30`, and the manifest `description`, still describe a dependency-free, single-endpoint server | An operator following them starts nothing: `Cannot find module 'express'` | Repository owner | 1.5 h |
| No automated tests, runner or CI exist in the repository | Both route contracts, the 404 family and the failure containment are unguarded against future edits | Repository owner | 7 h |
| The declared `^5.0.0` floor admits express 5.0.0 and 5.0.1, whose pinned trees carry advisories, and no lockfile pins resolution | An explicit downgrade would ship known advisories; installs are not reproducible | Repository owner | 0.5 h |
| The failure path's post-headers branch (`res.destroy()`) is not exercised against the shipped handler | One branch of the 500 path is unverified by any check | Repository owner | Included in the suite above |

## 1.5 Access Issues

No access issues identified. The dependency resolves from the public npm registry without a token, and the service needs no database, credential or third-party API.

## 1.6 Recommended Next Steps

1. [High] Regenerate `package-lock.json` so `npm ci` succeeds and dependency resolution is pinned.
2. [High] Add an automated suite and a `test` script covering both route contracts, the 404 family, the access line and the containment.
3. [Medium] Reconcile `README.md` lines 6 and 30 and the manifest `description`, including the install step.
4. [Medium] Stand up CI — install, `node --check`, the HTTP gate, an advisory check — plus a deployment runbook.
5. [Low] Raise the express floor to `^5.3.0` once resolution is pinned.

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|---|---|---|
| Express dependency declaration and manifest integrity | 1.5 | Adds the single `dependencies` field holding `express` at `^5.0.0` (`package.json:13`) while `main`, `scripts.start`, `engines`, the keyword list and `package-lock.json` stay as they were. |
| Express app, route registration and frozen route-table entry | 2.5 | Defines the app once, registers `GET /good-evening` and adds the app as the second frozen entry in `ROUTES` (`server.js:10-16`), with the app created above the table so the `const` binding is initialised before the table references it. |
| Dispatch, access-log and failure-containment integration | 5 | Gives the Express app dispatch's continuation and moves the former catch body into `handleFailure` (`server.js:71-86, 102-119`), so one containment covers the synchronous path and route-handler failures alike while every request still logs before routing. |
| Preserving `/hello`, the 404 family, lifecycle and entry points | 3.5 | Keeps the greeting route, the catch-all, the configuration constants, module state, port resolution, binding and the SIGINT shutdown identical in behaviour (`server.js:22-69, 122-196`). |
| Contract verification against live processes | 2.5 | Exercises status, media type, exact body bytes, headers, the 404 family, the access line, the containment (including a forced handler failure) and every exit code against running servers. |
| Package-manager and rule verification | 1 | Confirms npm installs the one dependency without writing either manifest, that `npm start`, `node .` and `node server.js` all reach the same program, and that the script set is untouched. |
| **Total** | **16** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|---|---|---|
| Lockfile reconciliation so lockfile-strict installs work | 1 | High |
| Automated regression suite for the delivered contracts | 4 | High |
| Operator documentation reconciliation: `README.md`, manifest description, install step | 1.5 | Medium |
| CI pipeline: install, syntax check, HTTP gate, advisory check | 3 | Medium |
| Deployment configuration and runbook | 3 | Medium |
| Express range floor raise once resolution is pinned | 0.5 | Low |
| **Total** | **13** | |

# 3. Test Results

The repository ships no test framework, runner or `test` script, and the change forbids adding one. Verification therefore ran as a whole-package HTTP gate: a `bash` + `curl` harness that starts the real server, asserts every observable contract against it, and exits non-zero on any mismatch. The run behind these figures executed **83 assertions, 83 passed, 0 failed**. No coverage instrumentation is bound to the project, so the Coverage column records instrumentation rather than a percentage.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Build and syntax check | `node --check` | 2 | 2 | 0 | Not instrumented | `server.js` parses cleanly and emits no output; this is the project's entire build |
| Existing `GET /hello` contract | bash + curl gate | 7 | 7 | 0 | Not instrumented | The pre-existing greeting keeps its status, media type without charset, length, body and absent `ETag` |
| `GET /good-evening` contract and conditional request | bash + curl gate | 11 | 11 | 0 | Not instrumented | The new route answers 200 with `text/plain`, exactly 13 bytes, one LF and no CR; query and conditional variants behave |
| Dispatch, method matching and the 404 family | bash + curl gate | 31 | 31 | 0 | Not instrumented | Only the one method-and-path pair is served; every variant, non-GET method and unmatched target keeps the plain-text 404 |
| Failure containment | bash + curl gate, incl. a forced handler throw | 11 | 11 | 0 | Not instrumented | Malformed targets and handler failures answer a plain-text 500 with no internals, and the process keeps serving |
| Access log and concurrency | bash + curl gate | 4 | 4 | 0 | Not instrumented | Exactly one ISO-8601 line per handled request, written before routing, including under 20 concurrent requests |
| Lifecycle, ports and exit codes | bash + curl gate | 9 | 9 | 0 | Not instrumented | Startup line, loopback-only bind, `EADDRINUSE`, invalid `PORT`, SIGINT shutdown and port release all hold |
| Manifest and repository integrity | bash + curl gate, npm | 8 | 8 | 0 | Not instrumented | `express` is the only dependency, the entry points are intact and only the two planned files differ from the base commit |

**Not Covered.** None of the above runs automatically on a future edit: no test file, runner or `test` script exists in the repository, so a change to `sendText`, the route table or the dispatch continuation would be caught by review alone. Four behaviours carry no executed check at all:

- The failure path's post-headers branch (`res.destroy()` at `server.js:80-83`) — a throw raised after headers are committed — was exercised only against an instrumented copy of the handler, never against the shipped handler, which cannot throw.
- The default-port path (`PORT` unset, falling back to 3000) was not exercised on this host; the `PORT`-override path and the documented default constant were.
- No browser rendering exists to verify: both routes return plain text and the project has no user interface.
- SIGINT forwarding from `npm start` to the child process is untested by design; npm does not forward the signal, and the program is signalled directly.

# 4. Runtime Validation & UI Verification

Every line below was driven against a running process on this host; nothing is inferred from reading source.

- ✅ **Start-up and binding** — `npm start`, `node .` and `PORT=<p> node server.js` each print `Server listening on port <p>` from the listen callback and bind `127.0.0.1` only.
- ✅ **`GET /hello`** — 200, `text/plain` without charset, `Content-Length: 11`, `Hello world`, no `ETag`, no `X-Powered-By`.
- ✅ **`GET /good-evening`** — 200, `text/plain; charset=utf-8`, `Content-Length: 13`, `Good evening` plus exactly one LF and zero CR bytes.
- ✅ **Unmatched targets** — `/`, `/invalid`, `/hello/`, `/Hello`, `/good-evening/`, `/Good-evening`, `/good-evening/extra`, `//hello` and every non-GET method answer the server's own 404 `Not Found` in 9 plain-text bytes.
- ✅ **Error containment** — a malformed request target and an instrumented handler throw both answer 500 `Internal Server Error` in 21 bytes with one stderr line, no stack frames or paths, and the process keeps serving.
- ✅ **Access log** — one ISO-8601 line per request written before routing; 20 concurrent requests produced exactly 20 lines.
- ✅ **Shutdown and exit codes** — SIGINT exits 0 with one `Server shutting down` and releases the port; a second bind and an invalid `PORT` each exit 1 with a single message.
- ⚠ **Installation** — `npm install --no-save --no-package-lock` installs 65 packages, resolves express 5.3.0, audits 0 vulnerabilities and leaves both manifests byte-identical, but `npm ci` exits 1 against the tracked zero-package lockfile.
- ⚠ **Framework-served response detail** — the Express route carries `charset=utf-8`, an `ETag` (so a matching `If-None-Match` answers 304) and `X-Powered-By: Express`, unlike the hand-written routes.
- ❌ **Never exercised at runtime** — the post-headers failure branch (`res.destroy()`), the default-port binding path on this host, and any UI rendering, since the project has no user interface.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| Deliverable | Benchmark | Status | Progress | Evidence |
|---|---|---|---|---|
| `express` declared as the sole dependency | Dependency hygiene | ✅ Pass | Complete | `package.json:13`; dependency keys are exactly `['express']` |
| Dependency imported and load-bearing | No dead declarations | ✅ Pass | Complete | `server.js:2`; boot fails with `Cannot find module 'express'` without it |
| New route contract | API contract fidelity | ✅ Pass | Complete | `server.js:11`; 200, `text/plain`, 13 bytes, single LF |
| Existing route untouched | Regression safety | ✅ Pass | Complete | `server.js:14, 54-65`; identical status, headers and body |
| No root route; catch-all 404 preserved | Scope discipline | ✅ Pass | Complete | `ROUTES` holds two entries; `/` answers the plain-text 404 |
| Dispatch, logging and containment integration | Observability and error isolation | ✅ Pass | Complete | One access line per request; handler failures answer the plain-text 500 |
| Error responses disclose no internals | Security (CWE-209) | ✅ Pass | Complete | 21-byte `Internal Server Error`; no frames, paths or framework page |
| Manifest fields and entry points preserved | Backward compatibility | ✅ Pass | Complete | `main` and `scripts.start` byte-identical; all three launch paths serve both routes |
| Documentation and lockfile untouched | Change-direction compliance | ✅ Pass | Complete by direction | `README.md` and `package-lock.json` byte-identical to the base commit |
| No tests, tooling, hardening or environment configuration added | Scope discipline | ✅ Pass | Complete | No `app.use`, `app.set`, `NODE_ENV`; no test script or runner |
| Smallest possible diff | Change economics | ⚠ Partial | Partial | `server.js` +34/−15 against a planned +5/0; the surplus is the containment work |
| npm as package manager of record (Rule 1) | Tooling compliance | ✅ Pass | Complete | npm installs the dependency; `npm run` lists only `start → node server.js` |

## 5.2 AAP & Rule Divergences and Gaps

| What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|
| §0.5 totals the change as 5 added lines in `server.js`, 0 deletions | +34/−15 in `server.js` and +2/−1 in `package.json` (`git diff 1b53a21..HEAD`) | §0.3 requires the access log and 500 containment to enclose the new route; a two-argument dispatch cannot deliver that, so the containment had to be extended | None to any contract; the surplus is additive error-handling work | None — reverting would reopen a stack-disclosure path |
| §0.3 describes dispatch calling `route.handler(req, res)` | `route.handler(req, res, continuation)` at `server.js:102` | Same cause: the continuation is the only way a handler failure reaches the file's own plain-text 500 | None; the plain handlers ignore the third argument | None |
| §0.5 caps the change at five added lines, with no function split | The former catch body was extracted into `handleFailure(res, error)` at `server.js:71-86` | Both the synchronous catch and the framework error path now share one containment instead of duplicating 15 lines | Improves maintainability; no behaviour change | None |
| §0.5's contract rows cover `GET /good-evening`, `GET /hello`, `GET /` and the log line only | The pathological target `/x/../good-evening` (sent with `--path-as-is`) now answers the file's plain-text `404 Not Found` instead of Express's HTML 404 page | Supplying the continuation removes Express's own response writer; without a response in the no-error branch the exchange would hang | Status unchanged (404); the body is now consistent with every other 404 | None |
| §0.5's check commands use `localhost:3000` | Every runtime check used a dedicated high port instead | The execution environment forbids the default port on a host shared by dozens of concurrent builds and allocates each run its own block of ten ports; those instructions outrank the plan's example URLs | None; the port is not part of any contract | None — sanctioned by the execution environment |

**The line-total departure is the one structural difference from the plan, and it is deliberate.** `server.js` grew by 34 lines and lost 15 rather than gaining five, because the route's failures had to reach the file's own plain-text 500. Express builds its own `finalhandler` when a request listener is handed no continuation; that handler renders `err.stack` as HTML whenever the environment is not `production`, and no `NODE_ENV` is set anywhere in the repository. A forced throw against the two-argument form returned 2035 bytes of HTML naming absolute filesystem paths and internal frames; the delivered form returns 21 bytes of `Internal Server Error` with one stderr line. A maintainer tempted to restore a five-line diff would restore that disclosure (`server.js:71-86, 102-112`).

**The dispatch call form changed for the same reason, and it is harmless.** The third argument is the `next` callback Express expects; `handleHello` and `handleNotFound` are declared `(req, res)` and ignore it, so the greeting route and the catch-all behave identically. The one thing to preserve in future edits is the pairing: the app must stay a route-table handler invoked through dispatch with its continuation, and must never be mounted with `http.createServer(app)` or `app.use`, or the access line and the containment both stop enclosing it (`server.js:102-112`).

**The function extraction keeps one failure path, not two.** The former `catch` body moved verbatim into `handleFailure`, so the synchronous `try`/`catch` at `server.js:117-119` and the framework error branch at `server.js:105-107` call the same code: same stderr message, same `writableEnded` guard, same post-headers teardown, same 21-byte body. The cost is a wider diff than the plan budgeted; the alternative was duplicating fifteen lines of containment and letting the two copies drift (`server.js:71-86`).

**One pathological request target now answers a different body, with the same status.** `/x/../good-evening` normalises onto the registered path, so dispatch invokes the Express app; the framework's router matches no layer and calls the continuation with no error, which now answers the file's plain-text `404 Not Found` instead of Express's HTML page. The status is unchanged, the new body matches every other 404, and the exchange always terminates. Anyone writing a client that special-cases dot-segment targets should expect the plain-text body (`server.js:110-111`).

**The port substitution is sanctioned by the execution environment.** The plan's examples address `localhost:3000`, but the environment forbids the default port on a host shared by dozens of concurrent builds and allocates each run its own block of ten ports; every check in this assessment used a port from such a block. No contract depends on the port number — status, media type, body bytes, log format, exit codes and shutdown behaviour are what were asserted, and the documented default of 3000 remains the constant in `server.js:4`.

# 6. Risk Assessment

Risks are forward-looking: what can still go wrong once this code is deployed.

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| A lockfile-strict pipeline cannot build or start the service: `npm ci` exits 1 because `package-lock.json` declares no packages | Operational | High | High | Install with `npm install --no-package-lock` until the lockfile is regenerated; make regeneration the first release task | Open — accepted by direction |
| Installations are unpinned: `^5.0.0` re-resolves to the newest 5.x on every install and no lockfile pins the result | Security | Medium | Medium | Regenerate the lockfile, then raise the floor to `^5.3.0` and add an advisory check to CI | Open |
| The declared range admits express 5.0.0 and 5.0.1, whose pinned `qs` and `cookie` versions carry advisories | Security | Medium | Low | Reachable only by an explicit downgrade; pin resolution and re-audit | Open — today's resolution audits 0 |
| No automated test or CI exists, so an edit to `sendText`, the route table or the dispatch continuation could regress either route silently | Technical | High | Medium | Add the regression suite and CI pipeline listed in Section 2.2 | Open |
| The containment depends on dispatch supplying the continuation; mounting the app with `http.createServer(app)` or dropping the argument restores framework stack pages | Technical | Medium | Low | The comment at `server.js:103-104` records the constraint; assert the plain-text 500 in the suite | Mitigated in code, unverified by a test |
| Both routes are unauthenticated, no security headers are sent, and the Express route discloses `X-Powered-By` | Security | Medium today, High if exposed | Low | Keep the `127.0.0.1` bind; terminate TLS, headers and rate limits at a fronting proxy; settle the authentication posture before any external exposure | Open — by direction |
| The access log writes the raw request target verbatim, so a credential placed in a query string would be persisted to stdout | Security | Medium | Low | Nothing in the application accepts a secret today; add redaction if a future route takes tokens in the query | Accepted |
| `README.md` and the manifest `description` contradict the deployed server | Operational | Medium | High | Reconcile both in the next change permitted to touch documentation | Open |

# 7. Visual Project Status

Completion and remaining effort, on the same hours basis as Sections 1.2 and 2.2.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (16h)" : 16
    "Remaining Work (13h)" : 13
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pie3': '#A8FDD9', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Remaining Work by Priority
    "High (5h)" : 5
    "Medium (7.5h)" : 7.5
    "Low (0.5h)" : 0.5
```

Remaining work is concentrated in two items — the automated regression suite (4 h) and the CI pipeline (3 h) — because the delivered contracts are currently protected by review alone. Delivered work is concentrated in the dispatch and containment integration (5 h of the 16 h completed), which is where the change's risk of regression also sits.

# 8. Summary & Recommendations

**What was delivered.** `server.js` gained a second route served by Express and registered in the file's existing frozen route table, and `package.json` gained a single `dependencies` field declaring express at `^5.0.0`. `GET /good-evening` answers 200 with `text/plain` and exactly 13 bytes of `Good evening\n`; `GET /hello` still answers its 11-byte `Hello world` with the same headers and no `ETag`; every other path, method and malformed target keeps the plain-text response it produced before. The work went beyond the literal line budget in one place: the Express route's failures now reach the file's own plain-text `500 Internal Server Error` instead of a framework page that would publish a stack trace, which required giving the app dispatch's continuation and sharing one containment between both error paths (`server.js:71-86, 102-119`).

**What was verified.** An 83-assertion HTTP gate run against live processes passed with zero failures, covering the build, both route contracts down to individual body bytes, the 404 family and every non-GET method, the access line and its accounting under concurrency, the failure containment including a forced handler throw, the lifecycle and each exit code, and the manifest and repository integrity. What remains uncovered is stated plainly in Section 3: no check runs automatically on a future edit, the post-headers teardown branch is unexercised against the shipped handler, and the default-port binding path was not exercised on this host. The delivered state is **55% complete** — 16 h completed of 29 h total, with 13 h remaining.

**The critical path to production** is short and unglamorous: regenerate `package-lock.json` so a lockfile-strict install works and resolution is pinned (1 h), add the automated regression suite that pins both contracts and the containment (4 h), then the CI pipeline that runs install, `node --check`, the HTTP gate and an advisory check (3 h). Reconciling `README.md` and the manifest description (1.5 h) belongs on the same release train because the current text tells an operator there is nothing to install, and following it produces `Cannot find module 'express'` instead of a running server. Raising the express floor to `^5.3.0` (0.5 h) and writing the deployment runbook (3 h) close the list.

**Production readiness.** The delivered change is production-ready in its own scope: it compiles with no output, the dependency installs cleanly with zero advisories, the server boots through three entry points, serves both routes and the whole 404 family from one process with one access line per request, survives malformed targets and oversized headers without leaking internals or dying, and shuts down cleanly on SIGINT while failing loudly on a busy port or an invalid `PORT`. Two caveats travel with it. Deployment must install with `npm install --no-package-lock` rather than `npm ci` until the lockfile is regenerated. And the inherited posture is unauthenticated with no security headers, so the loopback bind is the control that matters until a fronting proxy supplies TLS, headers and rate limiting.

# 9. Development Guide

### System Prerequisites

- **Node.js 22.23.5** (any 22.x at or above 22.12.0, or 20.x at or above 20.20.2). The manifest declares `engines.node ">=18.0.0"`. Check with `node -v`.
- **npm 11.21.3** for dependency installation. Check with `npm -v`.
- Nothing else: no compiler, bundler, database, cache, message queue, container, `.env` file or configuration file. The application is `server.js`, a single CommonJS program of about 200 lines. A shell with `curl` and `lsof` is enough to follow this guide.

### Install Dependencies

Run from the repository root:

```bash
npm install --no-save --no-package-lock
```

Expected output (abridged): `added 65 packages, and audited 66 packages` … `found 0 vulnerabilities`. Verify the resolved version and that neither tracked manifest changed:

```bash
node -e "console.log(require('express/package.json').version)"   # 5.3.0
git status --porcelain -- package.json package-lock.json           # no output
```

Use this exact command. `npm ci` fails because the tracked `package-lock.json` describes no packages (`npm error code EUSAGE … Missing: express@5.3.0 from lock file`), and a bare `npm install` rewrites the tracked lockfile, which this change must not do.

### Build and Syntax Check

There is no build step; the compile equivalent is Node's own parser:

```bash
node --check server.js    # exit 0, no output
```

### Start the Server

```bash
PORT=8080 node server.js      # direct
PORT=8080 npm start           # through scripts.start
PORT=8080 node .              # through main
```

All three start the same program. The startup line is printed from the `listen` callback, so wait for it before sending traffic:

```
Server listening on port 8080
```

The process binds `127.0.0.1` only and reads exactly one input, `PORT` (integer 1024–65535; unset means 3000). Pick a port that is free on your machine; the examples here use 8080 rather than the default so they never collide with a default-port service.

### Verify the Running Service

```bash
curl -s -i http://127.0.0.1:8080/hello          # 200, text/plain, Content-Length: 11, no ETag
curl -s    http://127.0.0.1:8080/hello          # Hello world
curl -s -i http://127.0.0.1:8080/good-evening   # 200, text/plain; charset=utf-8, Content-Length: 13
curl -s    http://127.0.0.1:8080/good-evening | od -An -c
#   G   o   o   d       e   v   e   n   i   n   g  \n      (13 bytes, one LF, no CR)
curl -s -i http://127.0.0.1:8080/               # 404, text/plain, Content-Length: 9, Not Found
curl -s -i -X POST http://127.0.0.1:8080/hello  # 404 Not Found — methods match exactly
curl -s -o /dev/null -w '%{http_code}\n' --request-target 'http://[' http://127.0.0.1:8080/
#   500   (the file's own plain-text containment), and the server keeps serving afterwards
```

Each request appends exactly one line to the server's stdout in `<ISO-8601> <METHOD> <target>` form.

### Whole-Package Gate

The assertions behind Section 3, copy-pasteable. It starts the server, checks every contract, and fails loudly on a mismatch. The log file it writes sits in the repository root and is untracked scratch — delete it when you are done.

```bash
P=8080; LOG=server-$P.log
fail=0; ck(){ [ "$2" = "$3" ] || { echo "FAIL $1: expected [$2] got [$3]"; fail=1; }; }
node --check server.js || exit 1
PORT=$P node server.js > "$LOG" 2>&1 & pid=$!
for _ in $(seq 1 100); do grep -q "Server listening on port $P" "$LOG" && break; sleep 0.1; done
ck startup "Server listening on port $P" "$(head -1 "$LOG")"
ck hello-status 200 "$(curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:$P/hello)"
ck hello-body "Hello world" "$(curl -s http://127.0.0.1:$P/hello)"
ck hello-clen 11 "$(curl -s -i http://127.0.0.1:$P/hello | tr -d '\r' | awk 'tolower($1)=="content-length:"{print $2}')"
ck ge-status 200 "$(curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:$P/good-evening)"
ck ge-clen 13 "$(curl -s -i http://127.0.0.1:$P/good-evening | tr -d '\r' | awk 'tolower($1)=="content-length:"{print $2}')"
ck ge-bytes 13 "$(curl -s http://127.0.0.1:$P/good-evening | wc -c | tr -d ' ')"
for t in / /invalid /hello/ /Hello /good-evening/; do
  ck "status$t" 404 "$(curl -s -o /dev/null -w '%{http_code}' --path-as-is http://127.0.0.1:$P$t)"
  ck "body$t" "Not Found" "$(curl -s --path-as-is http://127.0.0.1:$P$t)"
done
ck post-hello 404 "$(curl -s -o /dev/null -w '%{http_code}' -X POST http://127.0.0.1:$P/hello)"
ck head-ge 404 "$(curl -s -o /dev/null -w '%{http_code}' -I http://127.0.0.1:$P/good-evening)"
ck malformed 500 "$(curl -s -o /dev/null -w '%{http_code}' --request-target 'http://[' http://127.0.0.1:$P/)"
ck alive 200 "$(curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:$P/hello)"
before=$(grep -cE '^[0-9]{4}-' "$LOG"); curl -s -o /dev/null http://127.0.0.1:$P/good-evening
ck one-line-per-request 1 "$(( $(grep -cE '^[0-9]{4}-' "$LOG") - before ))"
PORT=$P node server.js > /dev/null 2>&1; ck eaddrinuse 1 $?
kill -INT $pid; wait $pid; ck sigint-exit 0 $?
ck shutdown-line "Server shutting down" "$(tail -1 "$LOG")"
PORT=abc node server.js > /dev/null 2>&1; ck invalid-port 1 $?
ck dependency-keys "[ 'express' ]" "$(node -e "console.log(Object.keys(require('./package.json').dependencies))")"
[ $fail -eq 0 ] && echo "GATE PASS" || echo "GATE FAIL"
```

### Stop the Server

```bash
kill -INT <pid>                 # prints "Server shutting down", closes within about a second, releases the port
lsof -iTCP:8080 -sTCP:LISTEN    # empty once it has stopped
```

Send SIGINT to the node process, not to the `npm start` wrapper: npm does not forward the signal to its child.

### Troubleshooting

| Symptom | Cause | Resolution |
|---|---|---|
| `Error: Cannot find module 'express'` and exit 1 | Dependencies were never installed, or `node_modules` was removed | Run `npm install --no-save --no-package-lock` |
| `npm error code EUSAGE … Missing: express@5.3.0 from lock file` | `npm ci` against the tracked zero-package lockfile | Use the install command above; `npm ci` is not a working path until the lockfile is regenerated |
| `npm error Missing script: "test"` and exit 1 | The project ships no `test` script | Expected, not a regression — run the whole-package gate instead |
| `Invalid PORT value "abc". PORT must be an integer between 1024 and 65535.` | `PORT` was set to something non-numeric, out of range, or empty | Set an integer in range, or unset it to fall back to the documented default |
| `Failed to start server: port <p> is already in use (EADDRINUSE).` | Another process holds the port | Pick a free port or stop the other process |
| `curl: (7) Failed to connect` although the server is running | The server binds `127.0.0.1` only | Address it as `127.0.0.1`, not as the host's external address |
| `/good-evening` answers 404 | The running process is an older copy of the file, or the request used another method | Restart from the delivered `server.js`; only `GET` is registered |
| `git status` shows `?? node_modules/` | The repository has no `.gitignore` | Leave it untracked; never commit `node_modules` or a rewritten lockfile |

# 10. Appendices

## A. Command Reference

| Purpose | Command |
|---|---|
| Install the dependency | `npm install --no-save --no-package-lock` |
| Compile check (the whole build) | `node --check server.js` |
| Start (direct / npm script / main) | `PORT=<p> node server.js` · `PORT=<p> npm start` · `PORT=<p> node .` |
| New route contract | `curl -s -i http://127.0.0.1:<p>/good-evening` |
| Existing route contract | `curl -s -i http://127.0.0.1:<p>/hello` |
| Catch-all 404 | `curl -s -i http://127.0.0.1:<p>/` |
| Method rejection | `curl -s -o /dev/null -w '%{http_code}' -X POST http://127.0.0.1:<p>/hello` |
| Failure containment probe | `curl -s -o /dev/null -w '%{http_code}' --request-target 'http://[' http://127.0.0.1:<p>/` |
| Declared dependencies | `node -e "console.log(Object.keys(require('./package.json').dependencies))"` |
| Script listing | `npm run` |
| Release the port check | `lsof -iTCP:<p> -sTCP:LISTEN` |
| Stop | `kill -INT <pid>` |

## B. Port Reference

| Item | Value |
|---|---|
| Listening port | One TCP port, supplied by `PORT` |
| Address bound | `127.0.0.1` only (constant `HOST`, `server.js:7`) |
| Default when `PORT` is unset | `3000` (constant `DEFAULT_PORT`, `server.js:4`) |
| Accepted range | Integer 1024–65535 inclusive; anything else exits 1 |
| Validation | Digits-only test first, then integer and range check (`server.js:22-48`) |
| Conflict behaviour | `EADDRINUSE` exits 1 with `Failed to start server: port <p> is already in use (EADDRINUSE).` |

## C. Key File Locations

| Path | Role |
|---|---|
| `server.js` | The entire application: routing table, dispatch, response funnel, failure containment, port resolution and shutdown |
| `package.json` | Manifest: `main`, `scripts.start`, `engines.node`, keywords and the single `dependencies` field |
| `package-lock.json` | Tracked lockfile; it declares no packages and predates the dependency, so `npm ci` cannot use it |
| `README.md` | Operator guide; its dependency and framework statements predate this change and are now stale |
| `blitzy/documentation/` | Prior-generation project document; inert, read by nothing |
| `100Pages.pdf`, `demo.jpg`, `sample.doc`, `industry.csv`, `test.py.txt`, `test.txt.txt` | Tracked sample fixtures; inert, read by nothing |
| `LoginTest.java` | Tracked orphan that does not compile (`LoginTest.java:7`) and belongs to no build target |

## D. Technology Versions

| Component | Version | Notes |
|---|---|---|
| Node.js | 22.23.5 | Manifest floor is `>=18.0.0`; `closeIdleConnections` is feature-detected for 18.2+ |
| npm | 11.21.3 | Package manager of record; installs the one dependency |
| express | 5.3.0 resolved, `^5.0.0` declared | Sole runtime dependency; 65 packages installed, 0 advisories |
| bash, curl, lsof | Host shell tools | Used to drive and observe the HTTP surface |
| Build toolchain | None | No bundler, compiler, linter, formatter, test runner or CI configuration exists |

## E. Environment Variable Reference

| Variable | Read by | Effect |
|---|---|---|
| `PORT` | `server.js:178` via `resolvePort` | Listening port; integer 1024–65535; unset falls back to 3000; invalid values exit 1 |
| `NODE_ENV` | Not read by the application | Express reads it for its own defaults: with `production`, `X-Powered-By` is suppressed. Status, media type and body are unaffected |

No credential, token, connection string or feature flag is read anywhere in the code.

## F. Developer Tools Guide

- **Parser check**: `node --check server.js` is the project's entire build and lint step; both are silent on success.
- **HTTP probing**: `curl -s -i` shows status and headers; `curl -s | od -An -c` proves exact body bytes, which matters for the 13-byte contract.
- **Process control**: `lsof -iTCP:<p> -sTCP:LISTEN` identifies the listener to signal; `ss -ltn` gives the same view.
- **Manifest inspection**: `npm pkg get dependencies scripts main` and `node -e "require('./package.json')"` read the manifest without editing it.
- **What does not exist**: no test runner, no lint or format configuration, no type checker, no CI workflow, no `.gitignore`. `npm test` exits 1 by design.

## G. Glossary

| Term | Meaning in this project |
|---|---|
| Route table (`ROUTES`) | The frozen array of `{ method, path, handler }` entries that dispatch searches; the Express app is one entry |
| Dispatch (`handleRequest`) | The single request entry point: log, parse the target, match exactly, invoke the handler, contain failures |
| Response funnel (`sendText`) | The hand-written writer that sets `content-type: text/plain` and an exact `Content-Length`; serves `/hello` and the catch-all |
| Containment (`handleFailure`) | The one failure path: stderr message, `writableEnded` guard, post-headers teardown, plain-text 500 |
| Continuation | The `next` callback dispatch hands the Express app so its failures return to the file's containment instead of a framework page |
| Access line | The single stdout line per handled request, `<ISO-8601> <METHOD> <target>`, written before routing |
| Framework default | A header or behaviour Express adds unless configured: `charset=utf-8`, `ETag`, `X-Powered-By` |

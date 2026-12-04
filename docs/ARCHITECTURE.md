# QSCAN Architecture

Design version 0.2. Implementation 0.1.0a1 follows this design with the deviations listed in [CHANGES.md](CHANGES.md): an in-process scan runner instead of Celery, SQLite by default, and browser printing instead of server-side PDF.

QSCAN is one Python codebase that runs as two processes, the API and the workers, around PostgreSQL as the single source of truth. Plugins run inside workers and can reach the network only through a scope-enforcing network layer called ScopedNet.

## Contents

1. [Design principles](#1-design-principles)
2. [Components](#2-components)
3. [Repository structure](#3-repository-structure)
4. [Scan lifecycle](#4-scan-lifecycle)
5. [Reliability mechanics](#5-reliability-mechanics)
6. [Scope enforcement and safety](#6-scope-enforcement-and-safety)
7. [Audit log](#7-audit-log)
8. [Access control](#8-access-control)
9. [API surface](#9-api-surface)
10. [Deployment](#10-deployment)
11. [Technology choices](#11-technology-choices)

## 1. Design principles

Seven rules drive every other decision in this repository.

1. **Facts, judgements and verdicts are separate layers.** Plugins record what they saw (Observations) with raw Evidence. A pure function turns Observations into Findings using a versioned ruleset. A second pure function turns Findings into compliance verdicts. Changing a rule re-evaluates stored scans without touching the network.
2. **An algorithm's property is not a control's verdict.** SHA-256 is quantum-SAFE as a property, yet it fails a CNSA 2.0 control that requires SHA-384. RSA-2048 is classically acceptable today and quantum-BROKEN. QSCAN stores both and never collapses them into one colour.
3. **Every number traces to bytes.** Each figure in the UI or report resolves to Findings, then Observations, then an Evidence blob addressed by its SHA-256. No evidence, no number. This is how "no placeholder or mock data" is enforced by the schema, not by policy.
4. **Every finding is PASS or FAIL.** A check that could not be decided is not a finding. It is a coverage gap with a reason code, it is retried automatically, and it stops the scan from being marked complete. Nothing undecided is ever shown as PASS.
5. **Completeness is enforced, not hoped for.** Every target, port, plugin and declared check forms a coverage matrix. A scan is COMPLETE only when every cell has reached a decided state. See [RESULTS_AND_VERDICTS.md](RESULTS_AND_VERDICTS.md).
6. **Safety lives in the network layer.** Plugins never open sockets. They receive a scoped network handle from the core, which checks scope, rate limits and writes the audit log before any packet leaves. A buggy plugin cannot reach an out-of-scope host.
7. **Anything that changes is data.** Algorithm catalogue, compliance controls, deadlines, CRQC scenarios and score weights are versioned YAML. Every result is stamped with the versions it was computed under, so a 2026 report can be reproduced in 2028.

## 2. Components

```mermaid
flowchart TB
    UI["Web UI<br/>React + TypeScript strict"]
    CLI["CLI (qscan)<br/>scan, doctor, audit verify, ruleset validate"]
    API["API (FastAPI)<br/>Pydantic v2, RBAC, server-sent events"]
    PG[("PostgreSQL<br/>source of truth")]
    RD[("Redis<br/>task transport, rate-limit buckets")]
    EV[("Evidence store<br/>raw bytes keyed by SHA-256")]

    subgraph W["Celery workers"]
        ORCH["Orchestrator<br/>coverage matrix, checkpoints, gap sweep"]
        PLUG["Plugins<br/>TLS, SSH, PKI, IKE, Kerberos"]
        ENG["Engines (pure)<br/>risk, verdicts, Mosca, scoring"]
        OUT["Outputs<br/>CBOM, JSON, CSV, PDF via Chromium"]
    end

    NET["ScopedNet<br/>scope check, DNS pinning, rate limits"]
    RULES["Rulesets (YAML, versioned)<br/>catalogue, controls, deadlines, scenarios"]
    AUD["Audit log<br/>hash-chained, JSONL mirror"]
    TGT["Targets<br/>authorized hosts or the Docker lab"]

    UI -- "HTTPS + SSE" --> API
    CLI -- "HTTPS" --> API
    API --> PG
    API -- "enqueue" --> RD
    API -- "read" --> EV
    RD -- "tasks" --> W
    W <--> PG
    W -- "write blobs" --> EV
    PLUG -- "every socket" --> NET
    NET -- "probes" --> TGT
    NET -- "logs" --> AUD
    RULES -- "load" --> ENG
```

| Component | Responsibility | Never does |
| --- | --- | --- |
| Web UI | Displays scans, findings, verdicts, evidence, demonstrations | Computes any number itself |
| CLI | Scripted scans, `doctor`, audit verification, ruleset validation | Bypasses the API for scans |
| API | Validates input, enforces roles, streams progress | Opens connections to targets |
| PostgreSQL | Stores scans, coverage matrix, observations, findings, verdicts, scores, audit chain | Holds raw evidence bytes |
| Redis | Moves tasks to workers, holds rate-limit token buckets | Holds any result (losing Redis loses time, never data) |
| Evidence store | Immutable, content-addressed raw bytes, redacted before write | Stores private keys or ticket cipher text |
| Orchestrator | Builds the coverage matrix, schedules tasks, runs the gap sweep, finalizes the scan | Marks a scan COMPLETE with open gaps |
| Plugins | Discover endpoints, collect observations, describe what they saw | Open sockets directly or decide algorithm risk |
| Engines | Classify algorithms, compute findings, verdicts, Mosca, scores | Perform I/O |
| Outputs | CBOM, report, exports | Recompute anything, they read stored results |
| ScopedNet | The only network path, enforcing scope, rate, halt flag, audit | Follow redirects or new names without re-checking scope |

## 3. Repository structure

Rulesets sit outside the Python package so auditors can review and version them without reading code.

```text
qscan/
├── backend/
│   ├── pyproject.toml              # uv-managed, hashes pinned in uv.lock
│   ├── qscan/
│   │   ├── core/
│   │   │   ├── models/             # Pydantic v2 domain models
│   │   │   ├── scope/              # scope loader, ScopeGuard, DNS pinning
│   │   │   ├── net/                # ScopedNet: the only way to open a socket
│   │   │   ├── audit/              # hash-chained audit log and verifier
│   │   │   ├── evidence/           # content-addressed evidence store, redactor
│   │   │   └── config.py
│   │   ├── plugins/
│   │   │   ├── base.py             # Plugin protocol, registry, contract
│   │   │   ├── servicedetect/      # identifies the protocol on every open port
│   │   │   ├── tls/  ssh/  kerberos/  pki/  ike/  cbomkit/
│   │   ├── engine/
│   │   │   ├── catalog/            # algorithm catalogue loader
│   │   │   ├── risk/               # quantum and classical classification
│   │   │   ├── verdicts/           # control verdicts and aggregation
│   │   │   ├── mosca/
│   │   │   └── scoring/
│   │   ├── scans/
│   │   │   ├── matrix.py           # coverage matrix
│   │   │   ├── orchestrator.py     # task graph, checkpoints
│   │   │   ├── sweep.py            # gap sweep and retries
│   │   │   ├── reconcile.py        # cross-checks after collection
│   │   │   └── finalize.py         # completion invariant
│   │   ├── workers/                # Celery app and task wrappers
│   │   ├── api/                    # FastAPI routers, auth, SSE
│   │   ├── outputs/                # cbom/, report/, export/
│   │   ├── db/                     # SQLAlchemy 2 models, Alembic migrations
│   │   └── cli/                    # Typer: scan, doctor, audit, ruleset, export
│   └── tests/
│       ├── unit/  property/  fuzz/  contract/
│       ├── integration/  golden/  accuracy/  chaos/
│       └── fixtures/               # recorded handshakes for doctor self-test
├── frontend/
│   ├── src/
│   │   ├── api/                    # generated from OpenAPI, never hand-edited
│   │   ├── features/               # overview, scans, findings, assets, compliance, risk, trends, demo, settings
│   │   ├── charts/                 # chart specs shared with the report route
│   │   └── components/
│   └── e2e/                        # Playwright specs
├── rulesets/
│   ├── catalog/algorithms.yaml     # every algorithm, all its names, quantum and classical status
│   ├── compliance/                 # one file per framework
│   ├── sources/                    # source registry, text snapshots, hashes
│   ├── deadlines.yaml
│   ├── scenarios/crqc.yaml         # CRQC timeline scenarios for Mosca
│   └── scoring/v1.yaml
├── lab/
│   ├── docker-compose.lab.yml
│   ├── services/                   # one folder per lab service
│   ├── ground-truth.yaml           # hand-written expected results
│   └── scope.lab.yaml
├── deploy/                         # docker-compose.yml, Dockerfiles, image digests
├── docs/
│   └── adr/                        # architecture decision records
└── .github/workflows/
```

Two rules keep this honest:

- The frontend API client is generated from the backend OpenAPI schema, and CI fails if the committed client is stale.
- A lint rule bans `socket`, `ssl`, `asyncio.open_connection`, `requests`, `httpx` and raw `impacket` transports inside `plugins/`. The only path to the network is `core/net`.

## 4. Scan lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending: scope valid and in window
    Pending --> Preflight
    Preflight --> Discovery: test_connection per plugin
    Discovery --> ServiceDetection: every in-scope IP and port
    ServiceDetection --> Collection: matrix built
    Collection --> Reconciliation
    Reconciliation --> GapSweep: open gaps exist
    Reconciliation --> Evaluation: no open gaps
    GapSweep --> Evaluation
    Evaluation --> Finalize
    Finalize --> Complete: zero gaps
    Finalize --> Incomplete: gaps remain, each with reason and fix hint
    Pending --> Failed: fatal error
    Collection --> Stopped: operator stop or halt flag
    Stopped --> Collection: resume
    Incomplete --> GapSweep: operator re-runs gaps
```

1. **Pending.** Validate the scope file and its time window, write the Scan, audit it.
2. **Preflight.** Run `test_connection()` for each plugin. Results appear in the UI immediately as Connected, Degraded or Failed with a reason and fix hint.
3. **Discovery.** Probe every in-scope IP against the port policy in the scope file. Every port is recorded as open, closed or filtered.
4. **Service detection.** Identify the protocol on every open port, so TLS on a non-standard port is never missed. Each identified service creates rows in the coverage matrix.
5. **Collection.** One task per endpoint and plugin. Each writes observations and the state of every declared check, then checkpoints.
6. **Reconciliation.** Cross-checks that catch silent misses, for example a certificate seen over TLS that is missing from the PKI inventory.
7. **Gap sweep.** Every gap with a retryable reason is re-run with longer timeouts, a lower rate and, where one exists, an alternative method.
8. **Evaluation.** Plugin `evaluate()`, then the risk engine, then verdicts, Mosca and scores. Pure and re-runnable.
9. **Finalize.** COMPLETE only if the coverage matrix has zero gaps. Otherwise INCOMPLETE, and every report and screen carries an "incomplete coverage" marking listing each gap.

Details of steps 3 to 9 are in [RESULTS_AND_VERDICTS.md](RESULTS_AND_VERDICTS.md).

## 5. Reliability mechanics

| Mechanism | How |
| --- | --- |
| Single source of truth | PostgreSQL. Redis only moves tasks. |
| Idempotent tasks | Task key = scan, plugin, endpoint, check-set hash. Observation keys are deterministic, so a re-run replaces rather than duplicates. |
| Resumable scans | `qscan scan resume` re-queues every task not marked done. Celery runs with late acknowledgement. |
| Retries | Exponential backoff with jitter, 3 attempts, only for `TransientError`. Then the gap sweep tries again with relaxed settings. |
| Timeouts | Connect, per probe and per task. All configurable, all recorded on the evidence. |
| Rate limiting | Token buckets per host and global, enforced inside ScopedNet, so no plugin can exceed them. |
| Re-evaluation | `qscan reevaluate <scan> --ruleset <version>` recomputes findings and verdicts from stored observations with zero network traffic. |
| Schema safety | Pydantic validation on every input and output. Versioned database schema with Alembic migrations, tested up and down. |
| Never silent | Every failure becomes a coverage gap with a reason code and fix hint, visible in UI and report. |

## 6. Scope enforcement and safety

A scan without a valid, in-window scope file does not start. Scope is checked at four points, and the last one, at socket-open time, cannot be bypassed. Example: [examples/scope.example.yaml](../examples/scope.example.yaml).

| Point | Check | On failure |
| --- | --- | --- |
| Load | Schema valid, window open, authorization hash present | Refuse to start, log `scope.rejected` |
| Discovery | Every candidate filtered against include and exclude lists. Exclusions always win. | Drop from targets, log `scope.filtered` |
| Socket open (ScopedNet) | Resolve the name, check the name and every resolved IP, pin the IP for that connection to defeat DNS rebinding, check rate limit and halt flag | Raise `OutOfScope`, task fails loudly, log `scope.blocked` |
| Demonstration | Re-validate scope, window and the per-check allowlist at run time | Button disabled with reason, API returns 403 |

Redirects, SNI names, SRV records and certificate SAN names are treated as new candidates. They pass through the same filter and are never followed automatically. SAN names that are out of scope are still listed in the report as "observed, not tested" so the client knows they exist.

### Safe demonstrations

Each demonstration is a registered check that declares its limits: maximum connections, maximum bytes, read-only, and `captures_secret_material: false`. The registry rejects any check that declares otherwise.

- **TLS and SSH:** a handful of handshakes, bounded by the per-host rate limit. No renegotiation loops, no connection floods.
- **Kerberos:** only the engagement's own test account and a designated canary SPN. Encrypted ticket parts are discarded before storage, only the encryption type and flags are kept. No roastable material reaches the evidence store.
- **IKE:** no aggressive-mode PSK hash capture. If a responder answers in aggressive mode, QSCAN records that fact and drops the hash payload.

A redactor runs on every evidence blob before it is written, removing private keys, ticket cipher text and session secrets.

### Halt

`qscan scan stop` and the UI stop button set a halt flag that ScopedNet checks before every connection. In-flight probes finish, nothing new starts.

## 7. Audit log

Every action writes one entry: scan start and stop, every connection, every demonstration, every export, every login, every ruleset change. Each entry holds the timestamp, actor, engagement ID, scope file hash, action, target, result, and the hash of the previous entry.

The log is stored in PostgreSQL and mirrored to an append-only JSONL file. `qscan audit verify` re-walks the hash chain. Every report prints the chain head hash, so a client can confirm nothing was edited after the fact.

## 8. Access control

| Role | Can |
| --- | --- |
| admin | Manage users, rulesets, branding |
| operator | Create and run scans, run demonstrations |
| auditor | Read everything, export reports, verify the audit log |

A demonstration needs the operator role and a confirm dialog naming the exact target and check.

## 9. API surface

Every response body is a Pydantic model, so the OpenAPI schema is exact and the generated TypeScript client is typed end to end.

| Area | Endpoints |
| --- | --- |
| Engagements | `POST /engagements` (upload scope), `GET /engagements/{id}` |
| Scans | `POST /scans`, `GET /scans/{id}`, `POST /scans/{id}/resume`, `POST /scans/{id}/stop`, `POST /scans/{id}/sweep`, `GET /scans/{id}/events` (SSE) |
| Coverage | `GET /scans/{id}/coverage` (full matrix), `GET /scans/{id}/gaps` |
| Findings | `GET /findings` (filter, sort, search, paginate), `GET /findings/{stable_id}/history` |
| Verdicts | `GET /verdicts?scan=&framework=`, `GET /verdicts/{control_id}?scan=` (with failing findings and evidence) |
| Assets and evidence | `GET /assets/{id}`, `GET /evidence/{sha256}` |
| Demonstrations | `POST /demonstrations`, `GET /demonstrations/{id}/events` |
| Analytics | `GET /scores`, `GET /trends` |
| Outputs | `GET /exports/{scan}.cbom.json`, `GET /exports/{scan}.json`, `GET /exports/{scan}.csv`, `POST /reports`, `GET /reports/{id}` |
| Operations | `GET /health`, `GET /health/plugins`, `GET /audit` |

## 10. Deployment

`deploy/docker-compose.yml` runs the full stack. The lab is a separate compose file so it can never be started by accident on a client network.

| Service | Image | Notes |
| --- | --- | --- |
| `api` | `qscan-backend` | Uvicorn, read-only root filesystem |
| `worker` | `qscan-worker` | Same code plus pinned OpenSSL 3.5, Chromium for PDF, needs UDP for IKE |
| `frontend` | `qscan-frontend` | Static build served by nginx |
| `postgres` | `postgres` pinned by digest | Volume for data |
| `redis` | `redis` pinned by digest | No persistence needed |
| `evidence` | Local volume, S3-compatible store optional | Content-addressed |

All base images are pinned by digest. Builds are reproducible from the lock files.

## 11. Technology choices

| Concern | Choice | Reason |
| --- | --- | --- |
| Language | Python 3.12 | Brief requirement, strong protocol and crypto libraries |
| API | FastAPI + Pydantic v2 | Typed models drive validation and OpenAPI |
| Database | PostgreSQL + SQLAlchemy 2 + Alembic | Transactions for the coverage matrix and audit chain, versioned migrations |
| Task queue | Celery + Redis (decision D2) | Late acknowledgement, retry backoff, fan-out for resumable scans |
| Certificate parsing | pyca/cryptography | Mature X.509 parsing |
| Raw TLS, SSH, IKE probes | QSCAN's own builders and parsers, fuzzed | Library scanners cannot offer every legacy and PQ codepoint in one probe |
| Full PQ handshakes | Pinned OpenSSL 3.5 | Real ML-KEM key shares for confirmation |
| AD and Kerberos | impacket through a ScopedNet transport shim | Most complete Kerberos and LDAP tooling in Python |
| Frontend | React, TypeScript strict, Vite, TanStack Query and Table | Typed, fast, testable |
| Component library | Mantine recommended (decision D1) | Theming, dark mode, accessible primitives |
| Charts | Apache ECharts | Same chart spec renders in the browser and in the PDF |
| PDF | Headless Chromium printing the report route | Report graphs are the UI graphs |
| End-to-end tests | Playwright + axe | Real browser, accessibility checks |
| Fault injection | Toxiproxy | Proves network faults become gaps, never PASS |

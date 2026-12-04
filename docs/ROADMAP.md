# QSCAN Roadmap and Decisions

Updated for release 0.1.0a3. See CHANGES.md for what 0.1.0a2 and 0.1.0a3 added (hosts registry, readiness report, rebuilt compliance mapping, New scan form, mandatory MFA, hardening).

Each phase ships only when its tests pass in CI. The TLS vertical slice (brief step 2) and the SSH plugin are done. The remaining work adds coverage layers, so that "complete" covers more of the organization, and closes the deviations listed in [CHANGES.md](CHANGES.md).

## Phases

```mermaid
flowchart TB
    M0["M0 Design approval<br/>Done"]
    M1["M1 Foundations<br/>Done: scope guard, ScopedNet, audit chain, evidence store, coverage matrix, doctor, installer"]
    M2["M2 TLS vertical slice<br/>Done: service detection, TLS collector with ML-KEM hybrids, verdicts, web UI, CBOM, report"]
    M4["M4 SSH<br/>Done early"]
    M3["M3 Readiness views<br/>Next: Mosca asset groups, trends across scans, migration burn-down, safe Demonstrate button"]
    LAB["Docker lab<br/>Next: vulnerable services, ground truth file, golden tests, precision and recall in CI"]
    subgraph P["Remaining protocol plugins"]
        direction LR
        M5["M5 PKI file import"] --> M6["M6 IKE / IPsec"] --> M7["M7 Kerberos / AD"]
    end
    subgraph L["New coverage layers"]
        direction LR
        H["Host collector<br/>Linux SSH, Windows WinRM"] --> T["Passive traffic import<br/>pcap, Zeek"] --> C["Cloud collector<br/>AWS, Azure, GCP"]
    end
    M8["M8 Release 1.0<br/>Celery workers optional, Alembic migrations, server-side PDF"]

    M0 --> M1 --> M2 --> M4 --> M3
    M3 --> LAB --> P --> L --> M8
```

| Phase | Status | Gate |
| --- | --- | --- |
| M0 Design | Done | Design approved |
| M1 Foundations | Done | Scope, audit and doctor tests green |
| M2 TLS vertical slice | Done | Integration tests against real OpenSSL and fake hybrid servers, CBOM schema validation, verdict truth table |
| M4 SSH | Done | SSH integration test |
| M3 Readiness views | Next | UI tests for asset groups and trends |
| Docker lab | Next | Lab scan with zero undecided checks, golden file, precision and recall 1.00 |
| M5 PKI, M6 IKE, M7 Kerberos | Planned | Each with its lab service, integration and golden tests |
| Host, traffic, cloud layers | Planned | Each with its own permissions page section and tests |
| M8 Release 1.0 | Planned | Full CI including install test on Kali, Ubuntu and Debian runners |

## Decisions

| ID | Decision | Outcome |
| --- | --- | --- |
| D1 | UI component library | **Decided:** Mantine 9, with IBM Plex Sans and Mono bundled locally |
| D2 | Task queue | **Changed for the alpha:** in-process asyncio runner. Celery stays an option for multi-scanner deployments in 1.0. |
| D3 | CBOM version | **Decided:** CycloneDX 1.6, validated against the official schema in CI |
| D4 | AES-128 quantum rating | **Decided:** WEAKENED, low severity, fails only controls that require 256-bit (CNSA 2.0) |
| D5 | Score weights | **Decided for v1:** as in DESIGN.md, revisit after the first real engagement |
| D6 | ENISA publications to map | Open |
| D7 | Licence | **Decided:** PolyForm Perimeter 1.0.1 |
| D8 | Default CRQC scenario | Open, needed for M3 (Mosca) |
| D9 | Optional lab pieces | RDP collector included. Windows ADCS VM documented, not built. |
| D10 | Ruleset reviewer | Open: every citation is marked pending review until a named reviewer confirms it |
| D11 | National NIS2 transposition | Open |
| D12 | Repository visibility | Owner's choice |
| D13 | Default port policy | **Decided:** `standard` (about 70 crypto and admin ports), `all` and `custom` available |

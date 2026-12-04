# Results and Verdicts

Design version 0.2 (pre-build).

This document answers two questions:

- **Part A:** How does QSCAN make sure it gets **all** results, and never silently misses something?
- **Part B:** How does QSCAN decide, for every control, whether the target is **COMPLIANT or NON-COMPLIANT**?

Short answer: every target, port, plugin and check is a cell in a coverage matrix that must be filled before a scan can be called complete, and every compliance control has machine-checkable criteria that always produce a verdict.

## Contents

- [Part A. Getting all results](#part-a-getting-all-results)
  - [A0. Coverage layers: what "all" means](#a0-coverage-layers-what-all-means)
  - [A1. Vocabulary](#a1-vocabulary)
  - [A2. The coverage matrix](#a2-the-coverage-matrix)
  - [A3. Eight completeness mechanisms](#a3-eight-completeness-mechanisms)
  - [A4. Gap reason codes](#a4-gap-reason-codes)
  - [A5. The completion invariant](#a5-the-completion-invariant)
  - [A6. How completeness is tested](#a6-how-completeness-is-tested)
- [Part B. Compliance verdicts](#part-b-compliance-verdicts)
  - [B1. Verdict states](#b1-verdict-states)
  - [B2. How a control is defined](#b2-how-a-control-is-defined)
  - [B3. Verdict truth table](#b3-verdict-truth-table)
  - [B4. Aggregation to asset group and organization](#b4-aggregation-to-asset-group-and-organization)
  - [B5. Future-dated requirements and deadlines](#b5-future-dated-requirements-and-deadlines)
  - [B6. Laws that do not name algorithms](#b6-laws-that-do-not-name-algorithms)
  - [B7. What every verdict carries](#b7-what-every-verdict-carries)
  - [B8. How verdicts are tested](#b8-how-verdicts-are-tested)

---

## Part A. Getting all results

### A0. Coverage layers: what "all" means

A network scan sees the cryptography that services offer to clients. It cannot see disk encryption, keystores, outbound connections, cloud keys or algorithms buried inside applications. So QSCAN states completeness **per layer**, and every scan and report lists which layers were covered and which were not.

| Layer | What it finds | Status | Access needed |
| --- | --- | --- | --- |
| Network services | TLS, STARTTLS, RDP and SSH on every open port | Available in v0.1 | None |
| Directory | Kerberos encryption types, LDAP signing, AD certificate templates | Planned | Standard domain user |
| Host configuration | Keystores, certificate stores, crypto configs, localhost-only services, installed crypto libraries | Planned | Read-only local account |
| Traffic | Outbound connections and the algorithms clients actually negotiate | Planned | None, client supplies captures |
| Cloud | KMS and Key Vault key types, cloud certificates, load balancer TLS policies | Planned | Read-only cloud role |
| Source code | Crypto API calls (via PQCA CBOMkit) | Planned | Repository access |

**COMPLETE means complete for the layers in scope.** A scan that covered only the network layer says so on the overview, the coverage page and the report appendix, so nobody mistakes a network scan for a full organization-wide inventory. Exact access per layer: [PERMISSIONS.md](PERMISSIONS.md).

### A1. Vocabulary

| Term | Meaning |
| --- | --- |
| **Check** | One question a plugin can answer, declared up front. Example: `tls.version.tls10_accepted`. |
| **Finding** | The answer to a check, applied to one asset. Always **PASS** or **FAIL**, always with evidence. |
| **Not applicable** | The check does not apply to this endpoint. Example: TLS 1.3 group checks on a server that does not speak TLS 1.3. Decided, with evidence of why. |
| **Gap** | The check could not be decided. Not a finding. Has a reason code and fix hint, is retried, and blocks COMPLETE. |

A check therefore ends in exactly one of four states: `PASS`, `FAIL`, `NOT_APPLICABLE`, or `GAP`. Only PASS and FAIL are findings. Nothing undecided is ever counted as PASS.

### A2. The coverage matrix

Before collection starts, the orchestrator builds a matrix with one cell per:

```text
target IP  x  port  x  identified service  x  plugin  x  declared check
```

Every cell starts as `PENDING` and must move to one of the four end states. The matrix lives in PostgreSQL, so it survives worker crashes and supports resume.

```mermaid
flowchart LR
    A["Scope file<br/>CIDRs, hosts, domains"] --> B["Discovery<br/>every IP x port policy"]
    B --> C["Service detection<br/>on every open port"]
    C --> D["Coverage matrix<br/>one cell per check"]
    D --> E["Collection"]
    E --> F["Reconciliation"]
    F --> G{"Any gaps?"}
    G -- "yes" --> H["Gap sweep<br/>relaxed settings, alternative method"]
    H --> I{"Gaps left?"}
    G -- "no" --> J["COMPLETE"]
    I -- "no" --> J
    I -- "yes" --> K["INCOMPLETE<br/>each gap listed with reason and fix"]
```

Coverage is reported as:

```text
coverage % = (PASS + FAIL + NOT_APPLICABLE cells) / all cells x 100
```

It is shown next to every score, on every screen, and on the report cover.

### A3. Eight completeness mechanisms

#### 1. Exhaustive discovery

Every in-scope IP is probed against the port policy in the scope file. The default policy is `standard`: all ports in the TLS, STARTTLS, SSH, LDAP, Kerberos, RDP and IKE port lists plus the top 1,000 TCP ports. `all` probes 1 to 65535. Every port is recorded as `open`, `closed` or `filtered`, with evidence. A filtered port is not a gap for crypto checks, but it is listed in the report so the client knows what could not be reached.

#### 2. Service detection on every open port

QSCAN does not trust port numbers. On every open TCP port it tries, in order: a direct TLS ClientHello, an SSH banner read, then STARTTLS dialogues chosen from any banner seen (SMTP, IMAP, POP3, FTP, LDAP), then RDP negotiation. TLS on 8443, 9443 or 10250 is found the same way as on 443. An open port where no cryptographic protocol is identified is listed as "open, no crypto protocol identified", so nothing disappears from the inventory.

#### 3. Exhaustive enumeration

| Protocol | What "all" means | How |
| --- | --- | --- |
| TLS versions | SSLv2, SSLv3, TLS 1.0, 1.1, 1.2, 1.3 | One probe per version. SSLv2 uses its own hello format. |
| TLS cipher suites | The full IANA TLS cipher suite registry plus known legacy and vendor codepoints, bundled with the catalogue | Offered in chunks to stay under ClientHello size limits. Server picks, the pick is removed, repeat until the server refuses. The refusal alert is recorded as proof the list is exhausted. |
| TLS groups | The full IANA supported groups registry, including hybrid and pure ML-KEM codepoints | TLS 1.3 ClientHello with an empty key_share. The server must name a group in a HelloRetryRequest or refuse. |
| TLS signature schemes | The full IANA signature scheme registry | Same remove-and-repeat method |
| Certificates | Every certificate in every chain, per SNI name in scope | Parsed fully, also fed to the PKI plugin |
| SSH | Everything the server advertises | SSH servers list all algorithms in KEXINIT, so one exchange is complete by protocol design. Host key size read once per host key type. |
| IKE | Every encryption, integrity, PRF and DH transform in the catalogue | One proposal per probe for IKEv2, main mode probes for IKEv1, bounded by rate limits |
| Kerberos | Every encryption type in the catalogue | One AS-REQ per etype for the test account |

#### 4. Unknown is never dropped

Any codepoint, OID or algorithm name not in the catalogue becomes a finding `catalog.unknown_algorithm` with result **FAIL** and the raw value as evidence. It cannot be silently ignored. A CI test fails if the lab produces any unknown algorithm, which forces the catalogue to be updated.

#### 5. Independent confirmation

Negotiated results from the raw probes are confirmed with a second implementation: a full OpenSSL 3.5 handshake for TLS, a real SSH client key exchange for SSH. If the two methods disagree, the cell becomes a gap with reason `INCONSISTENT_RESULT` and goes to the gap sweep. QSCAN never picks one answer quietly.

#### 6. Reconciliation after collection

| Cross-check | Catches |
| --- | --- |
| Every open port has a service-detection result | A port skipped by a crashed task |
| Every identified service has a result from its plugin | A plugin that never ran |
| Every certificate seen in any handshake is in the PKI inventory | A chain parsed by TLS but not evaluated |
| Every enumeration ended with a server refusal, not a timeout | A truncated cipher or group list |
| Probe count sent equals responses recorded plus documented timeouts | Lost results |

Any failed cross-check opens a gap.

#### 7. Gap sweep

After collection, every gap with a retryable reason is re-run with doubled timeouts, half the rate, and an alternative method where one exists (for example OpenSSL instead of the raw builder). An operator can trigger another sweep from the UI or with `qscan scan sweep <id>`.

#### 8. Completion invariant

See [A5](#a5-the-completion-invariant).

### A4. Gap reason codes

Every gap carries one code from a fixed list, a plain-language detail and a fix hint. Example subset:

| Code | Retryable | Fix hint shown |
| --- | --- | --- |
| `TCP_TIMEOUT` | Yes | Port filtered or host down. Confirm the scanner IP is allowed through the firewall. |
| `RATE_LIMITED_BY_TARGET` | Yes | Target throttled the scanner. Lower `per_host_rps` in the scope file. |
| `ENUMERATION_TRUNCATED` | Yes | The server stopped answering mid-list. Re-run the sweep at a lower rate. |
| `INCONSISTENT_RESULT` | Yes | Raw probe and OpenSSL disagree. Evidence for both is attached for manual review. |
| `DEPENDENCY_MISSING` | No | A required tool is missing. Run `qscan doctor`. |
| `AUTH_FAILED` | No | Credentials rejected. Check the credential reference in the scope file. |
| `PLUGIN_ERROR` | Yes | The collector hit an unexpected error on this one service (for example a malformed reply). The error is in the detail. The rest of the scan carries on. Report it if it repeats. |
| `ALL_VERSIONS_REFUSED` | Yes | The port answered TLS detection but refused every protocol version. Usually the server needs a host name (SNI): add it under `targets.hosts`. It may also need a client certificate. |
| `CERT_PARSE_FAILED` | No | The certificate could not be parsed. The raw bytes are in the evidence store. |
| `PLUGIN_NOT_ALLOWED` | No | The scope file does not allow the plugin for this service. |
| `RECONCILE_NOT_DISCOVERED` | Yes | The scan stopped before this host was port-scanned. Resume the scan. |
| `OUT_OF_SCOPE_REFERENCE` | No | The check needed a host outside scope. Extend the scope if it should be tested. |

### A5. The completion invariant

The finalizer applies one rule, and a database check constraint enforces the same rule so no code path can skip it:

> A scan can be marked `COMPLETE` only if every cell in its coverage matrix is `PASS`, `FAIL` or `NOT_APPLICABLE`.

Otherwise the scan is `INCOMPLETE`. In that case:

- Every screen showing a score or verdict shows a yellow "incomplete coverage" banner with the gap count.
- The PDF cover and every affected page carry an "INCOMPLETE COVERAGE" marking.
- The report has a Gaps section listing each gap with target, check, reason and fix hint.
- Scores are shown as a range (see [DESIGN.md](DESIGN.md#readiness-score)).

### A6. How completeness is tested

| Test | Proves |
| --- | --- |
| Lab full scan | Zero gaps and zero unknown algorithms on the lab, every run. Any gap fails CI. |
| Matrix test | The number of cells equals the number computed independently from ground truth. |
| Fault injection (Toxiproxy) | Dropped packets, added latency, connection resets and truncated responses each turn into a gap with the right reason code, get retried, and never become PASS. |
| Kill test | Killing a worker mid-scan, then resuming, produces the same golden output as an uninterrupted scan. |
| Non-standard port test | A lab TLS service on 8443 and an SSH service on 2222 are found and fully tested. |
| Truncation test | A lab service that stops answering after N cipher probes produces `ENUMERATION_TRUNCATED`, not a short list. |

---

## Part B. Compliance verdicts

### B1. Verdict states

Every applicable control gets exactly one verdict per asset, per asset group, and for the organization:

QSCAN is a readiness assessment. The UI and report therefore show these states as **Meets**, **Does not meet**, **Not assessed** and **Not applicable**: whether the observed configuration meets the technical criterion QSCAN derives from the article. They are not legal findings. The JSON and CSV exports keep the machine names below.

| Verdict | Shown as | Meaning |
| --- | --- | --- |
| **COMPLIANT** | Meets | Every requirement of the control was tested and passed. |
| **NON-COMPLIANT** | Does not meet | At least one requirement in force today failed. Failing findings and evidence are linked. |
| **NOT APPLICABLE** | Not applicable | The control does not apply to this organization profile or this asset. The reason is stated. |
| **NOT ASSESSED** | Not assessed | No requirement failed, but at least one could not be tested because of a gap. The gaps are listed. This state only exists while coverage is incomplete. On a complete scan every applicable control is COMPLIANT or NON-COMPLIANT. |

Each verdict also has a **deadline outlook** for requirements that come into force later (see [B5](#b5-future-dated-requirements-and-deadlines)).

### B1a. Requirements and evidence

Each control has a **kind**:

- **requirement**: the result counts towards the framework result.
- **evidence**: the article sets a risk-based duty with no fixed technical test, for example DORA RTS Article 6(4) (update cryptography as cryptanalysis develops), NIS2 Article 21(1) and GDPR Article 32(1) state of the art, Implementing Regulation 2024/2690 point 9.3, and NIST IR 8547's 2030 deprecation (which allows use with documented risk acceptance). QSCAN computes the same result but shows it as **Gap found** or **No gap found** for the assessor, and it never decides the framework result.

A control can also have its own applicability on top of the framework's, from the organization profile: `pqc_risk_tier` (high or medium, for the EU 2030 milestone), `dora_simplified_framework` (Title III of the DORA RTS replaces Articles 6 and 7), and `nis2_cir_2024_2690_entity` (the digital providers covered by the implementing regulation).

### B1b. Host results

Every host gets one result: **Ready** (something was assessed and every check passed), **Not ready** (at least one check failed), **Not fully assessed** (no failure, but some checks are undecided), **No TLS or SSH found** (open ports, none speaks TLS, SSH or STARTTLS), **No open ports**, or **Not scanned yet** (the scan stopped before the host was port-scanned). Only Ready counts as ready. A host with nothing to assess is never counted as ready.

### B1c. The hosts registry

The **Hosts** page is an asset registry with one row per host across all scans. When a scan finishes (complete or incomplete), each of its hosts updates the registry:

1. The host is matched to an existing entry by any shared host name, otherwise by IP address. A host with a different name on the same IP is a different entry.
2. A matched entry gets the new results, better or worse. The previous result is kept so the UI can show "Better than last scan" or "Worse than last scan".
3. A host seen for the first time is added.
4. Hosts that were not in the new scan keep their last results and the date they were last scanned.
5. A scan that started before the entry's current results never overwrites them.
6. Resuming a scan refreshes the entries it already wrote. Deleting a scan rebuilds the registry from the remaining scans.
7. An admin can remove hosts from the registry (**Remove from Hosts**). The removal is remembered with its time: results from scans that started before it are ignored, also when the registry is rebuilt. A scan that starts after the removal and finds the host adds it again as a new entry. Scans and evidence are never changed by a removal, and each removal is written to the audit log.

**Run again** creates a new scan with the same scope file, so a re-test after remediation is one click. The earlier scan stays as evidence until an admin deletes it. A scan whose time window has ended cannot be run again as it is: **Copy into a new scan** opens the form with the same targets and settings and a new window.

### B1d. The never-scan list

The never-scan list (Settings, Never scan, or `qscan never-scan`) holds IPs, ranges, subnets and host names that no scan may contact. Admins add entries directly or by ticking **Never scan these hosts again** when removing hosts from Hosts, which adds each host's IP address and host names. Every scan applies the list on top of its scope file's exclusions when it starts or resumes: a listed target is never contacted, appears under **Targets skipped** with the reason "on the never-scan list", and a host that a resumed scan had not port-scanned yet is dropped rather than reported as unfinished. Results already collected before an entry was added are kept as evidence. Every change to the list is written to the audit log.

### B2. How a control is defined

Each control in `rulesets/compliance/<framework>.yaml` holds its citation, its applicability, and a list of requirements. Each requirement points to one or more QSCAN rules. Full example: [examples/compliance.bsi-tr-02102-2.example.yaml](../examples/compliance.bsi-tr-02102-2.example.yaml).

```yaml
- id: bsi.tr02102-2.tls_versions
  title: "Only TLS 1.2 and TLS 1.3 are used"
  source: de.bsi.tr-02102-2.2026-01
  locator: { section: "<section number, filled during verification>" }
  excerpt: "<exact words copied from the official text>"
  criterion: >
    Every TLS endpoint accepts only TLS 1.2 or TLS 1.3.
  applicability:
    org: { benchmark_frameworks_enabled: true }
    asset: { has_protocol: tls }
  requirements:
    - rule: tls.version.sslv2_accepted       # FAIL here makes the control NON-COMPLIANT
    - rule: tls.version.sslv3_accepted
    - rule: tls.version.tls10_accepted
    - rule: tls.version.tls11_accepted
  informative:                               # shown beside the verdict, never changes it
    - rule: tls.kex.quantum_vulnerable
  citation_status: pending_review            # verified | pending_review
```

- **`criterion`** is the plain-language technical test. It is printed in the report beside the verdict, so a reader always knows exactly what was checked.
- **`requirements`** decide the verdict. **`informative`** rules are shown for context only.
- **`citation_status`** says whether a reviewer has confirmed the article and excerpt. It is shown as a badge. It never suppresses a verdict.

### B3. Verdict truth table

For one asset and one control, using requirements in force today:

| Requirement results | Verdict |
| --- | --- |
| Control not applicable to the org profile or this asset | NOT APPLICABLE |
| At least one FAIL | NON-COMPLIANT |
| No FAIL, at least one GAP | NOT ASSESSED |
| All requirements NOT_APPLICABLE | NOT APPLICABLE |
| All remaining requirements PASS (NOT_APPLICABLE ones ignored) | COMPLIANT |

Rows are evaluated top to bottom, the first match wins. The function is pure and is tested over every combination (see [B8](#b8-how-verdicts-are-tested)).

### B4. Aggregation to asset group and organization

| Asset verdicts within the group or organization | Aggregate verdict |
| --- | --- |
| Any NON-COMPLIANT | NON-COMPLIANT, with the count and list of failing assets |
| None NON-COMPLIANT, any NOT ASSESSED | NOT ASSESSED, with the list of unassessed assets |
| All applicable assets COMPLIANT | COMPLIANT |
| No applicable assets | NOT APPLICABLE |

The compliance score per framework is `COMPLIANT controls / applicable controls`, always shown with the counts behind it ("31 of 40 controls compliant, 9 non-compliant").

### B5. Future-dated requirements and deadlines

Some requirements only come into force later, for example NIST IR 8547 deprecating quantum-vulnerable public-key algorithms after 2030, or the EU roadmap's 2030 milestone for high-risk systems. A requirement can carry `effective_from`:

```yaml
requirements:
  - rule: tls.kex.quantum_vulnerable
    effective_from: 2031-01-01
```

A FAIL on such a requirement does not change today's verdict. It sets the **deadline outlook**:

| Today | Outlook | Shown as |
| --- | --- | --- |
| COMPLIANT | No future failures | COMPLIANT |
| COMPLIANT | Future-dated requirement fails | COMPLIANT, **becomes NON-COMPLIANT on 2031-01-01** (countdown) |
| NON-COMPLIANT | Any | NON-COMPLIANT |

The Overview deadline countdowns and the migration burn-down are built from these outlooks.

### B6. Laws that do not name algorithms

NIS2, DORA and GDPR require appropriate cryptography but do not list algorithms. QSCAN still gives a definite verdict for them, against an explicit technical criterion written in the ruleset. The report wording makes the basis clear:

> **NON-COMPLIANT:** GDPR Art. 32(1)(a), QSCAN technical criterion "personal data in transit uses no classically broken cryptography" (ruleset 2026.12.0). 3 assets fail: TLS 1.0 accepted, RC4 suites accepted.

This gives you a clear yes or no for every control, and it stays defensible because the criterion, the ruleset version and the evidence are printed with it. Changing the interpretation is a reviewed ruleset change, and old scans can be re-evaluated against it.

Frameworks are grouped by how binding they are for the client's profile:

| Group | Examples | Shown in |
| --- | --- | --- |
| Binding obligations | NIS2 and national transposition, NIS2 CIR 2024/2690 (digital sectors), DORA and RTS 2024/1774 (financial entities), GDPR | Compliance status |
| Roadmaps and recommendations | EU Coordinated PQC Roadmap | Compliance status, labelled "recommendation" |
| Benchmarks | NIST SP 800-131A and IR 8547, CNSA 2.0, BSI TR-02102, ENISA guidance | Benchmark view, verdicts computed the same way |

### B7. What every verdict carries

Example: [examples/verdict.example.json](../examples/verdict.example.json).

- Control ID, title, framework, and how binding it is
- Citation: source document, article or section, verbatim excerpt, link, citation status badge
- The plain-language criterion
- Verdict today and deadline outlook
- Every requirement with its result, and for each FAIL the failing findings with evidence links
- For NOT ASSESSED, every gap with its reason and fix hint
- Ruleset version and scan ID

### B8. How verdicts are tested

| Test | Proves |
| --- | --- |
| Exhaustive truth-table test | Every combination of requirement results (Hypothesis generated) maps to the verdict in B3 |
| Aggregation test | Group and organization verdicts follow B4 for every combination |
| Two-sided lab coverage | For every control, the lab contains at least one asset that is COMPLIANT and one that is NON-COMPLIANT. CI lists any control that is exercised only one way, so no control's logic goes untested. |
| Golden verdict matrix | The full verdict matrix for the lab scan is byte-identical to the approved snapshot |
| Ruleset gates | Every control has a criterion, at least one requirement, a valid source and locator, and an excerpt found verbatim in the source snapshot |
| Report test | Verdicts printed in the PDF equal verdicts in the database |

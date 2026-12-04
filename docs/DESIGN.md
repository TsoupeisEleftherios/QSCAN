# QSCAN Design

Design version 0.2. Implemented in 0.1.0a1 for the TLS, SSH and service layers. Read [ARCHITECTURE.md](ARCHITECTURE.md) first. Completeness and compliance verdicts are specified in [RESULTS_AND_VERDICTS.md](RESULTS_AND_VERDICTS.md).

## Contents

1. [Data model](#1-data-model)
2. [Plugin interface](#2-plugin-interface)
3. [Plugin designs](#3-plugin-designs)
4. [Risk engine](#4-risk-engine)
5. [Compliance ruleset and citation verification](#5-compliance-ruleset-and-citation-verification)
6. [User interface](#6-user-interface)
7. [Outputs](#7-outputs)

---

## 1. Data model

The chain is Evidence, Observation, CryptoUsage, Finding, Verdict. Each link holds the IDs of the one before it, which is what makes "every number traces to bytes" checkable.

```mermaid
erDiagram
    ENGAGEMENT ||--o{ SCAN : has
    ENGAGEMENT ||--|| ORG_PROFILE : has
    SCAN ||--o{ COVERAGE_CELL : tracks
    SCAN ||--o{ OBSERVATION : records
    ASSET_GROUP ||--o{ ASSET : groups
    ASSET ||--o{ ENDPOINT : exposes
    ENDPOINT ||--o{ COVERAGE_CELL : "checked in"
    OBSERVATION }o--o{ EVIDENCE : "backed by"
    OBSERVATION }o--o{ CRYPTO_USAGE : "normalized into"
    CRYPTO_USAGE ||--o{ FINDING : "evaluated as"
    COVERAGE_CELL ||--o| FINDING : "decided as"
    FINDING }o--o{ VERDICT : "feeds"
    SCAN ||--o{ VERDICT : produces
    SCAN ||--o{ SCORE_SNAPSHOT : produces
    FINDING ||--o{ DEMONSTRATION : "proved by"
```

| Entity | What it is | Key fields |
| --- | --- | --- |
| Engagement | One authorized job | scope file hash, window, authorization reference |
| OrgProfile | Facts that decide applicability | jurisdiction, sector, NIS2 entity class, DORA applies, US NSS, benchmark frameworks enabled |
| Scan | One run inside an engagement | status (`COMPLETE`, `INCOMPLETE`, ...), ruleset versions, coverage %, resumed_from |
| AssetGroup | A business grouping you define | business unit, data classification, shelf-life X (years), migration time Y (years) |
| Asset | A logical system | name, group, criticality 1 to 5, tags |
| Endpoint | A reachable service | IP, port, transport, identified protocol, STARTTLS variant, SNI |
| CoverageCell | One declared check on one endpoint | check ID, state (`PENDING`, `PASS`, `FAIL`, `NOT_APPLICABLE`, `GAP`), gap reason, attempts |
| ConnectionCheck | Result of `test_connection()` | Connected, Degraded or Failed, reason code, fix hint |
| Evidence | Immutable raw bytes | SHA-256 (primary key), media type, kind, redactions applied, collector version |
| Observation | One fact, no judgement | deterministic key such as `tls.group.accepted`, typed value, evidence IDs |
| CryptoUsage | One normalized use of an algorithm | role, catalogue algorithm ID, parameters, negotiated or only supported, observation IDs |
| Finding | One check decided on one asset | stable ID, PASS or FAIL, quantum class, vulnerable-to, threat model, severity, reason, remediation |
| Verdict | One control evaluated at asset, group or org level | control ID, verdict, outlook, requirement results, ruleset version |
| Demonstration | One live safe check | check ID, ordered steps, evidence per step, actor, outcome |
| ScoreSnapshot | A score at a point in time | level (asset, group, org), score, low and high bound, coverage, formula version |
| AuditEntry | One logged action | actor, action, target, result, previous hash |

### Finding

```python
class FindingResult(StrEnum):
    PASS = "pass"
    FAIL = "fail"

class CheckState(StrEnum):            # lives on CoverageCell, not on Finding
    PENDING = "pending"
    PASS = "pass"
    FAIL = "fail"
    NOT_APPLICABLE = "not_applicable"
    GAP = "gap"

class QuantumClass(StrEnum):
    SAFE = "safe"
    WEAKENED = "weakened"
    BROKEN = "broken"
    NOT_APPLICABLE = "n/a"

class VulnerableTo(StrEnum):
    SHOR = "shor"
    GROVER = "grover"
    CLASSICAL = "classical"
    MISCONFIG = "misconfig"

class ThreatModel(StrEnum):
    CONFIDENTIALITY_HNDL = "confidentiality_hndl"   # key exchange, encryption: harvest-now-decrypt-later applies
    AUTHENTICITY_FORGERY = "authenticity_forgery"   # signatures: exploitable only once a CRQC exists
    INTEGRITY = "integrity"                         # hashes, MACs

class Finding(BaseModel):
    model_config = ConfigDict(frozen=True, extra="forbid")

    stable_id: str              # sha256(rule_id|asset_id|endpoint_id|usage_key), identical across scans
    scan_id: UUID
    asset_id: UUID
    endpoint_id: UUID | None
    coverage_cell_id: UUID
    rule_id: str                # e.g. "tls.kex.quantum_vulnerable"
    rule_version: str
    usage_ids: list[UUID]
    result: FindingResult       # PASS or FAIL, nothing else
    quantum_class: QuantumClass
    vulnerable_to: set[VulnerableTo]
    threat_model: ThreatModel
    severity: Severity          # critical | high | medium | low | info
    title: str                  # "Key exchange uses X25519 only"
    reason: str                 # plain language, rendered from a template and stored facts
    remediation: list[RemediationStep]
    evidence_ids: list[Sha256]  # at least one, enforced by validator
    lifecycle: Lifecycle        # new | persisting | resolved | regressed, against the previous scan

    @field_validator("evidence_ids")
    @classmethod
    def must_have_evidence(cls, v: list[Sha256]) -> list[Sha256]:
        if not v:
            raise ValueError("a finding without evidence cannot exist")
        return v
```

- **`threat_model`** matters because harvest-now-decrypt-later only applies to confidentiality. A quantum-broken signature cannot be exploited retroactively, so it is weighted by the CRQC date, not by data shelf-life.
- **`stable_id`** hashes what was checked and where, never when. The same weakness has the same ID in every scan, which drives trends, burn-down and the "resolved since last scan" view.

---

## 2. Plugin interface

Every plugin implements the five methods from the brief, declares every check it can run up front, and gets no direct access to the network, the database or the clock. Declared checks become cells in the coverage matrix.

```python
class CheckSpec(BaseModel):
    id: str                            # "tls.version.tls10_accepted"
    description: str
    observation_keys: list[str]        # what collect() must produce to decide it
    applies_when: str | None           # e.g. "endpoint.protocol == 'tls'"

class PluginMeta(BaseModel):
    name: str                          # "tls"
    version: str                       # semver, stamped on every observation
    protocols: list[str]               # ["tls", "smtp+starttls", "rdp", ...]
    default_ports: list[PortSpec]
    requires_credentials: bool
    lab_gated: bool                    # needs an explicit scope grant (kerberos: true)
    checks: list[CheckSpec]
    demonstrations: list[DemoSpec]     # id, safety limits, step titles
    external_tools: list[ToolRequirement]   # e.g. openssl>=3.5, checked by doctor

class Plugin(Protocol):
    meta: PluginMeta

    async def test_connection(self, target: Target, ctx: PluginContext) -> ConnectionCheck: ...
    def discover(self, scope: ResolvedScope, ctx: PluginContext) -> AsyncIterator[Endpoint]: ...
    async def collect(self, endpoint: Endpoint, ctx: PluginContext) -> CollectionResult: ...
    def evaluate(self, obs: Sequence[Observation], catalog: AlgorithmCatalog) -> EvaluationResult: ...
    def demonstrate(self, demo_id: str, endpoint: Endpoint, ctx: PluginContext) -> AsyncIterator[DemoStep]: ...

class PluginContext:                   # built by the core, one per task
    net: ScopedNet                     # tcp(), udp(), tls_client(), resolve(): scope-checked and audited
    evidence: EvidenceWriter
    credentials: CredentialProvider
    limits: RateLimiter
    cancel: CancelToken
    log: BoundLogger

class CollectionResult(BaseModel):
    observations: list[Observation]
    cells: list[CellUpdate]            # one per declared check: decided state, or GAP with reason

class EvaluationResult(BaseModel):
    usages: list[CryptoUsage]
    protocol_findings: list[Finding]   # e.g. "downgrade sentinel missing"
```

**`evaluate()` is pure.** It takes no context, so it cannot do I/O. It turns protocol facts into normalized CryptoUsages and raises protocol-specific findings. Whether an algorithm is quantum-BROKEN is decided once, centrally, by the risk engine from the catalogue. Otherwise six plugins would each carry their own idea of what RSA-2048 means.

### Errors

| Error | Orchestrator action |
| --- | --- |
| `TransientError` | Retry with backoff, then gap sweep |
| `TargetRefused` | Record as evidence. Often this is the answer (a refused version is a decided PASS). |
| `AuthFailed` | Gap `AUTH_FAILED`, no retry |
| `OutOfScope` | Stop the task, alert, gap `OUT_OF_SCOPE_REFERENCE` |
| `ToolMissing` | Plugin Degraded, gap `DEPENDENCY_MISSING` |
| Any other exception | Gap `PLUGIN_ERROR` with stack trace, never swallowed |

### Rule naming

Rule IDs name the weakness, for example `tls.version.tls10_accepted` or `tls.kex.hybrid_not_preferred`. **PASS means the weakness is absent, FAIL means it is present.** This keeps every check readable the same way in tables, verdicts and the ground truth file.

### Plugin contract tests

A shared suite runs against every registered plugin (entry point group `qscan.plugins`):

- Every declared check produces a cell update on every lab endpoint where it applies.
- Every declared observation key is produced, and no undeclared key is produced.
- `evaluate()` is deterministic: same input, byte-identical output.
- No banned imports. Every reason code has a fix hint.

---

## 3. Plugin designs

### Service detection (runs before all protocol plugins)

On every open TCP port: direct TLS ClientHello, SSH banner, STARTTLS dialogues chosen from the banner, RDP negotiation. UDP 500 and 4500 for IKE. Result: an identified protocol per port, or "open, no crypto protocol identified". See [RESULTS_AND_VERDICTS.md A3](RESULTS_AND_VERDICTS.md#a3-eight-completeness-mechanisms).

### TLS (built first)

Raw ClientHello builder for enumeration, pinned OpenSSL 3.5 for full handshakes that need a real ML-KEM key share.

| Check | Technique | Evidence kept |
| --- | --- | --- |
| Protocol versions | One probe per version, SSLv2 to TLS 1.3 | Hello bytes and decoded JSON per probe |
| Cipher suites and server order | Full IANA registry offered in chunks. Record the pick, remove it, repeat until the server refuses. Per version. | Every round's offered list, pick, and the final refusal |
| Key exchange groups | TLS 1.3 ClientHello listing groups with an empty key_share. The server must answer with a HelloRetryRequest naming a group, or refuse. Detects X25519MLKEM768 (0x11EC), SecP256r1MLKEM768 (0x11EB), SecP384r1MLKEM1024 (0x11ED) and pure ML-KEM groups. | HRR or alert bytes |
| Hybrid preference | Full OpenSSL 3.5 handshake sending both X25519 and X25519MLKEM768 key shares. FAIL if the server picks classical while it supports hybrid. | Handshake transcript |
| Signature schemes | Full IANA registry, remove and repeat | Every round |
| Certificate chain | Every certificate: key type and size, curve, signature hash, validity, SAN, SHA-1 anywhere in the chain, expiry. Per in-scope SNI name. | DER of each certificate |
| Downgrade protection | Offer max TLS 1.2 to a TLS 1.3 server and check the RFC 8446 downgrade sentinel in ServerHello.random. Check TLS_FALLBACK_SCSV handling. | Both probes |
| STARTTLS and RDP | SMTP 25/587, IMAP 143, POP3 110, LDAP 389 extended operation, FTP AUTH TLS, RDP X.224 negotiation | Pre-TLS dialogue transcript |
| Confirmation | Negotiated version, suite and group re-checked with OpenSSL 3.5 | Transcript, disagreement opens a gap |

A TLS 1.3 server agreeing to TLS 1.2 when the client only offers 1.2 is normal behaviour. The FAIL is a missing downgrade sentinel or an ignored SCSV, which is what lets a man in the middle force the downgrade. The "Demonstrate" button shows exactly that, step by step.

### Other plugins (detailed further before each is built)

| Plugin | Technique | Key observations | Safe demonstration |
| --- | --- | --- | --- |
| SSH | Raw KEXINIT exchange, no authentication. Complete key exchange once per host key type to read key size. Confirmation with a real SSH client. | kex incl. mlkem768x25519-sha256 and sntrup761x25519-sha512, host key types and sizes, ciphers, MACs | Server completes kex with diffie-hellman-group1-sha1 when it is the only one offered |
| Kerberos / AD (lab-gated) | Authenticated with the test account only. LDAP reads plus one AS-REQ per etype. impacket through a ScopedNet transport shim. | KDC etypes, RC4 and DES, msDS-SupportedEncryptionTypes, LDAP signing and channel binding, ADCS template key algorithm and size | KDC issues an RC4-HMAC TGT for the test account. Ticket cipher text discarded before storage. |
| PKI | Certificates from other plugins, supplied files, ADCS CA objects. Optional CRL and AIA fetch, in scope only. | Weak keys and curves, SHA-1, validity length, root lifetime against the active CRQC scenario | None needed, the certificate is the evidence |
| IKE / IPsec | IKEv2 SA_INIT with one proposal per probe. INVALID_KE_PAYLOAD reveals the preferred group. IKEv1 main mode probes. RFC 9370 additional key exchange detection. | Versions, encryption and integrity transforms, PRFs, DH groups, ML-KEM additional key exchanges | Responder accepts modp1024 (group 2) |
| CBOMkit (optional) | Runs PQCA CBOMkit on supplied repositories, ingests its CBOM | Crypto API calls with file and line | None |

**Known risk:** impacket opens its own sockets. The transport shim that routes it through ScopedNet will be proven in isolation, with a test showing an out-of-scope connection is blocked, before the Kerberos plugin is started.

---

## 4. Risk engine

Three pure functions over the algorithm catalogue: classify each usage, apply Mosca per asset group, then score. All weights and thresholds live in YAML and are stamped on every result.

### Algorithm catalogue

One entry per algorithm, with every name it appears under (IANA codepoints, OpenSSL names, SSH names, IKE transform IDs, OIDs), so every plugin resolves to the same ID. Example: [examples/algorithms.example.yaml](../examples/algorithms.example.yaml).

### Classification rules

| Rule | Result |
| --- | --- |
| RSA, ECDH, ECDSA, EdDSA, finite-field DH, DSA | Quantum BROKEN (Shor) |
| AES-128 | Quantum WEAKENED (Grover), see decision D4 |
| AES-256, SHA-384 and above, ML-KEM, ML-DSA, SLH-DSA | Quantum SAFE |
| Hybrid KEM (X25519MLKEM768, SecP256r1MLKEM768, SecP384r1MLKEM1024, mlkem768x25519-sha256, sntrup761x25519-sha512) | Quantum SAFE if any component is SAFE |
| RSA below 2048 bits, SHA-1 signatures, MD5, RC4, DES, 3DES, export suites, DH below 2048 bits, SSL and TLS below 1.2 | Classical FAIL today |
| Downgrade sentinel missing, SCSV ignored, hybrid supported but not preferred, plaintext offered beside STARTTLS | FAIL (misconfiguration) |
| Algorithm not in catalogue | FAIL `catalog.unknown_algorithm` |

SHA-256 is quantum SAFE as a property, but CNSA 2.0 still fails it as a control. That is handled in the verdict layer, not here.

### Severity

| Condition | Severity |
| --- | --- |
| Classical FAIL on key exchange or encryption | Critical |
| Classical FAIL elsewhere, or misconfiguration FAIL | High |
| Quantum BROKEN, confidentiality, asset group at risk under Mosca | High |
| Quantum BROKEN, authenticity, trust anchor outlives the active CRQC scenario | High |
| Quantum BROKEN, other | Medium |
| Quantum WEAKENED | Low |

### Mosca's inequality

For each asset group you enter **X** (years the data must stay confidential) and **Y** (years the migration will take). **Z** (years until a cryptographically relevant quantum computer) comes from a named scenario in `scenarios/crqc.yaml`, each with its own source citation, and you choose which one is active.

- A group is **at risk** when X + Y > Z.
- The UI shows the slack, Z minus (X + Y), and the verdict under every scenario, not only the active one.
- Mosca applies only to findings whose threat model is confidentiality. For signatures the test is Y > Z, extended by the remaining validity of long-lived trust anchors such as a CA root.

### Readiness score

1. Each CryptoUsage earns points by quantum class: SAFE 1.0, WEAKENED 0.6, BROKEN 0.
2. Each usage is weighted by role: key exchange 3 (4 if its group is at risk under Mosca), signature or authentication 2, bulk cipher, MAC or hash 1.
3. Asset score = weighted mean x 100.
4. Caps: any classical FAIL caps the asset at 40. A misconfiguration FAIL caps it at 30.
5. Gaps widen the score into a range: the low bound treats undecided checks as BROKEN, the high bound as SAFE. On a COMPLETE scan the range collapses to one number.
6. Organization score = criticality-weighted mean of asset scores.

Every score opens a breakdown listing each contributing usage, its points and weight. Weights are a proposal (decision D5).

---

## 5. Compliance ruleset and citation verification

Verdict logic is in [RESULTS_AND_VERDICTS.md Part B](RESULTS_AND_VERDICTS.md#part-b-compliance-verdicts). This section covers how the ruleset is stored and how "never invent a reference" is enforced by CI.

### Files

| File | Job | Example |
| --- | --- | --- |
| `rulesets/sources/registry.yaml` | What each source document is, how binding it is, where its text snapshot is | [registry.example.yaml](../examples/registry.example.yaml) |
| `rulesets/compliance/<framework>.yaml` | Controls with citation, criterion, applicability, requirements | [compliance.bsi-tr-02102-2.example.yaml](../examples/compliance.bsi-tr-02102-2.example.yaml) |
| `rulesets/deadlines.yaml` | Every countdown date, tied to a source and locator | In the registry example |

### CI gates on the ruleset

1. Every control has a source, a locator (article, paragraph, point or section), a plain-language criterion and at least one requirement.
2. Every requirement points to an existing rule.
3. The excerpt is found verbatim, after whitespace normalization, in the source snapshot whose SHA-256 matches the registry. If it is not found, CI fails. A reference cannot be invented.
4. `citation_status: verified` requires a named reviewer and a date, and changes to it need approval from the designated CODEOWNER (decision D10).
5. Sources that cannot be redistributed (BSI and ETSI by default) are verified against a locally supplied copy by hash. Without that copy their citation status stays `pending_review`. Their verdicts are still computed.

### Initial anchors to verify

None enters the ruleset as `verified` until checked against the official text. See [SOURCES.md](SOURCES.md).

| Framework | Starting anchor | Binding |
| --- | --- | --- |
| EU PQC Roadmap | Milestones end 2026, end 2030, 2035 | Recommendation |
| NIS2 | Directive (EU) 2022/2555 Art. 21(2)(h), plus national transposition (decision D11) | Binding |
| NIS2 CIR | Implementing Regulation (EU) 2024/2690 Annex, section 9 | Binding for digital infrastructure and digital provider sectors |
| DORA | Regulation (EU) 2022/2554 Art. 9, Delegated Regulation (EU) 2024/1774 Art. 6 and 7 | Binding for financial entities |
| GDPR | Art. 32(1)(a) | Binding |
| NIST | SP 800-131A (revision to confirm), IR 8547 final (Oct 2026) | US guidance, benchmark |
| CNSA 2.0 | NSA advisory and FAQ timeline | Benchmark, binding only for US National Security Systems |
| BSI | TR-02102-1, -2 (TLS), -3 (IKEv2), version 2026-01 | German guidance, benchmark |
| ENISA | Publications to be chosen (decision D6) | Guidance |

---

## 6. User interface

Every number is a link to the findings behind it. Demo mode is a guided overlay on the real screens against the real lab, so it can never show data the product cannot produce.

| Screen | Route | What it answers | Main elements |
| --- | --- | --- | --- |
| Overview | `/` | How ready are we, and what is due when? | Org score and coverage, SAFE / WEAKENED / BROKEN split, classical FAIL count, verdict per framework, countdowns from `deadlines.yaml` |
| Scans | `/scans/:id` | Did we get everything? | Live progress, plugin status (Connected, Degraded, Failed) with fix hints, coverage matrix, gap list, "re-run gaps" button |
| Findings | `/findings` | What exactly is wrong? | Server-side table: asset, protocol, algorithm, key size, vulnerable to, severity, PASS/FAIL, data shelf-life, evidence link. Filters, search, saved views, CSV. |
| Asset | `/assets/:id` | Why is this system failing? | Tabs: Inventory, Findings, Evidence (transcript viewer), Verdicts, Demonstrate |
| Demonstration | drawer on Asset | Prove it live | Confirm dialog, steps streamed over SSE, evidence per step |
| Compliance | `/compliance` | Are we compliant, control by control? | Verdict matrix (controls x assets), framework totals, deadline outlooks, citation badges, heatmap by business unit |
| Control | `/compliance/:control` | Why is this control failing? | Citation and excerpt, criterion, each requirement result, failing findings with evidence |
| Risk timeline | `/risk` | When does exposure start? | Harvest-now-decrypt-later timeline per asset group: X, Y, CRQC scenario band, slack. Labelled "educational visualization, nothing is decrypted". |
| Trends | `/trends` | Are we improving? | Score over scans, risk by business unit, algorithm distribution, burn-down against deadlines |
| Settings | `/settings` | How is this configured? | Scope (read-only), org profile, asset groups with X and Y, CRQC scenario, ruleset versions, users, audit log |

Rules every screen follows:

- A page that shows a score or verdict also shows coverage, and the "incomplete coverage" banner when gaps exist.
- Empty states say why the data is empty and what to run. They never show zeros.
- Status always has an icon and a word as well as a colour.
- Light and dark themes. WCAG 2.2 AA target, Playwright runs axe on every screen in both themes.

---

## 7. Outputs

### CycloneDX CBOM

| QSCAN object | CycloneDX 1.6 representation |
| --- | --- |
| Algorithm in use | `cryptographic-asset`, assetType `algorithm`: primitive, parameter set, curve, mode, OID, NIST quantum security level |
| Certificate | assetType `certificate`: subject, issuer, validity, refs to signature algorithm and public key |
| Public key | assetType `related-crypto-material`: type, size, algorithm ref |
| TLS, SSH or IPsec endpoint | assetType `protocol`: type, version, cipher suites with algorithm refs |
| Asset and endpoint | `service` component, linked through `dependencies` |
| Quantum class, evidence hash, rule IDs | Namespaced `properties` (`qscan:quantum_class`, `qscan:evidence_sha256`) |

`bom-ref` values derive from stable IDs, so two CBOMs of the same estate diff cleanly. Every CBOM is validated against the official 1.6 JSON schema before it is written. The serializer is built so CycloneDX 1.7 can be added as an option (decision D3).

### PDF and HTML report

The PDF is a print of the same React report route the UI uses, rendered by headless Chromium, so report graphs are the UI graphs.

1. **Cover and executive summary:** org score, coverage, COMPLETE or INCOMPLETE, verdict per framework, top risks, nearest deadlines. Text is filled from templates with stored numbers, never free-written.
2. **Scope and method:** scope file hash, authorization reference, audit chain head hash, ruleset versions.
3. **Coverage:** matrix summary, and if incomplete, every gap with reason and fix hint.
4. **Graphs:** the same set as the Overview and Trends screens.
5. **Compliance verdicts:** per framework, every control with verdict, outlook, criterion, citation and failing assets.
6. **Findings:** by severity, each with reason, evidence excerpt, evidence hash and remediation.
7. **Migration roadmap:** classical FAILs first, then Mosca at-risk confidentiality, then long-lived trust anchors, then the rest, grouped into waves against `deadlines.yaml`.
8. **Appendix:** full evidence index with SHA-256 per item.

Branding (logo, colours, client name, classification marking) comes from a config file, so several report templates can sit side by side.

### Exports

- JSON: the full normalized model, with a published JSON Schema.
- CSV: the flat findings table and the flat verdict matrix.
- Every export ships with a SHA-256 manifest.

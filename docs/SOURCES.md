# Sources and Recent Changes

Ruleset 2026.12.1. Sources last checked on 4 December 2026.

## How each reference was checked

| Status | Meaning |
| --- | --- |
| **Text checked** (`verified`) | The article and the short excerpt shown in the UI and report were checked word for word against the official text. |
| **Location checked** (`locator_verified`) | The article and its meaning were checked against an official source. The wording is not quoted. |
| **Needs legal review** (`pending_review`) | Taken from secondary sources. A reviewer should confirm it before relying on it. The technical check still runs. |

## Legal and normative texts mapped

| Text | Articles used | Status |
| --- | --- | --- |
| [Directive (EU) 2022/2555 (NIS2)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) | Art. 21(2)(h) cryptography policy (requirement). Art. 21(1) state of the art, for quantum risk (evidence). | Art. 21(2)(h) text checked. Art. 21(1) needs legal review. |
| [Implementing Regulation (EU) 2024/2690](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj) | Annex points 9.2(a) and (b), approved protocols, algorithms and strength (requirement). Point 9.3, review against the state of the art (evidence). Only for the digital infrastructure and digital provider entities it lists. | Text checked |
| [Delegated Regulation (EU) 2024/1774 (DORA RTS on ICT risk management)](https://eur-lex.europa.eu/eli/reg_del/2024/1774/oj) | Art. 6(2)(a) and (c) encryption in transit and of internal connections. Art. 6(3) selection criteria based on leading practices. Art. 6(4) updating cryptography as cryptanalysis develops (evidence, this is where quantum risk sits). Art. 7(5) certificate renewal. Art. 7(4) certificate register, supported by the CBOM export. Title II only. | Art. 6 text checked. Art. 7(5) location checked. |
| [Regulation (EU) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) | Art. 32(1)(a) encryption of personal data, and the state of the art clause in Art. 32(1) (evidence for quantum risk). | Text checked |
| [Commission Recommendation (EU) 2024/1101](https://eur-lex.europa.eu/eli/reco/2024/1101/oj) and the [Coordinated Implementation Roadmap](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) (June 2025) | Start by end of 2026 with an inventory, high-risk use cases by end of 2030, as far as feasible by 2035. | 2030 milestone location checked on the [Commission's PQC page](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography). 2035 wording needs legal review. |
| [NIST IR 8547](https://doi.org/10.6028/NIST.IR.8547) (final, October 2026) | Sections 4.1.1 and 4.1.2: quantum-vulnerable signatures and key establishment deprecated after 2030 (evidence) and disallowed after 2035 (requirement). Hybrid key establishment stays allowed. | Text checked |
| [NIST SP 800-52 Rev. 2](https://doi.org/10.6028/NIST.SP.800-52r2) | Section 3.1 protocol versions and TLS 1.3. NIST announced a revision on 19 November 2026, and NIST's own summaries differ on whether TLS 1.3 support is required or recommended. | Needs legal review |
| [NIST SP 800-131A Rev. 2](https://doi.org/10.6028/NIST.SP.800-131Ar2) | Disallowed algorithms and key sizes. | Needs legal review |
| [BSI TR-02102](https://www.bsi.bund.de/dok/TR-02102-en) | TR-02102-1 (2026-01) hybrid key agreement after 2031 and signatures after 2035, TR-02102-2 TLS, TR-02102-4 SSH. | Needs legal review |
| [CNSA 2.0](https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/3148990/nsa-releases-future-quantum-resistant-qr-algorithm-requirements-for-national-se/) | AES-256, ML-KEM-1024 for web and cloud, exclusive use by 2033. | Needs legal review |

ENISA's [technical implementation guidance](https://www.enisa.europa.eu/sites/default/files/2025-06/ENISA_Technical_implementation_guidance_on_cybersecurity_risk_management_measures_version_1.0.pdf) (June 2025) for Implementing Regulation 2024/2690 is linked from the NIS2 framework as guidance. It is not mapped to separate controls.

## Background: what changed in 2025 and 2026

Several sources QSCAN relies on changed in 2025 and 2026, which is why the ruleset is versioned per source. The facts below come from search results and secondary reporting. The status of each reference in the ruleset is in the table above.

| Source | What changed | Effect on QSCAN |
| --- | --- | --- |
| [NIST IR 8547 final](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf), 27 Oct 2026 | Approved quantum-vulnerable public-key algorithms are deprecated after 2030 and disallowed after 2035, at every key size. The Nov 2024 draft only deprecated 112-bit parameter sets after 2030. ([CSA summary](https://labs.cloudsecurityalliance.org/research/csa-research-note-nist-ir8547-pqc-transition-20261030-csa-st/)) | NIST benchmark controls use the final text. RSA-3072 and P-256 get a 2031 deadline outlook. |
| BSI TR-02102-1 version 2026-01, Feb 2026 | Classical-only key agreement recommended only until end of 2031, classical-only signatures until end of 2035. ([summary](https://postquantum.com/security-pqc/bsi-tr-02102-cryptographic-guideline-update/)) | Adds a 2031 date. Deadlines are data, not hard-coded to 2026, 2030 and 2035. |
| BSI advisory on Classic McEliece, 2026 | Not recommended for new deployments after progress in cryptanalysis. ([it-daily](https://www.it-daily.net/?p=189852)) | The catalogue keeps a status per source and date, not one global SAFE flag. |
| [EU Coordinated Implementation Roadmap](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography), 23 Jun 2025 | Start transitioning by end of 2026, critical infrastructure by end of 2030, as much as feasible by 2035. A second NIS Cooperation Group deliverable is in progress. ([EC policy page](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography), [press release](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography)) | Matches the brief. The ruleset can take a v2 roadmap without code changes. |
| [CycloneDX 1.7](https://cyclonedx.org/news/cyclonedx-v1.7-released), Oct 2025 | Expanded CBOM: algorithm families, elliptic curves, citations. 1.6 BOMs remain accepted by consumers. | 1.6 by default as the brief asks, 1.7 as an option (D3). |
| [OpenSSH 10.0](https://www.openssh.com/txt/release-10.0), Apr 2025, and [OpenSSH PQ page](https://www.openssh.com/pq.html) | mlkem768x25519-sha256 is the default kex. The server disables finite-field DH by default. DSA removed. 10.1 warns on non-PQ key exchange. | The weak-SSH lab image pins an older OpenSSH. Current defaults are the PASS baseline. |
| [DORA RTS, Delegated Regulation (EU) 2024/1774](https://eur-lex.europa.eu/eli/reg_del/2024/1774/oj) | Art. 6 requires an encryption and cryptographic controls policy, Art. 7 covers key lifecycle management. | Primary DORA anchors for crypto controls. |
| [NIS2 Implementing Regulation (EU) 2024/2690](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj) | Annex section 9 covers cryptography, applying directly to digital infrastructure and digital provider entities. | Applicability depends on the organization profile. |
| CNSA 2.0 ([timeline summary](https://www.entrust.com/blog/2022/10/nsa-announces-new-post-quantum-resistant-algorithm-suite-2-0-and-transition-timetable)) | Binding only for US National Security Systems. Per-category dates from 2025 to 2033, all NSS quantum-resistant by 2035. | Benchmark group, never a legal obligation for EU clients. |

## Not yet confirmed

- Reports say NIST IR 8547 final supports an Executive Order 14412 and OMB Memorandum M-26-15. These documents have not been read, so they stay out of the ruleset until checked.
- The national NIS2 transposition law for the client's jurisdiction (decision D11).
- The exact NIST SP 800-131A revision in force.
- Which ENISA publications to map (decision D6).

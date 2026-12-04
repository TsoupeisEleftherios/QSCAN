# QSCAN

**Post-quantum cryptography readiness check** for penetration testers, auditors and security teams. Free to use, with the full source code public.

> **QSCAN is a readiness check, NOT a compliance check.** It shows how ready your systems are for post-quantum cryptography and what to change. It does not certify compliance and does not decide that anyone breaks a law. See [What QSCAN is, and what it is not](#what-qscan-is-and-what-it-is-not).

QSCAN connects to the systems you are authorized to test, records exactly which cryptography each service offers, and shows how ready every host is for the move to post-quantum cryptography. For each host it shows:

- **What is not ready yet**: protocol versions, cipher suites, key exchange groups, key sizes, certificates and SSH algorithms, with the evidence behind each result
- **Why it matters**: weak today (classical attack), exposed to a future quantum computer (Shor, Grover, harvest now and decrypt later), or a misconfiguration
- **How to fix it**: concrete remediation steps for nginx, Apache httpd, HAProxy, Windows, OpenSSH, Postfix, Dovecot and others
- **Which articles it relates to**: NIS2, the NIS2 implementing regulation, DORA, GDPR, the EU PQC Recommendation and Roadmap, NIST, BSI TR-02102 and CNSA 2.0, with the exact article, a link to the official text and the date each requirement takes effect

![Hosts registry: every host, its services, its readiness and what needs work](docs/screenshots/03-hosts.png)

## What QSCAN is, and what it is not

QSCAN is a **readiness assessment**. It measures the cryptography a service actually offers and compares it with a technical criterion for each article it maps to.

- A result of **"Does not meet"** means the observed configuration does not meet that technical criterion. It is a signal of what to improve.
- It is **not** a legal opinion, an audit conclusion, or a finding that an organization breaks a law. NIS2, DORA and GDPR set risk-based duties and do not name algorithms. Only the organization and its assessors can decide compliance.
- Provisions that set a risk-based duty with no fixed technical test, such as DORA RTS Article 6(4) (updating cryptography as cryptanalysis develops), are shown as **evidence for the assessor** and never decide a result on their own.

> **Status: 0.1.0 alpha.** Network scanning of TLS (including STARTTLS and RDP) and SSH works end to end, with the web UI, hosts registry, readiness report, CBOM export and installer. Kerberos, IKE, host and cloud collectors are on the [roadmap](docs/ROADMAP.md).

> **Authorized use only.** QSCAN refuses to run without a scope file that lists the authorized targets and a time window, and stops by itself when the window closes. Every connection is written to a tamper-evident audit log. See [AUTHORIZED_USE.md](docs/AUTHORIZED_USE.md).

## Quick start

Download the package for your system from the [Releases page](https://github.com/TsoupeisEleftherios/QSCAN/releases).

### Linux

On Kali, Ubuntu, Debian, Fedora, RHEL, Rocky, Arch or openSUSE:

```bash
tar xzf qscan-0.1.0a2.tar.gz && cd qscan-0.1.0a2
sudo ./install.sh                      # web UI on https://127.0.0.1:8443
sudo ./install.sh --listen 0.0.0.0     # or reachable from other machines
```

Open the address the installer prints and sign in with the admin password it shows (also saved in `/root/qscan-admin-credentials.txt`). Then go to **Scans, New scan**, fill in the scope template (engagement, authorization reference, time window and targets) and start the scan. [examples/scope.example.yaml](examples/scope.example.yaml) explains every field.

From the command line:

```bash
qscan doctor --scope my-scope.yaml          # check the installation and validate the scope
qscan scan --scope my-scope.yaml --name "Q4 PQC readiness"
qscan export --scan <id> --format cbom --out inventory.cdx.json
```

Re-running the installer upgrades QSCAN and keeps all data. `sudo ./uninstall.sh` removes it (add `--purge` to delete scans and the audit log too).

### Windows (preview)

On Windows 10, Windows 11 or Windows Server 2019 and later. No administrator rights needed, QSCAN installs for your user only:

```powershell
Expand-Archive qscan-0.1.0a2-windows.zip -DestinationPath .
cd qscan-0.1.0a2-windows
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer prints the address and the admin password, adds the `qscan` command and a **QSCAN** Start menu shortcut that starts the web UI. Add `-Autostart` to start it in the background when you sign in. Remove with `.\uninstall.ps1` (add `-Purge` to delete data too).

Full guide for both: [docs/INSTALL.md](docs/INSTALL.md).

## Do I need an account on the targets?

**No.** For the network checks in this release QSCAN connects to each service the way any client does and reads what the server offers during the handshake. It never logs in. You need:

- network reachability to the targets (from inside the network, or over VPN for internal systems)
- the scanner's IP allow-listed on firewalls and IPS, so blocked probes do not show up as undecided checks
- a heads-up to the SOC, because a full cipher enumeration looks like a scan

Future layers (Active Directory, host configuration, cloud key services) will need read-only accounts. [docs/PERMISSIONS.md](docs/PERMISSIONS.md) lists exactly which rights each one needs. None need administrator rights.

## The Hosts registry

**Hosts** in the sidebar is an asset registry: every host QSCAN has scanned, with its host names, IP address, services and the results of the **most recent** scan that covered it.

- When a scan finishes, each host in it replaces its previous results in the registry, whether they got better or worse, and the change is shown (for example "Better than last scan").
- Hosts seen for the first time are added. Hosts not in the new scan keep their last results and date.
- Hosts are matched by host name first, then by IP address, so a renumbered host keeps its history.
- **Run again** on the Scans page repeats a scan with the same scope file. Earlier scans stay available as evidence until an admin deletes them. Deleting a scan puts its hosts back to their previous results.
- The registry exports to CSV.

## What it checks

| Layer | Checks |
| --- | --- |
| TLS on any port, STARTTLS (SMTP, IMAP, POP3, FTP, LDAP), RDP | SSL 2.0 to TLS 1.3, every cipher suite in the IANA registry, every key exchange group including X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024, whether the server actually picks the hybrid group when a browser offers it, DH and curve sizes, the full certificate chain and its expiry, TLS 1.3 downgrade sentinel, fallback SCSV |
| SSH | Key exchange (including mlkem768x25519-sha256 and sntrup761x25519-sha512), ciphers, MACs, host key types and sizes |
| Services | Mail and FTP services that offer no TLS at all |

39 checks, each with a severity, a reason, raw evidence and remediation steps. See **Settings, Checks** in the UI or [rules.yaml](backend/qscan/rulesets/rules.yaml).

## Articles covered

Every control below shows the exact article, a link to the official text, how QSCAN turns it into a network check and how the reference was verified:

- **Text checked**: the article and a short excerpt were checked word for word against the official text.
- **Location checked**: the article and its meaning were checked, the wording is not quoted.
- **Needs legal review**: taken from secondary sources, a reviewer should confirm it before relying on it.

The organization profile in the scope file decides which frameworks and controls apply, for example DORA only for financial entities, the NIS2 implementing regulation only for the digital providers it lists, and the 2030 EU milestone for high-risk systems.

| Framework | Article or section | What QSCAN checks | Type | Source check |
| --- | --- | --- | --- | --- |
| EU PQC Recommendation and Roadmap | [Coordinated Implementation Roadmap (June 2025), timeline milestone end of 2030](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography) | High-risk use cases migrated to post-quantum key exchange by end of 2030, from 2031-01-01 | Requirement | Location checked |
| EU PQC Recommendation and Roadmap | [Coordinated Implementation Roadmap (June 2025), timeline milestone 2035](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) | Medium and low risk use cases transitioned as far as feasible by 2035, from 2036-01-01 | Requirement | Needs legal review |
| NIS2 Directive | [Directive (EU) 2022/2555, Article 21(2), point (h)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) | Cryptography in use is not broken today | Requirement | Text checked |
| NIS2 Directive | [Directive (EU) 2022/2555, Article 21(1), second subparagraph, read with Article 21(2)(h)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) | Quantum risk is handled in line with the state of the art | Evidence for the assessor | Needs legal review |
| NIS2 Directive | [Implementing Regulation (EU) 2024/2690, Annex, points 9.2(a) and 9.2(b)](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj) | Approved protocols, algorithms and cipher strength for data in transit | Requirement | Text checked |
| NIS2 Directive | [Implementing Regulation (EU) 2024/2690, Annex, points 9.2(b) and 9.3](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj) | Cryptography policy reviewed against the state of the art, with crypto agility | Evidence for the assessor | Text checked |
| DORA | [Delegated Regulation (EU) 2024/1774, Article 6(2), points (a) and (c)](https://eur-lex.europa.eu/eli/reg_del/2024/1774/oj) | Data in transit and internal network connections are encrypted | Requirement | Text checked |
| DORA | [Delegated Regulation (EU) 2024/1774, Article 6(3)](https://eur-lex.europa.eu/eli/reg_del/2024/1774/oj) | Cryptographic techniques follow leading practices and standards | Requirement | Text checked |
| DORA | [Delegated Regulation (EU) 2024/1774, Article 6(4)](https://eur-lex.europa.eu/eli/reg_del/2024/1774/oj) | Cryptography is updated as cryptanalysis develops, including quantum | Evidence for the assessor | Text checked |
| DORA | [Delegated Regulation (EU) 2024/1774, Article 7(5)](https://eur-lex.europa.eu/eli/reg_del/2024/1774/oj) | Certificates are renewed before they expire | Requirement | Location checked |
| GDPR | [Regulation (EU) 2016/679, Article 32(1), point (a)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) | Personal data in transit is protected by effective encryption | Requirement | Text checked |
| GDPR | [Regulation (EU) 2016/679, Article 32(1), point (a), read with the state of the art clause in Article 32(1)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) | Long-lived personal data is protected against harvest now, decrypt later | Evidence for the assessor | Text checked |
| NIST (IR 8547, SP 800-52 Rev. 2, SP 800-131A) | [NIST IR 8547, Sections 4.1.1 (Table 2) and 4.1.2 (Table 4)](https://doi.org/10.6028/NIST.IR.8547) | No quantum-vulnerable public-key cryptography after 2035, from 2036-01-01 | Requirement | Text checked |
| NIST (IR 8547, SP 800-52 Rev. 2, SP 800-131A) | [NIST IR 8547, Section 4.1.2 (Table 4)](https://doi.org/10.6028/NIST.IR.8547) | Quantum-vulnerable key establishment is deprecated after 2030, from 2031-01-01 | Evidence for the assessor | Location checked |
| NIST (IR 8547, SP 800-52 Rev. 2, SP 800-131A) | [NIST SP 800-52 Rev. 2, Section 3.1](https://doi.org/10.6028/NIST.SP.800-52r2) | Only TLS 1.2 and TLS 1.3 are accepted | Requirement | Needs legal review |
| NIST (IR 8547, SP 800-52 Rev. 2, SP 800-131A) | [NIST SP 800-52 Rev. 2, Section 3.1](https://doi.org/10.6028/NIST.SP.800-52r2) | TLS 1.3 is supported | Requirement | Needs legal review |
| NIST (IR 8547, SP 800-52 Rev. 2, SP 800-131A) | [NIST SP 800-131A Rev. 2](https://doi.org/10.6028/NIST.SP.800-131Ar2) | No disallowed algorithms or key sizes | Requirement | Needs legal review |
| BSI TR-02102 | TR-02102-1 (version 2026-01) | No classical-only key agreement after 2031, from 2032-01-01 | Requirement | Needs legal review |
| BSI TR-02102 | TR-02102-1 (version 2026-01) | No classical-only signatures after 2035, from 2036-01-01 | Requirement | Needs legal review |
| BSI TR-02102 | TR-02102-2 | Only TLS 1.2 and TLS 1.3 are used | Requirement | Needs legal review |
| BSI TR-02102 | TR-02102-2 | Only recommended cipher suites with forward secrecy | Requirement | Needs legal review |
| BSI TR-02102 | TR-02102-1 | Key lengths meet BSI minimums | Requirement | Needs legal review |
| BSI TR-02102 | TR-02102-4 | SSH uses only recommended algorithms | Requirement | Needs legal review |
| CNSA 2.0 | CNSA 2.0 algorithm table | Symmetric encryption uses AES-256 | Requirement | Needs legal review |
| CNSA 2.0 | CNSA 2.0 timeline: web browsers, servers and cloud services | Web servers support and prefer ML-KEM-1024, exclusively by 2033, from 2026-01-01 | Requirement | Needs legal review |

Sources were last checked on 2026-12-04. See [docs/SOURCES.md](docs/SOURCES.md) and [docs/RESULTS_AND_VERDICTS.md](docs/RESULTS_AND_VERDICTS.md).

## The report

**Report** in each scan is a printable readiness report (print or save as PDF from the browser) with:

1. An executive summary and readiness by framework, including the date from which each framework's requirements are no longer met with today's configuration
2. **What to fix**: every failing check, most severe first, with why it matters, the hosts and ports where it was found, the articles it relates to, and numbered remediation steps
3. The articles not met, with the hosts and checks behind each
4. Evidence for the assessor on risk-based provisions
5. A migration roadmap in four waves: fix what is broken today, protect recorded traffic, migrate authentication, complete the transition
6. Appendices: every failing check with its evidence hash, the scope file hash, the audit log chain head, coverage, and every legal reference with its link and source check

Exports: full JSON, findings CSV, readiness per control CSV, and a CycloneDX 1.6 cryptographic bill of materials (CBOM).

## How it guarantees complete results

Every host, port, service and check is a cell in a coverage matrix. A scan is **Complete** only when every cell is decided. Anything that cannot be decided (timeout, firewall, a server that needs a host name) is shown as an undecided check with its reason and how to fix it, retried automatically with longer timeouts and a lower rate, and never counted as a pass. A host only counts as **Ready** when something was actually assessed on it and everything passed. Stopped scans can be resumed. Details: [docs/RESULTS_AND_VERDICTS.md](docs/RESULTS_AND_VERDICTS.md).

## Screenshots

**Overview of one scan:** readiness score, hosts ready, failures and how long each framework's criteria stay met with today's configuration.

![Scan overview](docs/screenshots/02-overview.png)

**One host:** what needs work, why it matters, how to fix it and which articles it affects, with the raw evidence behind each result.

![Host detail](docs/screenshots/04-host-what-fails.png)

**Readiness by article and host:** every applicable control with its article, source check and result per host.

![Readiness matrix](docs/screenshots/06-compliance-matrix.png)

**Article detail:** the official text with a link, how QSCAN reads it, the dates, and every host's result. Risk-based provisions such as DORA RTS Article 6(4) are shown as evidence for the assessor.

| | |
| --- | --- |
| ![Article detail](docs/screenshots/07-control-detail.png) | ![Evidence for the assessor](docs/screenshots/11-evidence-control.png) |

**Report:** what to fix, with remediation steps and the articles each fix closes. Print it or save it as PDF.

![Report, what to fix](docs/screenshots/09-report.png)

| Coverage: every undecided check with its fix | Crypto inventory per service |
| --- | --- |
| ![Coverage](docs/screenshots/08-coverage.png) | ![Crypto inventory](docs/screenshots/05-host-crypto-inventory.png) |
| **Dark mode** | **On a phone** |
| ![Dark mode](docs/screenshots/10-overview-dark.png) | ![Phone](docs/screenshots/12-mobile-hosts.png) |

All screenshots come from QSCAN's own test lab (`*.corp.lab` on loopback addresses), not from a real organization.

## Documentation

| Document | What it covers |
| --- | --- |
| [INSTALL.md](docs/INSTALL.md) | Requirements, install, upgrade, uninstall, first scan, troubleshooting |
| [PERMISSIONS.md](docs/PERMISSIONS.md) | Network access and the read-only rights each layer needs |
| [RESULTS_AND_VERDICTS.md](docs/RESULTS_AND_VERDICTS.md) | Coverage, completeness, the hosts registry and how each result is decided |
| [SOURCES.md](docs/SOURCES.md) | Every regulation and standard referenced, with links |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Components, scan lifecycle, scope enforcement, audit log, API |
| [DESIGN.md](docs/DESIGN.md) | Data model, checks, risk engine, rulesets, UI, outputs |
| [LAB.md](docs/LAB.md) | The deliberately vulnerable lab and its ground truth |
| [TESTING.md](docs/TESTING.md) | Test layers, CI, `qscan doctor` |
| [ROADMAP.md](docs/ROADMAP.md) | What is done and what is next |
| [CHANGES.md](docs/CHANGES.md) | Release notes |
| [AUTHORIZED_USE.md](docs/AUTHORIZED_USE.md) | Rules of use |
| [RELEASING.md](docs/RELEASING.md) | How to publish a release on GitHub |

## Development

```bash
cd backend && uv venv && uv pip install -e ".[dev]" && uv run pytest -q
cd frontend && npm ci && npm run build      # builds into backend/qscan/web/static
./scripts/build_release.sh                  # release/: Linux tar.gz and Windows zip
```

## License

QSCAN is **free to use and source-available**: the full source code is public in this repository, under the [PolyForm Perimeter License 1.0.1](LICENSE).

- **Free to use for any purpose**, including commercial penetration tests, audits and internal assessments.
- **Changes are allowed**, for example fixes for your own use.
- **Not allowed:** selling, hosting or distributing QSCAN or a modified version of it as a product that competes with QSCAN, whether paid or free.

QSCAN is not "open source" in the OSI sense, because the licence restricts competing products. Official releases come only from this repository, maintained by the copyright holder.

Copyright (c) 2026 Tsoupeis Eleftherios Nikolaos.

# QSCAN

**Post-quantum cryptography readiness check** for penetration testers, auditors and security teams. Free to use, with the full source code public.

> **QSCAN is a readiness check, NOT a compliance check.** It shows how ready your systems are for post-quantum cryptography and what to change. It does not certify compliance and does not decide that anyone breaks a law. See [What QSCAN is, and what it is not](#what-qscan-is-and-what-it-is-not).

QSCAN connects to the systems you are authorized to test, records exactly which cryptography each service offers, and shows how ready every host is for the move to post-quantum cryptography. For each host it shows:

- **What is not ready yet**: protocol versions, cipher suites, key exchange groups, key sizes, certificates and SSH algorithms, with the evidence behind each result
- **Why it matters**: weak today (classical attack), exposed to a future quantum computer (Shor, Grover, harvest now and decrypt later), or a misconfiguration
- **How to fix it**: concrete remediation steps for nginx, Apache httpd, HAProxy, Windows, OpenSSH, Postfix, Dovecot and others
- **Which articles it relates to**: NIS2, the NIS2 implementing regulation, DORA, GDPR, the EU PQC Recommendation and Roadmap, NIST, BSI TR-02102 and CNSA 2.0, with the exact article, a link to the official text and the date each requirement takes effect

![Hosts registry: every host, its services, its readiness and what needs work](screenshots/03-hosts.png)

## What QSCAN is, and what it is not

QSCAN is a **readiness assessment**. It measures the cryptography a service actually offers and compares it with a technical criterion for each article it maps to.

- A result of **"Does not meet"** means the observed configuration does not meet that technical criterion. It is a signal of what to improve.
- It is **not** a legal opinion, an audit conclusion, or a finding that an organization breaks a law. NIS2, DORA and GDPR set risk-based duties and do not name algorithms. Only the organization and its assessors can decide compliance.
- Provisions that set a risk-based duty with no fixed technical test, such as DORA RTS Article 6(4) (updating cryptography as cryptanalysis develops), are shown as **evidence for the assessor** and never decide a result on their own.

> **Status: 0.1.0 alpha.** Network scanning of TLS (including STARTTLS and RDP) and SSH works end to end, with the web UI, New scan form, hosts registry, readiness report, CBOM export, MFA and installers for Linux and Windows. Kerberos, IKE, host and cloud collectors are on the [roadmap](docs/ROADMAP.md).

> **Authorized use only.** QSCAN refuses to run without a scope file that lists the authorized targets and a time window, and stops by itself when the window closes. Every connection is written to a tamper-evident audit log. See [AUTHORIZED_USE.md](docs/AUTHORIZED_USE.md).

## Quick start

Download the package for your system from the [Releases page](https://github.com/TsoupeisEleftherios/QSCAN/releases).

### Linux

On Kali, Ubuntu, Debian, Fedora, RHEL, Rocky, Arch or openSUSE:

```bash
tar xzf qscan-0.1.0a3.tar.gz && cd qscan-0.1.0a3
sudo ./install.sh                      # web UI on https://127.0.0.1:8443
sudo ./install.sh --listen 0.0.0.0     # or reachable from other machines
```

The installer prints the admin user name and a one-time password **once, in the terminal**. It is not written to any file and is never shown again. Open the address it prints and sign in. QSCAN then walks you through two required steps before anything else opens: **choose your own password**, then **set up two-step verification (MFA)** with an authenticator app, and save the recovery codes. MFA is mandatory for every account. Lost the first password? `sudo qscan user passwd admin --temporary` sets a new one.

Then go to **Scans, New scan**, list the IPs, ranges, subnets or host names to test, and start the scan (see [Starting a scan](#starting-a-scan)).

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
Expand-Archive qscan-0.1.0a3-windows.zip -DestinationPath .
cd qscan-0.1.0a3-windows
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer prints the address and a one-time admin password once (at first sign-in you choose your own password and set up MFA), adds the `qscan` command and a **QSCAN** Start menu shortcut that starts the web UI. Add `-Autostart` to start it in the background when you sign in. Remove with `.\uninstall.ps1` (add `-Purge` to delete data too).

Full guide for both: [docs/INSTALL.md](docs/INSTALL.md).

## Do I need an account on the targets?

**No.** For the network checks in this release QSCAN connects to each service the way any client does and reads what the server offers during the handshake. It never logs in. You need:

- network reachability to the targets (from inside the network, or over VPN for internal systems)
- the scanner's IP allow-listed on firewalls and IPS, so blocked probes do not show up as undecided checks
- a heads-up to the SOC, because a full cipher enumeration looks like a scan

Future layers (Active Directory, host configuration, cloud key services) will need read-only accounts. [docs/PERMISSIONS.md](docs/PERMISSIONS.md) lists exactly which rights each one needs. None need administrator rights.

## Starting a scan

**Scans, New scan** opens a form, much like other network scanners:

- **Targets**: paste them one per line or separated by commas, in any mix. Single IPs (`10.0.0.5`, IPv6 too), ranges (`10.0.0.10-10.0.0.50`, or the short form `10.0.1.20-40`), subnets (`192.168.10.0/24`) and host names (`vpn.example.com`). A URL is reduced to its host name. The form counts the addresses as you type and marks anything it cannot read. One scan covers up to 65,536 addresses.
- **Never touch these**: exclusions in the same formats. They always win, even inside an included subnet.
- **Ports**: the standard TLS and SSH ports, all 65,535, or your own list.
- **Engagement**: client, engagement reference, the signed authorization, and the time window. The scan stops by itself when the window closes.
- **Organization profile**: decides which frameworks and articles apply (NIS2 class, DORA, GDPR, EU PQC risk tier).
- **Performance**: how many hosts are scanned at the same time (default 8, up to 64), services per host, connections per second per host and in total, and timeouts. Admins set the defaults in **Settings, Scan defaults**. Lower them for fragile systems.

The form writes a normal scope file, which you can view and edit in the **Scope file (YAML)** tab, or load one you already have. **Check** validates it on the server before anything is contacted.

![New scan form with IPs, ranges, subnets, host names and exclusions](screenshots/15-new-scan.png)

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

## Security of QSCAN itself

QSCAN holds scan results about your network, so the application is hardened by default:

- **Nothing exposed by default.** The web UI listens on `127.0.0.1` only. Listening on other addresses is a deliberate choice (`--listen 0.0.0.0`). QSCAN refuses to serve plain HTTP on any address other than loopback.
- **HTTPS only, with post-quantum key exchange.** The installer creates a P-384 certificate. TLS 1.2 and 1.3 only, forward-secret AES-GCM and ChaCha20 suites only, no compression or renegotiation. With OpenSSL 3.5 or newer the web UI offers the hybrid post-quantum group X25519MLKEM768 first, so current browsers connect with post-quantum key exchange. QSCAN scanning itself shows hybrid key exchange supported and preferred, no legacy versions and no weak suites.
- **Accounts.** The first admin password is random, shown once in the terminal and saved nowhere. Every new account, including the first admin, must choose its own password and set up MFA at first sign-in before anything else opens. Passwords are hashed with scrypt. Sign-in is rate limited, and unknown users take the same time as known ones.
- **MFA is mandatory.** Time-based codes (TOTP, RFC 6238) from any authenticator app, with ten one-time recovery codes. It cannot be turned off. Codes cannot be replayed. Secrets are encrypted at rest with AES-256-GCM, recovery codes are stored only as hashes. Admins can reset MFA for a user who lost their phone, and that user sets it up again at next sign-in.
- **Changing your user name or password.** In **Settings, Your account**. Both need your password and a current code from your authenticator app, so a stolen session alone cannot take over an account. Moving MFA to a new phone needs a code from the old one, and the old one keeps working until the new one is confirmed. Every change ends your other sessions and is written to the audit log. Admins can rename users and change roles in **Settings, Users**.
- **Sessions.** Signed, HttpOnly, Secure, SameSite=Strict cookies with the `__Host-` prefix, valid 8 hours. Sign-out, a password or user name change, a role change, an MFA reset or deleting the user ends every session at once.
- **Browser protections.** A strict Content Security Policy (no inline scripts, no third-party content, no framing), HSTS, X-Frame-Options, nosniff, a no-referrer policy, cross-origin isolation headers, a Permissions-Policy, and `no-store` on every API response. Changes need a custom header that a cross-site page cannot send. Request bodies are limited to 1 MiB.
- **Small attack surface.** The interactive API docs are off (`api_docs: true` turns them on). No server version banner. CSV exports are protected against formula injection.
- **The service runs unprivileged.** On Linux, a dedicated `qscan` user with no capabilities in a systemd sandbox (read-only system, no home directories, private /tmp, system call filter, no privilege escalation). The configuration, key and secret files are readable only by the service.
- **Everything is audited.** Sign-ins, MFA changes, settings, user changes and every scan connection go to a hash-chained, tamper-evident audit log.
- **Checked in CI.** Dependency advisories (pip-audit and npm audit), the bandit security linter and the full test suite run on every change.

`qscan doctor` reports the web UI security state (HTTPS, certificate expiry, post-quantum key exchange, admins that have not finished MFA setup). Full details, and how to report a vulnerability: [SECURITY.md](SECURITY.md).

## How it guarantees complete results

Every host, port, service and check is a cell in a coverage matrix. A scan is **Complete** only when every cell is decided. Anything that cannot be decided (timeout, firewall, a server that needs a host name) is shown as an undecided check with its reason and how to fix it, retried automatically with longer timeouts and a lower rate, and never counted as a pass. A host only counts as **Ready** when something was actually assessed on it and everything passed. Stopped scans can be resumed. Details: [docs/RESULTS_AND_VERDICTS.md](docs/RESULTS_AND_VERDICTS.md).

## Screenshots

**Scans:** every scan with its client, status, hosts and coverage, with run again, stop and delete.

![Scans](screenshots/14-scans.png)

**Overview of one scan:** readiness score, hosts ready, failures and how long each framework's criteria stay met with today's configuration.

![Scan overview](screenshots/02-overview.png)

**One host:** what needs work, why it matters, how to fix it and which articles it affects, with the raw evidence behind each result.

![Host detail](screenshots/04-host-what-fails.png)

**Readiness by article and host:** every applicable control with its article, source check and result per host.

![Readiness matrix](screenshots/06-compliance-matrix.png)

**Article detail:** the official text with a link, how QSCAN reads it, the dates, and every host's result. Risk-based provisions such as DORA RTS Article 6(4) are shown as evidence for the assessor.

| | |
| --- | --- |
| ![Article detail](screenshots/07-control-detail.png) | ![Evidence for the assessor](screenshots/11-evidence-control.png) |

**Report:** what to fix, with remediation steps and the articles each fix closes. Print it or save it as PDF.

![Report, what to fix](screenshots/09-report.png)

| Coverage: every undecided check with its fix | Crypto inventory per service |
| --- | --- |
| ![Coverage](screenshots/08-coverage.png) | ![Crypto inventory](screenshots/05-host-crypto-inventory.png) |
| **Dark mode** | **On a phone** |
| ![Dark mode](screenshots/10-overview-dark.png) | ![Phone](screenshots/12-mobile-hosts.png) |

**Sign-in and accounts:** the first sign-in (your own password, then mandatory MFA with a QR code and recovery codes), the code at every sign-in, changing your user name or password, and the scan defaults admins control.

| First sign-in: your own password | First sign-in: set up MFA |
| --- | --- |
| ![Choose your own password](screenshots/19-first-sign-in.png) | ![Set up MFA with a QR code](screenshots/17-mfa-setup.png) |
| **Recovery codes, shown once** | **Every sign-in: the code** |
| ![Recovery codes](screenshots/21-recovery-codes.png) | ![Two-step verification](screenshots/16-sign-in-mfa.png) |
| **Your account: user name and password** | **Scan defaults** |
| ![Change user name or password](screenshots/22-settings-account.png) | ![Scan defaults](screenshots/18-settings-scanning.png) |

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
| [SECURITY.md](SECURITY.md) | How QSCAN itself is hardened, and how to report a vulnerability |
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

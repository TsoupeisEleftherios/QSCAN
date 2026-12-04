# Release Notes and Design Changes

## 0.1.0a3 (December 2026)

Account security and a hardened web UI, a scan form like other network scanners, and parallel host scanning.

### New

- **New scan form.** Paste targets in any mix: single IPs (IPv4 and IPv6), ranges (`10.0.0.10-10.0.0.50` or the short form `10.0.1.20-40`), subnets (`192.168.10.0/24`) and host names. Exclusions in the same formats always win. The form counts addresses as you type, flags entries it cannot read, and covers ports, the organization profile, the engagement window and performance. It writes a normal scope file that can be viewed and edited in a YAML tab. Scope files also accept `targets.include.ranges` and `targets.exclude.ranges`.
- **Parallel host scanning.** Hosts are scanned in parallel, 8 at a time by default (`limits.parallel_hosts`, 1 to 64). Each host is port-scanned, tested and finished on its own, so results appear host by host. Port probes stay capped across all hosts.
- **Scan defaults** in Settings: hosts at the same time, services per host, connections per second per host and in total, port probes in flight, timeouts and ports. They prefill the New scan form. Each scan keeps its own values.
- **Mandatory two-step verification (MFA)** for every account, with any TOTP authenticator app (RFC 6238), a QR code, 10 one-time recovery codes, replay protection, secrets encrypted at rest (AES-256-GCM) and recovery codes stored as hashes. It cannot be turned off. Admins can reset it for a lost phone. Users can move it to a new phone with a code from the old one.
- **First sign-in.** The installer prints the first admin password once in the terminal and saves it nowhere. Every new account (the first admin and any user an admin adds) chooses its own password and sets up MFA before anything else opens.
- **Change your user name or password** in Settings, Your account. Both need your password and a current MFA code, end your other sessions and are audited. Admins can rename users and change roles. New CLI commands: `qscan user rename NAME --to NEW`, `qscan user reset-mfa NAME`, and `--temporary` for `user add` and `user passwd`. CLI user changes are written to the audit log.
- **Web UI hardening.** Plain HTTP is refused on any address other than loopback. TLS 1.2 and 1.3 only with forward-secret AEAD suites, no compression or renegotiation, and the hybrid post-quantum group X25519MLKEM768 offered first with OpenSSL 3.5 or newer. `__Host-` session cookie over HTTPS, stricter Content Security Policy, cross-origin isolation and Permissions-Policy headers, `no-store` on API responses, 1 MiB request limit, no server banner, API docs off by default. The systemd unit drops all capabilities and adds a system call filter and more kernel protections.
- **`qscan doctor`** reports the web UI security state: HTTPS, certificate expiry, post-quantum key exchange, API docs, admins that have not finished MFA setup.
- **CI** adds pip-audit, npm audit and the bandit security linter.
- **SECURITY.md** documents the hardening and how to report a vulnerability.
- **Remove hosts from Hosts.** Admins can tick one or many hosts (with select-all) and remove them from the registry. Scans and evidence are unchanged. The removal is remembered, so older scans (including a registry rebuild after a scan is deleted) never bring the host back. A scan that starts later and finds it adds it again. Each removal is audited.
- **Never-scan list.** IPs, ranges, subnets and host names that no scan may contact, applied on top of every scope file by the web UI, the CLI, Run again and Resume. Fill it from Settings, Never scan, from `qscan never-scan`, or by ticking "Never scan these hosts again" when removing hosts. Skipped targets show on the Coverage page with the reason.
- **Copy into a new scan.** Opens the New scan form with an earlier scan's targets, exclusions, profile and performance settings, and a fresh time window. Run again on a scan whose window has ended now offers this instead of only failing.

### Fixed

- Service detection missed hardened TLS servers that accept only ECDHE with AES-GCM or ChaCha20, and servers that accept only TLS 1.3: the detection hello offered older suites first and no TLS 1.3. It now leads with modern suites and falls back to a TLS 1.3 hello, so these ports are tested instead of being listed as unidentified.
- The audit log could fork when the web service and a `qscan` command wrote at the same moment (for example a CLI scan while the service runs), which `qscan audit verify` then reported as a broken chain. Writers now share a file lock and always append after the current head.
- In the sidebar, the navy background ended at the first screen height on long pages and in full-page captures. It now runs the full height. The "Authorized use only" label at the bottom of the sidebar was removed.
- Long cipher and configuration strings in remediation steps widened the report on phones. They now wrap.
- The Coverage table wrapped host names and check names over two lines.
- The New scan form started the window at the current minute, so a computer whose clock ran slightly ahead of the server got "window is closed". It now starts 10 minutes back.
- The first admin account created by the installer was recorded in the audit log under the service account. It now says "installer".

### Upgrading from 0.1.0a2

Re-run the installer. The database moves to schema 4 by itself. At their next sign-in every existing user is asked to set up MFA before anything else opens. If `/root/qscan-admin-credentials.txt` from an earlier install still exists, the installer deletes it.

## 0.1.0a2 (December 2026)

A review release: every logic flaw found in 0.1.0a1 is fixed and has a regression test, the compliance mapping was rebuilt on the official texts, and QSCAN now presents itself as what it is, a readiness assessment.

### New

- **Hosts registry.** One row per host across all scans with its latest results. A new scan replaces each host's results (better or worse, with the change shown) and adds new hosts. CSV export.
- **Run again** repeats a scan with the same scope file.
- **Readiness wording.** Results read Meets, Does not meet, Not assessed and Not applicable. Hosts read Ready, Not ready, Not fully assessed, No TLS or SSH found, No open ports. The report states that it is a technical readiness assessment, not a legal opinion.
- **Report: What to fix.** Every failing check with why it matters, where it was found, the articles it relates to and numbered remediation steps. Every check now has concrete steps for nginx, Apache httpd, HAProxy, Windows, OpenSSH, Postfix, Dovecot and vsftpd, plus a verification step.
- **Compliance mapping rebuilt** (ruleset 2026.12.1, 25 controls): DORA RTS Art. 6(2), 6(3), 6(4) and 7(5), NIS2 Art. 21(2)(h) and 21(1), Implementing Regulation 2024/2690 Annex 9.2 and 9.3, GDPR Art. 32(1)(a) and the state of the art clause, Commission Recommendation 2024/1101 with the Roadmap, NIST IR 8547 final, SP 800-52 Rev. 2, SP 800-131A, BSI TR-02102 (including signatures after 2035), CNSA 2.0. Each control carries the official link, a short verbatim excerpt where checked, how QSCAN reads it, the date basis and a source check status.
- **Evidence controls.** Risk-based provisions with no fixed test (for example DORA RTS Art. 6(4), where quantum risk sits) are shown as evidence for the assessor and do not decide a framework result.
- **New organization profile fields:** `nis2_cir_2024_2690_entity`, `dora_simplified_framework`, `pqc_risk_tier`.
- **New check:** certificate expires within 30 days.
- **Windows package (preview):** `install.ps1` and `uninstall.ps1` install QSCAN for the current user without administrator rights, with the `qscan` command, a Start menu shortcut and optional autostart. New `qscan cert` command creates the web UI certificate without the openssl tool. CI installs, scans, upgrades and removes it on Windows.
- **Installer:** Fedora, RHEL, Rocky, Alma, Arch and openSUSE besides the Debian family. Installs only missing tools, checks the port, waits for the web UI to answer, falls back to the system Python when the Python installer cannot be downloaded, applies SELinux labels, hints at ufw and firewalld rules. CI installs, scans, upgrades and purges on eight distributions.

### Fixed

- A TLS server that refuses every version (typically one that needs SNI) was reported as passing the version checks. Every TLS check is now undecided with `ALL_VERSIONS_REFUSED` and a fix hint.
- One malformed reply from a hostile or broken service could crash the whole scan. Each service is now isolated: errors become `PLUGIN_ERROR` gaps and the scan carries on. Unparseable certificates become `CERT_PARSE_FAILED` gaps.
- Resume did not exist in practice: the re-run endpoint failed on every call, and hosts not yet port-scanned or services not yet collected were never picked up. Resume now finishes all outstanding work, and the Coverage page offers it for stopped scans.
- Hosts with no open ports, or with no TLS or SSH, were shown as qualifying. They now have their own states and are never counted as ready.
- An IP listed under `exclude.hosts` did not exclude it from an included CIDR, and an excluded host name did not exclude its addresses. Both now do. Exclusions always win.
- Scans kept running after the engagement window closed. The scan now halts at the end of the window and records it in the audit log.
- `plugins.allowed` was not enforced and accepted unknown names. Unknown plugins are rejected and disallowed protocols are recorded as gaps.
- A scope file with no targets was accepted. It is now rejected.
- Resuming a scan whose window has closed marked the finished scan as failed. It is now refused and the results are kept.
- Sessions stayed valid after logout, password change, role change or user deletion. Tokens are now revoked immediately. Login takes the same time for unknown users. The last admin cannot be deleted.
- CSV exports could carry spreadsheet formulas from hostile servers (certificate subjects, banners). Cells are neutralized.
- `mlkem1024nistp384-sha384` was reported as weak SSH key exchange because of the "1024" in its name.
- The certificate fetch for TLS 1.3 refused small keys at the default OpenSSL security level, hiding the weak certificates it should report.
- The installer reset `--listen` and `--port` to defaults on upgrade. The CLI wrapper could not read scope files in the caller's home directory and wrote exports as the service account. The audit log named the service account instead of the person. The release build could fail at random because of a broken pipe check.
- The shipped example scope listed plugins that do not exist yet and was rejected by this version.
- The NIST 2030 date was treated as a hard failure, but NIST IR 8547 deprecates (use with accepted risk) after 2030 and disallows after 2035.
- The UI: badges and columns no longer get cut off on narrow screens, every page fits a phone, evidence controls are labelled, and the compliance matrix stays readable for hundreds of hosts.

### Upgrading from 0.1.0a1

Run `sudo ./install.sh` from the new package. The database is upgraded in place (schema 3) and the hosts registry is built from existing scans.


## 0.1.0a1 (first working release, December 2026)

### What works

- **Installer and uninstaller** for Kali, Ubuntu and Debian: service account, private Python 3.13, systemd service with hardening, self-signed P-384 certificate, first admin account, `qscan doctor` at the end. Upgrades keep data and roll back on failure. Uninstall keeps data unless `--purge`.
- **Scope enforcement**: signed scope file with time window, include and exclude lists (exclusions win), DNS pinning, per-host and global rate limits, halt flag. Every connection goes through ScopedNet and the hash-chained audit log.
- **Discovery and service detection** on every open port, so TLS and SSH on non-standard ports are found.
- **TLS collector**: SSL 2.0 to TLS 1.3, full IANA cipher suite enumeration with proof of exhaustion, TLS 1.3 group enumeration including ML-KEM hybrids, browser-like hybrid preference test with real ML-KEM-768 key shares, TLS 1.2 curves, DH sizes, certificate chains, downgrade sentinel, fallback SCSV, STARTTLS for SMTP, IMAP, POP3, FTP and LDAP, and RDP.
- **SSH collector**: KEXINIT algorithms and host key sizes.
- **38 checks** (39 in 0.1.0a2), each always ending PASS, FAIL, not applicable or undecided, with evidence.
- **Coverage matrix**, gap sweep with relaxed settings, reconciliation cross-checks, and the completion invariant.
- **Compliance verdicts** for 7 frameworks and 18 controls, with deadline outlooks.
- **Readiness score** with ranges while checks are undecided.
- **Web UI**: overview with deadline rail, hosts and what does not qualify, host detail, findings, compliance matrix, control detail, coverage, printable report, settings, light and dark mode, three roles.
- **Exports**: full JSON, findings CSV, verdict matrix CSV, CycloneDX 1.6 CBOM validated against the official schema.
- **Tests**: 32 automated tests including a real OpenSSL server, fake hybrid ML-KEM servers, an SSH server, the exhaustive verdict truth table, CBOM schema validation and audit tamper detection. Lint and type checks clean. GitHub Actions CI included.

### Deviations from the design, on purpose for the alpha

| Design | 0.1.0a1 | Why |
| --- | --- | --- |
| Celery and Redis workers | In-process asyncio scan runner | One service to install on a Kali laptop. The runner already uses the coverage matrix and checkpoints, so moving to workers later does not change results. |
| PostgreSQL | SQLite by default, PostgreSQL supported | No database server to manage for a single tester. |
| Alembic migrations | Schema version check, tables created on first start | Migrations start with the first schema change. |
| PDF rendered server-side by Chromium | Report page printed from the browser (Print, Save as PDF) | Same content and charts, no browser bundled in the installer. |
| Separate vulnerable Docker lab | Local lab servers used by the tests (fake hybrid TLS 1.3, OpenSSL, SSH, plaintext SMTP) | The Docker lab comes with the remaining plugins. |
| One SNI per IP | One SNI name per IP address | Virtual hosts with different certificates per name need one scope entry per name for now. |

### Not yet

Kerberos and AD, IKE and IPsec, PKI file import, host collectors, passive traffic import, cloud collectors, CBOMkit, Mosca asset groups in the UI, live "Demonstrate" button. See [ROADMAP.md](ROADMAP.md).

---

# Design Changes: v0.1 to v0.2

v0.2 answers two review requests: get **all** results reliably, and say clearly **whether each control is compliant or not**.

## Getting all results

| v0.1 | v0.2 |
| --- | --- |
| Coverage tracked per plugin check, loosely | Explicit **coverage matrix**: target x port x service x plugin x check, stored in PostgreSQL |
| Plugins scanned their default ports | **Exhaustive discovery** against a port policy, every port recorded as open, closed or filtered |
| Protocol assumed from port number | **Service detection on every open port**, so TLS on 8443 or SSH on 2222 is found |
| Cipher enumeration method not bounded | Enumeration over the **full IANA registries**, ending only on a server refusal recorded as proof |
| Unknown algorithms not specified | **Unknown is never dropped**: it becomes a FAIL finding, and CI fails if the lab produces one |
| One method per check | **Independent confirmation** with OpenSSL or a real SSH client, disagreement opens a gap |
| No post-collection checks | **Reconciliation** cross-checks catch skipped ports, missing plugin results, truncated lists |
| Retries only | **Gap sweep** re-runs every retryable gap with relaxed settings and alternative methods |
| "Complete with coverage gaps" was a finishing state | **Completion invariant**, enforced by a database constraint: COMPLETE only with zero gaps |
| No fault testing | **Fault injection** (Toxiproxy), kill-and-resume, non-standard port and truncation tests |

## Clear PASS / FAIL and compliance verdicts

| v0.1 | v0.2 |
| --- | --- |
| Findings could be PASS, FAIL, NOT_TESTED or ERROR | **Findings are only PASS or FAIL**, as the brief requires. Undecided checks are coverage gaps, not findings. |
| Compliance shown as "gap against" or "relevant to", legal-review mappings excluded | **Every applicable control gets a verdict: COMPLIANT or NON-COMPLIANT** (NOT ASSESSED only while gaps exist) |
| Mappings linked rules to controls informally | Controls have a **plain-language criterion** and **requirements** that decide the verdict through a fixed truth table |
| Deadlines shown as countdowns only | **Deadline outlook**: "COMPLIANT today, becomes NON-COMPLIANT on 2031-01-01" |
| Legal-review status could hide results | **Citation status is a badge**, it never suppresses a verdict |
| No proof that each control works both ways | **Two-sided lab coverage**: CI checks every control has a COMPLIANT and a NON-COMPLIANT lab asset |

## Other fixes

- SSLv2 detection added. Signature scheme enumeration added.
- SAN names outside scope are listed as "observed, not tested" instead of disappearing.
- Severity table defined.
- New lab services: `tls-altport`, `ssh-altport`, `tls-flaky`.
- New screens: Control detail and the coverage matrix on the Scan page.
- New decision D13 (default port policy).
- Documents are now Markdown files ready to commit, with Mermaid diagrams that GitHub renders.

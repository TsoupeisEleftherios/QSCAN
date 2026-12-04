# Installing QSCAN

## Requirements

| | |
| --- | --- |
| Operating system | Kali Linux (rolling), Ubuntu 22.04 or later, Debian 12 or later, Parrot, Linux Mint, Fedora, RHEL, Rocky and AlmaLinux 9, Arch Linux, openSUSE. x86_64 or arm64. |
| Memory and disk | 2 GB RAM, 2 GB free disk plus evidence (roughly 1 MB per scanned service) |
| During installation | Internet access to your distribution's package mirrors, `astral.sh` and GitHub (private Python 3.13), and PyPI. Without `astral.sh` the installer falls back to the system Python 3.11 or later. A scan itself needs no internet access. |
| Privileges | `sudo` for installing. QSCAN itself runs as an unprivileged service account. |

## Install

Download the release package, check its hash, unpack it and run the installer:

```bash
sha256sum -c qscan-0.1.0a3.tar.gz.sha256
tar xzf qscan-0.1.0a3.tar.gz
cd qscan-0.1.0a3
sudo ./install.sh
```

The installer:

1. checks the distribution, installs only the missing tools (`curl`, `openssl`, `tar`, `sudo`, CA certificates) with apt, dnf, yum, pacman or zypper, and stops if the web UI port is already taken
2. creates the `qscan` system account and the folders `/opt/qscan`, `/etc/qscan` and `/var/lib/qscan`
3. installs a private Python 3.13 with all dependencies in `/opt/qscan/venv` (system Python is left alone). If the Python installer cannot be downloaded it uses the system Python 3.11 or later, installing `python3-venv` or `python3.11` where needed (Ubuntu 22.04)
4. writes `/etc/qscan/config.yaml` and a self-signed P-384 TLS certificate for the web UI
5. creates the first admin account with a random temporary password, printed once at the end of the run and saved nowhere
6. installs and starts the `qscan` systemd service and waits until the web UI answers
7. runs `qscan doctor`, which checks every component and runs a built-in self-test

Then open **https://127.0.0.1:8443**, accept the certificate warning once, and sign in.

### First sign-in

1. Sign in with the user name and one-time password the installer printed. Copy it before you close the terminal: it is not stored anywhere and an upgrade does not print it again.
2. Choose your own password (at least 12 characters, different from the user name).
3. Set up two-step verification. Scan the QR code with an authenticator app (Microsoft Authenticator, Google Authenticator, 1Password, Aegis or similar), enter the 6-digit code, and save the 10 recovery codes somewhere safe, away from your phone. **MFA is mandatory for every account** and cannot be turned off.
4. From then on every sign-in asks for your password, then a code from the app (or one recovery code).

Users that an admin adds in **Settings, Users** go through the same steps at their first sign-in.

### If you lose access

| Problem | Fix, on the QSCAN server |
| --- | --- |
| Lost the first password, or any password | `sudo qscan user passwd NAME --temporary` (the user chooses a new one at next sign-in) |
| Lost the phone and the recovery codes | Another admin uses **Reset MFA** in Settings, Users, or `sudo qscan user reset-mfa NAME`. The user sets MFA up again at next sign-in. |
| Forgot the user name | `sudo qscan user list` |
| Rename a user | `sudo qscan user rename NAME --to NEW` |

On Windows use the same commands without `sudo`. Every one of them ends the user's sessions and is written to the audit log.

### Changing your user name or password

In **Settings, Your account**. Both need your current password and a code from your authenticator app. Other sessions are signed out. To move MFA to a new phone use **Settings, Two-step verification, Move to a new phone or app**: it needs a code from the old app, and the old one keeps working until the new one is confirmed.

### Security defaults

The web UI listens on 127.0.0.1 only, over HTTPS with TLS 1.2 or 1.3 and, with OpenSSL 3.5 or newer, post-quantum hybrid key exchange. QSCAN refuses to serve plain HTTP on a network address. See [SECURITY.md](../SECURITY.md) for everything that is hardened and how.

### Options

| Option | Effect |
| --- | --- |
| `--listen 0.0.0.0` | Make the web UI reachable from other machines. Restrict access with a firewall. |
| `--port 9443` | Use another port for the web UI |
| `--admin lefteris` | Name the first admin account |
| `--no-service` | Do not install the systemd service, start it with `qscan serve` |
| `--from-source` | Build from a git checkout (needs Node.js 20 or later) |

### Upgrade

Run the installer of the new version. Configuration, users, scans, evidence and the audit log are kept, and the database is upgraded in place. `--listen` and `--port` change the existing configuration only when you pass them. If the upgrade fails, the previous version is restored.

### Uninstall

```bash
sudo ./uninstall.sh            # remove QSCAN, keep configuration, scans, evidence and audit log
sudo ./uninstall.sh --purge    # remove everything (asks you to type DELETE)
```

Export the results you need to keep for the engagement record before purging (`qscan export`).

## Windows (preview)

Windows 10 (1809 or later), Windows 11 or Windows Server 2019 and later, 64-bit. Installation needs internet access to `astral.sh` and PyPI, or an installed Python 3.11 or later from python.org. No administrator rights are needed: QSCAN installs for the current user.

```powershell
Get-FileHash qscan-0.1.0a3-windows.zip -Algorithm SHA256   # compare with the .sha256 file
Expand-Archive qscan-0.1.0a3-windows.zip -DestinationPath .
cd qscan-0.1.0a3-windows
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

| Folder | Contents |
| --- | --- |
| `%LOCALAPPDATA%\QSCAN\app` | private Python 3.13 and QSCAN |
| `%LOCALAPPDATA%\QSCAN\data` | database, evidence, audit log |
| `%LOCALAPPDATA%\QSCAN\config.yaml` | configuration |
| `%LOCALAPPDATA%\QSCAN\tls` | self-signed P-384 certificate for the web UI |
| `%LOCALAPPDATA%\QSCAN\bin` | `qscan` command (added to your PATH) |

| Option | Effect |
| --- | --- |
| `-Listen 0.0.0.0` | Reachable from other machines. Allow the port in Windows Defender Firewall (needs an administrator). |
| `-Port 9443` | Another port for the web UI |
| `-Admin lefteris` | Name the first admin account |
| `-Autostart` | Start the web UI in the background when you sign in (a scheduled task for your user) |
| `-NoStart` | Do not start the web UI at the end |

The installer prints the admin user name and a one-time password once, at the end. First sign-in works as on Linux: choose your own password, then set up MFA (see [First sign-in](#first-sign-in)).

Start the web UI from the **QSCAN** Start menu shortcut (a console window opens, close it to stop QSCAN) or with `qscan serve`. Re-running `install.ps1` upgrades and keeps all data. Remove with `.\uninstall.ps1`, add `-Purge` to delete configuration, scans, evidence and the audit log too.

The Windows package is a preview: it is the same scanner and web UI as on Linux, and the CI installs it, scans and removes it on Windows Server on every change. Report anything that behaves differently. Scanning many ports is slower on Windows, because Windows retries refused connections before reporting them.

## First scan

1. Copy `examples/scope.example.yaml` and edit it: engagement details, authorization reference, time window, organization profile and targets.
2. In the web UI, open **Scans**, then **New scan**, paste or load the scope file, click **Check scope**, then **Start scan**.

Or from the command line:

```bash
qscan doctor --scope my-scope.yaml     # validate the scope first
qscan scan --scope my-scope.yaml --name "Q4 PQC assessment"
qscan export --scan <id> --format cbom --out client.cdx.json
```

`qscan scan` exits with 0 when coverage is complete, 2 when some checks could not be decided, and 1 on failure, so it can be used in scripts.

## Useful commands

| Command | What it does |
| --- | --- |
| `qscan doctor` | Check dependencies, storage, database, audit chain, and run the self-test |
| `qscan scans` | List scans |
| `qscan export --scan ID --format json\|findings.csv\|verdicts.csv\|cbom` | Export results |
| `qscan user add NAME --role admin\|operator\|auditor --temporary` | Add a user who chooses their own password and sets up MFA at first sign-in |
| `qscan user passwd NAME --temporary` | Set a temporary password |
| `qscan user reset-mfa NAME` | Make the user set up MFA again (lost phone) |
| `qscan user rename NAME --to NEW` | Rename a user |
| `qscan user list` | List users with their MFA state |
| `qscan never-scan list` | Show the never-scan list |
| `qscan never-scan add 10.0.0.5 10.0.1.0/24 db.corp.example --note "production"` | Add targets that no scan may contact |
| `qscan never-scan remove 10.0.0.5` | Allow scans to reach a target again |
| `qscan audit verify` | Verify the hash-chained audit log |
| `sudo systemctl status qscan` | Service status |
| `sudo journalctl -u qscan -n 100` | Service logs |

## Configuration

`/etc/qscan/config.yaml`:

```yaml
listen_host: "127.0.0.1"
listen_port: 8443
data_dir: "/var/lib/qscan"
database_url: "sqlite:////var/lib/qscan/qscan.db"
tls_cert: "/etc/qscan/tls.crt"
tls_key: "/etc/qscan/tls.key"
```

- **Your own certificate:** replace `tls.crt` and `tls.key` (key readable by group `qscan`), then `sudo systemctl restart qscan`.
- **PostgreSQL:** install the extra with `sudo /opt/qscan/venv/bin/python -m pip install "psycopg[binary]"` and set `database_url: "postgresql+psycopg://qscan:PASSWORD@localhost/qscan"`.

## Running the CLI

`qscan` runs as the `qscan` service account, so the CLI and the web UI share one database. You can still use files in your own home directory: the wrapper reads the file given to `--scope` and writes the file given to `--out` as you, not as the service account, and the audit log records your login name.

```bash
qscan scan --scope ~/engagements/acme/scope.yaml --name "ACME Q4"
qscan export --scan 3f2a91c0 --format verdicts.csv --out ~/engagements/acme/readiness.csv
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| The browser cannot connect | `sudo systemctl status qscan`. If listening on 127.0.0.1, connect from the same machine or reinstall with `--listen 0.0.0.0`. |
| "Scope rejected: window is closed" | The scan time is outside `engagement.window`. Fix the dates, including the timezone offset. |
| Many undecided checks | Usually a firewall or IPS dropping probes. Open **Coverage** for the reason per check, lower the rate limits, then click **Re-run undecided checks**. |
| `qscan doctor` reports a failure | Each failing line includes a fix. |

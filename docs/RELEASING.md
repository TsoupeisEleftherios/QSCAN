# Publishing a release on GitHub

The repository holds the **source**. The packages people install go on the **Releases page**, not in the repository.

## 1. Repository contents

Upload the contents of `QSCAN-source-<version>.zip` (the `QSCAN` folder) to the repository root: `README.md`, `LICENSE`, `install.sh`, `uninstall.sh`, `install.ps1`, `uninstall.ps1`, `backend/`, `frontend/`, `docs/`, `screenshots/`, `examples/`, `scripts/` and `.github/`.

Do not commit build output. `.gitignore` already excludes `release/`, `backend/dist/`, `backend/qscan/web/static/`, `frontend/node_modules/` and virtual environments.

## 2. Wait for CI

The push runs `.github/workflows/ci.yml`: backend tests, web UI build, script checks, the release build, an install, scan, upgrade and uninstall on eight Linux distributions, and the same on Windows. Publish only when every job is green. The `release` job also uploads the packages as a build artifact named `qscan-release`.

## 3. Create the release

On GitHub: **Releases, Draft a new release**.

| Field | Value |
| --- | --- |
| Tag | `v0.1.0a3` (create it on publish, target `main`) |
| Title | `QSCAN 0.1.0a3` |
| Description | The 0.1.0a3 section of `docs/CHANGES.md` |
| Set as a pre-release | Yes, while the version ends in `a` (alpha) |

Attach these four files as release assets (drag them into the "Attach binaries" box):

| File | For |
| --- | --- |
| `qscan-0.1.0a3.tar.gz` | Linux |
| `qscan-0.1.0a3.tar.gz.sha256` | Linux checksum |
| `qscan-0.1.0a3-windows.zip` | Windows |
| `qscan-0.1.0a3-windows.zip.sha256` | Windows checksum |

GitHub adds the source code archives by itself.

## 4. Build the packages yourself (optional)

```bash
./scripts/build_release.sh
```

Writes all four files to `release/`. Needs Node.js 20+, uv and zip.

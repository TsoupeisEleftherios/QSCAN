# QSCAN Testing, CI and Self-Checks

Design version 0.2 (pre-build).

A feature is done only when its tests pass in CI. Beyond the brief's list, QSCAN adds parser fuzzing (a scanner parses bytes chosen by the target, so a hostile server must not be able to crash or exploit it), fault injection (to prove faults become gaps, never PASS) and verdict tests (to prove every control can go both ways).

## Test layers

| Layer | What it proves | Tool | Gate |
| --- | --- | --- | --- |
| Unit | Risk, verdict, Mosca and scoring logic | pytest | 90% branch coverage on `engine/`, fails below |
| Property | Invariants hold for any input, for example replacing a BROKEN usage with a SAFE one never lowers a score, and the verdict truth table holds for every combination | Hypothesis | Must pass |
| Parser fuzzing | TLS, SSH, IKE and LDAP response parsers survive malformed input | Hypothesis and Atheris | No crash, no hang over 2 seconds |
| Plugin contract | Every plugin honours the interface in [DESIGN.md](DESIGN.md#2-plugin-interface) | Shared pytest suite | Must pass |
| Integration | Each plugin against its real lab service, no mocks | pytest and the Docker lab | Must pass |
| Completeness | Lab scan ends COMPLETE with zero gaps and zero unknown algorithms. Matrix size equals the ground-truth count. | pytest and the lab | Any gap fails |
| Fault injection | Drops, latency, resets and truncation each become the right gap code, get retried, never become PASS | Toxiproxy (`tls-flaky`) | Must pass |
| Kill and resume | Killing a worker mid-scan and resuming gives the same golden output as an uninterrupted scan | pytest and Docker | Must pass |
| Golden | Lab scan output is byte-identical to the approved snapshot | Normalized JSON diff | Any diff fails |
| Accuracy | Findings match hand-written ground truth | Precision and recall script | Lab: 1.00 and 1.00. Extra fixture corpus: threshold set in config. |
| Verdicts | Golden verdict matrix matches. Every control is exercised both COMPLIANT and NON-COMPLIANT in the lab. | pytest | Must pass, one-sided controls listed |
| End to end | Every screen shows the same values the API holds for the lab scan, demo walkthrough completes | Playwright and axe | Must pass, no accessibility violations |
| Outputs | PDF numbers and verdicts equal the database. CBOM is schema-valid. | pdfplumber, JSON Schema | Must pass |
| Migrations | Upgrade and downgrade on an empty and a seeded database | Alembic | Must pass |
| Ruleset | Every control has criterion, requirements, source, locator, and an excerpt found verbatim in its snapshot | `qscan ruleset validate` | Must pass |

The lab accuracy threshold is 1.00 deliberately. The lab is fully known, so any miss there is a bug, not noise.

## CI on every pull request (GitHub Actions)

```mermaid
flowchart LR
    A["Lint and types<br/>ruff, ESLint, mypy strict, tsc strict"] --> D
    B["Fast tests<br/>unit, property, short fuzz, contract,<br/>ruleset gates, OpenAPI client drift"] --> D
    C["Build and supply chain<br/>images pinned by digest, Trivy,<br/>pip-audit, npm audit, gitleaks"] --> D
    D["Lab tests<br/>integration, completeness, fault injection,<br/>kill and resume, golden, accuracy, verdicts"] --> E
    E["Full stack<br/>Playwright E2E, report and CBOM validation"] --> F["Merge allowed"]
```

- The first three stages run in parallel.
- Python dependencies are locked with hashes through uv, frontend through pnpm, base images by digest.
- Renovate proposes dependency updates as reviewable pull requests.
- A nightly job runs the long fuzzing budget and the full-port (`all`) discovery against the lab.

## `qscan doctor`

Prints PASS or FAIL per component, each FAIL with a fix hint, and exits non-zero on any FAIL so it can gate scripted scans.

| Check | Why |
| --- | --- |
| Python and package versions match the lock file | Reproducibility |
| External tools present: OpenSSL 3.5+ with ML-KEM groups, any tool a plugin declares | Otherwise checks become `DEPENDENCY_MISSING` gaps |
| PostgreSQL reachable and at the latest migration, Redis reachable, at least one worker heartbeat | Scans cannot run otherwise |
| Evidence store writable | Findings need evidence |
| UDP socket permission | IKE probes |
| Clock skew under 60 seconds | Certificate expiry checks depend on it |
| Scope file valid and in window, if one is given | Fail before the scan, not during |
| Lab services detected outside a lab engagement | Safety warning |
| **Self-test:** full evaluate pipeline over bundled recorded handshakes, compared with expected findings and verdicts | Proves the engines work on this install |

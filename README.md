# A Formally Defined Open-Source DevSecOps Framework
### for Cloud-Native CI/CD Pipelines

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-blue)](https://github.com/features/actions)
[![Tools: OSS Only](https://img.shields.io/badge/Tools-Open--Source%20Only-orange)](https://github.com/itsmaniche18/cloud-native-devsecops-framework)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen)](CONTRIBUTING.md)

A **formally defined, language-agnostic, open-source** security enforcement framework for cloud-native CI/CD pipelines.

**No commercial tools. No usage limits. No licensing costs. No cloud account required for scanning.**

Drop it into any GitHub Actions workflow to add five automated security gates:

| Gate | Tool | Detects |
|------|------|---------|
| g1 | [Opengrep](https://opengrep.dev) — SAST | SQL injection, XSS, insecure code |
| g2 | [Gitleaks](https://github.com/gitleaks/gitleaks) — Secrets | API keys, credentials, private keys |
| g3 | [Trivy](https://trivy.dev) fs — SCA | Vulnerable dependencies |
| g4 | [Trivy](https://trivy.dev) image — Container | OS and app CVEs in Docker image |
| g5 | [OWASP ZAP](https://zaproxy.org) — DAST | Runtime vulnerabilities |
| — | [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | Centralised reporting (optional) |

---

## Quick Start — 2 Minutes

Copy `.github/workflows/security-scan.yml` from this repository into your own repository. Push or open a PR. Done.

Findings appear in the **GitHub Security tab** automatically — no DefectDojo, no AWS, no configuration needed.

```bash
cp .github/workflows/security-scan.yml your-repo/.github/workflows/
```

> For language-specific pre-configured workflows, see the `examples/` folder.

---

## Why This Framework

| Problem | Solution |
|---------|---------|
| Commercial tools have usage limits | All five gates use fully open-source tools |
| Most pipelines cover only 1-2 layers | Five layers: SAST, Secrets, SCA, Container, DAST |
| Blocking behaviour is ad hoc | Formal model — D(P) = block if any gate fails |
| Tied to one cloud provider | Scan-only mode works with no cloud account |
| Hard to scan open source projects | `scan-external.yml` scans any public GitHub repo |

---

## How It Works

The framework uses a formal security enforcement model:

```
Gate decision:   gi = 1  if all findings below threshold θi
                 gi = 0  otherwise

Deployment:      D(P) = deploy  if all gi = 1
                 D(P) = block   if any gi = 0
```

Gates g1, g2, g3 run **in parallel** (Phase 1). Gate g4 runs after Phase 1 passes (Phase 2). Gate g5 runs after Phase 2 passes (Phase 3).

---

## Gate Details

### g1 — Opengrep (SAST)

Scans source code before building and detects:

- SQL injection and command injection
- Cross-site scripting (XSS)
- Insecure cryptographic usage
- Hardcoded credentials
- OWASP Top 10 vulnerability patterns

**Changing the rule set for your language:**

```yaml
# In security-scan.yml, find the opengrep job and change --config:

# PHP
--config auto,p/php,p/owasp-top-ten

# Python
--config auto,p/python,p/django,p/flask,p/owasp-top-ten

# Java
--config auto,p/java,p/owasp-top-ten

# Node.js / JavaScript
--config auto,p/javascript,p/typescript,p/nodejs,p/owasp-top-ten

# Go
--config auto,p/golang,p/owasp-top-ten

# Ruby
--config auto,p/ruby,p/rails,p/owasp-top-ten
```

Browse all available rule packs at [opengrep.dev/rules](https://opengrep.dev/rules).

---

### g2 — Gitleaks (Secrets Detection)

Scans your full Git history and working directory for exposed credentials using 150+ detection patterns:

- AWS access keys and secret access keys
- Private keys (RSA, EC, PGP)
- API tokens (OpenAI, Stripe, Sendgrid, GitHub, and many more)
- Database connection strings with passwords
- OAuth tokens and client secrets

All findings are reported to the GitHub Security tab as SARIF. Any detected secret blocks the production pipeline.

---

### g3 — Trivy Filesystem Scan (SCA)

Scans dependency lock files against published vulnerability databases (NVD, GHSA, Red Hat, Debian). No configuration needed — Trivy auto-detects the lock files present in your repository:

| Language | Lock File |
|----------|-----------|
| PHP | `composer.lock` |
| Node.js | `package-lock.json`, `yarn.lock` |
| Python | `requirements.txt`, `Pipfile.lock`, `poetry.lock` |
| Java | `pom.xml`, `build.gradle` |
| Go | `go.sum` |
| Ruby | `Gemfile.lock` |
| Rust | `Cargo.lock` |
| .NET | `packages.lock.json` |

---

### g4 — Trivy Container Image Scan

Builds your Docker image and scans it before any push to a registry. Detects:

- **OS-level:** CVEs in base image packages (Ubuntu, Alpine, Debian)
- **App-level:** CVEs in libraries installed inside the container

g3 and g4 work together: g3 catches vulnerable declared dependencies, g4 catches vulnerable OS packages and anything in the base image that g3 cannot see.

---

### g5 — OWASP ZAP (DAST)

Performs active security testing against a running application. Detects runtime vulnerabilities that static analysis cannot find:

- Cross-site scripting via injected payloads
- SQL injection via active probing
- Missing security headers (CSP, HSTS, X-Frame-Options)
- Session management flaws
- Directory traversal

**Requires:** A publicly accessible `SANDBOX_URL`. Gate g5 is skipped automatically if this secret is not set.

---

## Workflow Files

### `security-scan.yml` — Scan Only (No Deployment)

Works with any repository. No cloud account needed. All findings go to the GitHub Security tab.

- Triggers on PR to any branch, push to main, or manual trigger
- Gates g1-g4 run automatically
- Gate g5 runs only if `SANDBOX_URL` is set
- DefectDojo upload runs only if `DEFECTDOJO_URL` is set

### `scan-external.yml` — Scan Any Public Repository

Scan any public GitHub repository from the Actions tab. Use this to:

- Research security posture of open source projects
- Find vulnerabilities to contribute fixes for
- Generate SARIF reports for responsible disclosure

**How to use:**
1. Go to **Actions tab** in this repository
2. Select **Scan External Repository**
3. Click **Run workflow**
4. Enter the target repository URL
5. Download the SARIF reports from the artifacts section

---

## Reporting Findings — GitHub Security Tab vs DefectDojo

The framework supports two reporting modes:

### Mode 1 — GitHub Security Tab (No setup required)

All SARIF files are uploaded to your repository's Security tab automatically. This is free and built into GitHub. Works for any public or private repository with GitHub Advanced Security enabled.

Go to: **Your repo > Security > Code scanning alerts**

### Mode 2 — DefectDojo (Optional, requires VPS)

For teams who want centralised vulnerability management with deduplication, remediation tracking, and a unified dashboard across all five gates.

**Requirements:** A VPS with a public IP. GitHub Actions runners cannot reach `localhost`.

```bash
# On your VPS (4 GB RAM minimum)
git clone https://github.com/DefectDojo/django-DefectDojo
cd django-DefectDojo
docker-compose up -d
docker-compose logs initializer | grep 'Admin password'
```

Then add these optional secrets to enable DefectDojo upload:

| Secret | Value |
|--------|-------|
| `DEFECTDOJO_URL` | `http://YOUR_VPS_IP:8080` |
| `DEFECTDOJO_TOKEN` | API v2 token from your profile |
| `DD_ENGAGEMENT_OPENGREP` | Engagement ID for g1 |
| `DD_ENGAGEMENT_GITLEAKS` | Engagement ID for g2 |
| `DD_ENGAGEMENT_TRIVY_SCA` | Engagement ID for g3 |
| `DD_ENGAGEMENT_TRIVY_CONTAINER` | Engagement ID for g4 |

---

## Optional Secrets

The only required secret for scanning is `SANDBOX_URL` (for g5 DAST). Everything else is optional:

| Secret | Required | Purpose |
|--------|----------|---------|
| `SANDBOX_URL` | Optional (g5 only) | URL of running app for DAST scanning |
| `DEFECTDOJO_URL` | Optional | Enable DefectDojo centralised reporting |
| `DEFECTDOJO_TOKEN` | Optional | DefectDojo API token |
| `DD_ENGAGEMENT_*` | Optional | DefectDojo engagement IDs per gate |

For deployment (if you use the full AWS example), additional secrets are needed — see the `examples/aws-ecs/` folder.

---

## Language Examples

Pre-configured workflows are in the `examples/` folder:

```
examples/
├── nodejs/           # Node.js / JavaScript / TypeScript
├── python/           # Python (Django, Flask, FastAPI)
├── java/             # Java (Maven, Gradle)
└── golang/           # Go
```

Copy the workflow file from your language folder to `.github/workflows/security-scan.yml` in your repository.

---

## Scanning Open Source Projects

Use `scan-external.yml` to find and report security vulnerabilities in open source projects.

### Responsible Disclosure Process

1. **Scan:** Run `scan-external.yml` against the target repository
2. **Review:** Download SARIF reports and review findings manually
3. **Verify:** Confirm findings are genuine vulnerabilities, not false positives
4. **Report:** Open a GitHub issue in the target repo with a clear description
5. **Contribute:** If you can fix it, open a Pull Request with the fix
6. **Wait:** Give maintainers reasonable time to fix before any public disclosure

### Finding Good Targets

Good candidates for scanning:
- Projects with no recent security audits
- Projects with many dependencies (g3 will find CVEs)
- Projects that handle user input (g1 SAST is valuable here)
- Projects with a `Dockerfile` (g4 container scan)

---

## Repository Structure

```
.github/workflows/
├── security-scan.yml          # Primary: scan-only, works for any repo
└── scan-external.yml          # Scan any public GitHub repository
examples/
├── nodejs/security-scan.yml   # Node.js / TypeScript
├── python/security-scan.yml   # Python (Django, Flask, FastAPI)
├── java/security-scan.yml     # Java (Maven, Gradle)
└── golang/security-scan.yml   # Go
CONTRIBUTING.md                # How to add gates and contribute
SECURITY.md                    # Vulnerability disclosure policy
LICENSE                        # MIT License
README.md
```

---

## Enabling Production Blocking

By default, all gates use exit-code 0 — the pipeline never blocks. This is intentional for the scan-only mode.

To enforce blocking in your own repository, change the exit codes in the workflow:

```yaml
# g1 Opengrep — remove '|| true' to block
run: opengrep scan --config auto --sarif-output opengrep.sarif --error .
# (remove '|| true' at the end)

# g2 Gitleaks — change exit-code
--exit-code 1

# g3 Trivy SCA — change exit-code
exit-code: 1

# g4 Trivy container — change exit-code
exit-code: 1

# g5 OWASP ZAP — change fail_action
fail_action: true
```

---

## Security of This Framework

All GitHub Actions in this workflow are pinned to **exact commit SHAs** — not mutable version tags. This protects against supply chain attacks where a tag is updated with malicious code.

```yaml
# Safe — pinned to exact SHA
uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683

# Unsafe — tag can be updated
uses: actions/checkout@v4
```

When updating action versions, always pin to the new SHA, not the tag.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **g1 Opengrep takes a long time** | Expected for large codebases. Narrow the scan path with `--include` or exclude vendor directories with `--exclude vendor/`. |
| **g2 Gitleaks finds too many false positives** | Add a `.gitleaks.toml` to your repository to configure allowed patterns. See [Gitleaks docs](https://github.com/gitleaks/gitleaks#configuration). |
| **g3 Trivy SCA finds 0 vulnerabilities** | Verify a supported lock file exists in the repository root. Trivy does not traverse subdirectories by default. |
| **g4 Container scan fails — no Dockerfile** | g4 requires a `Dockerfile`. If your repo has no Dockerfile, remove or skip the `trivy-container` job. |
| **g5 ZAP is skipped** | Set the `SANDBOX_URL` secret to a publicly accessible URL of your running application. |
| **DefectDojo upload fails (401)** | Regenerate the API v2 token from your DefectDojo profile page and update `DEFECTDOJO_TOKEN`. |
| **DefectDojo not reachable** | DefectDojo must be on a public IP. GitHub runners cannot reach `localhost`. Open port 8080 on your VPS firewall. |
| **SARIF not appearing in Security tab** | Ensure `security-events: write` is in the workflow permissions and GitHub Advanced Security is enabled for your repository. |
| **scan-external.yml fails to clone** | Verify the repository URL is a valid public GitHub repository URL (https://github.com/owner/repo). |

---

## Future Work

This framework is actively looking for contributors to add:

1. **Authenticated DAST** — ZAP with session credentials for scanning behind login
2. **IaC scanning (g6)** — Trivy config or Checkov for Terraform and CloudFormation
3. **License compliance** — detect dependencies with incompatible licenses
4. **SBOM generation** — generate Software Bill of Materials with Trivy
5. **Multi-language examples** — Ruby, Rust, .NET, PHP examples in `examples/`
6. **Slack/Teams notifications** — post findings summary to a channel
7. **PR comments** — post a findings summary as a PR comment

See [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

---

## Tools Reference

| Tool | Role | Version | License | Docs |
|------|------|---------|---------|------|
| [Opengrep](https://opengrep.dev) | SAST | v1.18.0 | LGPL-2.1 | [docs](https://opengrep.dev/docs) |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Secrets | latest | MIT | [wiki](https://github.com/gitleaks/gitleaks/wiki) |
| [Trivy](https://trivy.dev) | SCA + Container | latest | Apache-2.0 | [docs](https://aquasecurity.github.io/trivy) |
| [OWASP ZAP](https://zaproxy.org) | DAST | v0.13.0 action | Apache-2.0 | [docs](https://www.zaproxy.org/docs) |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | Reporting | latest | BSD-3-Clause | [docs](https://defectdojo.com/docs) |

---

## GitHub Topics

To help others discover this framework, the following topics are set on this repository:

`devsecops` `security` `github-actions` `sast` `dast` `sca` `secrets-detection`
`opengrep` `gitleaks` `trivy` `owasp-zap` `defectdojo` `vulnerability-scanning`
`ci-cd` `open-source-security` `sarif`

---

## License

MIT License — free to use, modify, and distribute. See [LICENSE](LICENSE).

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). All contributions welcome — new gates, language examples, bug fixes, documentation improvements.

---

## Acknowledgements

Thanks to the open-source community behind Opengrep, Gitleaks, Trivy, OWASP ZAP, and DefectDojo.

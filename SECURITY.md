# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| latest (main branch) | Yes |

## Reporting a Vulnerability in This Framework

If you discover a security vulnerability **in this framework itself** (in the workflow files, scripts, or documentation), please report it responsibly.

### Do Not

- Do not open a public GitHub issue with exploit details
- Do not submit a PR that demonstrates an exploit against this repository
- Do not publicly disclose the vulnerability before it is fixed

### Do

**Option 1 — GitHub Private Vulnerability Reporting (preferred):**

1. Go to the **Security** tab of this repository
2. Click **Report a vulnerability**
3. Fill in the details

**Option 2 — Email:**

Contact the maintainer directly with the subject line `[SECURITY] Vulnerability in devsecops-framework`.

### What to Include

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix if you have one

### Response Time

You will receive an acknowledgement within 72 hours. A fix will be released as soon as possible, typically within 7 days for critical issues.

---

## Reporting Vulnerabilities Found in Scanned Projects

If you use `scan-external.yml` to scan a public repository and find vulnerabilities in that project, follow responsible disclosure for that project:

1. Check if the project has a `SECURITY.md` or `.github/SECURITY.md`
2. If yes, follow their disclosure process
3. If no, open a GitHub issue describing the finding without including exploit code
4. Give maintainers at least 90 days to fix before public disclosure

---

## Security of This Framework

All GitHub Actions in this workflow are pinned to **exact commit SHAs** to protect against supply chain attacks. If you notice any action using a mutable tag instead of a SHA, please open an issue.

Example of safe pinning:
```yaml
uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4.2.2
```

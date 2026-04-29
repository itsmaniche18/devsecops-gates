# Contributing to the DevSecOps Framework

Thank you for your interest in contributing. This framework is built to be community-driven — anyone can add new security gates, improve existing ones, contribute language examples, or report vulnerabilities found in open source projects.

---

## Ways to Contribute

### 1. Report Vulnerabilities Found in Open Source Projects

Use the `scan-external.yml` workflow to scan any public repository. If you find High or Critical vulnerabilities:

1. Fork the target repository
2. Download the SARIF report from your workflow run
3. Open an issue in the target repo describing the findings
4. If you can fix it, open a Pull Request with the fix

This is responsible disclosure — always give maintainers time to fix before making findings public.

### 2. Add a New Security Gate

Each gate is a self-contained job in the workflow. To add a new gate:

1. Create a new branch: `git checkout -b gate/tool-name`
2. Add the job to `security-scan.yml` following the existing gate pattern
3. Add a description in the Gate Details section of `README.md`
4. Add a troubleshooting entry if relevant
5. Open a Pull Request

**Gate requirements:**
- Must use a fully open-source tool with no usage limits
- Must output SARIF format (or convert to SARIF)
- Must have a clear threshold (what blocks vs what is advisory)
- Must include a comment explaining what it detects

### 3. Add a Language Example

Add a pre-configured workflow for a language not yet covered:

1. Create `examples/your-language/security-scan.yml`
2. Set the correct Opengrep rule set for that language
3. Document any language-specific Trivy lock file if needed
4. Open a Pull Request

### 4. Improve Documentation

- Fix typos or unclear instructions
- Add a troubleshooting entry
- Translate the README

### 5. Improve Existing Gates

- Improve detection accuracy
- Reduce false positives
- Speed up execution
- Pin to a newer action SHA

---

## Pull Request Process

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-change`
3. Make your changes
4. Test your workflow by running it on a sample repository
5. Open a Pull Request with a clear description of what changed and why

**PR title format:**
- `gate: add <tool-name> as new security gate`
- `fix: resolve false positive in g1 Opengrep`
- `docs: add Python example workflow`
- `chore: pin g3 Trivy action to SHA`

---

## Security Policy

If you find a vulnerability in this framework itself (not in a target repo), please open an issue marked `[SECURITY]` or email the maintainer directly. Do not open a public PR with exploit code.

---

## Code of Conduct

Be respectful. Security research is important. Treat all contributors and maintainers with professionalism.

---

## Adding a Gate — Template

```yaml
  your-tool:
    name: "gN — Category (Tool Name)"
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@<SHA>  # pin to exact SHA

      - name: Run your tool
        run: |
          # install and run tool
          # output to tool-name.sarif

      - name: Upload SARIF to GitHub Security tab
        uses: github/codeql-action/upload-sarif@<SHA>
        if: always()
        with:
          sarif_file: tool-name.sarif
          category: your-tool-name

      - name: Upload SARIF as artifact
        uses: actions/upload-artifact@<SHA>
        if: always()
        with:
          name: your-tool-sarif
          path: tool-name.sarif
```

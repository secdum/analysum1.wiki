This page shows how to embed SecDojo Scanner in CI/CD pipelines. The primary example is GitHub Actions (the project's own CI provider), with notes on GitLab CI, Jenkins, and other systems.

---

## Why CI Integration Matters

Static analysis is most valuable when it runs **automatically on every change**. Manual scans miss the moment of intent,because by the time someone notices a vulnerability in code that landed three weeks ago, the author has moved on. CI integration shifts the feedback loop to seconds after the commit.

The two most common patterns:

1. **Block bad merges** - fail the PR check if new findings appear
2. **Track findings over time** - upload SARIF to a dashboard regardless of pass/fail

Both are supported.

---

## GitHub Actions: Minimal Example

A self-contained workflow that scans your repo on every push and PR:

```yaml
# .github/workflows/secdojo-scan.yml
name: SecDojo Security Scan

on:
  push:
    branches: [main]
  pull_request:

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install C tools
        run: |
          sudo apt-get update
          sudo apt-get install -y cppcheck flawfinder
          pip install semgrep

      - name: Install Rust tools
        run: |
          rustup component add clippy
          cargo install cargo-audit
          cargo install cargo-geiger

      - name: Clone SecDojo Scanner
        uses: actions/checkout@v4
        with:
          repository: secdum/analysum
          path: secdojo

      - name: Run scan
        run: python3 secdojo/secdojo/secdojo_scan.py --lang all --path .
```

This installs every dependency in the runner, clones SecDojo as a sibling repository, and runs the scan. Acceptable for an initial setup; slower than the Docker variant.

---

## GitHub Actions: Using the Docker Image

A faster, more reproducible variant uses the pre-built unified Docker image:

```yaml
name: SecDojo Security Scan

on:
  push:
    branches: [main]
  pull_request:

jobs:
  scan:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/secdum/secdojo-scanner:latest
    steps:
      - uses: actions/checkout@v4

      - name: Run scan
        run: python3 /app/secdojo/secdojo_scan.py --lang all --path .
```

The `container:` key tells GitHub Actions to run every step inside the scanner image. The checkout still happens in the runner workspace, which is automatically available inside the container.

**Note**: this assumes the image has been pushed to GitHub Container Registry (`ghcr.io`). If it hasn't, replace with your own registry path or fall back to the build-and-run pattern in **[[Docker Usage]]**.

---

## Uploading SARIF to GitHub Code Scanning

To make findings appear in the **Security → Code scanning** tab of your repository:

```yaml
- name: Run scan and produce SARIF
  run: |
    python3 secdojo/secdojo_scan.py --lang all --path . > results.sarif
  continue-on-error: true

- name: Upload SARIF
  if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: results.sarif
    category: secdojo-scan
```

Two important details:

- **`continue-on-error: true`** on the scan step ensures findings don't fail the job *before* the SARIF gets uploaded
- **`if: always()`** on the upload step runs even when the scan step failed
- **`category:`** distinguishes SecDojo findings from other scanners' findings on the same repo (CodeQL, Dependabot, etc.)

Once uploaded, findings appear in the GitHub UI with file annotations, severity badges, and per-PR diffs.

---

## Failing Builds on Findings

If you want PRs to fail when new findings appear:

```yaml
- name: Run scan
  run: python3 secdojo/secdojo_scan.py --lang all --path .
  # Exit code 1 (findings) and 2 (errors) both fail the step
```

To allow some findings (e.g., LOW only) but fail on others, post-process the SARIF:

```yaml
- name: Run scan
  run: python3 secdojo/secdojo_scan.py --lang all --path . > results.sarif
  continue-on-error: true

- name: Fail on critical/high findings
  run: |
    HIGH_COUNT=$(jq '[.runs[].results[] | select(.level=="error")] | length' results.sarif)
    echo "High-severity findings: $HIGH_COUNT"
    if [ "$HIGH_COUNT" -gt 0 ]; then
      exit 1
    fi
```

The SARIF format makes this filtering tractable. See **[[SARIF Output Format]]** for more `jq` recipes.

---

## Caching for Speed

Repeated CI runs benefit enormously from caching the Rust toolchain and Cargo registry:

```yaml
- name: Cache cargo
  uses: actions/cache@v4
  with:
    path: |
      ~/.cargo/registry
      ~/.cargo/git
      target
    key: ${{ runner.os }}-cargo-${{ hashFiles('**/Cargo.lock') }}
    restore-keys: |
      ${{ runner.os }}-cargo-
```

This can cut Rust scan time from several minutes to under one minute on subsequent runs.

For Semgrep, cache its rule downloads:

```yaml
- name: Cache semgrep
  uses: actions/cache@v4
  with:
    path: ~/.semgrep
    key: ${{ runner.os }}-semgrep-${{ hashFiles('**/.semgrepignore') }}
```

---

## Multi-Language Repositories

For repos with C and Rust in different subdirectories, run each scan separately and combine SARIF results:

```yaml
- name: Scan C subtree
  run: python3 secdojo/secdojo_scan.py --lang c --path ./c_module > c.sarif
  continue-on-error: true

- name: Scan Rust subtree
  run: python3 secdojo/secdojo_scan.py --lang rust --path ./rust_module > rust.sarif
  continue-on-error: true

- name: Combine SARIF
  run: |
    jq -s '{
      "$schema": "https://json.schemastore.org/sarif-2.1.0.json",
      "version": "2.1.0",
      "runs": [.[0].runs[], .[1].runs[]]
    }' c.sarif rust.sarif > combined.sarif

- name: Upload combined SARIF
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: combined.sarif
```

This pattern avoids the overhead of `--lang all` when the subtrees are small and well-separated.

---

## Scheduled Scans

For deep audits that take too long for per-PR runs:

```yaml
on:
  schedule:
    - cron: '0 3 * * 0'  # Sundays at 03:00 UTC

jobs:
  full-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Full polyglot scan
        run: python3 secdojo/secdojo_scan.py --lang all --path . --timeout 1800
```

Weekly scheduled scans catch issues introduced by dependency updates, new RustSec advisories, or rule database changes — things that don't appear on per-PR diffs.

---

## Self-Hosted Runners

For controlled environments (banking, government, hardware constraints), the project ships a self-hosted runner Docker image via the root-level `Dockerfile`. See **[[Docker Usage]]** for the runner build process.

Once registered with GitHub:

```yaml
jobs:
  scan:
    runs-on: [self-hosted, linux, secdojo]
    steps:
      # ...same as before
```

The `[self-hosted, linux, secdojo]` label set must match the runner's registration. Self-hosted runners are useful when you need pre-installed toolchains, network access to private dependencies, or compliance with on-prem policies.

---

## GitLab CI Example

```yaml
# .gitlab-ci.yml
stages:
  - scan

secdojo:
  stage: scan
  image: ghcr.io/secdum/secdojo-scanner:latest
  script:
    - python3 /app/secdojo/secdojo_scan.py --lang all --path .
  artifacts:
    when: always
    paths:
      - results.sarif
    reports:
      sast: results.sarif  # GitLab understands SARIF as SAST report
```

GitLab's SAST integration reads SARIF directly. Findings appear in the **Security & Compliance → Vulnerability Report** UI.

---

## Jenkins Example

A declarative pipeline:

```groovy
pipeline {
  agent {
    docker { image 'ghcr.io/secdum/secdojo-scanner:latest' }
  }
  stages {
    stage('Scan') {
      steps {
        sh 'python3 /app/secdojo/secdojo_scan.py --lang all --path . > results.sarif'
      }
    }
    stage('Publish') {
      steps {
        archiveArtifacts artifacts: 'results.sarif'
        recordIssues tool: sarif(pattern: 'results.sarif')
      }
    }
  }
}
```

The `recordIssues` step requires the Jenkins Warnings Next Generation plugin, which has native SARIF support.

---

## Exit Code Semantics in CI

Recall the exit code convention from **[[CLI Reference]]**:

| Code | CI Treatment |
|------|--------------|
| `0` | ✅ Job succeeds |
| `1` | Configurable — typically ⚠️ warning, optionally ❌ fail |
| `2` | ❌ Job fails (scan error) |

Most CI systems treat any non-zero exit code as failure by default. Use `continue-on-error: true` (GitHub Actions), `allow_failure: true` (GitLab), or `catchError` blocks (Jenkins) when you want to upload SARIF even after a non-zero exit.

---

## Performance Expectations

Rough benchmarks from real workflows:

| Codebase | Tool | Time (cold cache) | Time (warm cache) |
|----------|------|-------------------|-------------------|
| Small C project (50 files) | All C tools | 30s | 15s |
| Medium Rust crate (50 deps) | All Rust tools | 5min | 2min |
| Large Rust workspace (200 deps) | All Rust tools | 15min | 8min |
| Polyglot monorepo | `--lang all` | 20min | 10min |

Cargo dependency downloads and Rust compilation dominate the cold-cache numbers. Always cache `~/.cargo/registry` and `target/` in CI.

---

## See Also

- **[[CLI Reference]]** — exit codes and flag reference
- **[[Docker Usage]]** — image options for CI
- **[[SARIF Output Format]]** — how to consume the output
- **[[Quick Start]]** — local workflow before automating

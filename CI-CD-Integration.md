This page shows how to embed SecDojo Scanner in CI/CD pipelines. The primary example is GitHub Actions (the project's own CI provider), with notes on GitLab CI, Jenkins, and other systems.

---

## Why CI Integration Matters

Static analysis is most valuable when it runs **automatically on every change**. Manual scans miss the moment of intent, because by the time someone notices a vulnerability in code that landed three weeks ago, the author has moved on. CI integration shifts the feedback loop to seconds after the commit.

The two most common patterns:

1. **Block bad merges** — fail the PR check if new findings appear
2. **Track findings over time** — upload SARIF to a dashboard regardless of pass/fail

Both are supported.

---

## GitHub Actions: The Project's Own CI

The project uses two workflows:

### `ci.yml` — Runs on every push/PR

Tests the scanner against known vulnerable code in `examples/`. Uses `set +e` to handle exit code 1 (findings found) without failing the job:

```yaml
name: SecDojo-Scan CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  security-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build Unified Docker Image
        run: docker build -f Dockerfile.unified -t secdojo-scanner:test .

      - name: Run Tool Against C Test Files
        run: |
          set +e
          docker run --rm secdojo-scanner:test \
            python3 secdojo/secdojo_scan.py --lang c --path examples/c_vun_codes
          EXIT_CODE=$?
          set -e
          if [ $EXIT_CODE -eq 0 ] || [ $EXIT_CODE -eq 1 ]; then
            echo "C Scan passed (exit code $EXIT_CODE)."
            exit 0
          else
            echo "C Scan failed with runtime error (exit code $EXIT_CODE)."
            exit $EXIT_CODE
          fi

      - name: Run Tool Against Rust Test Repository
        run: |
          set +e
          docker run --rm secdojo-scanner:test \
            python3 secdojo/secdojo_scan.py --lang rust --path examples/rust_insecure
          EXIT_CODE=$?
          set -e
          if [ $EXIT_CODE -eq 0 ] || [ $EXIT_CODE -eq 1 ]; then
            echo "Rust Scan passed (exit code $EXIT_CODE)."
            exit 0
          else
            echo "Rust Scan failed with runtime error (exit code $EXIT_CODE)."
            exit $EXIT_CODE
          fi

      - name: Run Tool Against Combined Test Repository
        run: |
          set +e
          docker run --rm secdojo-scanner:test \
            python3 secdojo/secdojo_scan.py --lang all --path examples/vuln-test-final
          EXIT_CODE=$?
          set -e
          if [ $EXIT_CODE -eq 0 ] || [ $EXIT_CODE -eq 1 ]; then
            echo "Combined scan passed (exit code $EXIT_CODE)."
            exit 0
          else
            echo "Combined scan failed with runtime error (exit code $EXIT_CODE)."
            exit $EXIT_CODE
          fi
```

The key pattern is `set +e` before `docker run` to prevent bash from aborting on exit code 1 (which means "findings found", not "error"). Exit code 2 (runtime error) still fails the job.

### `upload-evidence.yml` — Runs on tag push

Automatically detects C and Rust files in the repo, runs the appropriate scans, and attaches evidence to a GitHub Release:

```yaml
name: Upload Evidence to Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release-evidence:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4

      - name: Build scanner image
        run: docker build -f Dockerfile.unified -t secdojo-scanner:release .

      - name: Detect scan targets
        id: detect
        run: |
          has_c=false
          has_rust=false
          if find . -name "*.c" -o -name "*.h" | grep -q .; then
            has_c=true
          fi
          if find . -name "Cargo.toml" | grep -q .; then
            has_rust=true
          fi
          echo "has_c=$has_c" >> "$GITHUB_OUTPUT"
          echo "has_rust=$has_rust" >> "$GITHUB_OUTPUT"

      - name: Run C Scan
        if: steps.detect.outputs.has_c == 'true'
        run: |
          set +e
          docker run --rm \
            -v ${{ github.workspace }}:/workspace \
            -w /workspace \
            secdojo-scanner:release \
            python3 secdojo/secdojo_scan.py --lang c --path /workspace
          echo "C scan exit code: $?"
          set -e
        continue-on-error: true

      - name: Run Rust Scan
        if: steps.detect.outputs.has_rust == 'true'
        run: |
          set +e
          docker run --rm \
            -v ${{ github.workspace }}:/workspace \
            -w /workspace \
            secdojo-scanner:release \
            python3 secdojo/secdojo_scan.py --lang rust --path /workspace
          echo "Rust scan exit code: $?"
          set -e
        continue-on-error: true

      - name: Collect and zip evidence
        run: |
          mkdir -p evidence
          find . -maxdepth 4 \
            \( -name "*.sarif" -o -name "*_report*" \) \
            ! -path "*/evidence/*" ! -path "*/.git/*" \
            -exec cp {} evidence/ \;
          zip -r evidence.zip evidence/

      - name: Create Release
        uses: softprops/action-gh-release@v2
        with:
          files: evidence.zip
          generate_release_notes: true
```

This workflow is **versatile** — it auto-detects what languages exist in any repository. Push a tag (`git tag v1.1.0 && git push origin v1.1.0`) and the Release is created with scan evidence attached.

---

## Saving Results in CI

Use the `--output` flag to save structured results alongside the console output:

```yaml
- name: Run scan with saved output
  run: |
    set +e
    docker run --rm \
      -v ${{ github.workspace }}:/workspace \
      -w /workspace \
      secdojo-scanner:test \
      python3 secdojo/secdojo_scan.py --lang all --path /workspace \
        --output /workspace/report.json
    set -e
  continue-on-error: true
```

Supported formats: `.json` (structured) and `.txt` (plain text without ANSI colors).

---

## Uploading SARIF to GitHub Code Scanning

To make findings appear in the **Security → Code scanning** tab of your repository:

```yaml
- name: Run scan
  run: |
    set +e
    python3 secdojo/secdojo_scan.py --lang all --path .
    set -e
  continue-on-error: true

- name: Upload SARIF
  if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: secdojo_report.sarif
    category: secdojo-scan
```

Two important details:

- **`continue-on-error: true`** on the scan step ensures findings don't fail the job *before* the SARIF gets uploaded
- **`if: always()`** on the upload step runs even when the scan step returned exit code 1

Once uploaded, findings appear in the GitHub UI with file annotations, severity badges, and per-PR diffs.

---

## Failing Builds on Findings

The scanner now uses meaningful exit codes:

| Code | Meaning | CI Treatment |
|------|---------|--------------|
| `0` | No findings | Job succeeds |
| `1` | Findings detected | Configurable — pass or fail |
| `2` | Runtime error | Job fails |

To **fail on any findings**:

```yaml
- name: Run scan
  run: python3 secdojo/secdojo_scan.py --lang all --path .
  # Exit code 1 (findings) fails the step automatically
```

To **allow findings but fail on errors only**:

```yaml
- name: Run scan
  run: |
    set +e
    python3 secdojo/secdojo_scan.py --lang all --path .
    EXIT_CODE=$?
    set -e
    if [ $EXIT_CODE -eq 2 ]; then
      echo "Scan error"
      exit 1
    fi
```

To **fail only on critical/high findings**, post-process the SARIF:

```yaml
- name: Run scan
  run: |
    set +e
    python3 secdojo/secdojo_scan.py --lang all --path .
    set -e
  continue-on-error: true

- name: Fail on critical/high findings
  run: |
    HIGH_COUNT=$(jq '[.runs[].results[] | select(.level=="error")] | length' secdojo_report.sarif)
    echo "High-severity findings: $HIGH_COUNT"
    if [ "$HIGH_COUNT" -gt 0 ]; then
      exit 1
    fi
```

---

## Caching for Speed

Repeated CI runs benefit from caching the Rust toolchain and Cargo registry:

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

For repos with C and Rust in different subdirectories, run each scan separately:

```yaml
- name: Scan C subtree
  run: |
    set +e
    python3 secdojo/secdojo_scan.py --lang c --path ./c_module --output c_report.json
    set -e
  continue-on-error: true

- name: Scan Rust subtree
  run: |
    set +e
    python3 secdojo/secdojo_scan.py --lang rust --path ./rust_module --output rust_report.json
    set -e
  continue-on-error: true
```

When using `--lang all`, the target path must contain both a `Cargo.toml` (for Rust tools) and `.c`/`.h` files (for C tools) in the same directory tree.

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

      - name: Build scanner
        run: docker build -f Dockerfile.unified -t secdojo-scanner:weekly .

      - name: Full polyglot scan
        run: |
          set +e
          docker run --rm \
            -v ${{ github.workspace }}:/workspace \
            -w /workspace \
            secdojo-scanner:weekly \
            python3 secdojo/secdojo_scan.py --lang all --path /workspace \
              --output /workspace/weekly-report.json
          set -e
        continue-on-error: true
```

Weekly scheduled scans catch issues introduced by dependency updates, new RustSec advisories, or rule database changes.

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
    - python3 /app/secdojo/secdojo_scan.py --lang all --path . --output report.json
  artifacts:
    when: always
    paths:
      - secdojo_report.sarif
      - report.json
    reports:
      sast: secdojo_report.sarif
  allow_failure: true  # exit code 1 (findings) should not block the pipeline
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
        sh '''
          set +e
          python3 /app/secdojo/secdojo_scan.py --lang all --path . --output report.json
          set -e
        '''
      }
    }
    stage('Publish') {
      steps {
        archiveArtifacts artifacts: 'secdojo_report.sarif, report.json'
        recordIssues tool: sarif(pattern: 'secdojo_report.sarif')
      }
    }
  }
}
```

The `recordIssues` step requires the Jenkins Warnings Next Generation plugin, which has native SARIF support.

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

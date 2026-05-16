# Docker Usage

This page covers all three Docker images shipped with SecDojo Scanner: the C-only image, the Rust-only image, and the unified image that supports both languages. Each has a different use case.

---

## The Three Images

| Image | Dockerfile | Size (approx) | Use Case |
|-------|------------|---------------|----------|
| C-only scanner | `scanners/C/dockerfile` | 500 MB | Lightweight CI for pure-C repos |
| Rust-only scanner | `scanners/Rust/Dockerfile.rust` | 1.3 GB | Lightweight CI for pure-Rust repos |
| Unified scanner | `Dockerfile.unified` | 1.7 GB | Local use, polyglot repos, full features |

---

## The Unified Image (Recommended)

The unified image contains all tools for both languages. This is what the CI workflows and most users should use.

### Build

```bash
docker build -f Dockerfile.unified -t secdojo-scanner .
```

Allow 10–15 minutes for a clean build. The Rust toolchain installation and `cargo install` commands dominate the time.

### Run: Interactive Wizard

```bash
docker run -it --rm -v "$(pwd):/workspace" -w /workspace secdojo-scanner
```

On Windows (PowerShell):

```powershell
docker run -it --rm -v "${PWD}:/workspace" -w /workspace secdojo-scanner
```

### Run: CLI Mode

```bash
# Scan both languages
docker run --rm \
  -v "$(pwd):/workspace" -w /workspace \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang all --path /workspace/examples/vuln-test-final

# Scan only Rust
docker run --rm \
  -v "$(pwd):/workspace" -w /workspace \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang rust --path /workspace/examples/rust_insecure

# Scan only C
docker run --rm \
  -v "$(pwd):/workspace" -w /workspace \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang c --path /workspace/examples/c_vun_codes
```

### Run: Save Output to File

Use the `--output` flag to save results as `.json` or `.txt`:

```bash
# JSON report
docker run --rm \
  -v "$(pwd):/workspace" -w /workspace \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang all --path /workspace/examples/vuln-test-final \
    --output /workspace/report.json

# Plain text report (no ANSI colors)
docker run --rm \
  -v "$(pwd):/workspace" -w /workspace \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang all --path /workspace/examples/vuln-test-final \
    --output /workspace/results.txt
```

The `report.json` and `results.txt` appear in your project directory on the host. SARIF reports (`secdojo_report.sarif` and `secdojo_rust_report.sarif`) are also generated automatically in the working directory.

### Run: Scan an External Repository

To scan a repo that is not part of the SecDojo project:

```bash
# Clone a target repo
git clone https://github.com/BurntSushi/ripgrep.git ~/repos/ripgrep

# Scan it (mount both the scanner and the target)
docker run --rm \
  -v "$(pwd):/app" \
  -v "$HOME/repos/ripgrep:/target" \
  -w /app \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang rust --path /target --output /target/report.json
```

On Windows:

```powershell
docker run --rm `
  -v "${PWD}:/app" `
  -v "C:\Users\matil\repos\ripgrep:/target" `
  -w /app `
  secdojo-scanner `
  python3 secdojo/secdojo_scan.py --lang rust --path /target --output /target/report.json
```

### Get a Shell

```bash
docker run -it --rm -v "$(pwd):/workspace" -w /workspace secdojo-scanner /bin/bash
```

---

## The C-Only Image

### Build & Run

```bash
docker build -t secdojo-c-scanner -f scanners/C/dockerfile .

# Run a single tool
docker run --rm -v "$(pwd)/target_repo:/scan" secdojo-c-scanner cppcheck --xml --xml-version=2 /scan

# Drop into a shell
docker run -it --rm -v "$(pwd)/target_repo:/scan" secdojo-c-scanner
```

### Use This When

- You only audit C code
- You need a small, fast image
- You want minimal attack surface in CI

---

## The Rust-Only Image

### Build & Run

```bash
docker build -t secdojo-rust-scanner -f scanners/Rust/Dockerfile.rust .

# Scan a Rust project
docker run --rm \
  -v "$(pwd)/my_rust_project:/work" \
  -w /work \
  secdojo-rust-scanner cargo audit --json
```

### Use This When

- You only audit Rust code
- You want to share the image across CI jobs for the same project type

### Caveats

The `cargo install cargo-geiger` step adds significant build time (several minutes) because it compiles from source. Consider prebuilding the image once and pushing to a registry rather than rebuilding per-CI-run.

---

## Mounting Targets

The convention used throughout this wiki:

```bash
docker run --rm \
  -v "$(pwd):/workspace" \
  -w /workspace \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang rust --path /workspace
```

Key points:

- **`-v $(pwd):/workspace`** — mounts your project read-write inside the container
- **`-w /workspace`** — sets the working directory so SARIF reports land in the right place
- **`--path /workspace`** — refers to the **in-container** path, not your host path
- On Windows, use **`${PWD}`** instead of **`$(pwd)`**

For CI runners that already have the repo checked out:

```bash
docker run --rm \
  -v "${{ github.workspace }}:/workspace" \
  -w /workspace \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang all --path /workspace
```

---

## Exit Codes in Docker

The scanner uses meaningful exit codes:

| Code | Meaning |
|------|---------|
| `0` | No findings |
| `1` | Findings detected |
| `2` | Runtime error |

In scripts, handle them explicitly:

```bash
set +e
docker run --rm -v "$(pwd):/workspace" -w /workspace \
  secdojo-scanner python3 secdojo/secdojo_scan.py --lang all --path /workspace
EXIT_CODE=$?
set -e

if [ $EXIT_CODE -eq 0 ]; then
  echo "Clean — no findings"
elif [ $EXIT_CODE -eq 1 ]; then
  echo "Findings detected — check report"
else
  echo "Error during scan"
  exit $EXIT_CODE
fi
```

---

## Performance Tips

### Cache Cargo Dependencies

For repeated scans of the same Rust project, mount the cargo cache:

```bash
docker run --rm \
  -v "$(pwd):/workspace" -w /workspace \
  -v "${HOME}/.cargo/registry:/root/.cargo/registry" \
  -v "${HOME}/.cargo/git:/root/.cargo/git" \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang rust --path /workspace
```

This avoids re-downloading crates every run.

### Limit Memory and CPU

For shared CI infrastructure:

```bash
docker run --rm \
  --memory=4g --cpus=2 \
  -v "$(pwd):/workspace" -w /workspace \
  secdojo-scanner \
  python3 secdojo/secdojo_scan.py --lang all --path /workspace
```

### Pre-build the Image

Push to a private registry once and pull repeatedly:

```bash
docker tag secdojo-scanner myregistry.example.com/secdojo:latest
docker push myregistry.example.com/secdojo:latest

# In CI
docker pull myregistry.example.com/secdojo:latest
```

This trades disk space for build time and works particularly well with GitHub Container Registry, ECR, or GitLab Container Registry.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `docker: command not found` | Docker not installed | Install Docker Desktop or Docker Engine |
| Mount appears empty inside container | SELinux on RHEL/Fedora | Add `:Z` flag: `-v "$(pwd):/scan:Z"` |
| `Permission denied` writing to mount | UID mismatch | Run with `--user $(id -u):$(id -g)` |
| SARIF file not appearing on host | Working directory mismatch | Add `-w /workspace` to the docker command |
| Image too large for CI cache | Unified image is big | Use the per-language images instead |
| Slow first run | Image not yet pulled | Pre-pull in a setup step |
| C findings empty on Windows | C tools not installed locally | Use Docker — C tools only exist inside the container |

---

## See Also

- **[[CI/CD Integration]]** — using these images in GitHub Actions
- **[[Installation]]** — native (non-Docker) install path
- **[[Quick Start]]** — your first scan, either native or in Docker

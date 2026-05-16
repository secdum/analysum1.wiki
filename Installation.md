# Installation

This page covers every way to get SecDojo Scanner running: native installation on Windows, Linux/macOS, Docker (recommended for reproducibility), and the unified container for full multi-language scans.

---

## Prerequisites

### Minimum Requirements

- **Python 3.10+** (for the orchestrator and parsers)
- **Git** (to clone target repositories)
- **8 GB RAM recommended** (Rust toolchain is memory-hungry on large projects)

### Per-Language Requirements

To scan **C code**, you need:
- `cppcheck` (2.x or newer)
- `flawfinder` (2.x or newer)
- `semgrep` (1.x or newer)

To scan **Rust code**, you need:
- `rustc` and `cargo` (stable, 1.70+)
- `cargo-audit`
- `cargo-geiger`
- `clippy` (a rustup component, not a separate cargo install)

You only need the toolchains for the languages you will actually scan. If you only care about Rust, you can skip Cppcheck/Flawfinder/Semgrep entirely.

---

## Option 1: Native Installation (Windows)

### 1. Clone the Repository

```powershell
git clone https://github.com/secdum/analysum1.git
cd analysum1
```

### 2. Install Python

Download Python 3.10+ from [python.org](https://www.python.org/downloads/). During installation, **check "Add Python to PATH"**.

Verify:

```powershell
python --version
```

### 3. Install C Tools

**Cppcheck:**
Download the installer from [cppcheck.sourceforge.io](http://cppcheck.sourceforge.io/). During installation, check "Add to PATH".

**Flawfinder:**
```powershell
pip install flawfinder
```

**Semgrep:**
```powershell
pip install semgrep
```

Verify:

```powershell
cppcheck --version
flawfinder --version
semgrep --version
```

### 4. Install Rust Toolchain

Download and run `rustup-init.exe` from [rustup.rs](https://rustup.rs/). Accept the defaults. Then open a **new** PowerShell window and run:

```powershell
rustup component add clippy
cargo install cargo-audit
cargo install cargo-geiger
```

Verify:

```powershell
cargo --version
cargo clippy --version
cargo audit --version
cargo geiger --version
```

### 5. Common Windows Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| `cargo` not recognized after install | PATH not refreshed | Close and reopen PowerShell |
| `cargo-geiger` build fails | Missing Visual C++ Build Tools | Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with "C++ build tools" workload |
| `semgrep` fails on Python 3.12+ | Dependency incompatibilities | Use Python 3.10 or 3.11 |
| `cppcheck` not recognized | Not added to PATH during install | Add `C:\Program Files\Cppcheck` to your system PATH manually |

---

## Option 2: Native Installation (Ubuntu / Debian)

### 1. Clone the Repository

```bash
git clone https://github.com/secdum/analysum1.git
cd analysum1
```

### 2. Install Python Dependencies

The scanner itself has minimal runtime dependencies (subprocess, json, dataclasses — all stdlib). Semgrep, however, is a Python package:

```bash
pip3 install semgrep
```

### 3. Install C Tools

```bash
sudo apt update
sudo apt install -y cppcheck flawfinder
```

Verify:

```bash
cppcheck --version
flawfinder --version
semgrep --version
```

### 4. Install Rust Toolchain

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"

rustup component add clippy
cargo install cargo-audit
cargo install cargo-geiger
```

Verify:

```bash
cargo --version
cargo clippy --version
cargo audit --version
cargo geiger --version
```

---

## Option 3: Native Installation (macOS)

```bash
# C tools
brew install cppcheck
pipx install flawfinder
pipx install semgrep

# Rust tools
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
rustup component add clippy
cargo install cargo-audit
cargo install cargo-geiger
```

`pipx` is preferred over `pip` for CLI tools because it isolates each tool in its own venv, avoiding global Python pollution.

---

## Option 4: Docker — Per-Language Images (Recommended for CI)

The repository ships Dockerfiles for each language plus a unified one. Use the per-language ones when you only care about a single language and want fast image builds.

### C-Only Image

```bash
docker build -t secdojo-c-scanner -f scanners/C/dockerfile .
docker run --rm -v "$(pwd)/target_repo:/scan" secdojo-c-scanner cppcheck /scan
```

### Rust-Only Image

```bash
docker build -t secdojo-rust-scanner -f scanners/Rust/Dockerfile.rust .
docker run --rm -v "$(pwd)/target_repo:/app" secdojo-rust-scanner cargo audit --json
```

On Windows, replace `$(pwd)` with `${PWD}` in PowerShell or use the full path:

```powershell
docker run --rm -v "${PWD}\target_repo:/scan" secdojo-c-scanner cppcheck /scan
```

---

## Option 5: Docker — Unified Image (Recommended for Local Use)

When you want a single container that can scan both languages:

```bash
docker build -f Dockerfile.unified -t secdojo-scanner .
docker run -it --rm -v "$(pwd):/work" secdojo-scanner
```

On Windows (PowerShell):

```powershell
docker build -f Dockerfile.unified -t secdojo-scanner .
docker run -it --rm -v "${PWD}:/work" secdojo-scanner
```

The unified image is larger (around 1.5 GB) because it installs the full Rust toolchain alongside the C tools, but it is the smoothest path for end users. See **[[Docker Usage]]** for `--lang` examples inside the container.

---

## Verifying Your Installation

From the repository root:

```bash
python3 secdojo/secdojo_scan.py --lang rust --path examples/rust_insecure
```

On Windows:

```powershell
python secdojo/secdojo_scan.py --lang rust --path examples/rust_insecure
```

You should see the SecDojo banner, a configuration confirmation, and then either findings or a clean "no issues found" report. If you see `cargo: command not found`, your Rust toolchain is not on PATH — restart your terminal.

To verify the C side:

```bash
python secdojo/secdojo_scan.py --lang c --path examples/c_vun_codes
```

---

## Known Installation Gotchas

| Symptom | Platform | Cause | Fix |
|---------|----------|-------|-----|
| `cargo geiger` hangs or fails | All | Missing system dev libraries (e.g. NASM for `aws-lc-sys`) | Install `nasm`; see [[Rust Toolchain]] |
| `cargo-geiger` build fails | Windows | Missing C++ compiler | Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) |
| Semgrep install fails | All | Python 3.12+ incompatibility | Use `pipx` or pin to Python 3.10/3.11 |
| Cppcheck reports `unknown checker` | All | Old Cppcheck version | Upgrade to 2.10+ |
| `flawfinder --csv` unexpected columns | Linux/macOS | Locale-dependent CSV dialect | Set `LC_ALL=C` before invoking |
| `python3` not recognized | Windows | Windows uses `python` not `python3` | Use `python` instead, or create an alias |
| Docker volume mount fails | Windows | Path format differences | Use `${PWD}` in PowerShell, not `$(pwd)` |

---

## Next Steps

Once your installation works, jump to **[[Quick Start]]** to run your first real scan, or **[[Architecture Overview]]** to understand what the orchestrator does under the hood.

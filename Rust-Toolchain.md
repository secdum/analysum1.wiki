# cargo-audit, cargo-geiger, Clippy
 
Static analysis and dependency auditing tools integrated into `secdojo-scan` for Rust security scanning. Results are normalized and exported in **SARIF 2.1.0** format.
 
---
 
## Overview
 
Rust provides strong memory safety guarantees at the language level, eliminating common vulnerabilities like buffer overflows and use-after-free errors. However, security risks can still arise from:
 
- **Vulnerable dependencies** - known CVEs in third-party crates
- **Unsafe code usage** - explicit bypass of Rust's safety guarantees
- **Poor coding practices** - patterns that introduce bugs or weaken security posture
Because of Rust's safety model, the toolchain focuses more on **dependency auditing and code quality** than on low-level memory bugs. The majority of findings from Rust tools are lints or advisory notices, not confirmed exploitable vulnerabilities.
 
| Vulnerability Class | Description | Tools |
|---|---|---|
| Known CVEs in dependencies | Crates with published advisories in the RustSec DB | cargo-audit |
| Unmaintained / yanked crates | Dependencies no longer actively maintained | cargo-audit |
| Unsafe code exposure | `unsafe` blocks and functions across the dependency tree | cargo-geiger |
| Code quality & risky patterns | Style issues, bad practices, suspicious logic | Clippy |
 
---
 
## Tool Summary
 
| Tool | Version | Role | Security Relevance | Native SARIF |
|---|---|---|---|---|
| `cargo-audit` | 0.22.1 | Dependency vulnerability scanner (RustSec DB) | High | Via JSON conversion |
| `cargo-geiger` | 0.13.0 | Measures `unsafe` code usage across the dependency tree | Medium | Via text parsing |
| `clippy` | 0.1.94 | Linter — code quality and risky patterns | Low | Via JSON conversion |
 
> **Note:** Neither `cargo` nor `rustup` are analysis tools - they are the core toolchain required to run the tools above. `cargo` version in use: `1.94.1`.
 
---
 
## cargo-audit
 
**Purpose:** Detects known security vulnerabilities (CVEs and advisories) in Rust dependencies by reading `Cargo.lock` and comparing against the [RustSec Advisory Database](https://rustsec.org/).
 
**How it works:** Reads the `Cargo.lock` file, checks each dependency against the RustSec DB, and reports advisories with IDs, affected crate, severity, and recommended fix versions.
 
**What it detects:**
- Crates with known CVEs (`vulnerability`)
- Unmaintained or abandoned crates (`warning`)
- Yanked crates (`warning`)
- Unsound crates - soundness issues in safe API
### Key Flags
 
```bash
cargo audit [FLAGS]
```
 
| Flag | Description | Practical Use |
|---|---|---|
| `--json` | Outputs findings in JSON format | **Primary flag** - easiest to parse and convert to SARIF |
| `--quiet` | Suppresses non-essential output | Useful in CI and automation |
| `--ignore <ID>` | Ignores a specific advisory ID | Temporary suppression for accepted risks or pending upgrades |
| `--db <path>` | Uses a local advisory database | Useful in offline or controlled environments |
| `--stale` | Fails if the advisory database is outdated | Useful for CI validation |
| `--all-features` | Enables all features during dependency resolution | Improves dependency coverage |
| `--no-default-features` | Disables default features | Useful for narrower, targeted scans |
| `--features <list>` | Enables selected features only | Useful for feature-specific scans |
 
**Usage examples:**
 
```bash
# Standard machine-readable scan (used in secdojo-scan)
cargo audit --json
 
# Quiet JSON output for CI
cargo audit --json --quiet
 
# Ignore a specific advisory
cargo audit --json --ignore RUSTSEC-2020-0001
 
# Audit with all features enabled
cargo audit --json --all-features
 
# Audit using a local advisory database
cargo audit --json --db ./rustsec-db
```
 
> **Selected usage for `secdojo-scan`:** `cargo audit --json`
> JSON is structured, stable, and directly useful for SARIF generation. Text parsing would be more fragile.
 
### Severity Mapping
 
`cargo-audit` identifies advisories from the RustSec DB. The mapping to the unified format is:
 
| cargo-audit Finding | Unified Level | Rationale |
|---|---|---|
| `vulnerability` - known CVE | **CRITICAL** | Confirmed vulnerability with a published advisory |
| `warning` - unmaintained / yanked | **HIGH** | Dependency risk: no fixes will be issued if a flaw is found |
| `informational` | **INFO** | Advisory without direct security impact |
 
**Examples by level:**
 
```
CRITICAL:
  - RUSTSEC-2019-0011 - memoffset 0.2.1: unsound, may cause SIGILL and drops of uninitialised memory
  - RUSTSEC-2021-0124 - tokio 0.2.25: data race in oneshot channels after close
  - RUSTSEC-2020-0071 - time 0.1.45: potential segfault in localtime_r
 
HIGH (warning):
  - RUSTSEC-2020-0077 - memmap: unmaintained crate
  - RUSTSEC-2018-0017 - tempdir: unmaintained crate
  - RUSTSEC-2024-0436 - paste 1.0.15: unmaintained crate
 
INFO:
  - Advisory without exploitable impact
```
 
### Limitations
 
- Only detects **known** vulnerabilities - no zero-day detection.
- Depends on the RustSec Advisory Database being up to date.
- Does not analyse source code - only reads `Cargo.lock`.
---
 
## cargo-geiger
 
**Purpose:** Measures the amount of `unsafe` code used in a Rust project and across its full dependency tree. Helps identify crates with higher risk exposure that may require manual inspection.
 
**How it works:** Scans the dependency graph, counts unsafe blocks and functions per crate, and produces a per-crate breakdown. It does **not** confirm vulnerabilities - it is a risk signal.
 
**What it detects:**
- `unsafe` blocks and `unsafe fn` declarations in the project
- `unsafe` usage across all dependencies
- Per-crate breakdown of unsafe exposure
### Key Flags & Usage Patterns
 
`cargo-geiger` is less flag-oriented than the other tools. The relevant modes are:
 
| Option / Pattern | Explanation | Practical Use |
|---|---|---|
| Standard execution | Runs geiger on the current crate | Main usage mode |
| Workspace execution | Can be run inside a Cargo workspace | Useful for multi-crate repositories |
| Feature-aware execution | Results may vary with enabled features | Relevant for broader scans |
| Output redirection | Save text output to file | Useful for parser testing and design |
| Project-directory execution | Run from a selected repository path | Useful in wrappers and automation |
 
**Usage examples:**
 
```bash
# Basic execution (used in secdojo-scan)
cargo geiger
 
# Save output to a file
cargo geiger > geiger-output.txt
 
# Run inside a target repository
cd path/to/rust-project
cargo geiger
```
 
> **Selected usage for `secdojo-scan`:** `cargo geiger`
> Simplest integration path. Enough for initial parser design. Output is text-based - parsing is more fragile than JSON and should focus only on stable, essential fields.
 
### Severity Mapping
 
`cargo-geiger` does not report vulnerabilities directly. Findings are treated as risk signals:
 
| Geiger Finding | Unified Level | Rationale |
|---|---|---|
| High unsafe concentration (heuristic) | **MEDIUM** | Greater potential risk across the dependency tree |
| Unsafe usage detected | **LOW** | Potentially unsafe code, but not a confirmed vulnerability |
| No unsafe detected | **INFO** | Code operates entirely within safe Rust |
 
> **Important:** `unsafe` is different vulnerability. In Rust, `unsafe` code is sometimes necessary and can be written correctly. Geiger findings should never automatically be treated as confirmed vulnerabilities - the parser logic must remain conservative.
 
**Examples by level:**
 
```
MEDIUM (contextual):
  - High unsafe usage concentration across multiple dependencies
 
LOW:
  - unsafe block usage in one or more crates
  - unsafe fn declarations
 
INFO:
  - No unsafe detected in the project or its dependencies
```
 
### Limitations
 
- Does not confirm vulnerabilities - findings are risk indicators only.
- Output is text-based; parsing is fragile and may break if output format changes.
- Requires a successful build to run - sensitive to environment dependencies (e.g. external assemblers).
- In testing, `cargo-geiger` produced no parseable findings in any of the tested repositories, partly due to environment issues and dependency matching warnings.
---
 
## Clippy
 
**Purpose:** Linting tool for Rust code that detects style issues, bad practices, suspicious patterns, and possible bugs. Provides complementary analysis - not a dedicated security scanner.
 
**How it works:** Runs as a compiler plugin. Reports warnings and suggestions for risky or non-idiomatic patterns. Can output machine-readable JSON via `--message-format=json`.
 
**What it detects:**
- Style issues and redundant code patterns
- Non-idiomatic Rust (unnecessary borrows, lifetimes, etc.)
- Suspicious logic and possible bugs
- Compiler configuration warnings (`unexpected_cfgs`)
### Key Flags
 
```bash
cargo clippy [FLAGS] [-- LINT_OPTIONS]
```
 
| Flag | Description | Practical Use |
|---|---|---|
| `--all-targets` | Runs analysis on all targets | Improves code coverage |
| `--all-features` | Enables all features | Increases analysis coverage |
| `--message-format=json` | Outputs results as JSON (one object per line) | Useful for parser integration |
| `--fix` | Automatically applies some lint suggestions | **Do not use in `secdojo-scan`** - the scanner must not modify code |
| `-- -D warnings` | Treats warnings as errors | Useful in strict CI |
| `-- -A <lint>` | Suppresses a specific lint | Useful to reduce noise from irrelevant lints |
| `-- -W <lint>` | Enables a specific lint | Useful for focused analysis |
| `-- -D <lint>` | Treats a specific lint as an error | Useful for strict policies |
 
**Usage examples:**
 
```bash
# Standard execution
cargo clippy
 
# Broader analysis (used in secdojo-scan)
cargo clippy --all-targets --all-features
 
# JSON output for parsing
cargo clippy --all-targets --all-features --message-format=json
 
# Strict mode
cargo clippy -- -D warnings
 
# Suppress a specific lint
cargo clippy -- -A clippy::needless_return
 
# Enable a specific lint
cargo clippy -- -W clippy::pedantic
```
 
> **Selected usage for `secdojo-scan`:** `cargo clippy --all-targets --all-features`
> Improves analysis coverage, avoids modifying code, keeps execution straightforward. `--fix` is explicitly excluded.
 
### Severity Mapping
 
Clippy findings should not dominate the final security report. Most map to `note` or `warning` in SARIF:
 
| Clippy Level | Unified Level | Rationale |
|---|---|---|
| `error` | **MEDIUM** | Serious issues but not necessarily security vulnerabilities |
| `warning` | **LOW** | Code quality and style issues |
| `note` | **INFO** | Informational messages |
| `help` | **INFO** | Suggestions and improvements |
 
**Examples by level:**
 
```
MEDIUM (error):
  - Incorrect logic patterns
  - Potential bugs (E0076, E0512, E0044 - compiler incompatibilities)
 
LOW (warning):
  - clippy::needless_borrow
  - clippy::needless_lifetimes
  - unexpected_cfgs
  - Redundant code, style issues
 
INFO (note/help):
  - Improvement suggestions
  - Alternative API suggestions
```
 
### Limitations
 
- Requires a successful build - sensitive to environment dependencies (e.g. external compilers, assemblers like NASM).
- Not a dedicated security tool - findings are primarily code quality.
- Output can be very noisy when -scanning old or unmaintained dependencies (e.g. in testing, `simd 0.2.5` alone generated ~165 findings in ripgrep).
- Clippy findings should not dominate the final security report.
---
 
## Output Formats
 
All parsers must normalize results to **SARIF 2.1.0**. The `tool.driver.name` field identifies the generating tool. Severities are mapped to the SARIF `level` field as follows:
 
| Unified Level | SARIF `level` | Description |
|---|---|---|
| CRITICAL / HIGH | `error` | Known CVEs, unmaintained crates with supply chain risk |
| MEDIUM | `warning` | Potential issues, serious lints |
| LOW / INFO | `note` | Unsafe signals, style warnings, improvements |
 
| Tool | Native Format | SARIF Support | Recommended Strategy |
|---|---|---|---|
| `cargo-audit` | JSON | No native SARIF | Parse `--json` output, convert to SARIF |
| `cargo-geiger` | Plain text | No native SARIF | Pattern matching on text output |
| `cargo clippy` | Compiler text / JSON lines | No native SARIF | Use `--message-format=json`, parse JSON lines |
 
---
 
## Severity Mapping Summary
 
| Tool | Native Output | Unified Severity |
|---|---|---|
| `cargo-audit` | `vulnerability` | CRITICAL |
| `cargo-audit` | `warning` (unmaintained/yanked) | HIGH |
| `cargo-audit` | `informational` | INFO |
| `cargo-geiger` | High unsafe concentration | MEDIUM |
| `cargo-geiger` | Unsafe usage detected | LOW |
| `cargo-geiger` | No unsafe | INFO |
| `cargo clippy` | `error` | MEDIUM |
| `cargo clippy` | `warning` | LOW |
| `cargo clippy` | `note` / `help` | INFO |
 
---
 
## Installation
 
```bash
# Install Rust toolchain
curl https://sh.rustup.rs -sSf | sh
 
# Install security tools
cargo install cargo-audit
cargo install cargo-geiger
rustup component add clippy
```
 
**Verify installation:**
 
```bash
cargo --version        # → cargo 1.94.1
cargo audit --version  # → cargo-audit 0.22.1
cargo geiger --version # → cargo-geiger 0.13.0
cargo clippy --version # → clippy 0.1.94
```
 
**MVP command set for `secdojo-scan`:**
 
```bash
cargo audit --json
cargo geiger
cargo clippy --all-targets --all-features
```
 
These commands provide the best balance between useful output, parser feasibility, automation readiness, and scan coverage.
 
This page documents how SecDojo Scanner is tested and validated: the fixtures used, the real-world repositories scanned during evaluation, the results obtained, and the gaps still open.

---

## Layers of Testing

The project tests at three layers:

| Layer | What it validates | Where it lives |
|-------|-------------------|----------------|
| **CI smoke tests** | End-to-end scan against deliberately vulnerable code | `examples/`, `.github/workflows/ci.yml` |
| **Fixture tests** | Scanner behaviour on known-vulnerable C and Rust code | `examples/c_vun_codes/`, `examples/rust_insecure/`, `examples/vuln-test-final/` |
| **Real-repo validation** | Scanner behaviour on actual open-source projects | `research/`, GitHub Releases |

The third layer is the most informative — it surfaces issues fixture tests cannot anticipate (tool output drift, performance under load, environmental fragility).

---

## Fixtures

### Rust Insecure Fixture

Location: `examples/rust_insecure/`

The fixture is a minimal Rust project whose `Cargo.toml` pins old versions of well-known crates known to trigger RustSec advisories:

```toml
[dependencies]
spin = "=0.5.0"        # RUSTSEC-2019-0031: Mutex flaw
smallvec = "=0.6.10"   # RUSTSEC-2021-0003: Buffer overflow
chrono = "=0.4.11"     # RUSTSEC-2020-0071: Segfault
hyper = "=0.11.0"      # RUSTSEC-2020-0056: Parsing flaw
```

Running the scanner against this fixture should produce **at least four cargo-audit findings**, confirming that the Rust pipeline runs, the advisory database lookup works, the parser correctly extracts advisory IDs, and severity mapping produces sensible levels. This is the smoke test for any change to the Rust side.

### C Vulnerable Examples

Location: `examples/c_vun_codes/` (`vun_exe.c`, `vun_exe2.c`, `vun_exe3.c`)

These are hand-crafted minimal C files exhibiting specific vulnerabilities:

- **`vun_exe.c`** — buffer overflow (`strcpy`), `gets`, format string, memory leak
- **`vun_exe2.c`** — use-after-free, NULL deref, format string, out-of-bounds
- **`vun_exe3.c`** — heap overflow, NULL deref, use-after-free, double free

Running the scanner against these files produces 33 findings (15 errors, 5 warnings, 13 notes) from Cppcheck, Flawfinder, and Semgrep combined.

### Combined Fixture (vuln-test-final)

Location: `examples/vuln-test-final/`

A single directory containing both Rust and C vulnerable code, designed to test the `--lang all` flow. Includes:

- `Cargo.toml` with `atty` (unsound) and `yaml-rust` (unmaintained) dependencies
- `src/main.rs` with unsafe pointer dereference and unsafe slice creation
- `vuln.c` with buffer overflow, format string, use-after-free, null pointer deref, and integer overflow

**Expected results (6 findings):**

| Tool | Severity | Description |
|------|----------|-------------|
| cargo-audit | warning | atty is unmaintained |
| cargo-audit | warning | yaml-rust is unmaintained |
| cargo-audit | warning | atty unsound (potential unaligned read) |
| flawfinder | error | CWE-120 — strcpy buffer overflow |
| flawfinder | error | CWE-134 — format string injection |
| flawfinder | note | CWE-119/CWE-120 — static array bounds |

**Known limitations:** Cppcheck does not detect use-after-free (CWE-416) or null pointer deref (CWE-476) in `vuln.c` because undefined functions called in `main()` prevent full analysis. See the `examples/vuln-test-final/README.md` for details.

### CI Smoke Tests

The `ci.yml` workflow runs all three fixtures on every push to `main` or `develop`:

```yaml
- Run Tool Against C Test Files         → examples/c_vun_codes
- Run Tool Against Rust Test Repository  → examples/rust_insecure
- Run Tool Against Combined Repository   → examples/vuln-test-final
```

Exit code 1 (findings detected) is treated as success using `set +e`. Exit code 2 (runtime error) fails the CI. See **[[CI/CD Integration]]** for the full workflow.

---

## Real-World Validation: Rust

We evaluated the Rust toolchain against three real, well-known repositories. Full methodology is in `research/Rust/rust_tools_testing_guide.md`. Raw outputs are preserved in the [v1.0.0 GitHub Release](../../releases/tag/v1.0.0) as `rust-raw-outputs.zip` (138 MB).

### Repositories Chosen

| Repo | Why |
|------|-----|
| **ripgrep** | Real-world tool with old dependencies that trigger advisories |
| **tokio** | Large workspace, useful for stressing the scanner |
| **rustls** | Security-critical library, tests edge cases with build dependencies |

### Methodology

For each repo:

1. Clone and `cd` into it
2. Run `cargo generate-lockfile` if no `Cargo.lock` exists
3. Run each tool with its production flags:

   ```bash
   cargo audit --json > <repo>_audit.json
   cargo clippy --all-targets --all-features --message-format=json > <repo>_clippy.jsonl
   cargo geiger > <repo>_geiger.txt
   ```

4. Process captured outputs with the analysis scripts in `research/`
5. Generate per-repo summary reports

### Results Summary

| Repository | Total | HIGH | MEDIUM | LOW |
|------------|-------|------|--------|-----|
| ripgrep | 238 | 15 | 206 | 14 |
| tokio | 223 | 10 | 6 | 207 |
| rustls | 1 | 1 | 0 | 0 |

### Tool Coverage

| Tool | ripgrep | tokio | rustls |
|------|---------|-------|--------|
| cargo-audit | 15 | 10 | 1 |
| cargo-clippy | 223 | 213 | 0 |
| cargo-geiger | 0 | 0 | 0 |

### Per-Repo Analysis

**ripgrep**: 15 cargo-audit findings include `RUSTSEC-2019-0011` (memoffset soundness), `RUSTSEC-2020-0070` (lock_api data race), `RUSTSEC-2021-0071` (grep-cli binary execution on Windows). Clippy findings concentrate in the `simd 0.2.5` dependency (165 of 223), reflecting incompatibilities with modern Rust rather than ripgrep's own code.

**tokio**: cargo-audit catches `RUSTSEC-2020-0071` (time crate segfault), `RUSTSEC-2021-0124` (tokio data race), `RUSTSEC-2020-0151` (generator data race). Clippy findings spread across tokio's own code.

**rustls**: Only `RUSTSEC-2024-0436` (paste 1.0.15 unmaintained) appeared. Clippy and Geiger produced no output because of a build failure caused by missing NASM (required for `aws-lc-sys`). This is a known environment limitation.

### Key Findings From Validation

1. **cargo-audit is the most reliable** — produces results in every environment, including rustls where the build failed
2. **Clippy volume is misleading** — most findings are code-quality issues, not security
3. **cargo-geiger is fragile** — produced zero parseable findings across all three repos in our environment
4. **Dependency-driven noise is real** — ripgrep's findings are dominated by one obsolete dependency, not its own code

These insights drove our severity-mapping decisions (see **[[Severity Mapping]]**) and our documentation about treating Geiger as a review-priority signal rather than a vulnerability finder.

---

## Real-World Validation: C

We evaluated the C toolchain against four deliberately vulnerable repositories from the security community.

### Repositories Chosen

| Repo | Description |
|------|-------------|
| **vulnerable-c-and-cpp** | Collection of buffer overflow / format string examples |
| **Damn_Vulnerable_C_Program** | Intentionally insecure C programs for fuzzing practice |
| **seeve** | Memory vulnerability examples in C/C++ |
| **SecureCodingDojo** | OWASP educational examples |

### Methodology

For each repo:

1. Clone
2. Run each tool with production flags
3. Parse outputs with `research/C/simple_scan.py`
4. Generate per-repo summary

### Results Summary

| Repository | Total | CRITICAL | MEDIUM | LOW | INFO |
|------------|-------|----------|--------|-----|------|
| Damn_Vulnerable_C_Program | 325 | 20 | 52 | 211 | 42 |
| seeve | 174 | 23 | 3 | 104 | 44 |
| SecureCodingDojo | 163 | 8 | 1 | 137 | 17 |
| vulnerable-c-and-cpp | 52 | 6 | 2 | 31 | 13 |

### Tool Coverage

| Tool | DVCP | seeve | SCD | VC&C |
|------|------|-------|-----|------|
| cppcheck | 191 | 118 | 31 | 33 |
| flawfinder | 134 | 53 | 46 | 19 |
| semgrep | 0 | 3 | 86 | 0 |

### Key Findings From Validation

1. **Cppcheck is the dominant C tool** in three of four repos
2. **Semgrep coverage varies wildly** — strong on SecureCodingDojo, near-zero on others
3. **Flawfinder is consistent but never best** — useful complement, not a primary tool
4. **No single tool is sufficient** — combined coverage materially exceeds individual coverage

---

## Reproducing the Validation

Raw tool outputs from the Rust validation are attached to the [v1.0.0 GitHub Release](../../releases/tag/v1.0.0). To reproduce locally:

```bash
# Clone a target repo
git clone https://github.com/BurntSushi/ripgrep.git
cd ripgrep

# Run each tool
cargo audit --json > ripgrep_audit.json
cargo clippy --all-targets --all-features --message-format=json > ripgrep_clippy.jsonl
cargo geiger > ripgrep_geiger.txt

# Run through the SecDojo scanner
docker run --rm \
  -v "$(pwd):/target" \
  -v "/path/to/analysum1:/app" \
  -w /app \
  secdojo-scanner:test \
  python3 secdojo/secdojo_scan.py --lang rust --path /target --output /target/report.json
```

The `--output report.json` flag saves structured results for comparison.

---

## Continuous Integration

Current CI status:

- ✅ Three fixture scans run on every push/PR (C, Rust, Combined)
- ✅ Docker image build validated on every CI run
- ✅ Exit codes correctly signal findings (1) vs errors (2)
- ✅ SARIF reports generated automatically for both languages
- ✅ `upload-evidence.yml` auto-detects languages and attaches evidence to Releases

---

## Known Gaps

The current testing story has these acknowledged gaps:

1. **No regression tests for the SARIF output structure** — a parser change could silently break the SARIF shape without detection
2. **No performance regression tests** — adding a slow regex to a parser would not be caught
3. **No fuzzing of the parsers** — malformed tool output (e.g., truncated JSON) is not systematically tested
4. **cargo-geiger produced no parseable findings** in any tested repository due to environment limitations

These are roadmap items, not blockers. See **[[Roadmap and Issues]]**.

---

## See Also

- **[[Architecture Overview]]** — what is being tested at each layer
- **[[C Toolchain]]** — per-tool details that the C validation exercised
- **[[Rust Toolchain]]** — per-tool details that the Rust validation exercised
- **[[Severity Mapping]]** — the rules whose correctness validation confirms
- **[[CI/CD Integration]]** — how the CI workflows run these tests

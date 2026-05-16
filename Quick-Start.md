This guide takes you from a clean clone to your first scan report in under five minutes. It assumes you have completed **[[Installation]]**.

---

## Your First Scan: Rust

The repository ships a deliberately vulnerable Rust fixture under `examples/rust_insecure/`. Its `Cargo.toml` pins old versions of `spin`, `smallvec`, `chrono`, and `hyper` that are known to trigger RustSec advisories.

```bash
python3 secdojo/secdojo_scan.py --lang rust --path examples/rust_insecure
```

On Windows:

```powershell
python secdojo/secdojo_scan.py --lang rust --path examples/rust_insecure
```

What you should see:

1. A banner identifying the tool
2. A spinner during validation and engine initialization
3. The Rust scanner running `cargo audit`, `cargo geiger`, and `cargo clippy` in sequence
4. A printed list of findings with severity, tool, type, message, and location
5. An exit code of `1` (findings were detected — see **[[CLI Reference]]** for exit code semantics)

A typical truncated output looks like:

```
[CRITICAL] cargo-audit (vulnerability)
    [RUSTSEC-2019-0031] Wrong Send/Sync bounds for spin's Mutex/RwLock ...
    Location: Cargo.lock:0
--------------------------------------------------
[HIGH] cargo-audit (unmaintained)
    [RUSTSEC-2020-0036] failure crate is officially deprecated/unmaintained
    Location: Cargo.lock:0
```

---

## Your First Scan: C

The repository ships vulnerable C code samples under `examples/c_vun_codes/`. These contain deliberate buffer overflows, format string vulnerabilities, use-after-free, and memory leaks.

```bash
python3 secdojo/secdojo_scan.py --lang c --path examples/c_vun_codes
```

On Windows:

```powershell
python secdojo/secdojo_scan.py --lang c --path examples/c_vun_codes
```

You should get findings from at least Flawfinder (on `strcpy`, `gets`) and Cppcheck (memory leaks, null pointer dereferences).

---

## Interactive Mode (Wizard)

If you run the scanner without any arguments, it drops you into a guided wizard:

```bash
python3 secdojo/secdojo_scan.py
```

On Windows:

```powershell
python secdojo/secdojo_scan.py
```

The wizard asks two questions:

1. Which language to analyze (Rust / C / All)
2. The path to the target repository

It is designed for first-time users and demos. Once you understand the flags, the direct CLI is faster.

---

## Combining Both Languages

For a polyglot repository:

```bash
python3 secdojo/secdojo_scan.py --lang all --path ./my_monorepo
```

This runs the C pipeline and the Rust pipeline sequentially and aggregates their findings into a single report. Note: at the time of this writing, the C side of `--lang all` is partially wired — see the open issue *"Implement end-to-end scan pipeline (Rust and C)"* in **[[Roadmap and Issues]]**.

---

## Where Does the Output Go?

Two destinations, depending on how you invoke the scanner:

### Console (default)

By default, findings are printed to stdout in a human-readable colorized format, one block per finding. This is what you see when you run the commands above.

### File output (via CLI flag)

```bash
# JSON report
python3 secdojo/secdojo_scan.py --lang all --path examples/vuln-test-final --output report.json

# Plain text report (no colors)
python3 secdojo/secdojo_scan.py --lang rust --path examples/rust_insecure --output results.txt
```

This is the simplest way to save results. The SARIF reports are also generated automatically alongside the `--output` file.
### SARIF File (programmatic)

To generate a SARIF 2.1.0 report, you can call the C scanner directly:

```bash
python3 scanners/C/c_scan.py /path/to/c/code > c_report.sarif
```

For Rust, the SARIF exporter can be called programmatically:

```python
from scanners.Rust.rust_scan import scan_raw
from scanners.Rust.rust_parser import parse_all_rust
from scanners.Rust.rust_sarif import export_to_sarif

raw = scan_raw("./my_rust_project")
findings = parse_all_rust(raw)
export_to_sarif(findings, "rust_report.sarif")
```

The integration of SARIF export as a first-class CLI flag (e.g., `--output results.sarif`) is tracked under the *"Normalize and validate final scan output"* issue.

---

## Reading the SARIF Output

SARIF reports contain one `run` per tool plus an aggregated run. To view human-readable summaries:

```bash
# Count results per tool
jq '.runs[] | {tool: .tool.driver.name, count: (.results | length)}' c_report.sarif

# List all critical findings
jq '.runs[].results[] | select(.level=="error") | .message.text' c_report.sarif
```

On Windows, install `jq` via `choco install jq` or `winget install jqlang.jq`, or use PowerShell:

```powershell
$sarif = Get-Content c_report.sarif | ConvertFrom-Json
$sarif.runs | ForEach-Object { "$($_.tool.driver.name): $($_.results.Count) findings" }
```

For visualization, drop the SARIF file into [[Microsoft SARIF Viewer Web](https://microsoft.github.io/sarif-web-component/)](https://microsoft.github.io/sarif-web-component/) or GitHub's Security tab if you upload it via CI.

See **[[SARIF Output Format]]** for the full schema mapping.

---

## What's Next?

- **[[CLI Reference]]** — every flag explained
- **[[Architecture Overview]]** — understand the orchestrator's design
- **[[Severity Mapping]]** — interpret the levels you are seeing
- **[[CI/CD Integration]]** — make the scanner run on every PR
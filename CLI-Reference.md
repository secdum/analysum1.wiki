This page documents every flag, argument, and exit code of `secdojo_scan.py`. It is the canonical reference, if behaviour differs from what is described here, please open an issue.

---

## Invocation

```bash
python3 secdojo/secdojo_scan.py [OPTIONS]
```

The orchestrator lives in `secdojo/secdojo_scan.py` and imports parsers and scanners from the `scanners/` package. Always invoke it from the repository root so the `sys.path` insertion at the top of the script resolves correctly.

---

## Flags

| Flag | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `--lang` | `rust` \| `c` \| `all` | Yes (when not in wizard mode) | - | Selects which language pipeline to run |
| `--path` | path | Yes (when not in wizard mode) | - | Path to the target repository (file or directory) |
| `--timeout` | integer (seconds) | No | 300 | Maximum execution time per tool invocation |
| `--max-files` | integer | No | unlimited | Soft cap on files analyzed (useful for very large repos) |
| `-h`, `--help` | flag | No | - | Print help and exit |
| `--output` | path | No | - | Save results to `.json` or `.txt` file (without ANSI colors) |

**Note on current implementation status**: `--timeout` and `--max-files` are documented in `docs/cli_spec.md` as part of the design but may not be fully wired through every code path yet. Treat them as forward-looking until issue *"Improve CLI output (summary and formatting)"* (#37) is closed.

---

## Wizard Mode

If you invoke the script with **zero arguments**, it enters an interactive wizard:

```bash
python3 secdojo/secdojo_scan.py
```

The wizard prompts:

1. **Language selection** - `1` for Rust, `2` for C, `3` for All
2. **Repository path** - the directory you want scanned

This mode exists for demos and first-time users. CI and scripts should always use explicit flags.

---

## Examples

### Scan a single Rust project

```bash
python3 secdojo/secdojo_scan.py --lang rust --path ./projects/my_rust_app
```

### Scan a single C project

```bash
python3 secdojo/secdojo_scan.py --lang c --path ./repos/curl-master
```

### Full polyglot scan with a strict timeout

```bash
python3 secdojo/secdojo_scan.py --lang all --path ./monorepo --timeout 60
```

### Show help

```bash
python3 secdojo/secdojo_scan.py --help
```

---

## Exit Codes

The exit code is meaningful in CI/CD pipelines. The convention (from `docs/cli_spec.md`):

| Code | Meaning |
|------|---------|
| `0` | Scan completed successfully and **no findings** were produced |
| `1` | Scan completed successfully and **findings were produced** |
| `2` | Execution error: invalid target, missing tool on PATH, parse failure, permission denied, etc. |

**Practical use in CI**: most pipelines should treat `0` as green and `1` or `2` as red. Some teams allow `1` to be yellow (findings exist but the scan worked) and only `2` as red. Choose based on your security posture.

Inside a GitHub Actions workflow:

```yaml
- name: Run SecDojo scan
  run: python3 secdojo/secdojo_scan.py --lang all --path .
  continue-on-error: false   # fail the job on any findings
```

If you want to upload findings as a SARIF artifact even when the scan returns non-zero:

```yaml
- name: Run scan
  id: scan
  continue-on-error: true
  run: python3 secdojo/secdojo_scan.py --lang all --path .

- name: Upload SARIF
  if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: results.sarif
```

---

## Environment Variables

The orchestrator itself reads no environment variables directly, but the underlying tools do honour several:

| Variable | Affects | Effect |
|----------|---------|--------|
| `CARGO_HOME` | cargo-audit, cargo-geiger, cargo-clippy | Where Cargo stores binaries and registries |
| `RUSTUP_HOME` | clippy | Where rustup keeps toolchains |
| `LC_ALL` | flawfinder | CSV dialect; set to `C` for stable parsing |
| `SEMGREP_RULES` | semgrep | Override the ruleset path |

If you are running inside Docker, the unified image sets `PATH` to include `/root/.cargo/bin` so all the Rust tools resolve automatically.

---

## Verbosity and Logging

The CLI currently uses ANSI-colored print statements with three implicit verbosity levels:

- `[INFO]` - progress and configuration messages
- `[OK]` - successful steps
- `[ERROR]` - fatal problems

There is no `--verbose` or `--quiet` flag yet. The Python `logging` module is configured in `scanners/rust_scan.py` with `logger = logging.getLogger(__name__)`, so you can control internal scan-engine verbosity by setting up a root logger in a wrapper script:

```python
import logging
logging.basicConfig(level=logging.DEBUG)
from scanners import rust_scan
rust_scan.scan_raw("./my_project")
```

A proper `--verbose` flag is part of issue #37 (*Improve CLI output*).

---

## Behaviour with Non-Existent Paths

If `--path` points to a directory that does not exist, the scanner currently prints an error and exits with code `2`. If the directory exists but contains no files of the selected language, individual tools will return empty results and the scan still succeeds with exit code `0`.

This soft handling is intentional: a monorepo with C in one subfolder and Rust in another should not fail when scanned with `--lang rust` simply because the C folder exists.

---

## Comparison with Underlying Tools

If you need to bypass the orchestrator and run a single tool with custom flags, every underlying tool remains accessible:

```bash
# Just cargo-audit
cargo audit --json

# Just Cppcheck with extra checkers
cppcheck --enable=all --xml --xml-version=2 ./src 2> cppcheck.xml

# Just Semgrep with a specific ruleset
semgrep --config=p/security-audit ./src
```

The orchestrator's contribution is the **normalization and aggregation**, not the analysis itself. See **[[Architecture Overview]]** for how each tool's output is transformed.

---

## See Also

- **[[Quick Start]]** - your first scan walkthrough
- **[[Architecture Overview]]** - how the CLI dispatches to scanners
- **[[CI/CD Integration]]** - embedding the CLI in pipelines

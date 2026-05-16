# Architecture Overview

This page explains the internal structure of SecDojo Scanner: which modules exist, what each does, and how a scan flows from CLI invocation to SARIF output.

---

## High-Level Picture

```
        ┌─────────────────────────────────────┐
        │   secdojo/secdojo_scan.py (CLI)     │
        │   - argparse / wizard               │
        │   - banner + progress UX            │
        │   - dispatches per language         │
        └────────────┬────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼                         ▼
┌───────────────────┐   ┌──────────────────────┐
│  Rust pipeline    │   │  C pipeline          │
│                   │   │                      │
│  scanners/ Rust   │   |   scanners/ C        │
│    rust_scan.py   │   │    c_scan.py         │
│      ↓            │   │      ↓               │
│    rust_parser.py │   │    c_parser.py       │
│      ↓            │   │      ↓               │
│    rust_sarif.py  │   │    c_sarif.py        │
└─────────┬─────────┘   └──────────┬───────────┘
          │                        │
          └─────────┬──────────────┘
                    ▼
        ┌─────────────────────────┐
        │  Unified SARIF 2.1.0    │
        │  (or console output)    │
        └─────────────────────────┘
```

Every scan, regardless of language, follows the same three phases: **run** (execute external tools), **parse** (transform raw output into the unified `Finding` model), **emit** (serialize to SARIF or print to console).

---

## Module Layout

| Path | Role |
|------|------|
| `secdojo/secdojo_scan.py` | CLI entry point, argparse, wizard, UX |
| `secdojo/models.py` | Unified `Finding` dataclass shared by all parsers |
| `scanners/rust_scan.py` | Runs cargo-audit, cargo-geiger, cargo-clippy |
| `scanners/rust_parser.py` | Parses each Rust tool's output into `Finding` objects |
| `scanners/rust_sarif.py` | Serializes a list of `Finding` to SARIF 2.1.0 |
| `scanners/c_scan.py` | Runs Cppcheck, Flawfinder, Semgrep |
| `scanners/c_parser.py` | Parses each C tool's output |
| `scanners/c_sarif.py` | Builds the per-tool and aggregated SARIF runs |
| `research/C/C_simple_scan.py` | Standalone C scan script (legacy, predates the unified orchestrator) |
| `research/Rust/rust_simple_scan.py` | Standalone C scan script (legacy, predates the unified orchestrator) |
| `examples/c_vun_codes` | Vulnerable code used for parser validation |
| `examples/rust_insecure` | Vulnerable code used for parser validation |
| `research/tests/test_rust_sarif.py` | Quick smoke test that runs the Rust pipeline against a hardcoded path |

---

## The Three Phases

### Phase 1: Run

The "run" phase is the only phase that touches the filesystem and the host environment. Each scanner module exposes a function (`scan_raw` for Rust, `scan_c` for C) that invokes external tools via `subprocess.run` with appropriate flags. Every invocation has:

- **A timeout** (default 300s) — to prevent runaway scans
- **A captured stdout/stderr** — for parser consumption
- **A captured return code** — to detect tool crashes vs. tool-with-findings (non-zero return codes are normal for these tools when they find issues)

Errors here are non-fatal: if `cargo-audit` fails because the project lacks a `Cargo.lock`, the orchestrator logs the failure and proceeds with `geiger` and `clippy`. Each tool contributes independently to the final report.

For C, the `c_scan.py` module additionally implements **parallel directory chunking**: when a target contains more than `MAX_FILES_PER_DIR` (200) C files, the directory is split and Cppcheck runs across subdirectories using a `ThreadPoolExecutor`. This is essential for scanning Linux-kernel-sized codebases without exhausting Cppcheck's memory.

### Phase 2: Parse

Each parser transforms its tool's native format into a list of `Finding` objects (Rust) or a list of dicts with the same shape (C, currently). The `Finding` dataclass in `models.py`:

```python
@dataclass
class Finding:
    tool: str          # "cargo-audit", "clippy", "cppcheck", ...
    type: str          # CWE ID, lint code, or category
    severity: str      # CRITICAL | HIGH | MEDIUM | LOW | INFO
    message: str       # human-readable description
    file: str          # source file path
    line: int          # line number (integer, never string)
    cwe: Optional[str] = None
```

The C side currently uses a similar but ad-hoc dict shape:

```python
{
    "ruleId": str,      # CWE-XXX or tool-specific identifier
    "level": str,       # "error" | "warning" | "note" (SARIF levels)
    "message": str,
    "uri": str,         # file path
    "startLine": int,
}
```

Unifying these two shapes is part of issue *"Define common findings schema"* (#25, closed) and *"Unify Rust parsers"* (#23, closed) - implementation cleanup is tracked under #35.

Parsers are intentionally pure functions: input is a string (or dict), output is a list of findings. No side effects, no I/O. This makes them trivially testable.

### Phase 3: Emit

The SARIF emitters in `rust_sarif.py` and `c_sarif.py` follow the same pattern: build one `run` per tool, plus one aggregated `run` containing deduplicated findings sorted by severity. The output strictly conforms to SARIF 2.1.0 — see **[[SARIF Output Format]]** for the schema mapping.

Console output is a separate, simpler emitter living inside `secdojo_scan.py` itself, with ANSI color codes for human consumption.

---

## Why This Structure?

Several design choices deserve explanation.

### Separation of runners from parsers

By splitting `rust_scan.py` (subprocess-heavy) from `rust_parser.py` (pure functions), we can:

- **Test parsers without installing the tools** - feed a captured JSON file into the parser and assert on the resulting `Finding` list
- **Cache raw tool outputs** — run the slow `cargo geiger` once and re-parse repeatedly during development
- **Swap parsers without touching runners** - if a tool's output format changes, only the parser needs updating

This is the single most valuable architectural decision in the project. Trying to do everything in one mega-function made the early prototypes (visible in `C/initial-tests/analyze_results.py`) hard to evolve.

### Per-language packages, shared model

A naive design would have one big "scanner" module that branches internally on language. We chose per-language packages because:

- Adding a new language (Go, Python, Java) means adding three small files, not editing one giant one
- Per-language teams can iterate independently without merge conflicts
- The shared `Finding` model in `models.py` provides the integration contract

### Aggregated SARIF run

The output includes both per-tool runs **and** an aggregated run. Per-tool runs let security engineers see "what did Cppcheck specifically say?" - useful for tool comparison and rule tuning. The aggregated run is what gets uploaded to dashboards and shown in PR comments: one deduplicated list sorted by severity.

Deduplication uses the tuple `(file, line, ruleId)` as the key. Two findings with the same triple are considered the same issue regardless of which tool reported it.

---

## Data Flow Through a Single Scan

A `--lang rust --path ./myproj` invocation walks this path:

1. **`secdojo_scan.py` parses arguments**, prints the banner, validates the path
2. It imports `scanners.rust_scan.scan_raw` and calls it with `path="./myproj"`
3. `scan_raw` calls `run_audit`, `run_geiger`, `run_clippy` in sequence, each returning a dict like `{"returncode": 0, "stdout": "...", "stderr": "...", "parsed": {...}, "parse_error": None}`
4. `scan_raw` returns a top-level dict with keys `audit`, `geiger`, `clippy` and the project path
5. `secdojo_scan.py` imports `scanners.rust_parser.parse_all_rust` and feeds it the raw dict
6. `parse_all_rust` dispatches to `parse_audit`, `parse_geiger`, `parse_clippy` and concatenates the resulting `Finding` lists
7. The orchestrator prints findings to the console (current behaviour) or, when invoked via `test_local.py`, passes the list to `scanners.rust_sarif.export_to_sarif` to write a SARIF file

A `--lang c` scan is structurally identical, just with `c_scan` / `c_parser` / `c_sarif`.

A `--lang all` scan runs the Rust pipeline first, then the C pipeline, then concatenates findings before emitting. (Full polyglot wiring is in progress under issue #34.)

---

## Extensibility

Adding a new tool to an existing language requires three steps:

1. **Add a runner** in the appropriate `*_scan.py` (e.g., a `run_miri()` function that invokes Miri and returns the raw dict)
2. **Add a parser** in `*_parser.py` (e.g., `parse_miri(result) -> List[Finding]`)
3. **Wire it into the dispatch function** (e.g., add `"miri" in raw_results: all_findings.extend(parse_miri(raw_results["miri"]))`)

The SARIF emitter requires no changes — it groups findings by `tool` field automatically.

Adding a new language is similar but requires creating a fresh module set under `scanners/` and a new dispatch branch in `secdojo_scan.py`. See **[[Contributing]]** for a step-by-step guide.

---

## See Also

- **[[Findings Schema]]** — the `Finding` dataclass in detail
- **[[SARIF Output Format]]** — how findings become SARIF results
- **[[Severity Mapping]]** — the rules each parser uses to normalize severity
- **[[Contributing]]** — adding tools, parsers, or languages

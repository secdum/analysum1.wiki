his page describes the unified `Finding` model used internally by all parsers, the rationale behind each field, and the differences between the Rust and C representations.

---

## The Canonical `Finding` Dataclass

Defined in `scanners/models.py`:

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class Finding:
    tool: str                    # The tool that emitted this finding
    type: str                    # Category, CWE, or rule identifier
    severity: str                # CRITICAL | HIGH | MEDIUM | LOW | INFO
    message: str                 # Human-readable description
    file: str                    # Source file path (or "Cargo.lock", etc.)
    line: int                    # Line number - always an integer
    cwe: Optional[str] = None    # Optional CWE identifier
```

This is the **single integration point** between heterogeneous tool outputs and the SARIF emitter. Every parser produces this shape; every SARIF emitter consumes this shape.

---

## Field-by-Field Reference

### `tool: str`

The name of the tool that produced the finding. Used to:

- Group findings into per-tool SARIF runs
- Allow filtering ("show me everything Clippy said")
- Attribute false positives back to the correct ruleset

Canonical values currently in use:

| Value | Source |
|-------|--------|
| `cargo-audit` | RustSec advisories |
| `cargo-geiger` | Unsafe code analysis |
| `clippy` | Rust linter |
| `cppcheck` | C/C++ static analyzer |
| `flawfinder` | C/C++ security-focused linter |
| `semgrep` | Pattern-based static analyzer |

When adding a new tool, choose the canonical lowercase invocation name as the value (e.g., `bandit` not `Bandit`).

### `type: str`

A categorization of the finding. The exact semantics depend on the tool:

- For `cargo-audit`: the advisory category (`vulnerability`, `unmaintained`, etc.) or the first element of `advisory.categories`
- For `cargo-geiger`: always `unsafe_code`
- For `clippy`: the lint code, e.g. `clippy::needless_borrow`
- For `cppcheck`: a CWE ID when available (`CWE-476`), otherwise the rule ID (`nullPointer`)
- For `flawfinder`: a CWE ID when available, otherwise `flawfinder/<rule-name>`
- For `semgrep`: the rule ID, e.g. `c.lang.security.insecure-use-gets-fn.insecure-use-gets-fn`

Treating `type` as a string (not an enum) is deliberate - tools emit thousands of distinct rule identifiers and trying to enumerate them all would be a maintenance burden.

### `severity: str`

The unified severity level. One of five values, listed in decreasing priority:

| Value | Meaning |
|-------|---------|
| `CRITICAL` | Confirmed vulnerability with severe impact, requires immediate action |
| `HIGH` | Serious flaw with high exploitation potential, urgent fix |
| `MEDIUM` | Relevant issue worth planning a fix for |
| `LOW` | Minor issue, code-quality lint, or low-impact problem |
| `INFO` | Informational only, no security impact |

The full mapping logic per tool is documented in **[[Severity Mapping]]**.

### `message: str`

A short, human-readable description. The convention is **one line, no trailing punctuation, no embedded newlines**. Parsers are responsible for collapsing multi-line tool messages into a single line, prefixing with identifiers where useful (e.g., `[RUSTSEC-2020-0071] segfault in localtime_r ...`).

The message should be self-contained enough that a reviewer reading just this field can decide whether to investigate further.

### `file: str`

The source file path. For most findings this is a relative path from the project root. Two notable conventions:

- **For `cargo-audit`**, the file is always `"Cargo.lock"` because advisories are attached to dependency manifest entries, not source lines
- **For `cargo-geiger`**, the file uses the convention `"<crate-name>/src"` to indicate the affected crate without pinning to a specific line

The string `"unknown"` is used as a fallback when no location can be extracted from the tool output. SARIF still accepts this and renders it as `unknown` in viewers.

### `line: int`

The line number, always an integer (never a string). Zero is acceptable and used by `cargo-audit` and `cargo-geiger` when no specific line can be identified. The SARIF emitter (`rust_sarif.py`) converts `0` to `1` because SARIF's `region.startLine` must be `>= 1`:

```python
valid_line = f.line if f.line > 0 else 1
```

This conversion happens **only at the SARIF boundary** - the internal `Finding` keeps `0` to preserve "no line info" semantics.

### `cwe: Optional[str]`

The CWE identifier when known, e.g. `"CWE-120"`. This is filled by parsers that have explicit CWE metadata:

- Cppcheck and Flawfinder both expose CWE in their output, so the C parsers populate this field
- Rust tools generally do not expose CWE mappings, so this is typically `None` for Rust findings
- Semgrep sometimes exposes CWE via rule metadata tags

When `cwe` is populated, it also tends to be reflected in `type` (parsers prefer CWE over rule IDs for the `type` field when both are available).

---

## The C Side Difference

The C parsers in `scanners/c_parser.py` currently emit dicts rather than `Finding` instances:

```python
{
    "ruleId": "CWE-120",
    "level": "error",              # SARIF level, not unified severity
    "message": "Buffer overflow",
    "uri": "src/main.c",            # SARIF artifactLocation.uri
    "startLine": 42,                # SARIF region.startLine
}
```

This shape uses **SARIF vocabulary directly** (`level`, `uri`, `startLine`) rather than the unified vocabulary (`severity`, `file`, `line`). It is a historical artifact of the C side being implemented first as a standalone SARIF generator.

Issue #25 (*Define common findings schema*) is closed, but the implementation work to fully migrate the C parsers onto `Finding` is tracked under #35 (*Normalize and validate final scan output*). Until that lands, treat the two shapes as semantically equivalent but syntactically different:

| Unified | C dict |
|---------|--------|
| `tool` | (implicit from SARIF run grouping) |
| `type` | `ruleId` |
| `severity` | `level` (after mapping `error/warning/note` ↔ `CRITICAL/MEDIUM/LOW`) |
| `message` | `message` |
| `file` | `uri` |
| `line` | `startLine` |
| `cwe` | (encoded inside `ruleId` when available) |

The aggregated SARIF output is correct either way because the SARIF emitter handles both shapes correctly.

---

## Deduplication Key

When merging findings from multiple tools into the aggregated SARIF run, the deduplication key is the tuple `(file, line, type)` (or, for the C side, `(uri, startLine, ruleId)`).

This means:

- Two tools reporting the same line as buffer-overflow-flavoured collapse into one entry
- Two tools reporting the same CWE on different lines stay separate
- The same tool reporting the same finding twice (which happens with Cppcheck on multi-location errors) collapses

The implementation lives in `c_sarif.py::_dedup`:

```python
def _dedup(findings: list[dict]) -> list[dict]:
    seen = set()
    unique = []
    for f in findings:
        key = (f["uri"], f["startLine"], f["ruleId"])
        if key not in seen:
            seen.add(key)
            unique.append(f)
    return unique
```

A more sophisticated key (including fuzzy line matching, or message similarity) is on the wishlist but not implemented. For now, the simple tuple works well in practice.

---

## Sorting

When emitting findings (console or SARIF), the ordering is **severity descending, then tool, then file, then line**. The severity ordering is encoded in `analyse_rust_report.py::PRIORITY_ORDER`:

```python
PRIORITY_ORDER = ["CRITICAL", "HIGH", "MEDIUM", "LOW", "INFO"]
```

For the C SARIF emitter, sorting is by SARIF level instead:

```python
_LEVEL_ORDER = {"error": 0, "warning": 1, "note": 2}
```

These two ordering vocabularies should be reconciled when the C parsers migrate to the unified `Finding` model.

---

## Future Schema Additions

The current `Finding` is intentionally minimal. Fields under consideration for future versions:

- **`column: Optional[int]`** - start column, useful for IDE integration
- **`endLine: Optional[int]`** and **`endColumn: Optional[int]`** - for range-based locations
- **`suggested_fix: Optional[str]`** - when a tool emits a fix suggestion (Clippy, Semgrep)
- **`confidence: Optional[str]`** - `LOW`/`MEDIUM`/`HIGH` confidence, distinct from severity
- **`first_seen: Optional[str]`** - ISO timestamp for finding age tracking across runs

Adding these would require coordinated changes to all parsers and the SARIF emitter. They are not on the immediate roadmap.

---

## See Also

- **[[Severity Mapping]]** - how each tool's native severity becomes one of the five unified levels
- **[[SARIF Output Format]]** - how `Finding` instances are serialized to SARIF 2.1.0
- **[[Architecture Overview]]** - where parsers fit in the overall data flow

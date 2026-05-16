# Severity Mapping

This page explains how the native severity concepts from the various supported security tools are mapped into a unified scale.

Analysum/SecDojo uses a unified five-level severity scale internally (for Rust tools via the `Finding` dataclass) and a simplified three-level scale for SARIF export (`error`, `warning`, `note`). Because each tool has its own vocabulary for how "bad" a finding is, our parsers explicitly map native outputs to these common levels.

---

## The Unified Scale (Rust side)

The `Finding` dataclass ideally expects one of five values for `severity`:
- `CRITICAL`
- `HIGH`
- `MEDIUM`
- `LOW`
- `INFO`

During the final export to SARIF (in `rust_sarif.py`), these are compressed:
- `CRITICAL`, `HIGH` ➔ `error`
- `MEDIUM` ➔ `warning`
- `LOW`, `INFO` ➔ `note`

*(Note: Some parsers currently bypass the five-level scale and emit `error`/`warning`/`note` directly to `Finding.severity` based on early design decisions, which are safely passed through to the SARIF emitter.)*

---

## Tool-Specific Mapping Rules

### Rust Scanners

#### `cargo-audit`
`cargo-audit` reports on vulnerable and unmaintained dependencies.
- **Active Vulnerabilities**: The parser attempts to extract a CVSS v3 vector.
  - CVSS `>= 7.0` ➔ mapped directly to `error`
  - CVSS `>= 4.0` ➔ mapped directly to `warning`
  - CVSS `< 4.0`  ➔ mapped directly to `note`
  - If no CVSS score is provided, it defaults to `error`.
- **Unmaintained Crates**: These are always mapped directly to `warning`.

#### `cargo-geiger`
`cargo-geiger` counts instances of `unsafe` code (functions, expressions, traits, impls, methods) across a crate.
The sum total of unsafe constructs determines the severity:
- `> 50` unsafe constructs ➔ `HIGH`
- `> 10` unsafe constructs ➔ `MEDIUM`
- `<= 10` unsafe constructs ➔ `LOW`

#### `clippy`
Clippy emits various levels of diagnostic messages. The parser ignores everything except `warning` and `error` messages. These are translated using an internal severity map, converting native Rust compiler severity into the unified vocabulary (e.g., mapping native warnings to `MEDIUM`).

---

## C Scanners

The C scanners currently map findings directly to the final SARIF levels (`error`, `warning`, `note`) through a shared normalization function in `c_parser.py`:
- Native levels like `critical`, `high`, `error` ➔ `error`
- Native levels like `medium`, `warning`, `moderate` ➔ `warning`
- All other values (e.g., `low`, `info`, `style`) ➔ `note`

#### `cppcheck`
Extracts the `severity` attribute from the XML output (e.g., `error`, `warning`, `style`, `performance`, `portability`, `information`). This raw text is passed directly to the normalization function.

#### `flawfinder`
Extracts a numeric risk level (0-5) from its CSV output.
- Levels `4` and `5` ➔ interpreted as `high` (becomes SARIF `error`)
- Level `3` ➔ interpreted as `medium` (becomes SARIF `warning`)
- Levels `0`, `1`, `2` ➔ interpreted as `low` (becomes SARIF `note`)

#### `semgrep`
Extracts the `extra.severity` field from its JSON output (typically `ERROR`, `WARNING`, or `INFO`), which is then passed to the shared normalization function.

---

## See Also
- **[[Findings Schema]]** - Details on the internal `Finding` model fields.
- **[[SARIF Output Format]]** - How these severities are serialized in the final SARIF report.

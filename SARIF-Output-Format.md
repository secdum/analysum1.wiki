# SARIF Output Format

This page explains how Analysum/SecDojo maps the results of its various security scanners (C and Rust) into the standardized **SARIF 2.1.0 (Static Analysis Results Interchange Format)**.

By exporting to a single, normalized SARIF document, the output can be easily ingested by CI/CD pipelines, GitHub Code Scanning, and other security dashboards.

---

## Overall Structure

The generated SARIF document follows the SARIF 2.1.0 specification:
```json
{
  "$schema": "https://json.schemastore.org/sarif-2.1.0.json",
  "version": "2.1.0",
  "runs": [ ... ]
}
```

The output groups the findings into **runs**. Each tool that was executed and produced findings (e.g., `clippy`, `cargo-audit`, `Cppcheck`) gets its own entry in the `runs` array. 
For C scanners, an additional `secdojo-scan-c-aggregated` run is generated that aggregates and deduplicates the results across all C tools.

If no findings are detected, an empty run is emitted on behalf of the "SecDojo Scanner" to signify a successful scan with zero issues.

---

## Result Mapping

The core of the translation happens when mapping the unified `Finding` model (for Rust) or the intermediate dictionary (for C) to the SARIF `results` array.

Each finding is converted into a SARIF result object as follows:

### `ruleId`
- **Mapping**: `Finding.type` (Rust) or `ruleId` (C)
- **Description**: The specific rule identifier, category, or CWE ID that triggered the finding. Examples include `unsafe_code`, `CWE-120`, or `clippy::needless_borrow`.

### `level`
- **Mapping**: `Finding.severity` is mapped to SARIF standard levels (e.g., `error`, `warning`, `note`).
- **Description**: The SARIF severity level. For a detailed breakdown of how each tool's native severities map to these unified levels, please refer to **[[Severity Mapping]]**.

### `message`
- **Mapping**: `{ "text": Finding.message }`
- **Description**: A human-readable, one-line summary of the finding.

### `locations`
- **Mapping**:
  ```json
  "locations": [
    {
      "physicalLocation": {
        "artifactLocation": { "uri": Finding.file },
        "region": { "startLine": Finding.line }
      }
    }
  ]
  ```
- **Description**: The location of the issue. 
- **Note on Line Numbers**: SARIF requires that `startLine` is `>= 1`. For tools that do not emit line numbers (such as `cargo-audit` reporting on `Cargo.lock` or `cargo-geiger`), the internal line value of `0` is automatically converted to `1` at the SARIF boundary.

---

## Tool Identity (`tool.driver`)

Each run identifies the tool that produced it under the `tool.driver` property:
```json
"tool": {
  "driver": {
    "name": "clippy",
    "informationUri": "https://github.com/secdum/analysum",
    "rules": []
  }
}
```
The `name` corresponds to the canonical lowercase tool name (e.g., `cargo-geiger`, `semgrep`). 

---

## C Scanners Specifics

While the Rust pipeline first normalizes output into the `Finding` dataclass before exporting to SARIF, the C parsers (`c_parser.py` and `c_sarif.py`) currently populate SARIF fields more directly (e.g., using `uri` and `startLine` internally).

For the C scanners, the findings from Cppcheck, Flawfinder, and Semgrep are collected, deduplicated, and sorted by severity. The deduplication key is the tuple `(uri, startLine, ruleId)`, meaning that if multiple tools report the exact same rule on the same line, it is collapsed into a single finding in the `secdojo-scan-c-aggregated` run.

---

## See Also
- **[[Findings Schema]]** - Details on the internal `Finding` dataclass representation.
- **[[Architecture Overview]]** - Where parsers fit in the overall data flow.

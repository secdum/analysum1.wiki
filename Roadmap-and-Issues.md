# Roadmap and Issues

This document tracks the high-level progress of the Analysum/SecDojo project, outlining what has been successfully implemented and identifying open issues, known limitations, and future development goals.

---

## What is Done (Completed Features)

- **Polyglot Scanning Orchestration**: A unified CLI interface to scan both C/C++ and Rust repositories seamlessly.
- **Tool Integration**: 
  - **C/C++**: Cppcheck, Flawfinder, and Semgrep.
  - **Rust**: cargo-audit, cargo-geiger, and cargo-clippy.
- **SARIF 2.1.0 Export**: Full support for emitting aggregated, CI/CD-ready SARIF documents.
- **Unified Severity Mapping**: Translation of tool-specific severities into a standard 5-level scale (for Rust) and standard SARIF levels (`error`, `warning`, `note`).
- **Basic Deduplication**: Merging overlapping findings based on the exact tuple of `(file, line, ruleId)`.
- **Finding Schema Definition**: Created a common `Finding` dataclass (resolving **Issue #25**).
- **Docker Environments**: Provisioned both per-language and unified Docker images to eliminate host environment pollution.
- **Interactive Wizard Mode**: A zero-configuration CLI wizard for easy onboarding.

---

## What is Next (Roadmap & Open Issues)

### 1. Advanced Deduplication
- **Current State**: Deduplication relies on strict exact matching `(file, line, ruleId)`.
- **Goal**: Implement a more sophisticated deduplication key that includes fuzzy line matching or message similarity. This will prevent alert fatigue when multiple tools report slightly different rule IDs for the exact same vulnerability, or when a vulnerability spans multiple lines.

### 2. Enhance the `Finding` Schema
- **Current State**: The schema is intentionally minimal.
- **Goal**: Add highly requested metadata fields to the `Finding` dataclass, including:
  - `column`, `endLine`, `endColumn` (for better IDE/SARIF integration).
  - `suggested_fix` (to pass through fixes from tools like Clippy and Semgrep).
  - `confidence` (to distinguish between low-confidence heuristics and definite vulnerabilities).
  - `first_seen` (timestamp tracking).

### 3. Robust Environment Handling for Rust Scanners
- **Current State**: Tools like `cargo-clippy` and `cargo-geiger` require a fully successful build to emit parseable findings. As seen during the testing of `rustls`, missing system dev libraries (like `nasm` for `aws-lc-sys`) cause these tools to fail silently or crash.
- **Goal**: Improve environment check heuristics before running build-dependent Rust tools, or introduce fallback parsing mechanisms to extract partial results even when compilation fails.

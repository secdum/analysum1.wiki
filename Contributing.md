# Contributing to Analysum/SecDojo

First off, thank you for considering contributing to SecDojo Scanner! 

This document provides both the general workflow for contributing (Git flow, PR rules) and detailed technical guides on how to extend the scanner by adding new tools, parsers, or entire languages.

---

## 1. General Workflow and Guidelines

We follow a simplified **Git Flow** model to ensure the stability of the `main` branch. All development should occur against the `develop` branch.

### The PR Process
1. **Find or Open an Issue**: Ensure the task is registered on GitHub. Assign it to yourself and move it to "In Progress". Document important decisions or doubts in the Issue comments to maintain a history.
2. **Fork and Sync (External Contributors)**: If you don't have write access, fork the repository, clone it locally, add the upstream remote, and sync with `develop`.
3. **Branch**: Create a feature branch from `develop` (e.g., `feature/add-bandit-scanner`).
4. **Commit**: Use conventional commits and reference the issue number (e.g., `feat: add Python bandit parser closes #42`).
5. **Pull Request**: Push your branch and open a PR against `develop`.
6. **Acceptance Criteria**:
   - At least one code review approval from a team member.
   - Validation proofs (attach screenshots or generated JSON/SARIF logs directly to the PR).
   - Passing CI (GitHub Actions for Docker builds and smoke tests).
   - Successful execution against local test files (`fixtures`).

### Ethics, Security, and Responsible Disclosure

The security of our software and the trust of our users are critical. 

**Vulnerability Reporting Scope:**
- **In Scope:** Bugs in our Python orchestrator, parser logic flaws, or Dockerfile configurations.
- **Out of Scope:** Vulnerabilities in the underlying tools (e.g., Cppcheck or Semgrep bugs), which should be reported to upstream maintainers.
- **Out of Scope:** Vulnerabilities found in third-party repositories scanned by SecDojo Scanner.

**Reporting Process:**
If you discover a vulnerability in SecDojo Scanner itself or find a critical vulnerability/exposed secrets in a real-world repository (e.g., `curl`, `tokio`) while testing:
1. **DO NOT publish details** in public issues, PRs, or the README.
2. Send your report privately via email to the team (`pg60244@alunos.uminho.pt`, `pg60283@alunos.uminho.pt`, or `pg58716@alunos.uminho.pt`) or use the GitHub Security Advisories feature (Security tab -> Vulnerabilities -> Report a vulnerability).
3. If reporting a vulnerability in a third-party repository, consult their `SECURITY.md` file and coordinate with our team for responsible disclosure.

---

## 2. Architecture Overview

To add new features, it's important to understand the pipeline (for a deeper dive, please see **[[Architecture Overview]]**):
1. **Orchestrator (`secdojo_scan.py`)**: Handles CLI arguments and routes the request to a specific language pipeline.
2. **Runner (`<lang>_scan.py`)**: Spawns subprocesses to execute security tools, capturing raw outputs (JSON, XML, CSV).
3. **Parser (`<lang>_parser.py`)**: Pure functions that convert heterogeneous raw outputs into our unified `Finding` dataclass.
4. **SARIF Emitter (`<lang>_sarif.py`)**: Converts the `Finding` dataclasses into a standardized SARIF 2.1.0 document.

---

## 3. How to Add a New Tool (Existing Language)

If you want to add a new security tool to an already supported language (e.g., adding `cargo-tarpaulin` to Rust), follow these steps:

### Step 1: The Runner
Edit the language's scanner file (e.g., `scanners/Rust/rust_scan.py`).
- Add the subprocess call to execute the new tool. Ensure you use flags that enforce a machine-readable output format (like `--json`).
- Capture `stdout` or the generated output file.

### Step 2: The Parser
Edit the language's parser file (e.g., `scanners/Rust/rust_parser.py`).
- Create a function (e.g., `parse_newtool(raw_output) -> list[Finding]`).
- Iterate over the raw output and map it to the `Finding` dataclass. 
- Ensure you map the tool's native severities to the unified 5-level scale (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFO`). See **[[Severity Mapping]]**.

### Step 3: Pipeline Integration
- Hook your parser into the aggregator (e.g., `parse_all_rust()` in `rust_parser.py`).
- Ensure the tool name used in the `Finding.tool` field is the canonical lowercase name (e.g., `newtool`).

### Step 4: Tests
- Add a vulnerable fixture for your new tool in the `examples/` directory.
- Update `README.md` if the tool requires manual host installation.

---

## 4. How to Add a New Language Pipeline

If you want to support an entirely new language (e.g., Python or Go), you need to build a new pipeline.

### Step 1: Setup Directory
Create a new directory: `scanners/<NewLang>/`.

### Step 2: Implement the Runner
Create `scanners/<NewLang>/<newlang>_scan.py`.
- Define an entry-point function: `scan_<newlang>(target_path: str) -> dict`.
- Execute the relevant tools for the language via subprocesses. Return a dictionary containing the raw outputs.

### Step 3: Implement the Parser
Create `scanners/<NewLang>/<newlang>_parser.py`.
- Create parsers for each tool that output `Finding` dataclasses. (Refer to **[[Findings Schema]]**).
- Export a master parsing function that runs all individual parsers and concatenates their `Finding` lists.

### Step 4: SARIF Export
Create `scanners/<NewLang>/<newlang>_sarif.py`.
- Implement a function `export_to_sarif(findings: list[Finding], output_path: str)`.
- Follow the rules defined in **[[SARIF Output Format]]** for mapping findings to runs and results.

### Step 5: Update the Orchestrator
Open `secdojo/secdojo_scan.py`:
- Update the `--lang` argument parser choices to accept your new language.
- Import your new `<newlang>_scan` module.
- Add an `elif lang == "<newlang>":` block to route execution to your new pipeline.
- Ensure the final SARIF report is saved to disk and printed securely.

### Step 6: Docker & Docs
- Create a standalone Dockerfile: `scanners/<NewLang>/Dockerfile`.
- Update the root `Dockerfile.unified` to include the system dependencies for your new language tools.
- Document the new prerequisites and supported tools in `README.md`.

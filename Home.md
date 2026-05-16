# SecDojo Scanner Wiki

Welcome to the official wiki for **SecDojo Scanner** (`secdojo-scan`), a unified static analysis CLI that aggregates some security tools for **C** and **Rust** codebases and produces a single, normalized [SARIF 2.1.0](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html) report.

---

## What is SecDojo Scanner?

SecDojo Scanner is a Python orchestrator that runs best-in-class static analysis tools per language, parses their heterogeneous outputs, normalizes severity into a common scale, and emits a single SARIF document suitable for CI/CD pipelines, security dashboards, and GitHub code scanning.

| Language | Tools Integrated |
|----------|------------------|
| **C / C++** | Cppcheck, Flawfinder, Semgrep |
| **Rust** | cargo-audit, cargo-geiger, cargo-clippy |

The goal is not to reinvent static analysis but to remove friction by giving teams a single command and a single output format regardless of which language they are auditing.

---

## Quick Links

### Getting Started
- **[[Installation]]** - system requirements and tool setup
- **[[Quick Start]]** - your first scan in under five minutes
- **[[CLI Reference]]** - every flag, every option

### Architecture
- **[[Architecture Overview]]** - modules, data flow, design decisions
- **[[Findings Schema]]** - the unified internal data model
- **[[SARIF Output Format]]** - how results map to SARIF 2.1.0
- **[[Severity Mapping]]** - how each tool's severity becomes a unified level

### Per-Language Guides
- **[[C Toolchain]]** - Cppcheck, Flawfinder, Semgrep details
- **[[Rust Toolchain]]** - cargo-audit, cargo-geiger, cargo-clippy details

### Operations
- **[[Docker Usage]]** - containerized scanning
- **[[CI/CD Integration]]** - GitHub Actions and beyond
- **[[Testing and Validation]]** - fixtures, real-repo testing, evaluation results

### Project
- **[[Roadmap and Issues]]** - what is done, what is next
- **[[Contributing]]** - how to add a tool, a parser, or a language
- **[[FAQ]]** - common questions and pitfalls

---

## At a Glance

```bash
# Scan a Rust project
python secdojo_scan.py --lang rust --path ./my_rust_project

# Scan a C project
python secdojo_scan.py --lang c --path ./my_c_project

# Scan everything
python secdojo_scan.py --lang all --path ./monorepo
```
# Scan and save results
python secdojo_scan.py --lang all --path ./monorepo --output report.json
The output is a SARIF 2.1.0 document containing one `run` per tool plus an aggregated `run` with deduplicated findings.

---
## Architecture Overview

The system is designed as a decoupled, containerized static analysis orchestrator. It standardizes disparate security tool outputs into a single, compliant SARIF 2.1.0 report.

### Data Flow & Component Interaction

| Layer | Responsibility | Key Artifacts / Technologies |
| :--- | :--- | :--- |
| **Orchestration** | CLI wizard, environment check, and container execution management. | Python 3.13, `argparse` |
| **Execution (C)** | Vulnerability scanning inside isolated Linux containers. | Docker, Cppcheck, Flawfinder, Semgrep |
| **Execution (Rust)** | Supply chain and code-quality auditing inside Rust containers. | Docker, cargo-audit, cargo-geiger, cargo-clippy |
| **Normalization** | Parsing raw log/JSON/text outputs into standardized objects. | Python SARIF Parsers, `secdojo.models` |
| **Consolidation** | Aggregating all normalized findings into the final diagnostic report. | `secdojo_report.sarif` |

See **[[Architecture Deep Dive]]** for detailed subsystem sequence diagrams.
---

## Why a Unified Scanner?

Most teams already have access to good static analysis tools, the problem is fragmentation. Cppcheck emits XML, Flawfinder emits CSV, Semgrep emits JSON, cargo-audit emits one JSON shape, cargo-geiger emits text, cargo-clippy emits NDJSON. Each has its own severity vocabulary. Reviewing them requires opening six terminals and reconciling six different worldviews.

SecDojo Scanner solves this by:

1. **Running every tool the same way**, with consistent flags and timeouts
2. **Parsing each output into a uniform internal `Finding` model**
3. **Normalizing severities** onto a single five-level scale (CRITICAL → INFO)
4. **Emitting one SARIF document** that any standard tool can consume

You still benefit from the depth of each individual scanner but with the advantage of stop paying the integration tax every time.

---

## Authors

This project was built by the **secdum/analysum** team as part of a university security engineering course. See the repository for individual contributions.

# C Toolchain - Cppcheck, Flawfinder, Semgrep
 
Static analysis tools integrated into `secdojo-scan` for C and C++ security scanning. Results are normalized and exported in **SARIF 2.1.0** format.
 
## 1. Overview
 
C and C++ are powerful but prone to memory safety issues and security vulnerabilities. The `secdojo-scan` project integrates three static analysis tools, each with a different detection approach.
 
Common vulnerability classes targeted by this toolchain:
 
| Vulnerability Class | Description | Tools |
|---|---|---|
| Buffer overflows | Writing beyond allocated memory boundaries | All three |
| Use-after-free | Accessing freed memory | Cppcheck, Semgrep |
| Format string issues | Improper handling of format specifiers | Flawfinder, Semgrep |
| Integer overflows | Arithmetic operations exceeding type limits | Cppcheck, Semgrep |
| Unsafe library functions | `strcpy`, `gets`, `sprintf`, etc. | Flawfinder |
| Injection attacks | SQL, OS command injection via unsafe input | Semgrep |
 
---
 
## 2. Tool Summary
 
| Tool | Version | Analysis Type | Security Relevance | Native SARIF |
|---|---|---|---|---|
| `cppcheck` | 2.20.0 | Deep static analysis (own parser + preprocessor) | Medium–High | Via XML conversion |
| `flawfinder` | 2.0.19 | Lexical pattern matching against function database | High | `--sarif` |
| `semgrep` | 1.159.0 | Structural AST pattern matching with YAML rules | High | `--sarif` |
 
---
 
## 3. Cppcheck
 
**Purpose:** Static analysis tool for C/C++ that detects bugs, undefined behaviour, dangerous coding constructs, portability and performance issues.
 
**How it works:** Performs static source code analysis without executing the program. Uses its own parser and internal preprocessor to inspect code paths, configurations, macros, and includes. Focuses on finding likely real defects while keeping the false positive rate relatively low.
 
**What it detects:**
- Out-of-bounds access and buffer misuse
- Null pointer dereferences
- Use of uninitialized variables
- Memory leaks, use-after-free, double free
- Integer/logic issues and undefined behaviour
- Portability and API misuse issues
### 3.1 Key Flags
 
```bash
cppcheck [FLAGS] <source-file-or-directory>
```
 
| Flag | Description |
|---|---|
| `--enable=<checks>` | Enables categories: `warning`, `style`, `performance`, `portability`, `information`, or `all` |
| `--xml --xml-version=2` | Writes results in XML format to stderr (used for SARIF conversion) |
| `--output-file=<file>` | Redirects output to a specified file |
| `--suppress=<id>` | Suppresses a specific warning or message ID |
| `--inconclusive` | Includes uncertain findings; may increase false positives |
| `--platform=<platform>` | Sets target platform model (e.g. `unix64`, `win64`) |
| `--inline-suppr` | Enables inline suppression comments in source code |
| `--project=<file>` | Imports build info (e.g. `compile_commands.json`, `.sln`, `.vcxproj`) |
| `--addon=<addon>` | Runs extra analysis addons (e.g. MISRA checks) |
| `-i <path>` | Ignores files or directories during analysis |
| `-j <jobs>` | Runs checks in parallel using multiple threads |
 
**Basic usage examples:**
 
```bash
# Basic scan
cppcheck src/
 
# Full analysis with XML output
cppcheck --enable=all --xml --xml-version=2 src/ 2> results.xml
 
# With project file and parallel jobs
cppcheck --project=compile_commands.json -j 4 --enable=all
```
 
### 3.2 Severity Mapping
 
Cppcheck uses its own severity vocabulary. The table below shows how each level maps to the unified format used by `secdojo-scan`:
 
| Cppcheck Severity | Unified Level | Rationale |
|---|---|---|
| `error` | **CRITICAL** | Confirmed bugs: null pointer deref, buffer overflow, use-after-free, double free |
| `warning` | **MEDIUM** | Probable issues: uninitialized variable usage, suspicious pointer arithmetic |
| `style` | **LOW** | Code style issues — no direct security impact |
| `performance` | **LOW** | Optimization hints — no security impact |
| `portability` | **LOW** | Platform differences — no security impact |
| `information` | **INFO** | Informational messages only |
 
**Examples by level:**
 
```
CRITICAL (error):
  - Null pointer dereference
  - Memory leak / double free
  - Buffer overflow
  - Use after free
 
MEDIUM (warning):
  - Uninitialized variable usage
  - Suspicious pointer arithmetic
  - Unchecked return value
 
LOW (style):
  - Unused variables
  - Redundant code
  - Variable naming conventions
```
 
### 3.3 Limitations
 
- May miss vulnerabilities that depend heavily on runtime behaviour or full program intent.
- Requires proper configuration or project import for best results, especially in complex builds.
- Security findings are often indirect. Many warnings are framed as bugs rather than explicit "vulnerabilities".
- No native SARIF output; results in XML must be converted externally before being consumed by the pipeline.
---
 
## 4. Flawfinder
 
**Purpose:** Security-focused static analysis tool for C/C++ that quickly scans source code for potentially dangerous functions and insecure coding patterns.
 
**How it works:** Performs lexical scanning of source code rather than deep semantic analysis. Matches code against a built-in database of risky functions and constructs, assigns risk levels from 0 to 5, and associates many findings with CWE identifiers.
 
**What it detects:**
- Use of dangerous C library functions (`strcpy`, `sprintf`, `gets`, etc.)
- Buffer overflow risks from unbounded string operations
- Format string issues via user-controlled format strings
- Race-condition related temporary file usage (`tmpnam`, `mktemp`)
- Weak input validation patterns
### 4.1 Key Flags
 
```bash
flawfinder [FLAGS] <source-files-or-directory>
```
 
| Flag | Description |
|---|---|
| `--minlevel=<level>` | Shows only findings at or above the chosen risk level (0–5) |
| `--sarif` | Produces output in SARIF format (preferred for the pipeline) |
| `--html` | Formats output as HTML |
| `--csv` | Produces CSV output for further processing |
| `--quiet` | Hides status/progress messages during analysis |
| `--context` | Includes the relevant source line/context in the output |
| `--inputs` | Focuses on functions that receive external input |
| `--falsepositive` | Helps reduce reports caused by misleading variable names |
| `--neverignore` | Disables ignore comments and reports everything |
 
**Basic usage examples:**
 
```bash
# Basic scan
flawfinder src/
 
# SARIF output, minimum level 3
flawfinder --sarif --minlevel=3 src/ > results.sarif
 
# Quiet mode with context lines
flawfinder --quiet --context --sarif src/
```
 
### 4.2 Severity Mapping
 
Flawfinder uses a numeric risk system (0–5). The table below shows the mapping to the unified format, with function examples at each level:
 
| Flawfinder Level | Unified Level | Example Functions | Rationale |
|---|---|---|---|
| `5` | **CRITICAL** | `gets()` | Extremely dangerous — buffer overflow guaranteed |
| `4` | **HIGH** | `strcpy()`, `strcat()`, `sprintf()`, `scanf("%s")` | High risk if misused — no bounds checking |
| `3` | **MEDIUM** | `strlen()`, `strcmp()`, `strtok()` | Potentially dangerous or non-thread-safe |
| `2` | **LOW** | `printf()` with user-controlled format | Context-dependent risk |
| `1` | **LOW** | Minor issues | Very low risk |
| `0` | **INFO** | — | Informational only |
 
### 4.3 Limitations
 
- Higher false positive rate, since detection is primarily lexical and pattern-based.
- Limited semantic understanding of control flow and data flow.
- Can flag dangerous functions even when surrounding validation makes them safe.
---
 
## 5. Semgrep
 
**Purpose:** Rule-based static analysis tool that detects insecure code patterns, vulnerabilities, and project-specific anti-patterns using structural pattern matching.
 
**How it works:** Uses structural pattern matching over parsed source code rather than plain text grep. Applies rules defined in YAML (local files, remote configs, or registry rulesets). Supports `scan` for local use and `ci` for CI/CD pipelines.
 
**What it detects:**
- Insecure coding patterns covered by chosen rulesets
- API misuse and unsafe function usage matched structurally
- Injection-prone patterns (OS command injection, SQL injection)
- Hardcoded secrets or dangerous configurations (depending on rules)
- Project-specific anti-patterns through custom rules
### 5.1 Key Flags
 
```bash
semgrep scan [FLAGS] --config=<rules> <target>
```
 
| Flag | Description |
|---|---|
| `--config=<config>` | Loads rules from YAML file, directory, URL, or registry entry (e.g. `auto`, `p/default`) |
| `--sarif` | Outputs results in SARIF format to stdout |
| `--sarif-output=<file>` | Writes SARIF output to a specific file |
| `--json` | Outputs results in Semgrep JSON format |
| `--severity=<level>` | Filters results to a specific severity level |
| `--exclude=<pattern>` | Excludes files or folders matching the given pattern |
| `--error` | Returns a failing exit code when findings are detected |
 
**Basic usage examples:**
 
```bash
# Basic scan with auto ruleset
semgrep --config=auto src/
 
# SARIF output to file
semgrep scan --config=auto --sarif-output=results.sarif src/
 
# CI mode (returns exit 1 on findings)
semgrep ci --config=auto --error
```
 
### 5.2 Severity Mapping
 
Semgrep uses 3 base severity levels. The unified level may be **increased** (never reduced) based on the associated CWE:
 
| Semgrep Severity | SARIF Level | Unified Level | Rationale |
|---|---|---|---|
| `ERROR` | `error` | **CRITICAL** | High-confidence confirmed vulnerabilities |
| `WARNING` | `warning` | **MEDIUM** | Base mapping — may be upgraded based on CWE |
| `INFO` | `note` | **LOW** | Suggestions and best practices |
 
> **Note:** The CWE override only increases severity, it never lowers it. A `WARNING` finding with `CWE-120` is upgraded to **CRITICAL**, not kept at MEDIUM.
 
### 5.3 CWE-Based Severity Overrides
 
Regardless of tool, certain CWEs always enforce a minimum severity level:
 
**Always CRITICAL:**
 
| CWE | Name | Reason |
|---|---|---|
| CWE-78 | OS Command Injection | Remote code execution |
| CWE-89 | SQL Injection | Database compromise |
| CWE-120 | Buffer Copy without Checking Size | Memory corruption, RCE |
| CWE-416 | Use After Free | Memory corruption, exploitation |
| CWE-787 | Out-of-bounds Write | Memory corruption |
| CWE-22 | Path Traversal | Arbitrary file access |
 
**Always at least HIGH:**
 
| CWE | Name | Reason |
|---|---|---|
| CWE-119 | Buffer Errors | Potential memory corruption |
| CWE-190 | Integer Overflow | Can lead to buffer overflow |
| CWE-476 | NULL Pointer Dereference | DoS, potential exploitation |
| CWE-134 | Format String Vulnerability | Information disclosure, RCE |
| CWE-131 | Incorrect Buffer Size Calculation | Buffer overflow |
| CWE-415 | Double Free | Memory corruption |
 
**Always at least MEDIUM:**
 
| CWE | Name |
|---|---|
| CWE-252 | Unchecked Return Value |
| CWE-401 | Memory Leak |
| CWE-457 | Use of Uninitialized Variable |
 
### 5.4 Limitations
 
- Quality depends heavily on the selected ruleset; poor rules yield poor results.
- Can miss issues outside the expressiveness of available rules or requiring deeper whole-program analysis.
- `--config auto` is convenient but rule selection may vary; should be reviewed for consistency in reproducible work.
---
 
## 6. Output Formats
 
All parsers must normalize results to **SARIF 2.1.0**. The `tool.driver.name` field identifies the generating tool. Severities are mapped to the SARIF `level` field as follows:
 
| Unified Level | SARIF `level` | Description |
|---|---|---|
| CRITICAL / HIGH | `error` | Severe flaws, buffer overflows, active CVEs |
| MEDIUM | `warning` | Potential vulnerabilities or insecure function usage |
| LOW / INFO | `note` | Style warnings or code quality improvements |
 
| Tool | Native Format | SARIF Support | Recommended Strategy |
|---|---|---|---|
| `cppcheck` | Text, XML | No native SARIF | Parse XML with `--xml --xml-version=2`, then convert |
| `flawfinder` | Text, HTML, CSV | Native via `--sarif` | Use `--sarif` directly |
| `semgrep` | Text, JSON, SARIF, JUnit XML | Native via `--sarif` | Use `--sarif` or `--sarif-output=<file>` |
 
---
 
## 7. Installation
 
> Python-based tools (`flawfinder`, `semgrep`) are best installed with `pipx` for environment isolation. `cppcheck` is typically installed via the system package manager.
 
**Ubuntu / Debian:**
 
```bash
sudo apt install -y cppcheck
sudo apt install -y flawfinder
sudo apt install -y semgrep
```
 
**macOS:**
 
```bash
brew install cppcheck
pipx install flawfinder
pipx install semgrep
```
 
**Verify installation:**
 
```bash
cppcheck --version    # → Cppcheck 2.20.0
flawfinder --version  # → Flawfinder version 2.0.19
semgrep --version     # → 1.159.0
```
 
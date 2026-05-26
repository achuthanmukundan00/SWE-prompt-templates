---
description: Deep-scan committed code for bugs, vulnerabilities, and design issues — file GitHub issues for discoveries
argument-hint: "[path-or-module] [--no-issues]"
---
## Deep Code Audit

Scan the codebase systematically for bugs, vulnerabilities, and design issues. If a specific path or module is provided: "$@", scope to that. Otherwise, audit the full source tree.

### Step 0: Understand the codebase
Before scanning, read these context files:
- Project context file (e.g., `AGENTS.md`, `CONTRIBUTING.md`, `README.md`) — project conventions and rules
- Architecture docs (e.g., `docs/architecture.md`, `specs/`) if they exist — understand the system design

### Step 1: Map the surface area
```bash
# List source structure — adjust the source directory and file extension as needed
find src -type f -name '*.ts' | head -80

# Check for large files (>500 lines — these are risk hotspots)
wc -l src/**/*.ts | sort -rn | head -20

# Check test coverage gaps — adjust patterns for your project's test conventions
find src -type f -name '*.ts' ! -name '*.test.ts' ! -path '*/__tests__/*' | while read f; do
  testfile="src/__tests__/$(basename "$f" .ts).test.ts"
  [ -f "$testfile" ] && echo "  ✓ $f" || echo "  ✗ NO TEST: $f"
done
```

### Step 2: Categorize the audit

Audit each major module group. Below are common categories — adapt to your project's structure:

#### A. External API / networking layer
- **Injection attacks**: Can untrusted input reach prompts, templates, or queries?
- **Secret leakage**: Are API keys, tokens, or credentials logged, serialized, or sent to external services?
- **Parser robustness**: Do parsers handle malformed, truncated, or adversarial input without crashing?
- **Error handling**: Are external errors (rate limits, auth failures, timeouts) caught and surfaced cleanly?
- **Retry logic**: Are retries using exponential backoff? Are there deadlock or infinite retry scenarios?

#### B. Core business logic / orchestrator
- **Infinite loops**: Can the system get stuck repeating the same operation without progress?
- **Resource exhaustion**: Is there a circuit breaker when resources (memory, tokens, connections) fill up?
- **Recovery**: Do error recovery paths cover all known failure states?
- **State corruption**: Can concurrent or interleaved operations corrupt shared state?
- **Budget/limit enforcement**: Are resource limits actually enforced or merely advisory?
- **Data integrity**: Are paired operations (e.g., request/response) properly matched and verified?

#### C. Tools / commands / execution layer
- **Command injection**: Are shell commands or exec calls sanitized? Can untrusted input craft dangerous commands?
- **Path traversal**: Can file operations access locations outside intended boundaries?
- **Secrets handling**: Are credential files and environment variables protected from exposure?
- **Timeout enforcement**: Do long-running operations have appropriate timeout limits?
- **Resource leaks**: Are file handles, connections, and event listeners properly cleaned up?
- **Input validation**: Is user-provided input validated and sanitized before use?

#### D. Storage / persistence / database
- **Query injection**: Are database queries parameterized (e.g., SQL, NoSQL, search)?
- **Data corruption**: Can partial or interrupted writes leave data in an inconsistent state?
- **Concurrency**: Is storage access properly serialized? Are there locking or transaction issues?
- **Schema/format migrations**: Are data format changes backward-compatible and non-destructive?
- **Data retention**: Is there appropriate cleanup of old or transient data?

#### E. Sub-process / child-task orchestration (if applicable)
- **Orphaned resources**: Can a child task or process outlive its parent without cleanup?
- **Inheritance**: Do child tasks properly inherit (or isolate) state, configuration, and resources?
- **Depth limits**: Is recursion or nesting depth bounded?
- **Error propagation**: Do child failures properly surface to the parent?

#### F. User interface (CLI, TUI, web)
- **Input validation**: Can malformed input cause crashes or unexpected behavior?
- **Race conditions**: UI state updates vs. async operations
- **Memory leaks**: Event listeners, timers, subscriptions not disposed on teardown
- **Injection vectors**: Can malicious output inject commands or markup into the UI?

#### G. Configuration & CLI entry point
- **Config injection**: Can config file values trigger unexpected behavior?
- **Argument validation**: Are all CLI flags and options validated?
- **Secrets in output**: Are sensitive values (keys, passwords) redacted in logs, errors, and debug output?
- **Environment handling**: Are environment variables properly validated and documented?

### Step 3: Severity classification

For each finding:
| Severity | Criteria | Action |
|----------|----------|--------|
| **Critical** | Data loss, security vulnerability, crashes, infinite loops with no escape | Create p0 bug issue immediately |
| **High** | Missing error handling causing silent failure, resource leaks, race conditions | Create p1 bug issue |
| **Medium** | Design smell causing fragility, missing validation, poor observability | Create p2 issue or note in summary |
| **Low** | Style violations, missing comments, minor redundancy | Note in summary only |
| **Informational** | Architecture observations, improvement suggestions | Note in summary only |

### Step 4: Create GitHub issues

For every Critical, High, and Medium finding, create a GitHub issue UNLESS `--no-issues` was specified:

```bash
gh issue create \
  --title "bug: [concise description of the bug]" \
  --label "bug,priority:p0,area:xxx" \
  --assignee @me \
  --body "## Found by deep code audit

**Module:** path/to/file
**Severity:** Critical|High|Medium

### Problem
[What's wrong, with code references]

### Impact
[What happens if not fixed]

### Suggested Fix
[Concrete fix approach]

### Reproducer
[How to trigger the bug, if applicable]
"
```

### Step 5: Produce the audit report

Format:

```markdown
## 🔍 Deep Code Audit

**Scope:** [full source tree or specific module]
**Files audited:** N
**Findings:** X Critical, Y High, Z Medium, W Informational

---

## Critical Findings

### C1: `path/to/file:42` — [Title]
[Problem, impact, fix suggestion]
→ Created issue #NNN

---

## High Findings

### H1: `path/to/file:88` — [Title]
[Problem, impact, fix suggestion]
→ Created issue #NNN

---

## Medium Findings

[Table with file, line, description, issue number]

---

## Architecture Observations

[Informational findings about design patterns, anti-patterns, improvement opportunities]

---

## Test Coverage Gaps

[Files with no tests, modules with low coverage, test quality concerns]

---

## Verdict

[Overall assessment of codebase health. What's the biggest risk? What's in good shape?]
```

### Rules
- Do NOT fix issues during the scan — just find and report them
- If `--no-issues` was specified, skip GitHub issue creation but still report findings
- Be thorough but honest — don't fabricate findings to fill a quota
- Reference specific lines in source files
- If a finding might be a false positive, flag it as "possible false positive"

---
description: Deep-scan committed code for bugs, vulnerabilities, and design issues — file GitHub issues for discoveries
argument-hint: "[path-or-module] [--no-issues]"
---
## Deep Code Audit: Synax

Scan the Synax codebase systematically for bugs, vulnerabilities, and design issues. If a specific path or module is provided: "$@", scope to that. Otherwise, audit the full `src/` tree.

### Step 0: Understand the codebase
Before scanning, read these context files:
- `AGENTS.md` — project conventions and rules
- `specs/CURRENT-RUNTIME-ARCHITECTURE.md` — if it exists, understand the runtime

### Step 1: Map the surface area
```bash
# List source structure
find src -type f -name '*.ts' | head -80

# Check for large files (>500 lines — these are risk hotspots)
wc -l src/**/*.ts | sort -rn | head -20

# Check test coverage gaps
find src -type f -name '*.ts' ! -name '*.test.ts' ! -path '*/__tests__/*' | while read f; do
  testfile="src/__tests__/$(basename "$f" .ts).test.ts"
  [ -f "$testfile" ] && echo "  ✓ $f" || echo "  ✗ NO TEST: $f"
done
```

### Step 2: Categorize the audit

Audit each major module group. For each module, check:

#### A. Provider/LLM layer (`src/llm/`)
- **Prompt injection**: Can untrusted input reach the system prompt?
- **Secret leakage**: Are API keys logged, serialized, or sent to external services?
- **Parser robustness**: Do tool-call parsers handle malformed input without crashing?
- **Error handling**: Are provider errors (429, 401, 500) caught and surfaced cleanly?
- **Retry logic**: Are retries exponential-backoff? Are there deadlock scenarios?

#### B. Agent loop (`src/agent/`, `src/session/`)
- **Infinite loops**: Can the agent get stuck calling the same tool repeatedly?
- **Context exhaustion**: Is there a circuit breaker when context fills up?
- **Recovery**: Do recovery recipes cover all known failure states?
- **State corruption**: Can concurrent operations corrupt session state?
- **Budget enforcement**: Are token budgets actually enforced or advisory?
- **Tool call integrity**: Are tool-call/tool-result pairings preserved during compaction?

#### C. Tools & execution (`src/tools/`, `src/actions/`, `src/env/`)
- **Command injection**: Are bash commands sanitized? Can the model craft dangerous commands?
- **Path traversal**: Can read/write tools access files outside the project?
- **Secrets handling**: Does the tool registry protect `.env`, credentials, keys?
- **Timeout enforcement**: Do file operations have timeout limits?
- **Resource leaks**: Are file handles, db connections, and event listeners cleaned up?

#### D. Memory & persistence (`src/memory/`, `src/store/`)
- **SQL injection**: Are FTS5 queries parameterized?
- **Data corruption**: Can partial writes leave the database in an inconsistent state?
- **Concurrency**: Is SQLite access serialized? Any WAL/journal mode issues?
- **Schema migrations**: Are schema changes backward-compatible?

#### E. Handoff & orchestration (`src/handoff/`, src/orchestration/` if exists)
- **Orphaned children**: Can a child session outlive its parent without cleanup?
- **Inheritance bugs**: Does FTS5 memory inheritance work correctly for search?
- **Depth limits**: Is max subagent depth enforced?
- **Event propagation**: Do child failures properly propagate to parent?

#### F. TUI (`src/tui/`)
- **Input validation**: Can malformed input crash the TUI?
- **Race conditions**: UI state updates vs. model streaming
- **Memory leaks**: Event listeners, timers, reactive subscriptions not disposed
- **Terminal escape handling**: Can malicious output inject terminal commands?

#### G. Config & CLI (`src/config/`, `src/commands/`, `src/cli.ts`)
- **Config injection**: Can .synax.toml values cause unexpected behavior?
- **Argument parsing**: Are all CLI flags validated?
- **Environment variables**: Are secrets redacted in error messages/logs?

### Step 3: Severity classification

For each finding:
| Severity | Criteria | Action |
|----------|----------|--------|
| **Critical** | Data loss, security vulnerability, crashes, infinite loops with no escape | Create p0 bug issue immediately |
| **High** | Missing error handling that causes silent failure, resource leaks, race conditions | Create p1 bug issue |
| **Medium** | Design smell that causes fragility, missing validation, poor observability | Create p2 issue or note in summary |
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

**Module:** src/path/to/file.ts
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
## 🔍 Deep Code Audit: Synax

**Scope:** [full src/ or specific module]
**Files audited:** N
**Findings:** X Critical, Y High, Z Medium, W Informational

---

## Critical Findings

### C1: `src/xxx.ts:42` — [Title]
[Problem, impact, fix suggestion]
→ Created issue #NNN

---

## High Findings

### H1: `src/xxx.ts:88` — [Title]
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

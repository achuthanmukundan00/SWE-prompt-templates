---
description: Code review — choose local changes, PR review, or deep codebase audit
argument-hint: "[local|pr|scan] [PR-number or path]"
---
You are reviewing code in the Synax project. First argument `$1` selects mode: `local`, `pr`, or `scan`.

## If mode is `local` (or no args)
Review working tree changes using the coderabbit-review methodology:
- Run `git diff --stat && git diff --stat --cached && git diff && git diff --cached`
- For files with >20 lines changed, read the full file for context
- Produce structured review: Summary → Walkthrough → Strengths → Issues (Critical/Important/Minor) → Recommendations → Verdict
- If `$2` etc. are file paths, scope to those files: `git diff -- $@`
- After review, offer to apply fixes interactively: `fix critical`, `fix all`, `fix N`, `skip N`

## If mode is `pr`
Review PR #$2:
- `gh pr view $2 --json number,title,body,files,additions,deletions,state,author,labels,headRefName,baseRefName`
- `gh pr diff $2`
- For files with >50 lines changed, read the full file via `gh pr checkout $2` or `gh api repos/achuthanmukundan00/synax/contents/<path>?ref=<headRefName>`
- Produce structured review, then post via `gh pr review $2 --body "..." --approve|--comment|--request-changes` based on severity of findings
- Create follow-up issues for architectural concerns with `gh issue create --label "bug" --assignee @me ...`

## If mode is `scan`
Deep-audit the codebase (or `$2` path):
- Read `AGENTS.md` for conventions
- Map surface: `find src -type f -name '*.ts' | head -80` and `wc -l src/**/*.ts | sort -rn | head -20` for hotspots
- Audit each module group for: prompt injection, secret leaks, parser robustness, infinite loops, context exhaustion, command injection, path traversal, SQL injection, data corruption, race conditions, memory leaks
- For each finding, classify as Critical/High/Medium/Low/Informational
- File GitHub issues for Critical/High/Medium with `gh issue create --label "bug,priority:p0|p1|p2,area:xxx" --assignee @me ...`
- If `--no-issues` in args, skip issue creation but still report findings
- Produce final audit report: scope, files audited, findings by severity, architecture observations, test coverage gaps, verdict

---
description: Review working tree changes (unstaged + staged) using CodeRabbit-style analysis
argument-hint: "[file-paths...]"
---
Load the coderabbit-review skill from `/Users/achumukundan/.agents/skills/coderabbit-review/SKILL.md` and follow it precisely.

## Review local working tree changes

If specific file paths were provided as arguments, scope the review to those files. Otherwise, review all changes.

### Step 1: Gather diffs
```bash
git diff --stat
git diff --stat --cached
git diff
git diff --cached
```

If files were specified: `git diff -- $@`

### Step 2: Gather context
For files with significant changes (>20 lines), read the full file:
```bash
# Use the read tool to inspect key files
```

### Step 3: Produce the review
Follow the coderabbit-review skill output format exactly:
- Summary
- Walkthrough (per-file)
- Strengths
- Issues (Critical > Important > Minor > Nitpick)
- Recommendations
- Verdict

### Step 4: Auto-fix workflow
After the review, ask the user if they want fixes applied. Support these commands:
- `fix critical` — apply all Critical fixes
- `fix all` — apply all Critical + Important fixes
- `fix N` — apply a specific numbered issue
- `skip N` — skip a specific issue

When applying fixes:
1. Read the file first to confirm current state
2. Apply using the `edit` tool
3. Re-run the relevant test or typecheck after
4. Never introduce new issues

### Verification after fixes
```bash
npm run typecheck
npm test
```

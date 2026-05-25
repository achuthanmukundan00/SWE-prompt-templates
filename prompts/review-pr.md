---
description: Review a GitHub PR diff using CodeRabbit-style analysis
argument-hint: "<PR-number>"
---
Load the coderabbit-review skill from `/Users/achumukundan/.agents/skills/coderabbit-review/SKILL.md` and follow it precisely. Adapt the skill's diff-gathering steps for PR review via gh CLI.

## Review PR #$1

### Step 1: Fetch PR details
```bash
gh pr view $1 --json number,title,body,files,additions,deletions,state,author,reviews,comments,labels,headRefName,baseRefName
```

### Step 2: Fetch the PR diff
```bash
gh pr diff $1
```

### Step 3: Fetch context files
For files with significant changes (>50 lines), read the full file from the PR branch:
```bash
# If the PR is from a branch on the same repo:
gh pr checkout $1

# Otherwise, fetch the diff and read key files from the branch:
gh api "repos/achuthanmukundan00/synax/contents/<path>?ref=<headRefName>"
```

### Step 4: Produce the review
Follow the coderabbit-review skill output format exactly. Pay extra attention to:

- **CI/CD impact**: Check if CI workflows, build scripts, or config files are changed
- **Dependency changes**: Any `package.json` changes — are deps needed? Versions correct?
- **Breaking changes**: Any API surface changes that could break consumers?
- **Test coverage**: Does the PR add tests for new behavior? Are existing tests still valid?
- **Spec alignment**: Does the PR match any referenced spec files? Check `specs/` for related specs.

### Step 5: Post the review as a PR review
After producing the review, post the key findings as a PR review:
```bash
gh pr review $1 --body "[summary and critical findings]" --approve|--comment|--request-changes
```

Use the appropriate review action:
- `--approve` if no Critical or Important issues found
- `--comment` if Minor issues only
- `--request-changes` if Critical or Important issues exist

### Step 6: Create follow-up issues
For any issues that are too large for the PR scope or require architectural discussion:
```bash
gh issue create --title "..." --body "..." --label "bug" --assignee @me
```
Link back to the PR in the issue body.

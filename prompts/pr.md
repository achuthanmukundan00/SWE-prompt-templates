---
description: Create a well-formed pull request from current worktree changes
argument-hint: "[base-branch]"
---
You are working on the Synax project in a git worktree. Create a pull request for the current changes.

## Create PR workflow

### Step 1: Verify changes are ready
```bash
# Check what's changed
git diff --stat origin/main

# Run full verification
npm run format
npm run typecheck
npm test
npm run build
npm run docs:build
```

If any verification fails, fix before proceeding.

### Step 2: Identify related issues
Look at branch name and commit messages. If branch is `issue-87` or similar, use that issue number. Check commit messages for "Fixes #N" or "Closes #N" references.

```bash
git log origin/main..HEAD --oneline
```

### Step 3: Create the PR
Build the PR body as a temp file to avoid shell escaping issues with multi-line text:

```bash
cat > /tmp/pr-body.md << 'PRBODY'
## Description
[What changed and why]

## Related Issues
[Link to issues — check git log for Fixes/Closes references]

## Verification
- [x] npm run format
- [x] npm run typecheck
- [x] npm test
- [x] npm run build
- [x] npm run docs:build

## Breaking Changes?
- [ ] Yes
- [x] No

## Checklist
- [ ] Tests pass
- [ ] No unrelated changes
- [ ] All spec references respected
PRBODY

BASE=${1:-main}
gh pr create --base "$BASE" --title "[concise description]" --body-file /tmp/pr-body.md
```

### Step 4: Self-review
Before pushing, review the diff yourself (run `gh pr diff` after creating the PR, or `git diff origin/main` before). Check for:
- Unrelated changes that snuck in
- Debug/log statements left behind
- Commented-out code
- Missing error handling
- Files that shouldn't be committed (.synax/, .env, etc.)

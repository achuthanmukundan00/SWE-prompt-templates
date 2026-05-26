---
description: Pick up a GitHub issue, create a git worktree, and start working on it
argument-hint: "<issue-number> [scope]"
---
Before doing anything else, load the project context from the project's context file (e.g., `AGENTS.md`, `README.md`, `specs/` directory if relevant).

## Pick up issue #$1

Execute this workflow step by step:

### Step 1: Fetch issue details
```bash
gh issue view $1 --json number,title,body,labels,assignees,comments,milestone
```

Read and understand:
- What is this issue asking for?
- What labels/milestone is it in?
- Are there dependencies or references to other issues?
- Is there a spec file referenced?

### Step 2: Create an isolated git worktree
```bash
# Create worktree directory if needed
mkdir -p ../.worktrees

# Name worktree by issue number
git worktree add ../.worktrees/issue-$1 main

# Switch to it
cd ../.worktrees/issue-$1
```

If the worktree already exists, just cd into it and do `git checkout main && git pull origin main`.

### Step 3: Set up the environment
```bash
npm install
npm run build
```

### Step 4: Understand the codebase impact
- Read the relevant source files the issue touches
- Read any spec files referenced in the issue body
- Read nearby tests to understand existing behavior
- Map out what files need to change

### Step 5: Plan the implementation
- Break the work into small, verifiable steps
- Each step should be a commit
- No step should touch files outside the issue's scope
- Write the plan as a comment on the issue using `gh issue comment $1 -b "..."`

### Step 6: Execute
- Work through the plan step by step
- Run your project's verification commands (typecheck, lint, test, etc.) after each step
- Never make unrelated cleanup changes
- Never refactor architecture unless the issue explicitly requests it

### Step 7: Verify and create PR
Run your project's full verification suite (format, lint, typecheck, test, build, etc.). Then create a PR using `gh pr create` with a descriptive title referencing the issue number.

### Step 8: Cleanup
When done and PR is merged:
```bash
cd /path/to/main/repo
git worktree remove ../.worktrees/issue-$1
```

## Scope (if provided): $@

If scope arguments were provided (e.g., "only docs" or "backend only"), constrain the implementation accordingly.

## Red flags
- Do NOT work on main branch directly
- Do NOT skip verification steps
- Do NOT make changes to files outside the issue scope
- Do NOT rebase or force-push
- Do NOT close the issue — the PR will auto-close it on merge

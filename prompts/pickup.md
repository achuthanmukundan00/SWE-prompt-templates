---
description: Find open issues, group related ones, and start working in an isolated worktree
argument-hint: "[milestone-filter] [label-filter]"
---
Before doing anything else, load the project context from the project's context file (e.g., `AGENTS.md`, `README.md`, `CONTRIBUTING.md`).

## Find and pick up work

Execute this workflow step by step. Use the filters provided: milestone="$1", labels="$2 $3".

### Step 1: Survey open issues
```bash
gh issue list --state open --limit 200 --json number,title,labels,milestone,assignees
```

### Step 2: Identify related clusters

Group issues by these criteria (in priority order):

1. **Same file(s) touched** — issues that modify the same source files. These should be done together to avoid merge conflicts. Check issue bodies for file references.
2. **Same spec** — issues referencing the same spec (e.g., "spec 021 phase 2" and "spec 021 phase 3"). These form a dependency chain.
3. **Same milestone** — issues in the same milestone are in the same deliverable.
4. **Same area** — issues with the same `area:xxx` label (e.g., `area:agent-loop`, `area:tools`, `area:session`).

### Step 3: Check for blockers

For each cluster, determine if any issue blocks others:
- Some issues explicitly list dependencies in their body ("Depends on: #X, #Y")
- Some issues are types/API work that other issues need
- p0 issues typically need to be done before p1/p2 in the same cluster

### Step 4: Recommend clusters

Present the user with 3-5 workable clusters, each showing:
- **Cluster name** (e.g., "Orchestration Types + Fork API")
- **Issues**: list with numbers and titles
- **Files touched**: key source files (to show merge-conflict risk)
- **Why together**: dependency chain, shared files, or milestone affinity
- **Suggested worktree name**: e.g., `orchestration-phase1`

Format as a compact table.

### Step 5: User selects cluster

Ask: "Which cluster should I pick up?" After the user selects:

### Step 6: Create worktree and start
```bash
mkdir -p ../.worktrees
git worktree add ../.worktrees/<cluster-name> main
cd ../.worktrees/<cluster-name>
npm install
npm run build
```

### Step 7: Kick off work

For each issue in the cluster, work through them in dependency order:
1. Fetch issue details via `gh issue view`
2. Read relevant spec files and source code
3. Plan the implementation
4. Implement with verification between each issue
5. Create a PR per issue or per cluster (if they're tightly coupled)

Start with the first (unblocked) issue in the cluster.

## Rules
- Do NOT work on main branch directly
- Always use a worktree under `../.worktrees/`
- Run your project's verification commands after every change (typecheck, lint, test, etc.)
- If two issues touch the same file, implement them in sequence, not parallel branches
- Prefer small, focused PRs over monolithic ones
- If blocked, report clearly and move to the next issue

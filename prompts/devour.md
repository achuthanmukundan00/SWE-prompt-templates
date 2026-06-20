---
description: Deep-dive an external git repo for lessons, then produce a detailed plan to improve the source repo
argument-hint: "<git-repo-url> [focus-area]"
---

Before doing anything else, load the project context from the source repo's context file (e.g., `AGENTS.md`, `README.md`, `CONTRIBUTING.md`, `specs/` directory). Then inventory all available skills plugged into the agent — you'll use them to enrich the analysis and plan.

## Devour: $1

Your mission: **devour** the external repo at `$1` and extract every actionable lesson that can improve **this** source repo. You are the bridge between a reference implementation and your own codebase.

Execute this workflow in four phases:

---

## Phase 1: Digest the Source Repo

Deep-dive **this** repo to build a thorough understanding before you touch the external repo. You need a crisp picture of what you have before you can judge what's missing.

### 1a. Map the landscape

```bash
# Understand the project shape
find . -maxdepth 1 -type f \( -name '*.md' -o -name '*.toml' -o -name '*.json' -o -name '*.yaml' -o -name '*.yml' \) | sort
find src -type f -name '*.ts' | head -80
```

### 1b. Understand the architecture

Read the key architectural files: `AGENTS.md`, `README.md`, any docs in `docs/architecture/`, any specs in `specs/`. Understand:
- What problem does this project solve?
- What are its core abstractions?
- What are the hard constraints (language, runtime, hosting, dependencies)?
- Where are the known pain points (check `specs/LEARNINGS.md`, `specs/PROGRESS.md`, TODO comments, open issues)?

### 1c. Understand the conventions

Read `AGENTS.md` and `CONTRIBUTING.md` thoroughly. Note:
- Testing conventions (framework, patterns, coverage expectations)
- Code style and linting rules
- Commit conventions and PR expectations
- Dependency policies (what's allowed, what's discouraged)
- File size and module boundaries
- Any "hard rules" or red lines

### 1d. Identify open challenges

```bash
# Survey open issues if the project uses GitHub
gh issue list --state open --limit 50 --json number,title,labels 2>/dev/null || echo "Not a GitHub project or gh CLI not available"

# Check for known pain points in specs
find specs -type f -name '*.md' 2>/dev/null | head -20
```

### 1e. Summarize the source repo

Produce a compact source repo dossier:
- **Project identity**: name, purpose, primary audience
- **Tech stack**: language, runtime, key dependencies
- **Architecture**: core modules, data flow, key abstractions
- **Conventions**: style, testing, commit norms
- **Pain points**: known issues, tech debt, missing features
- **Constraints**: hard rules that cannot be violated (from AGENTS.md or similar)

---

## Phase 2: Devour the External Repo

Now turn to the external repo at `$1`. Clone it (if not already present) and dissect it systematically.

### 2a. Clone and orient

```bash
# Extract the repo name from the URL for a local directory name
REPO_NAME=$(basename "$1" .git)
CLONE_DIR="/tmp/devour-$REPO_NAME-$$"

# Clone if not already present
if [ ! -d "$CLONE_DIR" ]; then
  git clone --depth 1 "$1" "$CLONE_DIR"
fi

cd "$CLONE_DIR"
```

If the repo is large, use `--depth 1` for a shallow clone. If you need full history for git archaeology, clone fully.

### 2b. Map the external landscape

```bash
# Understand the external project shape
find . -maxdepth 1 -type f \( -name '*.md' -o -name '*.toml' -o -name '*.json' -o -name '*.yaml' -o -name '*.yml' \) | sort
# Discover source tree — adapt extension based on the project language
find . -maxdepth 3 -type f \( -name '*.ts' -o -name '*.js' -o -name '*.py' -o -name '*.rs' -o -name '*.go' -o -name '*.rb' \) ! -path '*/node_modules/*' ! -path '*/.git/*' ! -path '*/dist/*' ! -path '*/build/*' ! -path '*/target/*' | head -100
```

### 2c. Read the external project context

Read the external repo's equivalent of `AGENTS.md`, `README.md`, `CONTRIBUTING.md`, architecture docs, and spec files. Understand:
- How does the external project solve the same or adjacent problems?
- What are its core abstractions? How do they map (or not map) to the source repo's abstractions?
- What conventions does it follow?
- What does it do better (or differently) than the source repo?

### 2d. Audit the external repo

Conduct a structured comparison across these dimensions. For each, ask: "What is the external repo doing that this source repo could learn from?"

#### Architecture & Design
- **Module boundaries**: How are concerns separated? Is the source repo too coupled? Too fragmented?
- **Abstractions**: What abstractions does the external repo have that the source repo lacks? Are they clean? Over-engineered?
- **Data flow**: How does data move through the system? Is the source repo's flow clearer or more tangled?
- **Error handling**: How are errors propagated, typed, and recovered? Compare to source repo.
- **Configuration**: How are settings, profiles, and environment handled? Is there a better pattern?

#### Developer Experience
- **CLI/API design**: How are commands/subcommands structured? What CLI conventions are used?
- **Documentation**: How is the project documented? Inline docs? Architecture docs? Getting-started guides?
- **Onboarding**: How quickly could a new developer contribute? Compare to source repo.
- **Tooling**: What dev tooling is used (linting, formatting, type checking, testing, CI/CD)? Is the source repo missing any?

#### Testing & Quality
- **Test organization**: How are tests structured? Beside source? Separate tree? Fixture patterns?
- **Test coverage strategy**: What's tested? Unit? Integration? E2E? Smoke tests?
- **Quality gates**: What runs in CI? Pre-commit hooks? Are there gaps in the source repo?

#### Performance & Robustness
- **Resource management**: How are memory, connections, file handles managed?
- **Concurrency**: How are async operations structured? Are there patterns the source repo should adopt?
- **Recovery**: How does the external repo handle failures? Retry? Circuit-breakers? Graceful degradation?
- **Limits and budgets**: Are there explicit resource budgets? Throttling? Compare to source repo.

#### Code Patterns & Idioms
- **Language-specific patterns**: What idioms does the external repo use that the source repo could adopt?
- **Naming conventions**: Are names clearer, more consistent?
- **File and module conventions**: What's the module/file size discipline? Better or worse?
- **Type usage**: Is the type system used more effectively? Discriminated unions? Generics? Branded types?

### 2e. Extract concrete artifacts

Look for specific, copyable patterns. Flag these explicitly — they're the most actionable takeaways:

- **Configuration file structures** (`.toml`, `.json`, `.yaml` shapes)
- **Directory layouts** (e.g., `src/commands/`, `src/lib/`, `src/types/`)
- **Build system patterns** (scripts, task runners, bundler config)
- **Test helpers and fixtures**
- **Documentation templates** (README structure, API doc conventions)
- **CI/CD pipeline definitions**
- **Type definitions and interfaces** that solve the same problems

---

## Phase 3: Synthesize Lessons (use sub-agents if available)

Now the critical synthesis phase. You've studied both repos. Extract the lessons.

### 3a. Categorize findings

Sort every observation into one of these buckets:

| Category | Definition | Priority |
|----------|------------|----------|
| **Gap** | The external repo has something the source repo completely lacks | High |
| **Pattern** | The external repo does something the source repo also does, but in a meaningfully better way | Medium |
| **Anti-pattern** | The source repo has a pattern the external repo wisely avoids | High |
| **Refinement** | The external repo has a small improvement over the source repo's approach | Low |
| **Confirmation** | Both repos do the same thing the same way — validates the source repo's approach | None |

### 3b. Use available skills to enrich analysis

Inventory the skills available to you (listed in the system prompt). For each relevant skill, apply it to deepen the analysis:

- **coderabbit-review**: If the external repo is a codebase you can diff against its earlier versions, use this skill to do a structured review of specific files or modules that are especially relevant.
- **Any security-audit skills**: Apply to both repos to find security patterns worth adopting or avoiding.
- **Any documentation skills**: Audit doc quality and structure.
- **Any testing skills**: Compare test strategies.
- **Any architecture-analysis skills**: Apply to compare architectural decisions.

If sub-agents are available, dispatch them in parallel:
```bash
# Conceptual — adapt to your agent's sub-agent mechanism
# Sub-agent 1: Deep-dive the external repo's testing patterns
# Sub-agent 2: Deep-dive the external repo's error handling patterns
# Sub-agent 3: Deep-dive the external repo's CLI/API design
# Sub-agent 4: Deep-dive the external repo's documentation approach
```

### 3c. Filter for applicability

Not every lesson transfers. For each finding, ask:
1. **Is it compatible with the source repo's hard constraints?** (e.g., language, runtime, dependency policy, architecture rules from AGENTS.md)
2. **Is the benefit worth the disruption?** A small improvement that requires a big refactor is rarely worth it.
3. **Can it be adopted incrementally?** Prefer lessons that can be applied in small, verifiable steps.
4. **Does it solve a real pain point?** If the source repo doesn't have the problem this lesson solves, deprioritize it.

Discard findings that fail these filters. Note them briefly in an appendix if they're interesting but not actionable.

---

## Phase 4: Produce the Improvement Plan

Present a detailed, prioritized plan. This is the deliverable.

### 4a. Plan structure

Format the plan as follows:

```markdown
## 🧠 Devour: Lessons from `[external-repo-name]`

**Source repo:** `[source-repo-name]`
**External repo:** `[url or name]`
**Date:** [today]
**Focus area:** ${2:-full codebase}

---

## 📋 Executive Summary

[3–5 sentences. What the external repo does, what it does better, and the top 1–3 highest-impact lessons for the source repo.]

---

## 🔍 Source Repo Dossier

[Compact summary from Phase 1e]

---

## 🎯 High-Priority Improvements

[Only Gap and Anti-pattern findings that pass the applicability filter. Ordered by impact.]

### 1. [Title] — Impact: [High / Critical]

**What the external repo does:**
[Clear description with file:line references from the external repo]

**What the source repo currently does:**
[Clear description with file:line references from the source repo]

**Why it matters:**
[What problem this solves or what capability it unlocks]

**Adoption plan:**
1. [Step — small, verifiable, reversible]
2. [Step]
3. [Step]

**Risks:** [What could go wrong? Mitigations?]

**Estimated effort:** [Small / Medium / Large]

---

## 🔧 Medium-Priority Improvements

[Pattern findings that pass the applicability filter.]

### N. [Title] — Impact: Medium

[...same structure as above...]

---

## 💅 Low-Priority Refinements

[Refinement findings.]

### N. [Title] — Impact: Low

[...same structure, but briefer...]

---

## ✅ Validations

[Confirmation findings — things the source repo already does well that the external repo also does. Boosts confidence in current design.]

- **[Pattern]**: Both repos [do X the same way]. This validates the source repo's approach.

---

## 📎 Appendix: Deferred Findings

[Interesting but not currently actionable. These are worth revisiting if constraints change.]

- **[Finding]**: [Brief description and why deferred]

---

## 🧰 Skills Used

[List the skills that contributed to this analysis and what each uncovered]

---

## 🏁 Next Steps

[Concrete actions the user can take immediately]

1. Review this plan and select which improvements to pursue
2. [Suggested starting point — the highest-impact, lowest-risk change]
3. [Suggested second step]
4. Create tracking issues for each improvement: `gh issue create --title "..." --label "enhancement,area:xxx" --body "..." --assignee @me`

To begin executing, say: **"Start with #1"** and I'll begin the first improvement step by step.
```

### 4b. Plan quality rules

- **Every high-priority item MUST include specific file:line references** to both the external repo and the source repo
- **Every adoption plan MUST be broken into small, verifiable steps** — no "rewrite the module" hand-waves
- **Every item MUST pass the applicability filter** — if you're not confident it applies, move it to Deferred Findings
- **Prefer depth over breadth** — 3–5 high-quality high-priority items beat 20 shallow ones
- **Be honest about effort** — don't call a 2-week refactor "Small"

### 4c. If the external repo has nothing to teach

If after thorough analysis the external repo is genuinely not better than the source repo in any meaningful way, say so honestly. This is a valid and valuable result. Report:
- What you analyzed
- Why there are no actionable lessons
- What the source repo does better (confirmation findings)

Do NOT fabricate findings to fill a quota.

---

## Red Flags

- Do NOT blindly copy patterns without the applicability filter — the source repo's constraints are real
- Do NOT recommend changes that violate the source repo's hard rules (from AGENTS.md or equivalent)
- Do NOT skip the source repo deep-dive — you need to understand what you have before judging what to improve
- Do NOT recommend a full rewrite — prefer incremental, reversible steps
- Do NOT prioritize cosmetic changes over functional improvements
- Do NOT clone the external repo into the source repo's directory
- Do NOT push any changes — this is a plan, not an execution

## If focus area provided: $2 $3 $4 $5 $6 $7 $8 $9

If additional arguments specify a focus area (e.g., "testing", "error handling", "CLI design"), scope the deep-dive and plan to that area. You still read the full project context, but prioritize the specified dimension in your analysis.

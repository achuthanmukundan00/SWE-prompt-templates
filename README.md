# swe-prompt-templates

Custom pi prompt templates for software engineering workflows.

## Templates

| Command | Description |
|---------|-------------|
| `/issue` | Pick up a GitHub issue, create a git worktree, and start working |
| `/pickup` | Find open issues, group related ones, start in isolated worktree |
| `/pr` | Create a well-formed pull request from current worktree changes |
| `/review` | Code review dispatcher — local changes, PR, or deep audit |
| `/review-scan` | Deep-scan committed code for bugs, vulnerabilities, design issues |

## Install

```bash
pi install git:github.com/achuthanmukundan00/swe-prompt-templates
```

## How I like to use these

Prompt templates like these are really useful when you have well-scoped work, and lots of it ahead of you for a codebase with a fair number of problems to solve within it. 
I like collaborating with an LLM/agent on a plan to parallelize lots of issues I've already created. The agent and I will scope the tasks, and come up with a plan, say:
```
Agent 1 will complete issues #31, #39 and #42
Agent 2 will complete issues #68, wait on #39 to complete from agent 1 then complete issues #81 and #22
Agent 3 will complete issues #32, #33, #34
Agent 4 will complete issues #49, #82, #83, #84, #85 and #87
Agent 5 will wait for all other agents to complete work on their worktrees then merge all the work into a single PR, or yolo to main. 
```

If using a coding agent like `pi`, without built in subagents, using templates makes this very easy. 
You can spin up pi in 10 different terminal windows and run `/issue <number>` in each one, or have Pi self-spawn instances with tmux and prompt them itself, if you give it the plan you came up with. 

Happy vibe co- *ahem*** *I mean*... Agentic Engineering!

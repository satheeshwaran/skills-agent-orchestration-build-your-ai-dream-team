# Agent Team for Mona's Project Pulse Dashboard

Four custom agents in `.github/agents/` work together. You talk to the **Orchestrator**, which delegates to the specialists.

| Agent | Role | Model | Tools |
|---|---|---|---|
| Orchestrator | Breaks requests into tasks, delegates, verifies the integrated result. Does not implement. | Claude Opus 5.5 | read, agent, memory |
| Planner | Researches the repo and docs, then returns a plan with steps, file assignments, dependencies, parallel/sequential work, edge cases, validation and open questions. Writes no code. | Claude Opus 5.5 | read, search, web, memory, todo |
| Coder | Implements logic and fixes bugs within its assigned files. Also creates runnable-app support such as `.vscode/launch.json` (strict JSON, `cwd` = `${workspaceFolder}/app`, opens `index.html`). | Claude Opus 5.5 | read, edit, search, execute, web, memory, todo |
| Designer | Handles UX, accessibility, hierarchy and visual design. Delivers a polished dashboard with project cards, status badges, priority treatment, responsive layout, and `.dashboard` / `.project-card` CSS hooks. | Claude Opus 5.5 | read, edit, search, web, memory, todo |

## Workflow

1. The Orchestrator asks the Planner for a plan.
2. The Orchestrator splits the plan into phases with explicit file scopes.
3. Tasks with no overlapping files or data dependencies run in parallel. Everything else runs sequentially.
4. The Orchestrator checks that the result hangs together and reports back.

## Shared rules

- Each specialist stays within the files the Orchestrator assigns.
- No agent stages, commits, or pushes. You control git through Copilot CLI prompts.

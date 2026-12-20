# Project Pulse Agent Team

The custom agents in `.github/agents/` will build Mona's Project Pulse dashboard.

| Agent | Model | Responsibility | Agent file |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Breaks down the request, delegates to specialists with explicit file scopes, sequences or parallelizes work, verifies the integrated result, and reports. Does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repo and docs, then returns an ordered plan with file assignments, dependencies, parallel/sequential work, edge cases, and validation. Writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Implements logic and fixes bugs within its assigned files, and creates runnable-app support such as `.vscode/launch.json` (cwd `${workspaceFolder}/app`, opening `index.html`). | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Handles UI/UX, accessibility, and visual design: polished dashboard styling with project cards, status badges, priority treatment, and responsive layout (`.dashboard`, `.project-card`). | `.github/agents/designer.agent.md` |

## How the team works together

1. The **Orchestrator** receives the Project Pulse request.
1. The **Planner** researches and returns a phased plan with file ownership.
1. The Orchestrator turns the plan into phases, giving each specialist an explicit file scope.
1. The **Coder** and **Designer** work in parallel only when their file scopes don't overlap; otherwise they run sequentially.
1. The Orchestrator verifies the integrated dashboard and reports the outcome.

All agents leave staging, committing, and pushing to the learner via Copilot CLI prompts.

# Project Pulse Final Handoff

## Summary

Mona's Project Pulse dashboard is a static frontend that shows each project as a card with its owner, status, recent activity and priority. It was built by the custom agent team defined in `.github/agents/` and documented in `docs/agent-team.md`, following `docs/project-pulse-plan.md`.

## Agent team

| Agent | Contribution |
| --- | --- |
| Orchestrator | Coordinates the phases and file scopes. Writes no code. |
| Planner | Produced `docs/project-pulse-plan.md`: file assignments, dependencies, parallel work decisions and validation expectations. |
| Designer | Wrote `app/styles.css`: responsive layout, cards, status badges, priority styling and accessibility details. |
| Coder | Wrote `app/index.html`, `app/project-data.json` and `.vscode/launch.json`. |

The Designer and Coder worked in parallel because their file scopes did not overlap. A shared class-name and data contract from the plan kept their files in sync.

## Deliverables

| File | Purpose |
| --- | --- |
| `app/index.html` | Page markup with the title "Project Pulse". Inline script fetches `project-data.json` and renders one `.project-card` per project, showing status, recentActivity and priority. |
| `app/styles.css` | Polished styling with `.dashboard`, `.project-card`, `border-radius`, `box-shadow` and a responsive grid. |
| `app/project-data.json` | Top-level `projects` array of six projects, each with name, owner, status, recentActivity and priority. |
| `.vscode/launch.json` | Launch configuration "Run Project Pulse Dashboard". |

## How to run

1. Open Run and Debug in VS Code.
1. Select **Run Project Pulse Dashboard** from `.vscode/launch.json` and start it.
1. It runs `python3 -m http.server 5500` from the `app/` directory and opens `http://localhost:5500/index.html`.

If no browser opens, open that URL manually (for example from the Ports panel). Opening `app/index.html` directly from disk will not work because the browser blocks `fetch` on `file://`; the page shows a message explaining this.

## Validation results

Checked on this repository:

- `app/project-data.json` and `.vscode/launch.json` are valid strict JSON.
- All six projects have name, owner, status, recentActivity and priority. Every status (On Track, At Risk, Blocked, Completed) and priority (High, Medium, Low) is used.
- `app/index.html` has the exact title "Project Pulse" and references `styles.css` and `project-data.json`.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow` and media queries.
- With a server started from `app/` on port 5500, `/index.html`, `/styles.css` and `/project-data.json` all returned HTTP 200. The server was stopped afterwards.

Not verified:

- Rendering in a real browser, including the 320–375px layout and error messages.
- Colour contrast ratios.
- Whether `serverReadyAction` actually opens the browser with the `node-terminal` launch type.

## Risks and follow-ups

- Port 5500 is also Live Server's default and may clash with it.
- `python3` must be installed.
- The sample data is fictional.
- The Designer suggested a `<li>` card layout with header and meta rows; a visual pass in a browser should confirm the markup and styles line up.

## Handoff notes

- The learner controls all git operations; the agents never stage, commit or push.
- To change the dashboard, edit the data in `app/project-data.json`, the markup and script in `app/index.html`, or the styling in `app/styles.css`.

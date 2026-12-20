# Project Pulse Dashboard: Implementation Plan

## Summary

Project Pulse is a small static dashboard for Mona's team. It shows each project's name, owner, status, recent activity and priority as cards. The first view should look like a finished dashboard, not a plain HTML page. It runs from a VS Code launch configuration called **Run Project Pulse Dashboard**, which starts a local HTTP server in `app/` and opens `index.html`.

**Repo findings:**
- `app/` and `.vscode/launch.json` do not exist yet. `.vscode/tasks.json` exists and must not be changed.
- The step 3 check workflow (`.github/workflows/3-step.yml`) does plain text matches, so the JavaScript should live **inside `app/index.html`** (no separate `app.js`).
- The Orchestrator has no `edit` or `execute` tool, and the Planner has no `edit` tool, so file writes and shell checks are delegated (see open questions).

| Agent | Role in Project Pulse |
| --- | --- |
| Orchestrator | Splits the work into phases, gives each agent a file scope, checks the combined result. Writes nothing itself. |
| Planner | Writes this plan. Writes no code. |
| Designer | Owns `app/styles.css`: layout, hierarchy, status badges, priority styling, responsive layout, accessibility. |
| Coder | Owns `app/index.html`, `app/project-data.json` and `.vscode/launch.json`: markup, rendering JavaScript, sample data, launch config. |

## Shared contract (agree before Phase 1)

The Orchestrator includes this in **both** the Designer and Coder briefs so they can work in parallel.

### Data contract: `app/project-data.json`
- Top-level object with one key, `projects`, an array.
- Each project has five string fields:

| Field | Allowed values |
| --- | --- |
| `name` | Project name |
| `owner` | Person who owns the project |
| `status` | `On Track`, `At Risk`, `Blocked`, `Completed` |
| `recentActivity` | Short text starting with an absolute date, e.g. "2026-12-18 — Merged accessibility fixes" |
| `priority` | `High`, `Medium`, `Low` |

- Optional: `summary`, a short contributor-friendly note.

### Markup and class contract (Coder writes, Designer styles)

| Element | Hook |
| --- | --- |
| Page wrapper (`<main>`) | `.dashboard` |
| Header with `<h1>Project Pulse</h1>` | `.dashboard-header` |
| Optional subtitle / status counts | `.dashboard-subtitle`, `.dashboard-summary` |
| Grid holding the cards (list element) | `.project-grid` |
| One card per project | `.project-card` |
| Inside a card | `.project-card__header`, `__title`, `__owner`, `__activity`, `__summary`, `__meta` |
| Status badge | `.status-badge` + `--on-track`, `--at-risk`, `--blocked`, `--completed`, `--unknown` |
| Priority label | `.priority-tag` + `--high`, `--medium`, `--low`, `--unknown` |
| Card attributes | `data-status` and `data-priority` with lowercase slugs |
| Loading / error / empty messages | `.dashboard-message`, `.dashboard-message--error`, in an `aria-live="polite"` region |

**Slug rule:** lowercase, trim, spaces to hyphens. Values outside the allowed list become `unknown`.

## Ordered implementation steps

### Step 0: Save this plan
- **File:** `docs/project-pulse-plan.md` — owner: Coder (or any agent with `edit`).

### Step 1: Sample data (Coder)
- **File:** `app/project-data.json`
- Strict JSON, 5–6 projects covering every status and priority value, including one with long text to test wrapping.
- **Depends on:** shared contract.

### Step 2: Markup and rendering (Coder)
- **File:** `app/index.html`, with all JavaScript in an inline `<script>`.
- Must contain: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
- `<html lang="en">`, charset and viewport meta tags, `<title>Project Pulse</title>`, `<link rel="stylesheet" href="styles.css">`.
- Structure: `<main class="dashboard">`, header, optional summary, `aria-live` message area, `<ul class="project-grid">`.
- Rendering: `fetch` the JSON (relative path), check `response.ok` and that `projects` is an array, build cards with DOM methods and `textContent` (never `innerHTML` with data). Show visible labels "Status", "Priority", "Owner", "Recent activity".
- **Depends on:** shared contract (not Step 1 output).

### Step 3: Visual design (Designer)
- **File:** `app/styles.css`
- CSS custom properties on `:root`, system font stack, generous spacing.
- `.dashboard`: centred, max width, padding.
- `.project-grid`: CSS Grid with `repeat(auto-fill, minmax(~280px, 1fr))`.
- `.project-card`: `border-radius`, `box-shadow`, contrasting surface, clear title → owner → activity order; hover/focus lift disabled under `prefers-reduced-motion`.
- Status badges: pill shapes, distinct colours, text contrast ≥ 4.5:1, never colour alone.
- Priority: `High` stands out (stronger tag, accent border via `data-priority="high"`); `Medium` and `Low` quieter.
- `--unknown` variants in neutral grey; styles for loading, error and empty messages.
- Accessibility: visible `:focus-visible`, `overflow-wrap: anywhere`, no fixed card heights.
- Must contain: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- **Depends on:** shared contract only.

### Step 4: Launch configuration (Coder)
- **File:** `.vscode/launch.json` — strict JSON, no comments or trailing commas.

| Setting | Value |
| --- | --- |
| `version` | `"0.2.0"` |
| `name` | `"Run Project Pulse Dashboard"` |
| `type` / `request` | `"node-terminal"` / `"launch"` |
| `command` | `"python3 -m http.server 5500"` |
| `cwd` | `"${workspaceFolder}/app"` |
| `serverReadyAction.pattern` | `port ([0-9]+)` |
| `serverReadyAction.uriFormat` | `"http://localhost:%s/index.html"` |
| `serverReadyAction.action` | `"openExternally"` |

- Do not modify `.vscode/tasks.json`.
- **Depends on:** nothing to be valid; needs `app/index.html` for end-to-end testing.

### Step 5: Integration review (sequential)
1. **Designer (read-only):** reviews `index.html` and `styles.css` and recommends markup changes (headings, landmarks, labels, list semantics). Does not edit `index.html`.
2. **Coder:** applies those changes in `app/index.html` only.
3. **Designer:** makes final CSS adjustments in `app/styles.css` only.
- **Depends on:** Steps 1–4.

### Step 6: Validation
- The Coder runs the checks below and reports; the Orchestrator summarises passes, failures and risks.
- **Depends on:** Step 5.

## File assignments

| File | Owner | Action | Phase |
| --- | --- | --- | --- |
| `docs/project-pulse-plan.md` | Coder | Create | 0 |
| `app/project-data.json` | **Coder** | Create | 1 |
| `app/index.html` | **Coder** | Create, then modify | 1, 2 |
| `.vscode/launch.json` | **Coder** | Create | 1 |
| `app/styles.css` | **Designer** | Create, then modify | 1, 2 |
| `.vscode/tasks.json`, `.github/**`, `scripts/**`, `README.md` | nobody | Do not touch | — |

Each file has one owner per phase. The Designer gives HTML feedback as recommendations and never edits `index.html`; the Coder never edits `styles.css`.

## Dependencies

```
Shared contract (in Orchestrator briefs)
├── Step 1  app/project-data.json   (Coder)
├── Step 2  app/index.html          (Coder)     needs contract, not Step 1 output
├── Step 3  app/styles.css          (Designer)  needs contract, not Step 2 output
└── Step 4  .vscode/launch.json     (Coder)     independent; needs index.html to test end to end
        ↓
Step 5  Integration review  (Designer review → Coder HTML fixes → Designer CSS fixes)
        ↓
Step 6  Validation
```

- **Data:** `index.html` reads `project-data.json` at runtime; the contract fixes the shape.
- **Styling:** `styles.css` targets classes produced by `index.html`; the contract fixes the names.
- **Runtime:** the launch config serves `app/`, so it is only tested end to end once `app/index.html` exists.

## Parallel work decisions

**Parallel (Phase 1):**
- **Designer** → `app/styles.css`
- **Coder** → `app/project-data.json`, `app/index.html`, `.vscode/launch.json`
- File scopes don't overlap, and cross-file dependencies are fixed by the shared contract.

**Sequential:**
- Phase 0 (save the plan) before Phase 1.
- Phase 2 integration after Phase 1 (needs both finished files); inside it: Designer review → Coder edits → Designer edits.
- Phase 3 validation last.

**Fallback:** if the contract can't be put in both briefs, run the Coder on `index.html` first, then the Designer on `styles.css`.

## Edge cases

**Data and rendering (Coder):**
- Opened via `file://`: `fetch` fails; show an error telling the user to use **Run Project Pulse Dashboard**.
- Data file missing or non-OK response: show an error including the status code.
- Malformed JSON, or `projects` missing / not an array: readable error, never a blank page.
- Empty `projects`: show "No projects to show yet".
- Missing or non-string field: show "Not specified" and keep rendering other cards.
- Unknown status or priority: `--unknown` style, still show raw text.
- Different capitalisation or spacing: apply the slug rule.
- HTML-like or special characters: use `textContent` only.
- Card order: JSON order (sorting is an open question).

**Layout and accessibility (Designer):**
- Long names or activity text wrap; never overflow or clip.
- 320–375px screens: one column, no horizontal scroll. Wide screens: capped width.
- Forced-colours mode: badges keep a border or outline.
- Reduced motion: no hover or transition effects.
- Visible focus ring if cards ever become links.

**Launch and environment (Coder):**
- Port 5500 may clash with Live Server's default; the server won't start and no browser opens.
- `serverReadyAction` may not fire if the regex doesn't match Python's output; use a loose pattern.
- Codespaces: confirm port forwarding opens `/index.html`.
- `python3` may be missing on some machines (present in the dev container).
- `launch.json` must be strict JSON because the check parses it with `python3 -m json.tool`.

## Validation expectations

### Automated (Coder runs and reports)
1. `python3 -m json.tool app/project-data.json` exits 0.
2. `python3 -m json.tool .vscode/launch.json` exits 0.
3. Every project has all five required fields.
4. Case-insensitive text checks, mirroring `.github/workflows/3-step.yml`:

| File | Must contain |
| --- | --- |
| `app/index.html` | `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority` |
| `app/styles.css` | `.dashboard`, `.project-card`, `border-radius`, `box-shadow` |
| `app/project-data.json` | `projects`, `name`, `owner`, `status`, `recentActivity`, `priority` |
| `.vscode/launch.json` | `Run Project Pulse Dashboard`, `index.html` |

5. Server smoke test: from `app/`, run `python3 -m http.server 5500`; `curl` of `/index.html` and `/project-data.json` returns HTTP 200 with expected content; stop the server afterwards.
6. Do not use `scripts/validate-exercise.sh` to judge this work; it checks the exercise template and fails when learner files are tracked.

### Manual (learner)
1. Run and Debug → **Run Project Pulse Dashboard** opens `http://localhost:5500/index.html`, not a directory listing.
2. "Project Pulse" title visible; one card per project showing name, owner, status badge, recent activity and priority.
3. Each status has a distinct badge; High priority is clearly emphasised.
4. At ~360px: one column, no horizontal scroll. On desktop: several columns.
5. Keyboard tab order is sensible and focus is visible; headings and labels make sense to assistive tech.
6. No browser console errors.
7. Temporarily rename `project-data.json` (then restore it) and confirm the error message appears.
8. Stop the server afterwards.

## Open questions

1. **Who writes files the Orchestrator can't?** Suggestion: the Coder saves this plan and runs validation commands.
2. **Can the Designer's Phase 2 review be read-only?** The Designer cannot execute, so the in-browser visual check falls to the learner.
3. **Should cards show `summary`?** Suggestion: optional field, shown when present.
4. **Sorting and status counts?** Suggestion: keep JSON order; counts in the header as an optional extra.
5. **Are the status and priority value sets right** for Mona's team?
6. **Port:** keep 5500 (as step 3 specifies) despite the Live Server clash? Suggestion: keep and document.
7. **`openExternally` vs `debugWithChrome`/`debugWithEdge`:** `openExternally` is most portable, but `serverReadyAction` with `node-terminal` is untested here; fallback is opening the URL by hand from the Ports panel.
8. **Sample data:** fictional or Mona's real projects?

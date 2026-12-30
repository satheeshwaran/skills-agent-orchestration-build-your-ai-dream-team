# Project Pulse — Final Handoff

Project Pulse is a static dashboard that shows one card per project: name, owner, status badge, recent activity, and priority. It was built by the agent team described in `docs/agent-team.md`, following `docs/project-pulse-plan.md`.

## Who did what

| Agent | Model | Contribution |
|---|---|---|
| **Orchestrator** | Claude Opus 5.5 | Coordinated the phases (contracts → build → integration review → validation) and ran Designer and Coder in parallel during the build phase. |
| **Planner** | Claude Opus 5.5 | Wrote the plan, `docs/project-pulse-plan.md`: file assignments, the data schema and CSS-hook contracts, edge cases, and open questions. |
| **Designer** | Gemini 3.7 Flash | Wrote `app/styles.css` and reviewed `app/index.html` for accessibility. |
| **Coder** | GPT-5.5 | Wrote `app/index.html`, `app/project-data.json` and `.vscode/launch.json`, cross-checked the CSS hooks, and added a "Loaded N projects." screen-reader announcement. |

## Deliverables

| File | Purpose |
|---|---|
| `app/index.html` | Markup plus an inline script that fetches `project-data.json` and renders `.project-card` items with `textContent` only |
| `app/styles.css` | Layout, cards, status badges, priority treatment, focus styles, reduced-motion, forced-colors and responsive (≤600px) rules |
| `app/project-data.json` | 6 sample projects covering every status (`on-track`, `at-risk`, `blocked`, `completed`) and every priority (`high`, `medium`, `low`) |
| `.vscode/launch.json` | The **"Run Project Pulse Dashboard"** launch configuration |

## How to run

1. Open **Run and Debug** in VS Code.
2. Select **Run Project Pulse Dashboard** and press **Start** (F5).
3. This runs `python3 -m http.server 5500` in `${workspaceFolder}/app`. When the server prints its "Serving HTTP" line, the browser opens `http://localhost:5500/index.html`.

To run it by hand: `cd app && python3 -m http.server 5500`, then open `http://localhost:5500/index.html`.

## Final validation results

All checks were run on 2026-12-30. No defects were found.

| Check | Result |
|---|---|
| `python3 -m json.tool app/project-data.json` | Pass |
| `python3 -m json.tool .vscode/launch.json` | Pass |
| Required literals in `app/index.html` (7) | All present |
| Exact `<title>Project Pulse</title>` | Present |
| Required literals in `app/styles.css` (4) | All present |
| Required literals in `app/project-data.json` (6) | All present; all 6 projects have every required field |
| Required literals in `.vscode/launch.json` (2) | All present |
| launch.json `cwd` / `command` / `uriFormat` | `${workspaceFolder}/app` / `python3 -m http.server 5500` / `http://localhost:%s/index.html`: all exact |
| `serverReadyAction.pattern` vs. real server output | Matches |
| Contract B CSS hooks (27 classes, including `--unknown` modifiers and message variants) | All defined in `app/styles.css` |
| `innerHTML` use in `app/index.html` | None |
| HTTP serve on port 5500: `index.html`, `styles.css`, `project-data.json` | 200, 200, 200 (correct content types); server stopped afterwards |
| Headless Chrome render of `/index.html` | 6 `.project-card` elements (matches the 6 projects); summary "2 on track · 2 at risk · 1 blocked · 1 completed"; live region "Loaded 6 projects." |
| Model names in `docs/agent-team.md` vs. `.github/agents/*.agent.md` | Consistent (Orchestrator and Planner: Claude Opus 5.5, Coder: GPT-5.5, Designer: Gemini 3.7 Flash); tool lists also match |

## Team handoff notes

### Done
- All four deliverables exist, agree with each other, follow the plan's data and CSS-hook contracts, and pass the checks above.
- The script handles error, empty, malformed-data and unknown-value paths, and status and priority are always shown as text, not by color alone.

### Manual checks still left
- **Visual:** confirm that badges and priority chips look distinct, cards have rounded corners and shadows, and colour contrast is at least 4.5:1 (not measured).
- **Responsive:** narrow the window to about 320px and check it drops to one column with no horizontal scroll, including at 200% zoom.
- **Error and unknown paths:** temporarily rename or break `app/project-data.json`, open `index.html` via `file://`, and add an unknown status or priority. Restore the file afterwards.
- **Keyboard focus:** tab through the page and confirm `:focus-visible` outlines are visible.
- Launch through VS Code F5 once to confirm the browser opens `/index.html`, not a directory listing.

### Known risks
- **Port 5500 conflict:** if another tool, such as the Live Server extension, already uses port 5500, the server won't start and the browser won't open. Stop the other server or change the port in `.vscode/launch.json`.
- **`file://` shows an instructional error:** double-clicking `index.html` doesn't load any data. Instead, the page shows an error message telling the user to use the launch configuration. This is the intended behavior.

### Open questions (from the plan)
1. Are the `status` and `priority` values fixed (four statuses, three priorities)?
2. Should `summary` be required? It is optional now but present in all sample data.
3. Should `recentActivity` include a structured date?
4. Card order: keep the JSON order (current) or sort by priority or status?
5. Keep the `.dashboard-summary` status strip in v1? It is currently included.
6. Is the `file://` error message enough, or should the data also be embedded in the page?
7. Is dark mode wanted? It isn't implemented, and it would double the contrast checking.
8. Confirm that no local tool will conflict on port 5500.

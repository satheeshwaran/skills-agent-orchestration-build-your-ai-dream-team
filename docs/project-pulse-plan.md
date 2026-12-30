# Project Pulse Dashboard — Implementation Plan

## Summary

Mona's team needs **Project Pulse**, a small static dashboard. Contributors use it to see which projects are active, who owns each one, its current status, recent activity, and its priority or risk level. Each project is shown as a card with a short summary, a status badge, and a clear priority marker.

The deliverable is four files:

| File | Purpose |
|---|---|
| `app/index.html` | Page markup and an inline script that loads `project-data.json` and renders one `.project-card` per project |
| `app/styles.css` | All visual design: layout, cards, badges, priority treatment, responsive and accessible styling |
| `app/project-data.json` | Sample data with a top-level `projects` array |
| `.vscode/launch.json` | The **Run Project Pulse Dashboard** launch configuration. It serves `app/` on port 5500 and opens `index.html`, not a directory listing |

Sources checked: `.github/project-pulse-brief.md`, `docs/agent-team.md`, `.github/agents/*.agent.md`, `.github/steps/2-step.md`–`4-step.md`, `.github/workflows/3-step.yml`, and `scripts/validate-exercise.sh`. There is no `app/` directory yet and no `.vscode/launch.json`. The only file in `.vscode/` is `tasks.json`. This is a new build with no earlier app conventions to follow.

Hard constraints from the repo's checks (the Step 3 workflow uses case-insensitive keyword checks):

- `app/index.html` must contain these strings: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
- `app/styles.css` must contain `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- `app/project-data.json` must be valid JSON (`python3 -m json.tool`) and contain `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`.
- `.vscode/launch.json` must be valid JSON (no comments, no trailing commas). It must contain `Run Project Pulse Dashboard` and `index.html`.

---

## File assignments

| File | Owner agent | Reviewer | Notes |
|---|---|---|---|
| `app/index.html` | **Coder** | Designer (accessibility and markup review only, no edits) | Uses the shared class names and data schema below |
| `app/styles.css` | **Designer** | Coder (checks that the hooks match, no edits) | Styles only the shared class names below |
| `app/project-data.json` | **Coder** | — | Must follow the shared data schema exactly |
| `.vscode/launch.json` | **Coder** | Orchestrator | Strict JSON, `cwd` = `${workspaceFolder}/app`, opens `index.html` |

No other files are created or changed. In particular, `.vscode/tasks.json`, `.devcontainer/*`, `.github/*`, and `scripts/*` are out of scope. There is no separate `app.js`. The script stays inline in `app/index.html` so the deliverable is exactly the four files above.

---

## Shared contracts (Phase 0 — fixed before any file is written)

These two contracts are the dependencies the files rely on. They are what make parallel work safe. Any change to them after Phase 1 starts must go through the Orchestrator, and both the Designer and the Coder must be told.

### Contract A — Data schema (`app/project-data.json` ⇄ `app/index.html`)

```json
{
  "projects": [
    {
      "name": "string, required",
      "owner": "string, required",
      "status": "on-track | at-risk | blocked | completed",
      "recentActivity": "string, required (short human-readable sentence)",
      "priority": "high | medium | low",
      "summary": "string, optional (one-sentence contributor-friendly description)"
    }
  ]
}
```

- `projects` is a top-level array.
- `status` and `priority` values are lowercase and kebab-case. They become CSS modifier classes directly.
- `summary` is optional. The brief asks for a "short contributor-friendly summary", but the Step 3 checks don't require it. If it's missing, the card leaves out that line.

### Contract B — CSS class hooks (`app/index.html` ⇄ `app/styles.css`)

| Class | Element / meaning |
|---|---|
| `.dashboard` | `<main>` wrapper for the whole app (required by the checks) |
| `.dashboard-header` | Header with the `<h1>Project Pulse</h1>` title and a tagline |
| `.dashboard-summary` | Optional strip with counts per status (e.g. "3 on track · 1 blocked") |
| `.project-grid` | `<ul>` that holds the cards |
| `.project-card` | `<li>` / `<article>` for each project (required by the checks) |
| `.project-card__header` | Card top row: name and status badge |
| `.project-name` | `<h2>` project name |
| `.project-owner` | Owner line |
| `.project-summary` | Optional summary paragraph |
| `.project-activity` | Recent activity line (labeled "Recent activity") |
| `.status-badge` + `.status-badge--on-track` / `--at-risk` / `--blocked` / `--completed` / `--unknown` | Status pill |
| `.priority` + `.priority--high` / `--medium` / `--low` / `--unknown` | Priority indicator |
| `.project-card--priority-high` (etc.) | Optional card-level modifier, e.g. an accent border for high priority |
| `.dashboard-message` + `.dashboard-message--loading` / `--error` / `--empty` | Loading, error, and empty states |
| `.visually-hidden` | Screen-reader-only text utility |

Rendered card structure (described here, not code): `li.project-card` > `div.project-card__header` (`h2.project-name`, `span.status-badge.status-badge--{status}`) > `p.project-owner` > `p.project-summary` (optional) > `p.project-activity` > `span.priority.priority--{priority}`. Badges and priority show **text labels** ("On track", "High priority"), so meaning never depends on color alone.

---

## Designer responsibilities (`app/styles.css`)

1. **Layout:** `.dashboard` is a centered container with a max width (about 1200px) and generous padding. `.project-grid` is a CSS grid, e.g. `repeat(auto-fill, minmax(280px, 1fr))`, with consistent gaps and no list bullets or padding.
2. **Cards:** `.project-card` has a light surface, `border-radius`, a soft `box-shadow`, internal padding, and a clear hierarchy: name first, then status and priority, then owner, summary, and activity. An optional subtle hover or focus-within lift is fine. Use `transition` only inside `prefers-reduced-motion: no-preference`.
3. **Status badges:** pill shape (`border-radius`), uppercase or small-caps label, a distinct color pair for each modifier (`on-track` green, `at-risk` amber, `blocked` red, `completed` blue or gray), and a neutral style for `--unknown`. Each color pair must have at least 4.5:1 text contrast.
4. **Priority treatment:** visually distinct from status, for example an outlined chip or icon-dot plus text. High is the most prominent. An optional left accent border uses `.project-card--priority-high`. Neutral style for `--unknown`.
5. **Typography and spacing:** a system font stack, a readable base size (16px), a clear h1/h2 scale, and comfortable line-height. Define colors, spacing, and radii once as CSS custom properties in `:root`.
6. **States:** style `.dashboard-message` variants so loading, error, and empty states look intentional, not like raw text.
7. **Accessibility:** visible `:focus-visible` outlines, a `.visually-hidden` utility, and no information shown by color alone. Optionally support `prefers-color-scheme: dark`, but only if contrast is checked for both themes.
8. **Responsive:** one column under about 600px, with smaller padding and header sizes on narrow screens. No horizontal scrolling at 320px width.
9. **Required literals:** `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
10. **Review task (Phase 2):** read `app/index.html` and report accessibility or markup issues (landmarks, heading order, labels, live regions) to the Orchestrator. Don't edit the file.

## Coder responsibilities

### `app/index.html`
1. Use `<!doctype html>`, `<html lang="en">`, `<meta charset>`, a viewport meta tag, and `<title>Project Pulse</title>`, and link `styles.css` with a relative path.
2. Put `<main class="dashboard">` around `<header class="dashboard-header">` with `<h1>Project Pulse</h1>`, the optional `.dashboard-summary`, a `.dashboard-message` region (`role="status"` / `aria-live="polite"`), and `<ul class="project-grid">`.
3. Add an inline `<script>` that runs `fetch("project-data.json")` (relative path). Check `response.ok`, parse the JSON, validate the shape, then render one `li.project-card` per project following Contract B.
4. Build DOM nodes with `createElement` and `textContent`. Don't use `innerHTML` with data values, so the data can't inject markup.
5. Turn `status` and `priority` into safe class names: lowercase them, and fall back to `unknown` if the value isn't in the allowed list. Map them to human labels ("On track", "At risk", "Blocked", "Completed", "Unknown status"; "High", "Medium", "Low", "Unknown priority").
6. Label each field visibly or with visually hidden text, e.g. "Owner:", "Recent activity:", "Priority:".
7. Keep the JSON file order (deterministic). Sorting is an open question.
8. Required literals: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`. These will appear naturally as property accesses such as `project.recentActivity`.

### `app/project-data.json`
1. Use a top-level `{ "projects": [ ... ] }` with 5–6 realistic sample projects.
2. Cover every `status` value (`on-track`, `at-risk`, `blocked`, `completed`) and every `priority` value (`high`, `medium`, `low`) at least once, so every badge style can be checked by eye.
3. Every project has `name`, `owner`, `status`, `recentActivity`, `priority`, and ideally a `summary`.
4. Use strict JSON: double quotes, no comments, no trailing commas.

### `.vscode/launch.json`
1. Use strict JSON with no comments: `"version": "0.2.0"` and a `configurations` array with one entry.
2. `"name": "Run Project Pulse Dashboard"`.
3. `"type": "node-terminal"`, `"request": "launch"`, `"command": "python3 -m http.server 5500"`. `node-terminal` runs a shell command through VS Code's built-in JavaScript debugger, so no extra extension is needed. The devcontainer doesn't install the Python extension, so avoid `debugpy`.
4. `"cwd": "${workspaceFolder}/app"`, so the server root is `app/`.
5. `"serverReadyAction"`: `"action": "openExternally"`, `"pattern": "Serving HTTP on .* port ([0-9]+)"`, `"uriFormat": "http://localhost:%s/index.html"`. This opens the dashboard page instead of the directory listing. In Codespaces, localhost is port-forwarded automatically.
6. Avoid backslash escapes in the regex (use `[0-9]` rather than `\\d`) to keep the JSON simple.

---

## Ordered phases

### Phase 0 — Lock the contracts (Orchestrator, sequential, no files)
- The Orchestrator gives Contract A (data schema) and Contract B (class hooks) word for word to both the Designer and the Coder.
- **Dependencies:** none. Every later phase depends on this one.

### Phase 1 — Build (parallel)
| Track | Agent | Files | Depends on |
|---|---|---|---|
| 1A | Designer | `app/styles.css` | Contract B |
| 1B | Coder | `app/project-data.json`, then `app/index.html` | Contract A and Contract B |
| 1C | Coder | `.vscode/launch.json` | Nothing beyond the fixed file names `app/` and `index.html` |

- Inside the Coder's work, write `app/project-data.json` before `app/index.html`. The renderer can then be tested against real data immediately. 1C can happen at any point.

### Phase 2 — Integration review (sequential)
1. **Designer** reads `app/index.html` (read-only) and reports accessibility and hook-name mismatches.
2. **Coder** reads `app/styles.css` (read-only) and reports any class used in the markup but missing from the CSS, or the reverse.
3. Fixes are made by each file's **owner only**: the Coder fixes `index.html` and the Designer fixes `styles.css`. These can run in parallel, since the scopes don't overlap.

### Phase 3 — Validation (Orchestrator coordinates, Coder runs the commands)
- Run the per-file and integrated checks listed below. Any failure goes back to the file's owner. Then report to the user.

---

## Parallel work decisions

**Runs in parallel:**
- **Designer on `app/styles.css` alongside Coder on `app/index.html`, `app/project-data.json`, and `.vscode/launch.json` (Phase 1).** None of the files overlap, and the only coupling, the class names, is fixed in Contract B before work starts. Each agent builds against the contract, not against the other's output.
- **`.vscode/launch.json` (1C) alongside everything else.** It depends only on the folder name `app/` and the file name `index.html`, both fixed by the brief.
- **Phase 2 fixes:** the owner edits to `index.html` and `styles.css` touch separate files.

**Runs sequentially:**
- **Phase 0 before Phase 1.** Without fixed contracts, parallel work drifts. For example, the Designer styles `.card` while the Coder outputs `.project-card`.
- **`app/project-data.json` before `app/index.html`, within the Coder's work.** The renderer's field names and enum values must match the data. Writing the data first lets the Coder check rendering straight away. It's the same agent, so this costs nothing.
- **Phase 2 review after Phase 1.** A review needs finished files to read.
- **Phase 3 validation last.** The integrated check needs all four files.
- **Never** assign the same file to two agents in the same phase. The Designer doesn't edit `index.html`, and the Coder doesn't edit `styles.css`.

---

## Edge cases to handle

| Case | Expected behavior | Owner |
|---|---|---|
| Opened via `file://` (double-clicking `index.html`) | `fetch` fails (CORS / disallowed scheme). Show a `.dashboard-message--error` explaining: "Couldn't load project data. Open this dashboard with the **Run Project Pulse Dashboard** launch configuration (it serves `app/` over HTTP)." | Coder (text), Designer (style) |
| `project-data.json` missing / 404 / network error | `response.ok` is false or fetch rejects. Show an error message with the HTTP status if there is one. Log the details with `console.error`. | Coder |
| Malformed JSON | Catch the `response.json()` error and show "Project data is not valid JSON." | Coder |
| JSON valid but `projects` missing or not an array | Show "Project data must contain a top-level `projects` array." | Coder |
| `projects` is an empty array | Show a `.dashboard-message--empty` message: "No projects yet." and no error styling | Coder / Designer |
| A project is missing a required field or has a non-string value | Still render the card. Show "Not provided" for that field, and log a warning that includes the project index. Skip the entry only if it isn't an object at all. | Coder |
| Unknown `status` (e.g. `"paused"`, `"On Track"`) | Lowercase it. If it's still not one of the four allowed values, use `.status-badge--unknown` with the label "Unknown status". Never put raw data into a class name. | Coder (logic), Designer (neutral style) |
| Unknown `priority` | Use `.priority--unknown` and the label "Unknown priority" | Coder / Designer |
| Very long names, activity text, or long words | Cards wrap text (`overflow-wrap: anywhere`) and the grid doesn't overflow | Designer |
| Data containing HTML or script characters | Rendered with `textContent`, so it shows as literal text | Coder |
| Port 5500 already in use | The server fails to start and the browser doesn't open. Note this in the handoff: stop the other server or change the port in `launch.json` | Coder (documented risk) |
| Browser opens the root URL / directory listing | Prevented by `uriFormat` ending in `/index.html` and `cwd` set to `app/` | Coder |
| Narrow screen (320px) or 200% zoom | Single column, no horizontal scroll, text stays readable | Designer |
| Reduced-motion preference | No hover or transition animation | Designer |

---

## Validation expectations

### `app/project-data.json` (Coder)
- `python3 -m json.tool app/project-data.json` exits 0.
- There is a top-level `projects` array. Every item has `name`, `owner`, `status`, `recentActivity`, `priority`.
- Every `status` and `priority` value appears at least once, and every value is one of the allowed values.

### `.vscode/launch.json` (Coder)
- `python3 -m json.tool .vscode/launch.json` exits 0, so there are no comments or trailing commas.
- Contains `"name": "Run Project Pulse Dashboard"`, `"cwd": "${workspaceFolder}/app"`, `"command": "python3 -m http.server 5500"`, and `serverReadyAction.uriFormat` = `http://localhost:%s/index.html`.
- The `serverReadyAction.pattern` matches the server's startup line, e.g. `Serving HTTP on 0.0.0.0 port 5500 (http://0.0.0.0:5500/) ...`.

### `app/styles.css` (Designer; Coder checks the hooks)
- Contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- Defines every class in Contract B, including all `--unknown` modifiers and `.dashboard-message` variants.
- Includes a responsive rule (media query or auto-fill grid) and `:focus-visible` styles.
- Badge and priority color pairs meet 4.5:1 contrast. Check by hand or with a contrast tool, because the Designer has no execute tool.

### `app/index.html` (Coder; Designer reviews)
- Contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
- Uses `lang`, a viewport meta tag, a `<main class="dashboard">` landmark, a single `<h1>`, and `<h2>` for each card.
- Data values are rendered only through `textContent`. There's no `innerHTML` with data.
- The error, empty, and unknown-value paths exist in the script.

### Integrated result (Orchestrator; Coder runs the commands)
1. Repo keyword checks: grep for every required literal listed in the Summary in the matching file. All must match.
2. Serve test: from `app/`, run `python3 -m http.server 5500`. Then `curl -s -o /dev/null -w "%{http_code}" http://localhost:5500/index.html` returns `200`, and `curl -s http://localhost:5500/project-data.json` returns the JSON. Stop the server afterwards.
3. Launch test (learner, by hand): **Run and Debug** → **Run Project Pulse Dashboard** → the browser opens `/index.html` and shows the Project Pulse header and one card per project, with no directory listing and no console errors.
4. Visual check: every status badge and priority level is visible and distinguishable. Cards have rounded corners and shadows. Layout goes from multiple columns to one column when the window is narrowed.
5. Failure paths: temporarily rename the data file or break its JSON, or open `index.html` via `file://`. The friendly error message should appear. Restore the file afterwards. Add a temporary unknown status, check the neutral badge, then revert.
6. Optional: `bash scripts/validate-exercise.sh`. Note that this script checks the template repo, and its "learner files are not tracked" check is expected to fail once these files are committed. Use it only for reference, not as a gate.
7. No git operations by any agent.

---

## Open questions

1. **Are `status` and `priority` values fixed?** This plan assumes four statuses and three priorities in kebab-case. If Mona's team uses different terms (e.g. "risk" instead of "priority", or "paused" as a status), Contract A and the badge styles need updating before Phase 1.
2. **Is `summary` required?** The brief mentions a "contributor-friendly summary", but the checks don't require it. The plan treats it as optional but recommends including it in the sample data.
3. **Should `recentActivity` include a date?** It's currently free text. A structured `{ text, date }` would allow "3 days ago" formatting but would make the schema and rendering more complex.
4. **Card order:** keep the JSON order (current plan, deterministic), or sort by priority (high first) or by status?
5. **Status summary strip (`.dashboard-summary`):** include it in v1, or leave it out to keep the scope small?
6. **Fallback for `file://`:** the plan shows an instructive error rather than embedding a duplicate copy of the data in `index.html`. Embedding would allow `file://` viewing but risks the two copies of the data drifting apart. Is the error message enough?
7. **Dark mode:** optional in this plan. Confirm whether it's wanted, since it doubles the contrast checking.
8. **Port 5500:** fixed by the Step 3 instructions. Confirm no other local tool (e.g. a Live Server extension, which defaults to 5500) will conflict.

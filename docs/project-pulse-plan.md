# Project Pulse — Implementation Plan

> **Produced by:** Planner agent  
> **Requested by:** Orchestrator  
> **Target files:** `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json`  
> **Plan location:** `docs/project-pulse-plan.md`

---

## Project Pulse Goal

Project Pulse is a lightweight, fully static HTML/CSS/JSON dashboard built for Mona's contributor team. It gives every team member an at-a-glance view of the project portfolio: which projects are active, who owns each one, what the current status is, what recent activity has occurred, and what the priority or risk level is. The dashboard renders project cards with status badges and priority highlights directly in the browser — no build step, no server-side logic, and no external dependencies — making it trivial to open, share, and maintain. The primary audience is open-source contributors who need situational awareness across several concurrent projects without navigating multiple issue trackers or project boards.

---

## File Assignments

| File | Owner | Purpose |
|---|---|---|
| `app/index.html` | **Coder** | Semantic HTML5 scaffold; loads CSS and JSON; renders project cards |
| `app/styles.css` | **Designer** | Full visual design system; card layout; status badges; priority treatment; responsive grid; accessibility |
| `app/project-data.json` | **Coder** | JSON schema definition; ≥ 4 sample projects with varied statuses and priorities |
| `.vscode/launch.json` | **Coder** | VS Code launch configuration named **Run Project Pulse Dashboard**; strict JSON, no comments |

---

## Implementation Phases

### Phase 1 — Foundation (Sequential, must run first)

**Goal:** Agree on the shared contract between all files before any implementation begins.

**Owner:** Planner (produces this document); Orchestrator confirms before dispatching agents.

**Tasks:**

1. Define the JSON schema for `app/project-data.json`:
   - Top-level key: `"projects"` (array)
   - Required fields per project: `name`, `owner`, `status`, `recentActivity`, `priority`
   - Allowed `status` values: `"active"`, `"paused"`, `"complete"`
   - Allowed `priority` values: `"high"`, `"medium"`, `"low"`
2. Define the CSS class contract that both Coder (HTML) and Designer (CSS) must honor:
   - `.dashboard` — top-level grid wrapper
   - `.project-card` — individual card container
   - `.badge` — base status badge class
   - `.badge--active`, `.badge--paused`, `.badge--complete` — badge variants
   - `.card--priority-high` — highlight modifier for high-priority cards
3. No files are written in this phase; both agents receive these contracts before starting.

**Why sequential:** The JSON schema and CSS class contract are the shared interface. If either agent starts before this is agreed, they will make incompatible assumptions.

---

### Phase 2 — Parallel Implementation (Coder + Designer run simultaneously)

**Goal:** Both agents implement their respective files concurrently because their file scopes do not overlap.

#### Phase 2A — Coder: Data, Markup, and Launch Config

**Files:** `app/project-data.json`, `app/index.html`, `.vscode/launch.json`

**Tasks:**

1. **`app/project-data.json`**
   - Write a top-level `"projects"` array
   - Include at least 4 sample projects covering all three statuses (`active`, `paused`, `complete`) and all three priority levels (`high`, `medium`, `low`)
   - Every project entry must include: `name`, `owner`, `status`, `recentActivity`, `priority`
   - File must be valid JSON (no trailing commas, no comments)

2. **`app/index.html`**
   - Valid HTML5 with `<!DOCTYPE html>`, `<html lang="en">`, `<head>`, `<body>`
   - `<meta charset="UTF-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
   - `<title>Project Pulse</title>`
   - Link `styles.css` via `<link rel="stylesheet" href="styles.css">`
   - Semantic landmarks: `<header>` for the dashboard title, `<main>` wrapping the card grid
   - A `<div class="dashboard">` grid container inside `<main>`
   - Use a `<script>` block (or inline `fetch`) to load `project-data.json` and render cards dynamically **OR** pre-render cards statically — either approach is acceptable; dynamic fetch is preferred
   - Each rendered card must use class `project-card` on its container element
   - Each card must display: project name, owner, status badge (using `.badge` + `.badge--{status}`), recentActivity, and priority
   - High-priority cards must receive the `card--priority-high` modifier class

3. **`.vscode/launch.json`**
   - Strict JSON, no comments, no trailing commas
   - Launch configuration name: `"Run Project Pulse Dashboard"` (exact string, required by validation)
   - Use the VS Code Live Server extension (`liveServer.changeWorkspaceFolderToRoot` + `serverReadyAction`) **or** a simple `open` command pointing to `app/index.html`
   - Must open `app/index.html` directly, not a directory listing
   - Recommended configuration type: `"chrome"` or `"msedge"` with `"file": "${workspaceFolder}/app/index.html"` — this works without a running server and is deterministic

#### Phase 2B — Designer: Visual Design System

**File:** `app/styles.css`

**Tasks:**

1. **Design tokens** — define CSS custom properties at `:root`:
   - Color palette: background, surface (card), text-primary, text-secondary, border, accent
   - Status colors: `--color-active`, `--color-paused`, `--color-complete`
   - Priority highlight: `--color-priority-high-border`, `--color-priority-high-bg`
   - Spacing scale: `--space-xs`, `--space-sm`, `--space-md`, `--space-lg`
   - Border radius: `--radius-card`, `--radius-badge`
   - Shadow: `--shadow-card`
   - Typography: `--font-family`, `--font-size-base`, `--font-size-sm`, `--font-size-lg`

2. **Global reset and base styles**
   - `box-sizing: border-box` on `*`
   - Body background, font, and color using design tokens
   - Smooth focus rings for keyboard navigation

3. **`.dashboard` grid**
   - CSS Grid with `repeat(auto-fill, minmax(280px, 1fr))`
   - Responsive — single column on narrow viewports, multi-column on wider screens
   - Appropriate gap using spacing tokens

4. **`.project-card` component**
   - `background`, `border-radius`, `box-shadow` using design tokens (`border-radius` and `box-shadow` are required by validation)
   - Padding using spacing tokens
   - Clear visual separation between card sections (name, owner, badge, activity, priority)
   - Hover state: subtle lift or border color change
   - Focus-within state for keyboard accessibility

5. **`.badge` and `.badge--{status}` variants**
   - Pill shape using `border-radius`
   - `.badge--active`: green background, dark-on-light text, WCAG AA contrast
   - `.badge--paused`: amber/yellow background, dark text
   - `.badge--complete`: grey/blue background, appropriate text
   - All badge color combinations must pass WCAG AA (4.5:1 for normal text)

6. **`.card--priority-high` modifier**
   - Distinct left border accent or top banner in a warm highlight color
   - Must be visually distinguishable from standard cards without relying solely on color (add a "⚠ High Priority" label or icon via CSS `content` or HTML)

7. **Responsive breakpoints**
   - Mobile-first base styles
   - `@media (min-width: 600px)` for 2-column grid
   - `@media (min-width: 960px)` for 3+ column grid

8. **Accessibility**
   - Minimum 4.5:1 contrast ratio for all text/background pairs (WCAG AA)
   - Focus-visible outlines on interactive elements
   - No content conveyed by color alone

---

### Phase 3 — Integration (Sequential, runs after Phase 2)

**Goal:** Wire everything together and verify the complete dashboard.

**Owner:** Coder (with Orchestrator review)

**Tasks:**

1. Verify `app/index.html` correctly references `styles.css` (relative path, same directory)
2. Verify the JavaScript data-loading logic (if dynamic) correctly reads `project-data.json` from the same directory using a relative URL (`./project-data.json`)
3. Confirm all CSS class names used in generated HTML exactly match the class contract from Phase 1
4. Confirm `.vscode/launch.json` opens `app/index.html` and not the `app/` directory listing
5. Run all validation checks from the checklist below

---

## Dependencies

```
Phase 1 (Schema + CSS Contract)
  └──► Phase 2A: Coder (app/project-data.json, app/index.html, .vscode/launch.json)
  └──► Phase 2B: Designer (app/styles.css)
        └──► Phase 3: Integration (Coder wires + validates)
```

Detailed dependency chain:

- `app/styles.css` **depends on** the CSS class contract from Phase 1 (class names `.dashboard`, `.project-card`, `.badge`, `.badge--*`, `.card--priority-high` must be agreed before Designer begins)
- `app/index.html` **depends on** the CSS class contract (uses those class names in markup) and the JSON schema (must match field names when rendering cards)
- `app/project-data.json` **depends on** the JSON schema from Phase 1 (field names and allowed values)
- `.vscode/launch.json` **depends on** `app/index.html` existing (the launch target must be a real file)
- Phase 3 integration **depends on** all four files existing from Phase 2

---

## Parallel Work Decisions

### ✅ CAN run in parallel

| Task A | Task B | Reason |
|---|---|---|
| Phase 2A — Coder writing `app/project-data.json` | Phase 2B — Designer writing `app/styles.css` | No file overlap; JSON data has no dependency on CSS |
| Phase 2A — Coder writing `app/index.html` | Phase 2B — Designer writing `app/styles.css` | Different files; class names are pre-agreed in Phase 1 contract |
| Phase 2A — Coder writing `.vscode/launch.json` | Phase 2B — Designer writing `app/styles.css` | Completely independent files and concerns |

### 🔒 MUST run sequentially

| Step | Reason |
|---|---|
| Phase 1 before Phase 2 | JSON schema and CSS class contract must be locked before any file is written; otherwise agents will make incompatible assumptions that require rework |
| `app/index.html` after JSON schema is agreed | Card markup field names must match the agreed JSON property names exactly |
| Phase 3 after Phase 2 | Integration and validation require all four files to exist |
| `.vscode/launch.json` after `app/index.html` is known to exist | The launch target path must resolve to a real file |

---

## Designer Responsibilities — Detailed

1. **Visual design tokens** — all colors, spacing, radii, shadows, and typography as CSS custom properties on `:root`
2. **CSS custom properties naming** — use `--color-*`, `--space-*`, `--radius-*`, `--shadow-*`, `--font-*` naming convention for maintainability
3. **Card component styles** — `.project-card` with `border-radius`, `box-shadow`, padding, background, and hover/focus states
4. **Status badge variants** — `.badge--active` (green), `.badge--paused` (amber), `.badge--complete` (grey/slate), all WCAG AA compliant
5. **Priority highlight treatment** — `.card--priority-high` with a distinct visual affordance (left accent border recommended) that does not rely solely on color
6. **Responsive grid layout** — `.dashboard` CSS Grid, mobile-first, `auto-fill` columns, appropriate gap
7. **Typography** — readable base font size (≥ 16px), clear hierarchy between card title, metadata, and badge
8. **Accessibility** — all text/background contrast ≥ 4.5:1; focus-visible outlines; no information conveyed by color alone; semantic landmark support (Designer does not write HTML but must ensure CSS does not hide or obscure landmark elements)
9. **Deterministic CSS hooks** — `.dashboard` and `.project-card` selectors must appear exactly as specified (required by automated validation)

---

## Coder Responsibilities — Detailed

1. **Semantic HTML5 scaffold** — `<!DOCTYPE html>`, `<html lang="en">`, proper `<head>` with charset and viewport meta, `<header>`, `<main>`, `<footer>` as appropriate
2. **Link CSS** — `<link rel="stylesheet" href="styles.css">` in `<head>`
3. **Project card markup** — each card uses `class="project-card"` (required by validation); high-priority cards also get `card--priority-high`; status badges use `class="badge badge--{status}"`
4. **Dynamic or static card rendering** — load `project-data.json` via `fetch('./project-data.json')` inside a `<script>` block and generate card HTML from the data array; fallback to `<noscript>` message if JavaScript is unavailable
5. **JSON schema definition** — `project-data.json` must have a top-level `"projects"` key (exact key name required by validation) containing an array of project objects
6. **Sample project data** — at minimum 4 projects:
   - At least 1 `"active"` + `"high"` priority
   - At least 1 `"paused"` + `"medium"` priority
   - At least 1 `"complete"` + `"low"` priority
   - At least 1 additional project with any combination
   - All five fields populated: `name`, `owner`, `status`, `recentActivity`, `priority`
7. **`.vscode/launch.json`** — strict JSON with no comments; `"version": "0.2.0"`; configuration name must be exactly `"Run Project Pulse Dashboard"`; type `"chrome"` or `"msedge"`; `"file": "${workspaceFolder}/app/index.html"`; must open the HTML file directly, not a server directory listing

---

## Edge Cases to Handle

| Edge Case | Risk | Mitigation |
|---|---|---|
| `fetch()` blocked by browser security when opening `file://` directly | Dynamic data loading fails silently | Use a VS Code Live Server launch or the `"chrome"` launch type with `"file":` URL which bypasses CORS on local files; document this in HTML comments |
| Missing or misspelled JSON field | Card renders blank field | HTML rendering code should gracefully handle undefined fields with a fallback string like `"—"` |
| Unknown `status` value in JSON | Badge renders without style | CSS should include a default `.badge` style that renders acceptably even without a matching variant modifier |
| Very long project names or activity strings | Card layout breaks | Use `overflow: hidden`, `text-overflow: ellipsis`, or `word-break: break-word` in CSS |
| High-priority treatment conveyed by color only | Fails WCAG 1.4.1 (Use of Color) | Add a visible text label or icon (e.g., "⚠ High") alongside the border color |
| `.vscode/launch.json` opens directory instead of file | User sees file listing, not dashboard | Set `"file": "${workspaceFolder}/app/index.html"` explicitly, not `"${workspaceFolder}/app"` |
| JSON with trailing commas or comments | `python3 -m json.tool` validation fails | Coder must write strict JSON; no JS-style comments, no trailing commas |
| CSS class name mismatch between HTML and CSS | Cards render unstyled | Phase 1 contract locks class names before both agents start; Phase 3 integration step verifies alignment |

---

## Validation Expectations

### Visual

- [ ] Dashboard renders project cards in a grid layout
- [ ] Each card displays: project name, owner, status badge, recent activity, priority
- [ ] Status badges show distinct colors: green for `active`, amber for `paused`, grey/slate for `complete`
- [ ] High-priority cards have a visible highlight treatment (border accent or background tint) distinct from standard cards
- [ ] Cards have visible rounded corners (`border-radius`) and shadow (`box-shadow`)
- [ ] Layout is responsive: single column on narrow screens, multi-column on wider screens
- [ ] No unstyled or broken layout visible in a modern browser

### Structural

- [ ] `app/index.html` passes HTML5 validation (no missing `<!DOCTYPE>`, no unclosed tags, valid `lang` attribute)
- [ ] `app/styles.css` loads without errors in browser DevTools console
- [ ] `app/project-data.json` is valid JSON: `python3 -m json.tool app/project-data.json` exits 0
- [ ] `.vscode/launch.json` is valid JSON: `python3 -m json.tool .vscode/launch.json` exits 0
- [ ] `.vscode/launch.json` contains no comments and no trailing commas
- [ ] `app/project-data.json` has a top-level `"projects"` key
- [ ] Each project entry has all five fields: `name`, `owner`, `status`, `recentActivity`, `priority`
- [ ] `app/styles.css` contains `.dashboard` selector
- [ ] `app/styles.css` contains `.project-card` selector
- [ ] `app/styles.css` contains `border-radius`
- [ ] `app/styles.css` contains `box-shadow`
- [ ] `app/index.html` contains elements with class `project-card`

### Accessibility

- [ ] HTML uses semantic landmark elements: `<header>`, `<main>` (and optionally `<footer>`)
- [ ] All text/background color pairs pass WCAG AA contrast ratio (≥ 4.5:1 for normal text, ≥ 3:1 for large text)
- [ ] Status badges do not rely solely on color to convey meaning (text label present)
- [ ] High-priority treatment is not color-only (visible text or icon present)
- [ ] Interactive elements have visible focus outlines
- [ ] `<html lang="en">` is set

### Functional

- [ ] `.vscode/launch.json` contains a configuration named exactly `"Run Project Pulse Dashboard"`
- [ ] Opening the launch configuration in VS Code opens `app/index.html` in a browser, not a directory listing
- [ ] All four required files exist: `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json`

---

## Open Questions

1. **Dynamic vs. static cards:** The brief does not specify whether `app/index.html` should use JavaScript to load `project-data.json` at runtime or pre-render cards as static HTML. Dynamic fetch is preferred for maintainability (data changes don't require HTML edits) but may require a local server for `file://` CORS. The recommended `.vscode/launch.json` using the `"chrome"` file-type launch bypasses this. **Recommendation:** use dynamic fetch; document the requirement to open via the launch config rather than double-clicking the file.

2. **JavaScript framework:** No framework is specified. Plain vanilla JavaScript (`fetch` + `innerHTML` or `createElement`) is sufficient and keeps the app dependency-free. **Recommendation:** no framework.

3. **Number of sample projects:** The brief says "at least 4." The Coder may add more for visual richness (e.g., 6 projects fills a 3-column grid more naturally). **Recommendation:** 6 projects covering all status/priority combinations.

4. **Font source:** System font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`) avoids external network requests and keeps the app fully static. **Recommendation:** system font stack; no Google Fonts.

5. **Dark mode support:** Not specified in the brief. Designer may optionally add `@media (prefers-color-scheme: dark)` styles using the CSS custom property tokens, but this is not required for initial delivery.

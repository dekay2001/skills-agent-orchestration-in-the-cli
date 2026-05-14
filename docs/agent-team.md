# Agent team

This document describes the custom agent team used to build Mona's Project Pulse dashboard, orchestrated from a GitHub Codespace using the GitHub Copilot CLI.

## Orchestration approach

All coordination runs through the GitHub Copilot CLI in a Codespace. The **Orchestrator** receives the top-level request, delegates research to the **Planner**, then dispatches implementation work to the **Coder** and **Designer** in parallel or sequentially based on file ownership and dependencies.

---

## Agents

### Orchestrator
- **Model:** Claude Opus 4.7
- **Definition:** `.github/agents/orchestrator.agent.md`
- **Responsibility:** Coordinates the full build. Breaks the request into phases, assigns explicit file scopes to each specialist, runs parallel tasks when there are no file conflicts, sequences dependent tasks, and delivers a final integrated outcome.

### Planner
- **Model:** Claude Opus 4.7
- **Definition:** `.github/agents/planner.agent.md`
- **Responsibility:** Researches the repository, documentation, and dependencies. Identifies edge cases, risks, and implicit requirements. Produces an ordered implementation plan with file assignments, parallel/sequential work breakdown, and open questions for the Orchestrator to act on.

### Designer
- **Model:** Gemini 3.1 Pro
- **Definition:** `.github/agents/designer.agent.md`
- **Responsibility:** Handles all UI/UX work — visual hierarchy, accessibility, responsive layout, and interaction flow. For Project Pulse, produces a polished dashboard with project cards, status badges, priority treatment, readable spacing, and deterministic CSS hooks such as `.dashboard` and `.project-card`.

### Coder
- **Model:** GPT-5.5
- **Definition:** `.github/agents/coder.agent.md`
- **Responsibility:** Implements all logic, data structures, and application code within the file scope assigned by the Orchestrator. Also creates runnable-app support files such as `.vscode/launch.json` so the dashboard is easy to open and preview.

---

## How the team builds Project Pulse

1. **Orchestrator** receives the dashboard request and calls **Planner**.
2. **Planner** researches the repo and returns an ordered plan with file ownership and dependency notes.
3. **Orchestrator** runs **Designer** and **Coder** in parallel where file scopes do not overlap.
4. Sequential phases (e.g., Coder wires up data after Designer defines the HTML structure) are queued in order.
5. **Orchestrator** verifies the integrated result and reports the final outcome.

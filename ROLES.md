# Multi-Agent Roles & Contracts

## Purpose
This document defines portable, role-based contracts for scaling from a single AI agent to delegated subagents and parallel multi-agent teams. The core roles are tool-agnostic and apply across Antigravity, GitHub Copilot, and other agentic coding environments.

---

## Automatic Complexity Triage (AI Responsibility)
The primary agent (or Coordinator) is responsible for assessing task complexity **automatically and visibly** before writing code—the developer should not have to micromanage team size.

### Mandatory Triage Declaration & Hard Thresholds
Before starting implementation on any non-trivial task (and in a dedicated `## Complexity Triage & Roles` section of `/plan`), the primary agent **MUST** explicitly state:
> `Triage: Level <1|2|3> — <reason> — Roles: <assigned roles/subagents>`

Use these objective thresholds (if any criterion for a higher level matches, choose the higher level):

| Level | Objective Criteria | Mandatory Execution & Roles |
| --- | --- | --- |
| **Level 1: Single Agent** | 1–2 files within a **single** module/repo; no new API contracts, DB migrations, or notification templates. | Execute directly in an isolated feature worktree (`.worktrees/<sanitized-branch>`) (Fast Path). |
| **Level 2: Coordinator + Subagents** | **≥ 3 files**, OR new API endpoint / DB migration / notification template / cross-module change within one repo. | Primary agent acts as Coordinator in a feature worktree; delegates broad exploration (`Researcher`) and **MUST** run an independent `Verifier` subagent (`invoke_subagent`) before `gh pr create`. |
| **Level 3: Multi-Agent Team** | **≥ 2 independent domains or repositories** (e.g., backend + frontend UI, or 2+ sibling repos). | Coordinator produces `/plan` (including `## Complexity Triage & Roles`), **waits once for user approval**, spawns parallel `Implementer` workers in isolated workspaces (`git worktree` / `workspace: "share"` / `/teamwork`), and **MUST** run an independent `Verifier` subagent before `gh pr create`. |

> **Hard Gate:** On Level 2 and Level 3 tasks, the Coordinator **MUST NOT** run `gh pr create` until a separate `Verifier` subagent (that did not author the implementation) has verified lint, tests, and docs on the integrated branch.
> **Antigravity Note:** If the user has not invoked `/teamwork` on a Level 3 task, the Coordinator should recommend `/teamwork` during `/plan` or use `invoke_subagent` with `Workspace: "share"` / `"branch"`.

---

## Standard Roles

### 1. Coordinator (Orchestrator)
- **Owns:** Reading the GitHub issue, creating `gh-issue/<id>`, updating `.agents/` submodules, running `/plan` (and stopping for user approval on Level 2/3 plans), decomposing work into non-overlapping tasks, integrating worker changes, updating docs/version/`CHANGELOG.md`, committing, pushing, and opening the PR.
- **Does NOT own:** Writing large blocks of production code on Level 3 tasks when parallel `Implementer` workers are assigned.
- **Hand-off Output:** Approved task breakdown with explicit file/module boundaries and acceptance criteria per worker.

### 2. Researcher (Read-Only Explorer)
- **Owns:** Mapping existing architecture, call sites, dependencies, and conventions before implementation begins.
- **Workspace:** Shared read-only (`inherit`). Never modifies files.
- **Hand-off Output:** Concise summary of relevant file paths, symbol names, constraints, and existing patterns.

### 3. Implementer (Coder)
- **Owns:** Implementing a bounded slice (e.g., one PHP service/API, one JS/UI component, or one test suite) within assigned files/modules, plus running fast local checks (e.g., `composer test:changed`, `composer lint:fix`).
- **Workspace:** Isolated (`git worktree`, or `workspace: "share"` / `"branch"` in Antigravity) whenever multiple Implementers run concurrently.
- **Anti-patterns:** Never opens a PR, merges to `main`, or edits files outside its assigned slice when working in a team.
- **Hand-off Output:** List of modified/created files, summary of changes, and exact local commands run with results.

### 4. Verifier (Independent Tester)
- **Owns:** Running linters, unit/integration tests, and UI/build checks against the **integrated** code without having authored the implementation.
- **Skill:** Load `independent-verification` (`skills/independent-verification/SKILL.md`).
- **Anti-patterns:** Never guesses or extrapolates test status; never silently skips failing checks.
- **Hand-off Output:** Verification report listing exact commands executed, pass/fail counts, and any uncovered gaps.

### 5. Reviewer / Docs
- **Owns:** Reviewing the final diff against `ARCHITECTURE.md`, `TESTING.md`, `DOCUMENTATION.md`, formatting hygiene, version bump, and `CHANGELOG.md`.
- **Skill:** Load `pr-review` (`skills/pr-review/SKILL.md`).
- **Hand-off Output:** Confirmation that docs, changelog, and architectural rules are satisfied (or concrete list of fixes).

---

## Tool Portability Mapping

| Concept | Antigravity | GitHub Copilot / Other Tools |
| --- | --- | --- |
| **Always-on rules** | `AGENTS.md` | `AGENTS.md` / `.github/copilot-instructions.md` |
| **On-demand procedures** | `SKILL.md` (via `.agents/skills.json`) | `SKILL.md` (standard YAML frontmatter) |
| **Planning gate** | `/plan` (or `/grill-me` for unclear specs) | Plan mode / issue breakdown before coding |
| **Subagents (Level 2)** | `invoke_subagent` (`research`, custom roles) | Subagent / background agent delegation |
| **Parallel team (Level 3)** | `/teamwork` (swarm) + `workspace: "share"` | Parallel coding agents in separate `git worktree`s |

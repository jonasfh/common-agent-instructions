---
name: submodule-workflow
description: >-
  Standard workflow for updating .agents/ instruction submodules and propagating changes
  from common-agent-instructions into consuming repositories with proper issue references.
---

# Agent Submodule Workflow

Use this skill when updating `.agents/` instruction submodules in a consuming repository, or when making changes to shared instructions in `common-agent-instructions`.

## 1. Updating Submodules at Task Startup (Consuming Repo)

After creating and checking out your feature branch in the consuming repository:

1. Check out `main` and fast-forward each submodule under `.agents/` (avoid plain `git submodule update` or `git submodule update --remote`, which leave a detached `HEAD`):
   ```bash
   git -C .agents/common-agent-instructions checkout main
   git -C .agents/common-agent-instructions pull --ff-only origin main
   ```
   Repeat for any other submodules under `.agents/` (e.g., `php-agent-instructions`, `node-agent-instructions`, `diagram-agent-instructions`).

2. Check `git status` in the consuming repository. If any submodule pointer changed (`modified: .agents/...`), commit the pointer update in its own commit on the feature branch:
   ```bash
   git add .agents/
   git commit -m "chore(agents): update .agents submodule pointers (#<consuming-issue-id>)"
   ```
   - If the submodule update brings in a specific upstream change you are adopting, include the upstream reference in the header/footer (e.g. `Refs: jonasfh/common-agent-instructions#<upstream-id>`).

## 2. Modifying Shared Instructions (`common-agent-instructions`)

When a task requires updating shared workflows, roles, or skills:

1. **Create a dedicated issue** in `jonasfh/common-agent-instructions` (or use an existing one in that repo).
2. Follow `git-workflow` inside `.agents/common-agent-instructions`:
   - Check `git status`, `git fetch origin --prune`, `git checkout main`, `git pull --ff-only origin main`.
   - Create a branch `<type>/<description>-<id>` (e.g., `feat/git-workflow-14`).
3. Implement, test, commit with Conventional Commits (`Closes #<id>`), push, and open a PR in `jonasfh/common-agent-instructions`.
4. **Stop and wait for merge** (do not auto-merge).
5. **Back in the consuming repository**:
   - Pull the merged `main` into `.agents/common-agent-instructions` (`git -C .agents/common-agent-instructions checkout main && git -C .agents/common-agent-instructions pull --ff-only origin main`).
   - Commit the updated submodule pointer on your consuming feature branch, referencing the `common-agent-instructions` issue:
     ```text
     chore(agents): update common-agent-instructions submodule (jonasfh/common-agent-instructions#<id>)

     Refs: jonasfh/common-agent-instructions#<id>
     ```

---
name: git-workflow
description: >-
  Safe git startup, branch creation, and commit/push hygiene before starting any task.
  Ensures a clean working tree, fast-forwards main from origin, creates a properly named
  feature branch, and prevents accidental commits or force-pushes to main.
---

# Git Workflow & Safe Branch Handling

Run this startup sequence **before** modifying any files on a new task.

## 1. Pre-Flight Working Tree Check

Inspect the current branch and working tree:

```bash
git status --short --branch
git branch --show-current
```

- **If the working tree is dirty** (modified, staged, or untracked files that do not belong to the new task):
  - **Stop and ask the user** whether to commit them to the current branch, stash them, or discard them.
  - Never silently discard changes (`git reset --hard` / `git checkout --`) and never carry unrelated dirty changes onto a new feature branch.

## 2. Fetch & Keep `main` Clean

Keep the root checkout on `main` as a clean base (do not check out feature branches directly in the root checkout when parallel sessions may run):

```bash
git fetch origin --prune
git pull --ff-only origin main   # when in the root checkout on main
```

- If `git pull --ff-only origin main` fails because local `main` has diverged, **stop and report** to the user rather than creating a merge commit or force-resetting.
- If the repository uses `master` instead of `main`, substitute `master`.

## 3. Create an Isolated Worktree & Feature Branch

Create a dedicated worktree under `.worktrees/<sanitized-branch>` (replacing `/` with `-`) off `origin/main` using `<type>/<description>-<issue-nr>`:

```bash
# Preferred when ./dev wt is available:
./dev wt new <type>/<description>-<issue-nr> origin/main

# Or with plain git (and submodules if present):
git worktree add -b <type>/<description>-<issue-nr> .worktrees/<sanitized-branch> origin/main
git -C .worktrees/<sanitized-branch> submodule update --init --recursive
```

- If the session is already running inside a task worktree, stay in that worktree.
- **Examples**: `feat/git-workflow-14`, `fix/ble-reconnect-87`, `docs/readme-links-21`.
- **Security / Dependabot alerts**: `sec-<ids>-<short-desc>` or `dep-<ids>-<short-desc>`.
- **Fallback (no issue ID)**: `<type>/<description>` (only when a repository explicitly does not track work via issues).

## 4. Guardrails During Work

- **Never commit directly to `main`**: Verify `git branch --show-current` before running `git commit` or `git push`.
- **Never force-push `main`**: Use `git push --force-with-lease` only on your own feature branch when explicitly needed (e.g., after an intentional rebase).
- **Separate concerns**: Keep unrelated fixes or different issue numbers on separate branches and commits.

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

## 2. Fetch & Fast-Forward `main`

Always refresh remote refs and update local `main` using `--ff-only`:

```bash
git fetch origin --prune
git checkout main
git pull --ff-only origin main
```

- If `git pull --ff-only origin main` fails because local `main` has diverged, **stop and report** to the user rather than creating a merge commit or force-resetting.
- If the repository uses `master` instead of `main`, substitute `master`.

## 3. Create a Feature Branch

Branch off the updated `main` using `<type>/<description>-<issue-nr>`:

```bash
git checkout -b <type>/<description>-<issue-nr>
```

- **Examples**: `feat/git-workflow-14`, `fix/ble-reconnect-87`, `docs/readme-links-21`.
- **Security / Dependabot alerts**: `sec-<ids>-<short-desc>` or `dep-<ids>-<short-desc>`.
- **Fallback (no issue ID)**: `<type>/<description>` (only when a repository explicitly does not track work via issues).

## 4. Guardrails During Work

- **Never commit directly to `main`**: Verify `git branch --show-current` before running `git commit` or `git push`.
- **Never force-push `main`**: Use `git push --force-with-lease` only on your own feature branch when explicitly needed (e.g., after an intentional rebase).
- **Separate concerns**: Keep unrelated fixes or different issue numbers on separate branches and commits.

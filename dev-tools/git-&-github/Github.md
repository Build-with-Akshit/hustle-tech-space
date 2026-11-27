# Git & GitHub Notes

> **Reference Tutorial:** These notes and visual diagram were created from **[Complete Git and GitHub Tutorial for Beginners – Kunal Kushwaha](https://youtu.be/apGV9Kg7ics)** (`https://youtu.be/apGV9Kg7ics`).
>
> [⬅️ Back to Repository Index](../../README.md)

---

## Table of Contents

- [Visual Workflow Diagram](#visual-workflow-diagram)
- [1. Setup & Inspect](#1-setup--inspect)
- [2. Core Local Workflow](#2-core-local-workflow)
- [3. Remote Repositories & Fork Sync (`origin` vs `upstream`)](#3-remote-repositories--fork-sync-origin-vs-upstream)
- [4. Branching & Golden PR Rule](#4-branching--golden-pr-rule)
- [5. Merge, HEAD & Conflicts](#5-merge-head--conflicts)
- [6. Squash Commits (Interactive Rebase)](#6-squash-commits-interactive-rebase)
- [7. Open Source Pull Request (PR) Flow](#7-open-source-pull-request-pr-flow)
- [References & Credits](#references--credits)

---

## Visual Workflow Diagram

![Git Notes Visual Diagram](./git-notes.png)

*(Full-resolution image: [`git-notes.png`](./git-notes.png))*

---

## 1. Setup & Inspect

Commands used for initial Git configuration, starting/cloning a repo, and inspecting repo state:

```bash
# First-time setup
git config --global user.name "<your-name>"
git config --global user.email "<your-email>"

# Initialize or download a repository
git init                  # Initialize a new local Git repository
git clone <repo-url>      # Clone an existing remote repository

# Inspect status, history & remotes
git status                # Check untracked, modified, and staged files
git log                   # View commit history and commit hashes
git remote -v             # Verify linked remote URLs (origin & upstream)
```

---

## 2. Core Local Workflow

Understanding how files move between **Untracked**, **Staged**, **Backstage (Stash)**, and **Committed (Local)** states:

### A. Untracked ↔ Staged
- **Untracked:** Newly created files not yet tracked by Git.
- **Stage changes:** Move all modified/new files to the staging area before committing.
- **Unstage changes:** Remove a file from the staging area without losing your edits.

```bash
git add -A                      # Stage all changes across the repository
git add .                       # Stage changes in the current directory
git restore --staged <file>     # Unstage a specific file
```

### B. Backstage (Stash)
Use stash when you want to temporarily set aside uncommitted work without making a commit (for example, to switch branches).

```bash
git stash          # Move current changes backstage
git stash pop      # Re-apply the latest stashed changes and remove from stash
git stash clear    # Permanently discard all stashed changes (send to void)
```

### C. Committed (Local History) & Reset
- Committing saves a snapshot of staged changes into your local Git history.
- Resetting moves your branch history back to a previous commit `<hash>`.

```bash
git commit -m "<commit-message>"   # Save staged changes to local history
git reset <hash>                   # Revert commit pointer back to a specific commit hash
```

---

## 3. Remote Repositories & Fork Sync (`origin` vs `upstream`)

| Remote Name | Meaning |
|-------------|---------|
| `origin` | **Your own** GitHub repository (or your fork) |
| `upstream` | The **original repository** you forked from |

### Working with `origin` (Your Remote Repo)
```bash
git remote add origin <link>       # Connect local repo to your GitHub repo
git push origin <branch>           # Push local branch commits to your remote repo
git push origin <branch> -f        # Force push (use carefully after rebase/squash)
git fetch                          # Download remote changes without merging
```

### Working with `upstream` (Original / Forked-From Repo)
```bash
git remote add upstream <repo-link>   # Link the original repository as upstream
git fetch --all --prune               # Fetch all remotes & remove deleted remote refs
git pull upstream main                # Pull & merge updates from upstream's main branch
```

> **Important Note (from [45:48](https://youtu.be/apGV9Kg7ics?t=2748) in the tutorial):**
> You cannot run `git push upstream <branch>` unless you have write access to the original repository. In open source contributions, always push to **`origin`** and open a Pull Request (PR).

---

## 4. Branching & Golden PR Rule

### Branch Creation
```bash
# Separate commands
git branch <new>
git checkout <new>

# Shortcut (create + switch in one step)
git checkout -b <new>

# Modern alternative
git switch <branch>
git switch -c <new>
```

### Branch Listing
```bash
git branch                 # Show local branches
git branch -r              # Show remote branches (origin, upstream) — or --remotes
git branch -a              # Show all branches (local + remote) — or --all
```

### Reset Branch to Any Point
```bash
git reset --hard upstream/main    # Reset current branch cleanly to match upstream/main
```

### Golden Rule for Pull Requests
> ⭐ **One branch can open only 1 PR until it gets merged.**
>
> **One branch = One feature** — always create a fresh branch for each new feature or bug fix so commits from different tasks don't get mixed into an open PR.

---

## 5. Merge, HEAD & Conflicts

- **`HEAD`:** A pointer that indicates the currently active branch or commit you are on.
- **`git merge <branch>`:** Combines changes from `<branch>` into your current branch.
- **Merge Conflict:** Occurs when the same line(s) in a file are edited differently across two branches being merged.
  - **How to resolve:** Open the conflicted file, choose/edit the final code between conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), then run `git add <file>` and `git commit`.

---

## 6. Squash Commits (Interactive Rebase)

Squashing combines multiple messy/work-in-progress commits into a single clean commit (combining them into the commit just above the squashed ones) before opening a Pull Request:

```bash
git rebase -i <hash>
# or
git rebase --interactive <hash>
```

1. Find the commit hash just before the commits you want to combine (using `git log`).
2. In the interactive editor, keep the topmost commit as `pick` and change the commits below it from `pick` to `squash` (or `s`).
3. Save and write the combined commit message.
4. If the branch was already pushed earlier to your fork, update it with `git push origin <branch> -f`.

---

## 7. Open Source Pull Request (PR) Flow

Complete end-to-end contribution cycle:

```text
Fork (GitHub) → Clone → Add Upstream → Create Branch → Commit → Push (origin) → Open PR
```

1. **Fork** the original repository (`upstream`) to your GitHub account (`origin`).
2. **Clone** your fork: `git clone <your-fork-url>`
3. **Add upstream**: `git remote add upstream <original-repo-url>`
4. **Create a feature branch**: `git checkout -b <feature-branch>` *(1 branch = 1 feature)*
5. **Make edits, stage & commit**: `git add .` → `git commit -m "<message>"`
6. **Sync & clean up commits (if needed)**: `git fetch --all --prune` / `git rebase -i <hash>`
7. **Push to `origin`**: `git push origin <feature-branch>`
8. **Open a Pull Request** on GitHub from your `origin/<feature-branch>` into `upstream/main`.

---

## References & Credits

- **Primary Video Reference:** [Complete Git and GitHub Tutorial](https://youtu.be/apGV9Kg7ics) by **Kunal Kushwaha** (`https://youtu.be/apGV9Kg7ics`)
  - Key topic referenced for upstream push permissions: [Fork & Pull Request workflow (~45:48)](https://youtu.be/apGV9Kg7ics?t=2748)
- **Notes & Visual Diagram:** Created by Akshit for [hustle-tech-space](../../README.md) ([YouTube @sanki_ceo](https://youtube.com/@sanki_ceo))

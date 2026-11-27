# Git & GitHub Notes — Complete Revision

> **Video Walkthrough:** [Watch the full explanation on YouTube](https://youtu.be/uZiRB1JPx00) (`https://youtu.be/uZiRB1JPx00`)
>
> **Learning & Notes Credit:** Learned & created from **[Complete Git and GitHub Tutorial – Kunal Kushwaha](https://youtu.be/apGV9Kg7ics)** (`https://youtu.be/apGV9Kg7ics`)
>
> [⬅️ Back to Repository Index](../../README.md)

---

## Table of Contents

- [Visual Workflow Diagram](#visual-workflow-diagram)
- [The 4 Core Stages of Git](#the-4-core-stages-of-git)
- [1. Setup & Inspect](#1-setup--inspect)
- [2. Core Local Workflow](#2-core-local-workflow)
- [3. Remote Repositories & Fork Sync (`origin` vs `upstream`)](#3-remote-repositories--fork-sync-origin-vs-upstream)
- [4. Branching & Reset](#4-branching--reset)
- [5. Golden Rule for Open Source PRs](#5-golden-rule-for-open-source-prs)
- [6. Merge, HEAD & Conflicts](#6-merge-head--conflicts)
- [7. Squash Commits (Interactive Rebase)](#7-squash-commits-interactive-rebase)
- [8. End-to-End Open Source PR Flow](#8-end-to-end-open-source-pr-flow)
- [References & Credits](#references--credits)

---

## Visual Workflow Diagram

![Git Notes Visual Diagram](./git-notes.png)

*(Full-resolution image: [`git-notes.png`](./git-notes.png))*

---

## The 4 Core Stages of Git

Git tracks your project across **4 main stages**:

| Stage | Location | Meaning |
|-------|----------|---------|
| **1. Untracked** | Local | Files in your folder that Git isn't tracking yet |
| **2. Staged** | Local | Changes marked and ready to be saved in the next commit |
| **3. Committed** | Local | Saved snapshot in your local Git history |
| **4. Pushed** | Remote (GitHub / GitLab) | Commits synced to a remote server repository |

> **Backstage (Stash)** also lives locally — it temporarily holds staged/modified changes off to the side without committing them.
>
> **Tip:** Before you can push any local project to GitHub/GitLab, it must first be a Git repository (`git init`).

---

## 1. Setup & Inspect

Commands for first-time configuration, initializing/cloning repositories, and inspecting state:

```bash
# First-time setup
git config --global user.name "<your-name>"
git config --global user.email "<your-email>"

# Initialize or download a repository
git init                  # Initialize Git tracking in a local project folder
git clone <repo-url>      # Clone an existing remote repository to your system

# Inspect status, history & remotes
git status                # Check untracked, modified, and staged files
git log                   # View commit history and copy commit hashes
git remote -v             # Verify linked remote URLs (origin & upstream)
```

---

## 2. Core Local Workflow

### A. Untracked ↔ Staged
- **Stage changes:** Move new/modified files from Untracked to the Staged area.
- **Unstage changes:** Pull a file back out of the Staged area without deleting your edits.

```bash
git add -A                      # Stage all changes across the repository
git add .                       # Stage changes in the current directory
git restore --staged <file>     # Unstage a specific file
```

### B. Committed (Local History) & Reset
- `-m` stands for **message** — a short description of what changed in that commit.
- `git reset <hash>` moves your commit history back to a specific commit hash.

```bash
git commit -m "<commit-message>"   # Save staged changes into local history
git reset <hash>                   # Move back to an earlier commit hash
```

### C. Backstage (Stash)
Use **Stash** when you are mid-way through a task, don't want to commit half-finished work, and need a clean working folder for something urgent:

```bash
git add .          # Stage the work you want to shelve
git stash          # Send staged changes backstage (clears working directory)
git stash pop      # Bring back the stashed changes from backstage when ready
git stash clear    # Permanently clear backstage (send to void — cannot be undone)
```

---

## 3. Remote Repositories & Fork Sync (`origin` vs `upstream`)

| Remote Name | Meaning |
|-------------|---------|
| `origin` | **Your own** GitHub/GitLab repository (or your forked copy) |
| `upstream` | The **original repository** you forked from |

### Working with `origin` (Your Remote Repo)
```bash
git remote add origin <link>       # Connect your local repo to your remote repo
git remote -v                      # Confirm origin/upstream links are connected
git push origin <branch>           # Push commits (e.g., main, master, or feature branch)
git push origin <branch> -f        # Force push (used after rewriting history like rebase/squash)
git fetch                          # Bring remote changes you don't have locally yet
```

### Working with `upstream` (Original / Forked-From Repo)
When contributing to an open-source repo, you fork it first (creating a copy under your own account), then link the original repo as `upstream`:

```bash
git remote add upstream <repo-link>   # Connect the original repository as upstream
git fetch --all --prune               # Fetch all branches & remove stale deleted-branch refs
git pull upstream main                # Pull and sync directly from upstream's main branch
```

- `--all` fetches updates across all remotes/branches.
- `--prune` avoids keeping useless references to branches that were deleted on the remote.

> **Important Note (from [45:48](https://youtu.be/apGV9Kg7ics?t=2748) in Kunal Kushwaha's tutorial):**
> You can only run `git push upstream <branch>` if you have direct write access to the original repository. For normal open-source contributions, always push to **`origin`** and open a Pull Request (PR).

---

## 4. Branching & Reset

### Branch Creation & Switching
`git branch <new>` creates a branch in the background while keeping you on your current branch; `git checkout` or `git switch` moves you onto it:

```bash
# Step-by-step
git branch <new>
git checkout <new>

# Shortcut (create + switch in one command)
git checkout -b <new>

# Modern alternative (same behavior as checkout)
git switch <new>
git switch -c <new>
```

### Branch Listing
```bash
git branch                 # Show local branches
git branch -r              # Show remote branches (origin, upstream) — or --remotes
git branch -a              # Show all branches (local + remote) — or --all
```

### Reset to Any Point
Use `git log` to find any commit hash, or reset cleanly to `upstream/main`:

```bash
git reset --hard <hash>           # Reset working tree & history to a specific commit (drops later work)
git reset --hard upstream/main    # Reset current branch cleanly to match upstream/main
```

*(Note: `upstream` must already be connected via `git remote add upstream <repo-link>` before resetting to `upstream/main`.)*

---

## 5. Golden Rule for Open Source PRs

> ⭐ **One branch can open only 1 PR until it gets merged.**
>
> **One branch = One feature**

**Why this matters:**
Suppose you create a feature branch, commit, push to `origin`, and open a Pull Request (showing 1 commit). While waiting for that PR to be reviewed/merged, if you make more changes on that **same branch** and push to `origin`, those new commits automatically get added to the **same open PR** until it gets merged. Always create a fresh branch for every separate feature or bug fix.

---

## 6. Merge, HEAD & Conflicts

- **`HEAD`:** Pointer to your currently active branch or commit.
- **`git merge <branch>`:** Combines changes from `<branch>` into your current branch.
- **Merge Conflict:** Happens when the same line(s) are edited differently across two branches. Resolve the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) manually in your editor, then run `git add <file>` and `git commit`.

---

## 7. Squash Commits (Interactive Rebase)

If you made multiple small commits (`commit 1`, `commit 2`, `commit 3`, `commit 4`) and want to combine them into one clean commit (combining them into the commit just above the squashed ones) before or during a PR:

```bash
git rebase -i <hash>
# or
git rebase --interactive <hash>
```

1. Run `git log` and copy the `<hash>` of the commit **just before/below** the commits you want to combine.
2. In the interactive editor, keep the topmost commit as `pick` and change the commits below it to `squash` (or `s`).
3. Save and finalize the combined commit message.
4. If already pushed to your fork, update the remote branch with `git push origin <branch> -f`.

---

## 8. End-to-End Open Source PR Flow

```text
Fork (GitHub) → Clone → Add Upstream → Create Branch → Commit → Test/Verify → Push (origin) → Open PR
```

1. **Fork** the original project (`upstream`) to your GitHub account (`origin`).
2. **Clone** your fork locally: `git clone <your-fork-url>`
3. **Add upstream**: `git remote add upstream <original-repo-url>`
4. **Create a dedicated branch**: `git checkout -b <feature-branch>` *(1 branch = 1 feature)*
5. **Make changes, test, stage & commit**: `git add .` → `git commit -m "<message>"`
6. **Clean up / sync if needed**: `git fetch --all --prune`, `git rebase -i <hash>`
7. **Push to `origin`**: `git push origin <feature-branch>`
8. **Open a Pull Request** on GitHub from `origin/<feature-branch>` to `upstream/main`.

---

## References & Credits

- **Video Walkthrough:** [Git & GitHub Complete Revision](https://youtu.be/uZiRB1JPx00) by **Akshit** ([YouTube @sanki_ceo](https://youtube.com/@sanki_ceo))
- **Learning & Notes Credit:** [Complete Git and GitHub Tutorial](https://youtu.be/apGV9Kg7ics) by **Kunal Kushwaha** (`https://youtu.be/apGV9Kg7ics` — including [45:48](https://youtu.be/apGV9Kg7ics?t=2748) on upstream push permissions)
- **Repository Index:** [hustle-tech-space](../../README.md)

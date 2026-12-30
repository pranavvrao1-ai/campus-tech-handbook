# Branching and Collaboration Guide

This guide explains Git branching, merging, conflict resolution, and GitHub
pull requests using Git Bash on Windows. Refer to
[CONTRIBUTING.md](../CONTRIBUTING.md) for the team's full project rules.

## What Is a Git Branch?

A Git branch is a lightweight, movable pointer to a specific commit in your
repository history. When you create a branch and add new commits, that branch
pointer advances independently without changing other branches.

### Why Teams Use Feature Branches

- **Isolate work in progress:** Incomplete edits stay off `main` until ready.
- **Keep `main` stable:** Teammates can always branch from clean, working code.
- **Enable parallel work:** Multiple contributors can work on separate tasks
  at the same time without overwriting each other.
- **Support peer review:** Isolating each task on a branch makes diffs focused
  and easy to review in a pull request.

## Main vs. Feature Branches

| Aspect | `main` Branch | Feature Branch (`feature/*`) |
| --- | --- | --- |
| Purpose | Shared, stable integration branch | Isolated branch for one task |
| Direct commits | Never commit directly here | All new commits happen here |
| Lifespan | Permanent throughout project | Short-lived; deleted after merge |
| Example | `main` | `feature/branching-guide` |

Always create your feature branch from an up-to-date `main` branch and keep
its scope focused on the files you own.

## Core Branch Commands (Git Bash)

### Listing Branches

View local branches (`*` marks the active branch), or include remote branches:

```bash
git branch
git branch -a
git branch -v
```

### Creating and Switching Branches

Update `main` first, then create and switch to a new feature branch in one
step:

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/my-topic
```

To switch between existing local branches or inspect commit history:

```bash
git switch main
git switch feature/my-topic
git log --oneline --graph --all
```

### Deleting Branches

After a feature branch is merged into `main`, delete the local branch safely
with `-d` (Git prevents deletion if unmerged commits exist):

```bash
git switch main
git pull --ff-only origin main
git branch -d feature/my-topic
```

To also remove a merged branch from GitHub:

```bash
git push origin --delete feature/my-topic
```

Use `git branch -D <branch>` only when you intentionally want to discard
unmerged local work.

## Merging and Fast-Forward Merges

Merging combines commits from one branch into another. Before merging locally,
switch to the target branch (`main`) and verify a clean working tree with
`git status`.

### Fast-Forward Merge

A **fast-forward merge** happens when the target branch has no new commits
since your feature branch diverged. Git simply moves the target branch
pointer forward to match your feature branch without creating a merge commit:

```text
Before: main -> A -> B
                      \
                       C -> D (feature)

After:  main -> A -> B -> C -> D
```

In Git Bash, you can enforce a fast-forward update (for example, when syncing
`main` from `origin`):

```bash
git switch main
git pull --ff-only origin main
```

### Three-Way Merge

If both `main` and your feature branch have new commits since diverging, Git
performs a three-way merge and creates a new merge commit combining both sets
of changes:

```bash
git switch main
git merge feature/my-topic
```

## Merge Conflicts and Safe Resolution

A **merge conflict** occurs when two branches edit the same lines of a file,
or when one branch modifies a file that another branch deleted. Git pauses the
merge and marks the conflicting regions in the file:

```text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> feature/my-topic
```

### Resolving Conflicts Safely

1. Check which files have conflicts:

```bash
git status
```

2. Open each conflicted file and compare both blocks carefully. Never blindly
   delete a teammate's changes.
3. Edit the file to keep the correct combined content and remove all markers
   (`<<<<<<<`, `=======`, and `>>>>>>>`).
4. Verify line lengths, formatting, and tests before staging.
5. Stage the resolved file and complete the merge commit:

```bash
git add docs/example.md
git commit
```

If you need to cancel the merge and return cleanly to the pre-merge state:

```bash
git merge --abort
```

## Pull Requests and Peer Review

A **Pull Request (PR)** proposes merging changes from your feature branch into
another branch on GitHub. It gives teammates a place to inspect diffs, run
automated CI checks, and discuss improvements before merging.

Creating a Pull Request does **not** automatically merge your changes into the
target branch. The merge must be performed separately only after peer review,
approval, and successful CI checks.

### Base vs. Compare Branches

- **Base branch:** The destination branch that will receive your changes
  (for this project, `main`).
- **Compare branch:** Your pushed feature branch containing the new commits
  (for example, `feature/branching-guide`).

### Opening a Pull Request

1. Push your feature branch and set upstream tracking:

```bash
git push -u origin feature/branching-guide
```

2. On GitHub, choose **Compare & pull request** (or **New pull request**).
3. Confirm `base: main` and `compare: feature/branching-guide`.
4. Add a concise title and summary of your work, then click
   **Create pull request**.
5. Wait for GitHub Actions CI checks to finish and verify they pass.

### Peer Review Actions on GitHub

- **Files changed:** Open this tab on a PR to inspect the exact line-by-line
  diff of every modified or added file.
- **Inline comments:** Hover over a specific line in **Files changed** and
  click `+` to leave targeted feedback on that line.
- **Request changes:** Submit this review option when fixes are needed before
  merging.
- **Responding to feedback:** Reply to review comments on GitHub, make the
  fixes locally on the **same** feature branch, commit, and push. Pushing to
  the same branch updates the open PR and re-runs CI automatically.
- **Approval and merge:** Once comments are resolved and CI is green, the
  reviewer submits **Approve**. Merge the PR cleanly into `main` on GitHub
  (never force-push shared branches).

## Concise End-to-End Example

The workflow below shows creating a branch, pushing a PR, pushing a
corrective commit after peer review, and cleaning up after merge:

```bash
# 1. Start from an up-to-date main branch
git switch main
git pull --ff-only origin main
git switch -c feature/branching-guide

# 2. Create your file, verify status, stage, and commit
git status
git add docs/branching-guide.md
git diff --cached
git commit -m "docs: add branching and collaboration guide"

# 3. Push branch and open PR (base: main, compare: feature/branching-guide)
git push -u origin feature/branching-guide

# 4. After peer review requests changes, fix locally on the same branch
git add docs/branching-guide.md
git commit -m "fix: address peer review comments"
git push

# 5. After PR approval and merge on GitHub, sync main and clean up
git switch main
git pull --ff-only origin main
git branch -d feature/branching-guide
```

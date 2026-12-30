# Contributing to Campus Tech Handbook

All team members must follow this workflow using **Git Bash** on Windows.
**Never develop or commit directly on `main`.** All changes must go through
an individual feature branch, pass the local `pre-commit` hook, pass
GitHub Actions CI, and receive an independent peer review approval.

## 1. Clone the Repository

```bash
git clone https://github.com/pranavvrao1-ai/campus-tech-handbook.git
cd campus-tech-handbook
```

## 2. Configure Git Identity

Set your name and email if you have not already configured them globally:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Verify your configuration:

```bash
git config --list --show-origin
```

## 3. Install the Local Pre-Commit Hook

Git hooks are local to each clone. Copy the tracked hook into `.git/hooks`:

```bash
cp hooks/pre-commit .git/hooks/pre-commit
```

On Windows Git Bash, `chmod` is not required.

## 4. Synchronise Local `main` and Create a Feature Branch

Always start from an up-to-date `main` branch:

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/example
```

Replace `feature/example` with your assigned branch name:

- Pranav: `feature/git-commands`
- Shree Lakshmi: `feature/branching-guide`
- Nethan: `feature/quality-gate`
- Nithin: `feature/ci-guide`

## 5. Develop, Stage, and Commit Changes

Edit only the files assigned to you. Keep Markdown and text lines at or
below 80 characters, avoid trailing spaces/tabs, and never include secrets.

Inspect and stage your changes:

```bash
git status
git add docs/your-file.md
git diff --cached
```

Commit your changes (this triggers `.git/hooks/pre-commit`):

```bash
git commit -m "docs: add initial guide"
```

If the hook rejects your commit, fix the reported issue, re-stage the
file with `git add`, and run `git commit` again.

## 6. Push Your Feature Branch

```bash
git push -u origin feature/example
```

## 7. Create a Pull Request

1. Open the repository on GitHub:
   `https://github.com/pranavvrao1-ai/campus-tech-handbook`
2. Click **Compare & pull request** for your pushed branch.
3. Ensure the base branch is `main` and the compare branch is your
   `feature/*` branch.
4. Write a clear title and summary of your changes, then create the PR.
5. Wait for GitHub Actions CI to finish and check its status.

## 8. Peer Review Process

### Review Allocation

- **Pranav** reviews **Shree Lakshmi's** PR.
- **Shree Lakshmi** reviews **Nethan's** PR.
- **Nethan** reviews **Nithin's** PR.
- **Nithin** reviews **Pranav's** PR.

### Reviewing and Requesting Changes

1. Open the assigned Pull Request and inspect the **Files changed** tab.
2. Verify file ownership, clarity, formatting, and CI status.
3. Leave inline review comments on specific lines where improvements are
   needed.
4. Submit your review as **Request changes** if corrections are required.

### Correcting Review Comments

If changes are requested on your PR:

```bash
git switch feature/example
# Edit files to address review feedback
git add <updated-files>
git commit -m "fix: address peer review comments"
git push
```

Pushing to the same branch automatically updates the Pull Request and
re-runs GitHub Actions CI.

### Approving and Merging into `main`

1. Once all review comments are resolved and CI is green, the reviewer
   submits **Approve**.
2. Merge the Pull Request into `main` on GitHub (do not force-push).

## 9. Synchronise Local `main` After Merge

After your PR (or a teammate's PR) is merged on GitHub, update your local
`main` branch:

```bash
git switch main
git pull --ff-only origin main
```

Optionally delete your merged local feature branch:

```bash
git branch -d feature/example
```

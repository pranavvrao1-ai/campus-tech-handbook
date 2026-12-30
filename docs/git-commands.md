# Git Commands Guide

A beginner-friendly reference to everyday Git commands and workflows used
in the Campus Tech Handbook project. For team-specific contribution rules,
see [CONTRIBUTING.md](../CONTRIBUTING.md).

## A. Introduction to Git

**Git** is a distributed **version control system (VCS)** that tracks
changes to files over time. It lets developers save snapshots of a project,
inspect history, undo mistakes, and work in parallel without overwriting
each other's changes.

### Why Developers Use Git

- Keeps a complete history of who changed what and why.
- Allows safe experimentation on isolated branches.
- Makes collaborating across a team predictable and recoverable.
- Works offline for local commits, diffs, and history inspection.

### Git vs GitHub

- **Git** is the command-line tool installed on your computer that manages
  snapshots and history.
- **GitHub** is a cloud platform that hosts Git repositories online and
  adds collaboration features such as pull requests, code reviews, issues,
  and GitHub Actions CI.

### Local vs Remote Repository

- A **local repository** lives on your computer (inside the hidden `.git`
  folder) and stores your working history.
- A **remote repository** (usually named `origin`) is hosted on GitHub and
  acts as the shared copy that team members synchronise with.

## B. Git Configuration

Run these commands once after installing Git to verify the installation and
set the identity recorded on your commits:

```bash
git --version
```

Prints the installed Git version (for example,
`git version 2.55.0.windows.5`).

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Sets the author name and email attached to every commit you create across
repositories on your machine.

```bash
git config --list
```

Displays your active Git settings, including `user.name`, `user.email`,
and repository-level options.

## C. Repository Commands

These commands create a new repository, copy an existing one, or check
which remote URL is connected.

```bash
git init -b main
```

Initialises a new empty local Git repository in the current folder with
`main` as the default branch name. Output confirms creation of the `.git`
directory.

```bash
git clone REPOSITORY_URL
```

Downloads a remote repository, its full commit history, and all branches
into a new local folder. Output reports object counts and automatically
configures `origin` pointing to `REPOSITORY_URL`.

```bash
git remote -v
```

Lists configured remote names along with their `fetch` and `push` URLs,
verifying that your local repo points to the intended GitHub repository.

## D. Working Tree and Staging Area

Git manages local changes across three areas:

1. **Working directory:** The files you actually edit on disk.
2. **Staging area (index):** A preparation zone holding the exact changes
   scheduled for the next commit.
3. **Repository history:** Permanent snapshots saved as commits in `.git`.

```mermaid
flowchart LR
    W[Working Directory] -->|git add| S[Staging Area]
    S -->|git commit| R[Repository History]
    R -->|git push| G[Remote Repository]
```

Key commands for inspecting and staging changes:

```bash
git status
```

Shows the current branch, untracked files, modified files, and staged
changes ready to commit.

```bash
git add filename
```

Stages changes in a single specific file so they will be included in the
next commit.

```bash
git add .
```

Stages all new, modified, and deleted files under the current directory.
Check `git status` first so you do not accidentally stage unintended files.

```bash
git diff
```

Shows line-by-line unstaged changes between your working directory and the
staging area.

```bash
git diff --staged
```

Shows line-by-line staged changes that will be saved in your next commit.

> **Important distinction:** `git add` only places changes into the
> staging area—it does **not** record them in history. `git commit` saves
> the staged snapshot permanently into the repository history.

## E. Commit Commands

```bash
git commit -m "message"
```

Saves everything in the staging area as a new snapshot with the supplied
short summary message and triggers local hooks such as `pre-commit`.

```bash
git log
```

Displays full commit history with commit hashes, authors, dates, and
commit messages.

```bash
git log --oneline
```

Shows a compact one-line summary (short hash + message) for each commit.

```bash
git log --oneline --graph --all
```

Renders an ASCII branch graph across all local and remote-tracking
branches, making merges and parallel work easy to visualise.

### Writing Meaningful Commit Messages

Good messages briefly state *what* changed and *why*:

- Prefer short imperative prefixes such as `docs:`, `fix:`, or `chore:`.
- Example: `docs: add Git commands guide`
- Avoid vague messages such as `update`, `changes`, or `final`.

## F. Branching Commands

A branch is a lightweight movable pointer to a commit. Branches let you
work on a task independently without disrupting `main`.

```bash
git branch
```

Lists local branches and marks the active branch with `*`.

```bash
git branch -a
```

Lists both local branches and remote-tracking branches (such as
`remotes/origin/main`).

```bash
git switch main
```

Switches your working tree to the existing `main` branch.

```bash
git switch -c feature/example
```

Creates a new branch named `feature/example` from your current commit and
switches to it immediately.

```bash
git switch existing-branch
```

Moves to another branch that already exists locally.

```bash
git branch -d branch-name
```

Safely deletes a local branch **only** if its commits have already been
merged.

### Why Use Feature Branches?

When everyone commits directly to `main`, incomplete edits and conflicting
changes break the shared codebase. Feature branches isolate each task so
work can be tested, reviewed, and approved before joining `main`.

## G. Remote Synchronisation

```bash
git fetch origin
```

Downloads the latest commits and branch updates from `origin` into your
remote-tracking branches **without** modifying your local working files.

```bash
git pull --ff-only origin main
```

Fetches and fast-forwards your local `main` branch to match `origin/main`.
Using `--ff-only` refuses to create an accidental merge commit if your
local `main` has diverged.

```bash
git push -u origin feature/example
```

Uploads your new local branch to `origin` and sets up tracking (`-u`) so
future pushes on that branch know their remote target.

```bash
git push
```

Uploads new commits on the current branch to its tracked remote branch.

### `fetch` vs `pull` vs `push`

| Command | Direction | Updates Working Tree? |
| :--- | :--- | :--- |
| `git fetch` | Remote -> Local metadata | No (safe to inspect first) |
| `git pull` | Remote -> Local branch | Yes (fetches and integrates) |
| `git push` | Local branch -> Remote | No (publishes your commits) |

## H. Merging

**Merging** combines commit histories from two branches into one:

```bash
git merge branch-name
```

Brings the changes from `branch-name` into the currently checked-out
branch.

### Types of Merges

- **Fast-forward merge:** When the target branch has no new commits since
  you branched, Git simply moves the branch pointer forward.
- **Three-way merge:** When both branches have new commits, Git combines
  them using their common ancestor and creates a merge commit.

### Merge Conflicts and Resolution

A **merge conflict** occurs when both branches edit the same lines in the
same file. Git pauses the merge and marks the conflicting section with
`<<<<<<<`, `=======`, and `>>>>>>>`.

To resolve a conflict safely:

1. Open the conflicted file and choose or combine the intended lines.
2. Remove all conflict marker lines (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Stage the fixed file with `git add filename`.
4. Complete the merge with `git commit`.

### Syncing After a GitHub PR Merge

After a Pull Request is merged on GitHub, update your local `main`:

```bash
git switch main
git pull --ff-only origin main
```

## I. Pull Request Workflow

A **Pull Request (PR)** is a **GitHub review and integration mechanism**,
not a Git command. It lets teammates inspect proposed changes before they
are merged into `main`.

### Key PR Concepts

- **Base branch:** The destination branch receiving the changes (`main`).
- **Compare branch:** Your pushed feature branch containing new commits.
- **Files changed:** Side-by-side or unified diff of every modified line.
- **Inline review comments:** Feedback left directly on specific lines.
- **Request changes:** Reviewer asks the author to fix issues first.
- **Corrective commits:** New commits pushed to the same feature branch
  to address review comments; the PR updates automatically.
- **Reviewer approval:** Confirmation that the PR is ready to integrate.
- **Explicit merging:** Combining the approved PR into `main` once checks
  pass.

### Complete Development Lifecycle

```mermaid
flowchart LR
    A[Clone] --> B[Branch] --> C[Edit] --> D[Stage] --> E[Commit]
    E --> F[Push] --> G[PR] --> H[Review]
    H -->|Changes Requested| I[Correction] --> E
    H -->|Approved| J[Merge]
```

## J. Practical Team Example

In Campus Tech Handbook, all four students work in parallel inside
separate branches created from an up-to-date `main`:

- **Pranav:** `feature/git-commands` (`docs/git-commands.md`)
- **Shree Lakshmi:** `feature/branching-guide` (`docs/branching-guide.md`)
- **Nethan:** `feature/quality-gate` (`hooks/pre-commit`,
  `docs/quality-gate.md`)
- **Nithin:** `feature/ci-guide` (`.github/workflows/ci.yml`,
  `docs/ci-guide.md`)

Because each student edits only their assigned files on their own branch
and opens a PR for peer review, nobody commits directly to `main` and
merge conflicts stay minimal. For full submission and review steps, see
[CONTRIBUTING.md](../CONTRIBUTING.md).

## K. Common Git Problems

### Nothing to Commit

- **Cause:** Changes were not saved, not staged, or already committed.
- **Fix:** Save files, run `git status`, and stage changes with
  `git add filename` before running `git commit`.

### Authentication Errors

- **Cause:** Expired credentials, wrong account, or missing sign-in.
- **Fix:** Re-authenticate through Git Credential Manager when prompted,
  and verify the remote URL with `git remote -v`. Never store passwords or
  tokens inside repository files.

### Rejected Push

- **Cause:** The remote branch has commits you do not have locally.
- **Fix:** Run `git fetch origin` and integrate remote changes safely
  before pushing again. Avoid force-pushing shared branches.

### Merge Conflicts

- **Cause:** Two branches modified the same lines of the same file.
- **Fix:** Resolve the conflict markers manually, test your changes, run
  `git add filename`, and commit the resolved merge.

### Accidentally Editing `main`

- **Cause:** You started editing files before creating a feature branch.
- **Fix:** If you have **not** committed yet, run
  `git switch -c feature/your-branch` to move your uncommitted changes onto
  a new branch safely.

### Pre-Commit Hook Rejecting a Commit

- **Cause:** A staged `.md` or `.txt` file has trailing whitespace, a line
  over 80 characters, or a pattern matching a credential assignment.
- **Fix:** Read the hook error message, fix the flagged lines, re-stage
  with `git add`, and commit again. Do not bypass the hook.

### Local `main` Is Outdated

- **Cause:** A teammate's PR was merged on GitHub after your last pull.
- **Fix:** Switch to `main` and run `git pull --ff-only origin main`
  before starting new branches.

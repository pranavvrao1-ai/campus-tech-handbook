# Campus Tech Handbook

A collaborative Git and GitHub engineering mini-project built by a
four-member student team. The project demonstrates real-world version
control workflows, local pre-commit quality gates, peer code reviews, and
automated Continuous Integration (CI) using GitHub Actions.

## Aim

To establish and practice a disciplined, production-style Git and GitHub
collaboration workflow with automated quality checks before and after code
integration.

## Objectives

1. Maintain a shared GitHub repository with a protected integration model.
2. Isolate all feature work inside dedicated student feature branches.
3. Enforce formatting, line-length, and secret-detection rules locally via
   a Git `pre-commit` hook.
4. Validate repository structure and baseline content on every push and
   pull request using GitHub Actions CI.
5. Practice structured pull requests, independent peer reviews, corrective
   commits, approvals, and clean merges into `main`.

## Technologies Used

- **Git** (Windows Git Bash) for distributed version control
- **GitHub** for remote hosting, pull requests, and peer review
- **Bash** for the local `pre-commit` quality gate hook
- **GitHub Actions** (`ubuntu-latest`) for automated CI verification
- **Markdown** for engineering documentation

## Main Features

- **Clear File Ownership:** Each team member owns a specific branch and
  documentation/automation scope.
- **Local Pre-Commit Quality Gate:** Automatically checks staged `.md` and
  `.txt` files for trailing whitespace, lines over 80 characters, and
  accidental secret assignments.
- **Automated CI Pipeline:** Runs on every push to any branch and on pull
  requests targeting `main`, verifying required files and comparing
  `project.txt` against `tests/expected.txt`.
- **Cross-Platform Line Endings:** `.gitattributes` enforces `LF` line
  endings for shell hooks, YAML workflows, and text files.

## Directory Structure

```text
campus-tech-handbook/
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions CI workflow
├── docs/
│   └── .gitkeep            # Placeholder for team documentation files
├── hooks/
│   └── pre-commit          # Tracked Bash pre-commit quality gate
├── tests/
│   └── expected.txt        # Expected baseline content for CI diff check
├── .gitattributes          # Line-ending normalization rules
├── .gitignore              # Windows, IDE, temp, and secret exclusions
├── CONTRIBUTING.md         # Step-by-step Git Bash contribution guide
├── README.md               # Project overview and architecture
└── project.txt             # Baseline project status file checked by CI
```

## Team Members and Responsibilities

- **Pranav (Team Leader)**
  - Branch: `feature/git-commands`
  - Assigned file: `docs/git-commands.md`
  - Responsibilities: Initial repository setup, Git/GitHub commands
    documentation, repository coordination, final integration.
- **Shree Lakshmi**
  - Branch: `feature/branching-guide`
  - Assigned file: `docs/branching-guide.md`
  - Responsibilities: Branching, merging, pull requests, and peer
    collaboration documentation.
- **Nethan**
  - Branch: `feature/quality-gate`
  - Assigned files: `hooks/pre-commit`, `docs/quality-gate.md`
  - Responsibilities: Pre-commit quality gate implementation, validation,
    and documentation.
- **Nithin**
  - Branch: `feature/ci-guide`
  - Assigned files: `.github/workflows/ci.yml`, `docs/ci-guide.md`
  - Responsibilities: GitHub Actions CI implementation, CI testing, and
    documentation.

### Peer Review Allocation

- **Pranav** reviews **Shree Lakshmi's** pull request.
- **Shree Lakshmi** reviews **Nethan's** pull request.
- **Nethan** reviews **Nithin's** pull request.
- **Nithin** reviews **Pranav's** pull request.

## Collaborative Development Workflow

```mermaid
flowchart LR
    A[Clone Repo] --> B[Install pre-commit Hook]
    B --> C[Create feature/* Branch]
    C --> D[Edit Assigned Files]
    D --> E[git commit - Hook Runs]
    E -->|Fails| D
    E -->|Passes| F[Push Branch to origin]
    F --> G[Open PR to main]
    G --> H[GitHub Actions CI + Peer Review]
    H -->|Changes Requested| D
    H -->|Approved & CI Green| I[Merge PR into main]
    I --> J[Sync Local main]
```

### Feature Branches

No team member develops directly on `main`. Each student creates their
assigned `feature/*` branch from an up-to-date `main` branch.

### Pull Requests and Peer Review

1. Push the feature branch to `origin`.
2. Open a Pull Request (PR) targeting `main`.
3. The assigned peer reviewer inspects the diff, leaves constructive
   review comments, and requests changes if needed.
4. The author pushes corrective commits to the same feature branch.
5. Once approved and CI passes, the PR is merged into `main`.

## Pre-Commit Quality Gate

The script `hooks/pre-commit` inspects staged `.md` and `.txt` file
snapshots (handling spaces in filenames, renames, and deletions) for:

1. **Formatting:** Rejects trailing spaces or trailing tabs.
2. **Line Length:** Rejects any line longer than 80 characters.
3. **Secret Detection:** Rejects non-empty assignments to `API_KEY`,
   `SECRET_KEY`, or `ACCESS_TOKEN` without printing the secret value.

## GitHub Actions CI

The workflow `.github/workflows/ci.yml` runs on `ubuntu-latest` for every
push to all branches and for pull requests targeting `main` with
read-only `contents: read` permissions:

1. Checks out the repository with `actions/checkout@v4`.
2. Verifies that all required starter files exist.
3. Runs `diff -u --strip-trailing-cr tests/expected.txt project.txt`.

## Installation Instructions

Open **Git Bash** on Windows and clone the repository:

```bash
git clone https://github.com/pranavvrao1-ai/campus-tech-handbook.git
cd campus-tech-handbook
```

### How to Install the Local Hook

Git hooks inside `.git/hooks/` are not tracked automatically when cloning.
Every team member must install the tracked hook locally after cloning:

```bash
cp hooks/pre-commit .git/hooks/pre-commit
```

On Windows Git Bash, `chmod` is not required for this hook to execute.

## How to Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md) for the complete Windows Git Bash
command reference covering identity setup, branching, committing, pushing,
pull requests, peer reviews, and syncing `main`.

## How to Verify CI

1. Push your branch or open a pull request on GitHub.
2. Open the **Actions** tab in the GitHub repository:
   `https://github.com/pranavvrao1-ai/campus-tech-handbook/actions`
3. Select the latest workflow run and confirm that both the required-files
   check and the `diff` comparison step pass.

## Expected Results

- Valid staged `.md` and `.txt` commits pass `hooks/pre-commit` with exit
  code `0` and print `All text-file checks passed.`.
- Invalid commits (trailing spaces, lines > 80 chars, or non-empty
  secrets) are rejected with exit code `1`.
- Matching `project.txt` and `tests/expected.txt` produce a green GitHub
  Actions CI run; any mismatch fails the CI job.

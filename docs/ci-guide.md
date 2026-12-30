# Continuous Integration (CI) Guide

This guide explains how Continuous Integration (CI) works in the
**Campus Tech Handbook** repository using GitHub Actions. It is written
for BTech students who are learning Git, GitHub, and automated testing.

For team contribution rules, see [CONTRIBUTING.md](../CONTRIBUTING.md).
To view the workflow file itself, open
[.github/workflows/ci.yml](../.github/workflows/ci.yml).

## 1. Introduction to Continuous Integration

**Continuous Integration (CI)** is a software engineering practice where
automated checks run every time developers upload changes to a shared
repository.

In a team project, different students work on different branches at the
same time. Without CI, someone might accidentally delete an important file
or break baseline project data without noticing. CI solves this by running
the same verification steps automatically on every update.

### Why CI Matters for Our Team

- **Early error detection:** Finds missing files or broken content before
  code is merged into `main`.
- **Consistent testing:** Runs in a clean cloud environment instead of
  relying on one student's laptop setup.
- **Safer collaboration:** Gives peer reviewers confidence when approving
  pull requests.

## 2. What Is GitHub Actions?

**GitHub Actions** is the built-in automation platform inside GitHub. It
watches your repository for events (such as a `git push` or a pull request)
and runs a list of commands on a virtual machine hosted by GitHub.

Each automation is defined as a **workflow** written in a YAML (`.yml`)
file inside the `.github/workflows/` directory. In our repository, that
file is `.github/workflows/ci.yml`.

## 3. Structure of the CI Workflow YAML File

YAML uses indentation (spaces, not tabs) to organize settings. Our
workflow file `.github/workflows/ci.yml` has four main top-level sections:

```yaml
name: Campus Tech Handbook CI

on:
  push:
    branches:
      - "**"
  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  verify:
    name: Verify Repository and Content
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
```

Here is what each top-level key does:

- **`name`:** Sets the display title (`Campus Tech Handbook CI`) shown in
  the GitHub **Actions** tab.
- **`on`:** Defines which GitHub events start the workflow.
- **`permissions`:** Limits what the workflow token can do. Setting
  `contents: read` gives read-only access to repository files for safety.
- **`jobs`:** Groups the tasks to run. Our workflow has one job named
  `verify` (**Verify Repository and Content**).
- **`steps`:** Lists the tasks inside a job in order. A step uses either
  `uses:` (a reusable GitHub Action) or `run:` (a shell command).

## 4. Workflow Triggers: `push` and `pull_request`

Triggers tell GitHub Actions *when* to start running the workflow:

```yaml
on:
  push:
    branches:
      - "**"
  pull_request:
    branches:
      - main
```

- **`push` (`"**"`):** Runs whenever any commit is pushed to any branch,
  including `main` and nested feature branches like `feature/ci-guide`.
  The `"**"` pattern is quoted because `*` is a special character in YAML.
- **`pull_request` (`main`):** Runs when a pull request targeting `main` is
  opened, updated with new commits, or reopened.

> Note: Pushing to an open pull request branch in the same repository
> triggers both a `push` run and a `pull_request` run in the Actions tab.

For example, when you run these Git Bash commands on your branch:

```bash
git add docs/ci-guide.md
git commit -m "docs: add CI guide"
git push -u origin feature/ci-guide
```

GitHub automatically starts a `push` workflow run for `feature/ci-guide`.
When you later open a pull request into `main`, it also runs for the PR.

## 5. GitHub-Hosted Runner and `ubuntu-latest`

A **runner** is the virtual machine that executes your workflow job. Our
workflow specifies:

```yaml
runs-on: ubuntu-latest
```

- **`ubuntu-latest`** tells GitHub to spin up a fresh Linux (Ubuntu)
  virtual machine for each run.
- Because the runner starts clean every time, the checks do not depend on
  your personal Windows setup, installed tools, or local Git hooks.
- Standard Linux commands like `bash`, `for`, and `diff` work out of the
  box on `ubuntu-latest`.

## 6. Checkout Action and Its Purpose

When the `ubuntu-latest` runner starts, its workspace folder is empty. The
very first step downloads your repository files into that workspace:

```yaml
- name: Checkout repository
  uses: actions/checkout@v4
```

- **`uses: actions/checkout@v4`** runs major version 4 of GitHub's official
  checkout action.
- It fetches the exact commit from your branch (or pull request) so later
  steps can inspect `README.md`, `project.txt`, `tests/expected.txt`, and
  all other files in the repository.

## 7. Required-File Validation

The second step checks that none of the essential starter files were
deleted, renamed, or moved:

```yaml
- name: Verify required files exist
  run: |
    required_files=(
      "README.md"
      "CONTRIBUTING.md"
      ".gitignore"
      ".gitattributes"
      "project.txt"
      "docs/.gitkeep"
      "hooks/pre-commit"
      "tests/expected.txt"
      ".github/workflows/ci.yml"
    )
    for file in "${required_files[@]}"; do
      if [ ! -f "$file" ]; then
        echo "Missing required file: $file"
        exit 1
      fi
    done
    echo "All required files are present."
```

How this step works:

1. It stores all 9 required file paths in a Bash array `required_files`.
2. It loops over each path and checks `[ ! -f "$file" ]` (true if the path
   is missing or not a regular file).
3. If any file is missing, it prints `Missing required file: <path>` and
   exits immediately with code `1`, failing the job.
4. If all 9 files exist, it prints `All required files are present.`.

## 8. Comparison Between `project.txt` and `tests/expected.txt`

The third step verifies that `project.txt` still matches the expected
baseline content in `tests/expected.txt`:

```yaml
- name: Compare project.txt against tests/expected.txt
  run: |
    diff -u --strip-trailing-cr tests/expected.txt project.txt
    echo "Content verification passed."
```

- **`diff -u`:** Compares both files and prints a unified diff if they
  differ (showing `-` for expected lines and `+` for changed lines).
- **`--strip-trailing-cr`:** Ignores Windows carriage return (`\r`)
  differences so line-ending variations do not cause false failures.
- If both files match, `diff` exits with `0` and the step prints
  `Content verification passed.`.
- If `project.txt` was changed or corrupted, `diff` prints the mismatch
  and exits with `1`, failing the CI job.

## 9. Meaning of Successful (Green) and Failed (Red) CI Results

On GitHub, each workflow run ends with one of two main statuses:

- **Green checkmark (Success):** Every step in `Verify Repository and
  Content` exited with code `0`. All 9 required files exist and
  `project.txt` matches `tests/expected.txt`. The file and content checks
  passed. A peer still needs to review and approve the changes before
  merging.
- **Red cross (Failure):** At least one step exited with a non-zero code
  (such as `1`). Either a required file is missing or `project.txt` differs
  from `tests/expected.txt`. Fix the issue on your feature branch before
  merging into `main`.

## 10. How to View GitHub Actions Execution Logs

Follow these steps to inspect a CI run on GitHub:

1. Open the repository on GitHub and click the **Actions** tab.
2. Under **All workflows**, select **Campus Tech Handbook CI**.
3. Click the workflow run for your branch or pull request commit.
4. Click the job named **Verify Repository and Content**.
5. Expand any step (**Checkout repository**, **Verify required files exist**,
   or **Compare project.txt against tests/expected.txt**) to read its exact
   terminal output.

You can also click **Details** next to the check at the bottom of your pull
request to jump directly to the logs.

## 11. How to Troubleshoot CI Failures

### Case A: `Missing required file: <file>`

- **Cause:** A required file was deleted, moved, or renamed on your branch.
- **Fix:** Restore the missing file from `origin/main` in Git Bash, commit,
  and push:

  ```bash
  git status
  git restore --source=origin/main -- <file>
  git add <file>
  git commit -m "fix: restore required file"
  git push
  ```

### Case B: `diff` Fails on `project.txt` vs. `tests/expected.txt`

- **Cause:** `project.txt` no longer matches `tests/expected.txt`.
- **Fix:** Check the difference locally in Git Bash, restore `project.txt`
  from `origin/main`, and push a corrective commit:

  ```bash
  diff -u --strip-trailing-cr tests/expected.txt project.txt
  git restore --source=origin/main -- project.txt
  git add project.txt
  git commit -m "fix: align project.txt with tests/expected.txt"
  git push
  ```

### Case C: Running the CI Checks Locally Before Pushing

You can test both CI checks in Git Bash before you push:

```bash
(
  for f in README.md CONTRIBUTING.md .gitignore .gitattributes \
    project.txt docs/.gitkeep hooks/pre-commit tests/expected.txt \
    .github/workflows/ci.yml; do
    test -f "$f" || { echo "Missing: $f"; exit 1; }
  done

  diff -u --strip-trailing-cr tests/expected.txt project.txt
)
```

## 12. Conclusion

GitHub Actions in `.github/workflows/ci.yml` protects the
**Campus Tech Handbook** repository by checking required files and
verifying `project.txt` against `tests/expected.txt` on every push and
pull request to `main`. Combined with the local `hooks/pre-commit` quality
gate and peer reviews, CI helps the team keep `main` clean and reliable.

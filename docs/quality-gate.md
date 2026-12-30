# Pre-commit quality gate

Git runs this local check when you run `git commit`, before it creates the
commit. It can catch formatting mistakes and some accidental credentials
before you share a change.

## Install in each clone

From the repository root in Git Bash, check the script and install it.
If you already use a local pre-commit hook, save it before copying.

```bash
bash -n hooks/pre-commit
cp hooks/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

The first command checks Bash syntax. Stop if it reports an error.
Git tracks `hooks/pre-commit`. The copy in `.git/hooks` stays local.
Repeat the installation after pulling an update to the tracked hook.

## Which version does Git check?

Running `git add` saves a snapshot in the index (the staging area).
The hook uses `git diff --cached --name-only -z --diff-filter=ACMR`
to list added, copied, modified and renamed paths. The zero byte between
paths keeps names with spaces intact. Deleted paths are skipped.

For each matching `.md`, `.txt`, `.MD` or `.TXT` path, `git show ":$file"`
reads the entire staged file. Even lines outside the edited section count.
If you stage a long line and then shorten it in your editor, the hook still
sees the long line until you stage the correction.

## Three checks

1. **Trailing whitespace.** Remove spaces and tabs at the end of a line.
   The hook strips a final carriage return to handle Windows line endings.
2. **Line length.** A line of 80 characters passes. At 81 or more, split
   the line at a sensible point and move the rest to the next line.
3. **Possible secrets.** The hook flags non-empty values assigned to
   `API_KEY`, `SECRET_KEY` or `ACCESS_TOKEN` with an equals sign or colon.
   It reports the key name, file and line without printing the value.
   Remove the assignment. In examples, mention only the variable name.
   Other credentials can escape this check, so review your staged changes.

## Recover from a rejected commit

Exit code **0** lets Git continue, including when no matching files are
staged. Exit code **1** blocks the commit. Your edits and staging area
remain available. Read each error, fix the reported line and save the file.

For example, after correcting this guide, run the following commands.

```bash
git add docs/quality-gate.md
git diff --cached -- docs/quality-gate.md
git commit -m "docs: explain the pre-commit quality gate"
```

Use `git add -p` for a partially staged file so unrelated edits stay out.
If the same error persists, inspect the exact snapshot with
`git show :docs/quality-gate.md`.

## Test in a temporary repository

Install the hook in a fresh Git repository with no remote. Stage each
case separately and attempt a commit. Use only a dummy value for the
secret test. Keep test files out of the handbook.

| Staged content | Expected result |
| --- | --- |
| Valid Markdown with an 80-character line | Allow |
| A line ending in a space or tab | Block |
| An 81-character line | Block |
| A non-empty dummy API key assignment | Block |
| Corrected content saved but still unstaged after a failure | Block |
| Corrected content staged again | Allow |

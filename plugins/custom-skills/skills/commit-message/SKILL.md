---
name: commit-message
description: Writes a clear git commit message from the staged changes. Use when the user asks for a commit message, asks to commit, or says "write the commit" or "what should I call this commit".
---

# Commit message writer

## Steps

1. Run `git diff --staged` to see what will be committed. If nothing is staged, run `git status` and ask the user what to stage instead of guessing.
2. Run `git log --oneline -10` and match the repo's existing style (prefixes like `feat:`/`fix:`, capitalization, tense).
3. Write the message:
   - **Subject line**: 50 characters or fewer, imperative mood ("Add", "Fix", "Remove"), no trailing period.
   - **Blank line**, then a **body** only if the change needs explaining. Wrap at 72 characters. Say *why* the change was made and anything surprising, not a file-by-file list of *what* changed.
   - Reference issue numbers if the user mentioned any.
4. Show the message to the user. Commit only if they asked you to commit.

## Examples

Good:
```
Fix crash when config file is empty

An empty file parsed to None, and the loader assumed a dict.
Treat it as an empty config instead.
```

Avoid:
```
Updated files
```

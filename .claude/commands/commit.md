---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git diff:*), Bash(git commit:*), Bash(git log:*)
description: Generate a Conventional Commits message for staged changes and commit after approval
---

## Context

- Current git status: !`git status`
- Staged changes: !`git diff --cached`
- Recent commit style: !`git log -10 --oneline`

## Task

1. If nothing is staged, stop and tell the user to stage with `git add -p` first. Do NOT stage files yourself.

2. Review the staged diff and write a commit message following **Conventional Commits**.

   **Format:**

```
   <type>(<scope>): <subject>

   <optional body>

   <optional footer>
```

**Rules:**

- **type** — one of: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `style`
- **scope** — affected app/package (e.g. `web`, `mobile`, `api`, `ui`, `types`, `config-ts`)
- **subject** — imperative mood, lowercase, no trailing period, ≤72 chars
- **breaking change** — append `!` after type/scope and add `BREAKING CHANGE:` footer
- Match the style of recent commits shown above
- Body only when the "why" isn't obvious from the subject

**Examples:**

```
   feat(web): add login form with email + password
   fix(api): prevent duplicate session on parallel refresh
   chore(mobile): bump expo to 52.0.11
   refactor(ui): consolidate button variants into cva
```

**Breaking change example:**

```
   feat(api)!: switch session cookie to SameSite=strict

   BREAKING CHANGE: existing mobile clients <1.4.0 will fail to authenticate.
```

3. Sanity-check the commit size:
   - If staged changes touch **>15 files** or mix unrelated concerns, warn the user and suggest splitting (by layer / by feature / by concern). Ask whether to proceed anyway.

4. Show the proposed commit message to the user and wait for approval. Allow inline edits to scope/subject before confirming.

5. On approval, run `git commit` with the final message.

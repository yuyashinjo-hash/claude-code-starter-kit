---
description: End-of-session protocol — commit, push, and log a one-line summary
---

Run the end-of-session protocol:

1. Show `git status` so the user can see uncommitted changes.
2. If there are changes, propose a concise commit message (present tense, focus on *why* over *what*) and ask for approval before running `git add` + `git commit`.
3. Run `git push` (only if the branch has an upstream and the user hasn't asked you to wait).
4. Append a 1-line summary to `SESSION_LOG.md` at the project root in the form:
   `- YYYY-MM-DD HH:MM — <one-line summary of what shipped>`
   Create the file if it doesn't exist.
5. If there are notable decisions, learnings, or incidents from this session, offer to write them to `docs/decisions/YYYY-MM-DD.md`.

**Never** use `--no-verify`, `--force`, or `--amend` without explicit user approval.

Close with a 2-3 line summary of what got done this session.

---
description: Convert a rough idea into a ticketed implementation plan (files under docs/)
---

The user is about to describe a feature / refactor / fix. Before writing any code:

1. **Hearing**: Ask 3-5 sharp questions to clarify the intent.
   - What problem does this solve? (Who is the user?)
   - What's the acceptance criteria? (When is it done?)
   - What's explicitly out of scope?
   - Are there existing files/modules that must not break?
   - Is there a deadline?

2. **Spec doc**: Write a short spec to `docs/plans/YYYY-MM-DD-<kebab-title>.md`:
   - **Goal** (1-2 sentences)
   - **Acceptance criteria** (bulleted, testable)
   - **Out of scope**
   - **Files to touch** (with purpose)
   - **Risks** (what could break)

3. **Ticket split**: Break the work into 3-7 sequential tickets. Each ticket has:
   - A one-line title
   - A concrete "done" definition
   - Estimated complexity (S/M/L)

4. **Confirm**: Show the plan to the user. **Do not start implementation** until they approve. Parallel implementation across tickets is forbidden — serial only.

Keep the plan editable. If the user redirects during implementation, update the spec doc first, then code.

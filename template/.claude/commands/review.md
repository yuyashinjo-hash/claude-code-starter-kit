---
description: Pre-commit self-review — security / quality / regression gates
---

Before you approve your own code for commit, run through this checklist.

Report each item as ✅ / ⚠️ / ❌ with a one-line note.

## Security
- [ ] No secrets (API keys, passwords, tokens) in diff
- [ ] No hardcoded absolute paths pointing to the developer's machine
- [ ] User input that touches SQL / shell / HTML is properly escaped/parametrized
- [ ] Auth checks on any new endpoint / route
- [ ] No sensitive data written to logs or error messages

## Correctness
- [ ] All code paths have been mentally executed (happy + edge cases)
- [ ] External API calls have timeouts and error handling
- [ ] Database writes are inside transactions where needed
- [ ] Concurrent access paths are safe (no race conditions)
- [ ] Migrations are reversible OR a rollback plan is noted

## Quality
- [ ] Names describe intent, not type (`unpaidInvoices` not `arr`)
- [ ] No dead code / commented-out code blocks
- [ ] No unnecessary comments (code should be self-documenting; comments only for non-obvious why)
- [ ] Functions are one-screen-or-less OR split for a reason
- [ ] New dependency? Justified and lockfile updated

## Regression risk
- [ ] Tests added or updated for the changed behavior
- [ ] All existing tests still pass locally
- [ ] Manual smoke test done for user-facing changes (UI / CLI output)
- [ ] CHANGELOG / release notes updated if the repo uses them

## Final
Provide a **go / no-go** verdict.
If no-go, state the blockers in priority order.

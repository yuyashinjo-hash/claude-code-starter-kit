# Project — CLAUDE.md

📌 **Purpose**: Your project's tech constitution. Claude Code reads this first.
Keep it ≤300 lines. Move long context to `docs/`.

## Owner Profile

- **Name**: [Your name / team name]
- **Role**: [e.g. Freelance consultant / 2-person startup / Internal tooling team]
- **Primary goals**: [what you're building, in one sentence]
- **Default language**: [ja / en]

Claude Code will use this to calibrate tone and assumptions.

## 🔴 Forbidden (never violate — violations cause incidents)

### Security & auth
- Do not commit `.env`, `credentials.json`, `token*.json`, or any secret file
- Do not log API keys, passwords, or tokens to files or stdout
- When editing auth files, run your credential sync step immediately

### Database & data
- No destructive operations (DROP, DELETE, bulk UPDATE) on production DB without confirmation
- Never change IDs baked into config (calendar IDs, Notion DB IDs, webhook URLs)

### Git
- No `git push --force` to main/master without explicit approval
- No `--no-verify`, `--no-gpg-sign` unless the user asks
- Do not discard uncommitted changes with `git checkout -- .` / `git clean -f` — ask first

### Code
- Do not break existing API paths, DB schema, or public function signatures without approval
- Minimal changes. Don't refactor surrounding code while fixing a bug

## ⚠️ Dev rules (recommended)

- After editing `.py`: run tests (e.g. `pytest -q`)
- Use project-standard auth helpers, don't roll your own flow
- For large features: **requirement hearing → spec doc → ticketed subtasks → serial implementation**

## Autonomous working style

When given a goal:
- Plan the steps yourself, execute to completion
- Ask only when judgment is genuinely needed
- Log progress to your task tracker, not to the user in chat
- If something errors, debug and fix yourself before reporting

## ⚠️ Common pitfalls (learned the hard way)

- **Markdown + PowerShell wildcards**: `*` outside code blocks italicizes. Always fence PowerShell snippets with triple backticks
- **PowerShell paste wrap**: long lines break at invisible wraps. Write to `tmp/*.ps1` and run with `-File` instead of inline
- **Terminal choice**: (fill in your preferred terminal — Cursor / Windows Terminal / iTerm2, etc.)

## Task & memory

- TODOs live in [Notion / Linear / plain `TODO.md` — pick one]
- Session handoff: write a 1-line summary to [shared log] at end of session
- New dependency? Update `requirements.txt` / `package.json` AND your setup script

## File layout (edit to match)

```
.
├── CLAUDE.md           # this file
├── .claude/commands/   # custom slash commands
├── src/                # main code
├── tests/              # pytest / vitest / etc.
├── docs/               # requirements, ADRs
└── scripts/            # one-off scripts, cron jobs
```

## Tech stack

- Language: [Python 3.12 / TypeScript / Go / ...]
- Framework: [FastAPI / Next.js / ...]
- DB: [SQLite / Postgres / ...]
- Deploy: [Vercel / Cloud Run / self-hosted / ...]

## APIs & integrations

List the APIs this project talks to, with auth mechanism and rate-limit notes.

- [Service]: [auth method] — [rate limit / quirks]

## Deploy & env

- Local: `[your dev command]`
- Staging: `[URL / deploy command]`
- Prod: `[URL / deploy command]`

Environment variables live in `.env` (gitignored). Template is `.env.example`.

---

📚 **Tip**: When Claude Code asks "should I do X?" twice about the same thing, add the decision here as a rule. This file grows into your operating manual.

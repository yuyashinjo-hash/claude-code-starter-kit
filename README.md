# Claude Code Starter Kit

> Get productive with Claude Code in 5 minutes — minimal CLAUDE.md + 3 essential slash commands.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Supported version](https://img.shields.io/badge/Claude%20Code-Pro%2FTeam%2FEnterprise-6A3EA1)](https://claude.com/product/claude-code)

**Free & open-source.** If this saves you time, a ⭐ helps.

---

## What you get

A battle-tested minimal setup for Claude Code, distilled from running 200+ sessions across real business automation work.

| File | Purpose |
|------|---------|
| `template/CLAUDE.md` | Minimal but complete starter CLAUDE.md (≈200 lines) — the tech constitution for your project |
| `template/.claude/commands/save.md` | `/save` — end-of-session protocol: commit, push, memory sync, one-line log |
| `template/.claude/commands/plan.md` | `/plan` — convert a rough idea into a ticketed implementation plan |
| `template/.claude/commands/review.md` | `/review` — before-commit review checklist with security/quality gates |

---

## Why a CLAUDE.md starter kit matters

If you've used Claude Code for more than a week, you've probably noticed:

- Every session starts from zero
- The same instructions get repeated across sessions
- Custom slash commands are powerful but writing them from scratch is tedious
- There's no "official" starter — everyone reinvents the wheel

This kit ships what we actually use in production — nothing more, nothing less.

## Setup (5 minutes)

```bash
# 1. Clone (or download ZIP)
git clone https://github.com/shiro-tools/claude-code-starter-kit.git
cd claude-code-starter-kit

# 2. Copy the template into your own project
cp template/CLAUDE.md /path/to/your/project/
cp -r template/.claude /path/to/your/project/

# 3. Edit CLAUDE.md — fill in owner info, forbidden actions, tech stack

# 4. Start Claude Code and try:
#    /save  /plan  /review
```

No external dependencies.

## Prerequisites

- **Claude Code** (Pro, Team, or Enterprise) — <https://claude.com/product/claude-code>
- A git repository (for `/save` to push)

## What's in the box

```
template/
├── CLAUDE.md                      # starter tech constitution
└── .claude/
    └── commands/
        ├── save.md                # /save
        ├── plan.md                # /plan
        └── review.md              # /review
```

## License

MIT — use in any project (personal, commercial, client work). Attribution appreciated but not required.

## Author

**shiro** ([@shiro-tools](https://shirotools.gumroad.com)) — runs a small consultancy that automates paperwork, payments, and staff logistics entirely with Claude Code + GAS.

---

## 🛠 Related Tools

実装ノウハウを公開しています(社員ゼロでAI経営する小規模法人・個人事業主向け):

### 受け取り請求書PDFを Google Drive 標準OCRで全自動管理(GAS実装)

PDFを Drive に置くだけで自動でリネーム・整理・期日リマインドする実装。
完全コード(Code.gs + index.html Webアプリ) + セットアップ手順 + 運用1年で踏んだ罠と対策。
**外部API完全不要・運用コスト¥0/月**:

📝 [社員ゼロ社長の月末請求書地獄を10分で終わらせるGAS実装(note記事)](https://note.com/shiro_tools/n/n7816a8ff1860)

---

## Paid add-ons (optional)

This starter kit is **100% free**. These are **optional paid packages** for teams that want more than a starter:

| Package | Price | What's in it |
|---|---|---|
| [📘 Claude Code Starter Kit (Gumroad)](https://shirotools.gumroad.com/l/mzolhm) | $4.99 | This repo as a polished ZIP + priority email support + early access to new templates |
| [🏢 AI Virtual Organization Template](https://shirotools.gumroad.com/l/kgqzwi) | $49 | 6-department virtual org (secretary / engineering / research / finance / sales-marketing / corporate-planning) with cross-department coordination rules. The "next step" after outgrowing this starter |
| [💰 AI Invoice Manager for Google Workspace](https://shirotools.gumroad.com/l/zmmxo) | $24.99 | PDF → AI-parsed rename → Drive auto-file → Sheets auto-log + reminders |

Buying a paid package helps keep these open-source versions maintained.

## Related articles

- [Claude Code を始めて最初に躓くポイントを全部解決する — 5分セットアップガイド](https://qiita.com/shiro-tools/items/6bb1bb82e1ba833684b5) (Qiita, 日本語)
- [CLAUDE.md が肥大化する本当の原因と、"組織構造"で解決した話](https://qiita.com/shiro-tools/items/4faaf04983e0110505b0) (Qiita, 日本語)

## Contributing

Issues and PRs welcome. Small, opinionated improvements preferred over large rewrites.

## Changelog

- 2026-04-23: v1.0.0 — initial open-source release (extracted from production use)

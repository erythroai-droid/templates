# Agent notes — Scroll Film

Shared entry for Cursor, Claude, Gemini/Antigravity, Grok, and any other agent that reads `AGENTS.md`.

## Demo noindex (mandatory)

This template ships **closed from search indexing** (`robots: noindex`, `X-Robots-Tag`, empty sitemap, demo `robots.txt`). Rule: `.cursor/rules/demo-noindex.mdc`. Repo-wide: `../AGENTS.md`.

Open indexing only on the client’s own production domain — then follow `ai-search-visibility`. Never index `*.erythro.ai` demos.

## Skills (auto-discover)

| Skill | Paths | Use when |
|---|---|---|
| `ai-search-visibility` | `.agents/skills/ai-search-visibility/SKILL.md` (Antigravity / Codex / shared) · `.cursor/skills/…` (Cursor) · `.claude/skills/…` (Claude Code) · `.grok/skills/…` (Grok Build) | Creating or auditing a public site; robots.txt / sitemap / WAF / SEO meta; landing copy for AI citation |

Human-readable copy: `docs/seo/ai-search-visibility-playbook.md`.

Short pointers: `CLAUDE.md`, `GEMINI.md` (Antigravity also loads `.agents/` + this file).

## Stack reminders

See `README.md` and `SITE.md`. Do not regress fonts, the studio frame (StudioBar) + first-seconds metrics, `/Video/` + `/Foto/` gitignore, demo noindex defaults, or shipping llms/OG/analytics.

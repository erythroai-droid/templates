# Erythro templates — agent rules

Read this before editing any template in this repo.

## Demo noindex (mandatory)

All templates and demos deployed under `*.erythro.ai` (or Vercel preview) stay **closed from search indexing**:

- `metadata.robots = { index: false, follow: false }`
- `X-Robots-Tag: noindex, nofollow` on every path
- `public/robots.txt` without `Sitemap:` (crawl allowed so bots can see noindex)
- `app/sitemap.ts` returns `[]`

Cursor rule: `.cursor/rules/demo-noindex.mdc` (also copied into each template).

Open indexing only when the client goes live on **their** domain — then load skill `ai-search-visibility` inside the template folder.

## Templates

| Folder | Pattern |
|---|---|
| `ai-smart-card` | Scroll-assembled product landing (ORA 60A) |
| `scroll-film` | Film-behind-the-page (EMBER) |

Each folder has its own `AGENTS.md`, `README.md`, and `ai-search-visibility` skill.

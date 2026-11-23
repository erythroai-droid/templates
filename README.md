# Erythro templates

Reusable site starters for fast client deploys. Each folder is a self-contained Next.js app you can copy into a new repo.

## Demo noindex (default)

Templates and demos on `*.erythro.ai` stay **closed from search indexing** (`noindex` meta + `X-Robots-Tag`, empty sitemap). Agent rule: `AGENTS.md` and `.cursor/rules/demo-noindex.mdc`.

Open indexing only when the client goes live on their own domain — then use each template’s `ai-search-visibility` skill.

| Template | Use when |
|---|---|
| [**AI Smart Card**](./ai-smart-card) (`ai-smart-card`) | Scroll-assembled product landing (ORA 60A pattern): GSAP pin/scrub frames, phone hero clip, i18n EN/RU/HE/AR + RTL, WhatsApp demo card with ad-source tagging, lead form → n8n, Vercel Analytics + GA4 + Meta Pixel, OG cards, Vercel + `*.erythro.ai` |
| [**Scroll Film**](./scroll-film) (`scroll-film`) | Film-behind-the-page landing (EMBER pattern): a fixed WebP frame film scrubbed by the scroll with scenes scrolling over it, autoplay intro, desktop scroll magnet, photo table gallery, optional footer loop; studio frame for ad traffic (demo strip + portfolio link + WhatsApp CTA), first-seconds metrics (`EngagedVisit` for Meta), i18n EN/RU/HE/AR + RTL |

## Start a new site from a template

```bash
# option A — degit one folder
npx degit erythroai-droid/templates/ai-smart-card my-client-site

# option B — sparse clone
git clone --filter=blob:none --sparse https://github.com/erythroai-droid/templates.git
cd templates
git sparse-checkout set ai-smart-card
```

Then inside the template folder:

```bash
npm install
npm run new-site -- <slug> "<Brand>" "<Model>"
npm run dev
```

See each template’s `README.md` and `SITE.md` for media, i18n, and Vercel/DNS steps.

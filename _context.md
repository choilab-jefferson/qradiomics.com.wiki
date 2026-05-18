# qradiomics.com — Wiki Context

**Project:** Qualia Radiomics website (Hugo static site)
**Repo:** `choilab-jefferson/qradiomics.com`
**Live URL:** https://www.qradiomics.com
**Stack:** Hugo 0.150 + PaperMod theme, GitHub Pages auto-deploy
**Source migration:** WordPress.com XML export → `wordpress-export-to-markdown` → Hugo content/
**Current content:** 52 published posts, 7 projects, 2 standalone pages, ~90 image assets

## Roles
- **PI / Site owner:** Wookjin Choi
- **Domain registration:** WordPress.com (until Nov 2026, then evaluate Cloudflare transfer)
- **CDN / Hosting:** GitHub Pages (Let's Encrypt)

## Layers
- `content/` — site Markdown (52 published posts, 7 projects, profile, cad)
- `static/` — favicon, logo, CNAME for custom domain
- `themes/PaperMod/` — git submodule
- `layouts/shortcodes/` — custom Hugo shortcodes (slideshare)
- `migration/` — one-shot WP→Hugo conversion tooling (regenerable)
- `.github/workflows/hugo.yml` — build & deploy

## Categories (Layer 2)
- [Architecture](architecture) — stack, build pipeline, content conventions
- [Migration](migration) — WP→Hugo conversion runbook, domain cutover plan
- [Content Corpus](content-corpus) — publication-level project context (funding, authorship, prior-work chains) for posts on the site
- [Protocols](protocols) — LLM-Wiki Protocol (canonical lives in nexus repo)

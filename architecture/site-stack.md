---
title: Site Stack
last_updated: 2026-05-17
status: published
---

# Site Stack — Hugo + PaperMod + GitHub Pages

## Stack
| Layer | Component | Version | Source |
|---|---|---|---|
| Content | Markdown (Goldmark with `unsafe: true`) | — | `content/` |
| Theme | [PaperMod](https://github.com/adityatelange/hugo-PaperMod) | submodule pinned | `themes/PaperMod` |
| Engine | Hugo extended | 0.150.0 | `~/.local/bin/hugo` (local), `dpkg` install (CI) |
| CI | GitHub Actions | `actions/configure-pages@v5`, `actions/deploy-pages@v4` | `.github/workflows/hugo.yml` |
| Hosting | GitHub Pages | — | repo Settings → Pages, source = workflow |
| TLS | Let's Encrypt (GitHub-issued) | — | `https_enforced: true` |

## Repo layout
```
qradiomics.com/
├── content/
│   ├── posts/           # 51 published blog posts (+ 2 drafts under _drafts/)
│   ├── projects/        # 7 project pages (including the qradiomics repo page)
│   ├── profile/         # CV page
│   └── cad/             # Lung CAD intro page
├── themes/PaperMod/     # git submodule
├── layouts/shortcodes/
│   └── slideshare.html  # custom SlideShare embed (responsive)
├── static/
│   ├── CNAME            # www.qradiomics.com (custom domain)
│   ├── favicon.ico
│   └── qualia-logo.png
├── hugo.yaml            # site config
├── .github/workflows/
│   └── hugo.yml         # build & deploy
├── migration/           # one-shot WP→Hugo tooling (regenerable)
└── wiki/                # submodule → choilab-jefferson/qradiomics.com.wiki
```

## Build pipeline (CI)
1. Push to `main` triggers `.github/workflows/hugo.yml`.
2. Job `build`:
   - Install Hugo 0.150 (deb) + Dart Sass (snap).
   - Checkout with `submodules: recursive` (PaperMod + wiki).
   - `actions/configure-pages@v5` → outputs `base_url` (e.g. `https://www.qradiomics.com`).
   - `hugo --gc --minify --baseURL "<base_url>/"` → `./public/`.
   - Upload artifact.
3. Job `deploy`: `actions/deploy-pages@v4` publishes artifact to Pages.

**Critical:** the `--baseURL` override on the CLI takes precedence over `hugo.yaml`. Asset URLs in the rendered HTML are derived from this — if `https_enforced` is `false` at build time, the workflow emits `http://` links and HTTPS pages get mixed-content blocks. Always verify `https_enforced: true` *before* triggering a deploy after domain changes.

## Content conventions
- **Page bundles only** — every leaf content node is `<slug>/index.md`. Images live in `<slug>/images/`. This keeps assets co-located and survives slug renames.
- **Frontmatter** — `title`, `date` (ISO with TZ), `categories`, `tags`, optional `cover.image` (relative to bundle).
- **HTML allowed** — `markup.goldmark.renderer.unsafe: true` is on, because the WordPress migration left raw HTML blocks (notably `<p>`, `<img>` with explicit sizing) inside posts.
- **Shortcodes** — see [../migration/wordpress-to-hugo.md](../migration/wordpress-to-hugo.md#shortcode-conversion).

## Local dev
```bash
~/.local/bin/hugo server --buildDrafts        # http://localhost:1313
~/.local/bin/hugo --gc --minify               # production build → public/
```

## Operational gotchas
- Theme upgrades: `git submodule update --remote themes/PaperMod` — PaperMod requires Hugo ≥ a minimum version stated in its `theme.toml`; bump `HUGO_VERSION` in the workflow if needed.
- CNAME file (`static/CNAME`) is copied to `public/CNAME` by Hugo on every build. GitHub Pages reads this to decide which custom domain to serve.
- Custom domain changes require both: (a) `static/CNAME` updated, AND (b) `gh api -X PUT /repos/.../pages -f cname=...` (or UI). The repo's Pages config and the artifact's CNAME must agree, otherwise GitHub serves a 404.

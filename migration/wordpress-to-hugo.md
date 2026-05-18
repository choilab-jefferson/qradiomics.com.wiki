---
title: WordPress → Hugo Conversion Runbook
last_updated: 2026-05-17
status: published
---

# WordPress → Hugo Conversion Runbook

End-to-end log of the WordPress.com → Hugo migration done on 2026-05-17. This page captures the *durable* knowledge: what was chosen, what surprised us, what to do differently next time.

## Decision summary
| Question | Choice | Why |
|---|---|---|
| SSG | **Hugo** (not Astro/Jekyll/Next) | Mature WP-migration ecosystem, single binary, fastest build for ~50 posts, academic-friendly themes |
| Theme | **PaperMod** | Clean, dark/light auto, archives + taxonomies built-in, active maintenance |
| Conversion tool | **`wordpress-export-to-markdown`** (npm) | Handles posts, pages, custom post types; auto-downloads images (`--save-images=all`); preserves frontmatter |
| Repo visibility | **Private** | Pro account covers Pages for private repos; content drafts safer |
| Domain strategy | **Staging on `www.qradiomics.com` first** | WP-hosted apex continues to serve until Nov; zero-downtime user-side switch |

## Pipeline
```
WordPress.com XML export
        │
        ▼  npx wordpress-export-to-markdown (see migration/convert.sh)
migration/output/
    posts/        → content/posts/
    pages/2016-06-22-profile/ → content/profile/
    pages/2014-10-01-cad/ → content/cad/
    custom/jetpack-portfolio/ → content/projects/
        │
        ▼  Hugo build + GitHub Actions
public/  → choilab-jefferson/qradiomics.com (gh-pages artifact)
        │
        ▼  Pages deploy
https://www.qradiomics.com/
```

## Conversion script options (`migration/convert.sh`)
```
npx wordpress-export-to-markdown \
  --wizard=false \
  --input=wordpress-export.xml \
  --output=output \
  --post-folders=true       # → page-bundle layout: <slug>/index.md
  --prefix-date=true        # → date-prefixed folder names
  --date-folders=none
  --save-images=all         # downloads both attached + scraped images
  --timezone=America/New_York
  --include-time=true
  --quote-date=true
  --request-delay=300       # be polite to wordpress.com CDN
```

**Do not** pass `--frontmatter-fields="...,wpId,..."` — the tool only knows a fixed set of "getters". Unknown names abort the run.

## Post-conversion corrections (apply after every re-import)

### 1. PaperMod cover image key
The tool writes `coverImage: "image-3.png"`. PaperMod wants `cover.image`. Run:
```python
re.sub(
  r'^coverImage:\s*"([^"]+)"',
  r'cover:\n  image: "images/\1"\n  alt: ""\n  relative: true',
  content, flags=re.MULTILINE
)
```
(see commit `28e4796` — 5 posts had explicit `coverImage`).

### 2. Profile icons lose width/height
WP renders `<img width=32 height=32>` for inline icons. Markdown image syntax discards these attributes, so 32-pixel social icons render at native 150–500 px. Replace the entire markdown block with raw HTML `<img>` tags carrying explicit `width="32" height="32"`. Keep `markup.goldmark.renderer.unsafe: true` in `hugo.yaml` so the HTML is preserved.

### 3. Shortcode conversion
WP shortcodes are inert in Hugo. The conversion left ~40 stranded shortcodes:

| WP shortcode | Hugo replacement | Layer |
|---|---|---|
| `[slideshare id=N&doc=...]` | `{{< slideshare id="N" >}}` | Custom in `layouts/shortcodes/slideshare.html` (responsive 16:9 iframe to `slideshare.net/slideshow/embed_code/N`) |
| `[embed]youtube_url[/embed]` | `{{< youtube ID >}}` | Hugo built-in |
| `[embed]vimeo_url[/embed]` | `{{< vimeo ID >}}` | Hugo built-in |
| `[youtube=url]` (legacy) | `{{< youtube ID >}}` | Hugo built-in |

Conversion script (re-run after every fresh import): see commit `e1b401e`.

### 4. PDF attachments are not downloaded
`--save-images=all` covers PNG/JPG/SVG only. PDFs (CV, posters, MDPI banners) stay as absolute `https://qradiomics.com/wp-content/uploads/...` URLs — they 200 today but will 404 the moment the WP hosting is deactivated. Mirror PDFs locally before cutover:
```bash
# example
curl -sSL -o content/profile/images/wookjin-choi-cv.pdf \
  https://qradiomics.com/wp-content/uploads/2022/04/wookjin-choi-cv.pdf
```
Then patch the markdown link to the bundle-relative `images/...pdf`.

### 5. Old qradiomics.wordpress.com links inside post body
Many posts cross-link siblings via `https://qradiomics.wordpress.com/YYYY/MM/...`. These still resolve today (WP redirects to the new domain) but should be rewritten to `/posts/YYYY-MM-DD-slug/` before cutover, otherwise the new site links externally to a domain that will be gone.

## Build/deploy gotchas

### `--baseURL` from Pages API
The workflow injects `--baseURL "${{ steps.pages.outputs.base_url }}/"`. This **overrides** `hugo.yaml`'s `baseURL`. The Pages API returns `http://` until `https_enforced: true` is set, so every asset URL in the build is HTTP. On HTTPS pages this triggers mixed-content blocks (CSS/JS/images fail silently in some browsers, refuse to load in others). **Always**:
1. Verify custom domain set + verified.
2. Verify `https_enforced: true`.
3. *Then* trigger redeploy (`gh workflow run "Deploy Hugo site to Pages"`).

### Hugo version vs PaperMod
PaperMod's `theme.toml` declares `min_version`. Upgrading the theme submodule without bumping `HUGO_VERSION` in the workflow yields:
```
ERROR  hugo vX.Y.Z or greater is required for hugo-PaperMod to build
```
Fix: bump `HUGO_VERSION` in `.github/workflows/hugo.yml` *and* in any local install scripts.

### Custom domain change requires three things
- `static/CNAME` file with the new hostname.
- `gh api -X PUT /repos/.../pages -f cname=<host>` (or UI toggle).
- DNS CNAME at the registrar pointing to `<org>.github.io.`.

Missing any one → request to `<host>` resolves to GitHub but hits `<org>.github.io` root (which is empty for orgs without a `<org>.github.io` repo) → user-visible 404.

## What to do *next time* a fresh export is needed
1. Drop new XML at `migration/wordpress-export.xml`.
2. Run `./migration/convert.sh`.
3. Re-apply post-conversion corrections (cover key, icon sizing, shortcodes, PDFs).
4. Diff `content/` against committed state — preserve any manual edits the user made between the two imports.
5. `hugo --gc --minify` locally to validate.
6. Commit + push; the workflow handles the rest.

## Tooling references
- WP exporter: https://github.com/lonekorean/wordpress-export-to-markdown
- Hugo: https://gohugo.io/
- PaperMod: https://github.com/adityatelange/hugo-PaperMod/wiki
- GitHub Pages with Actions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow

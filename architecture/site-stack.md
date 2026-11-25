---
title: Site Stack
last_updated: 2026-11-25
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


---
## Dream Note - 2026-11-25
## Supplementary notes: Site Stack

These notes draw only on what `architecture/site-stack.md` already states. They flag cross-references, internal inconsistencies, and open questions that the page implies but does not resolve.

## Cross-references worth making explicit

- **Shortcode inventory is split across two places.** The page lists `layouts/shortcodes/slideshare.html` as the only custom shortcode and defers conversion details to `../migration/wordpress-to-hugo.md#shortcode-conversion`. Whether other shortcodes exist (theme-provided or otherwise) is undocumented here.
- **The `wiki/` submodule is built into the site checkout.** The workflow checks out with `submodules: recursive`, so the wiki repo (`choilab-jefferson/qradiomics.com.wiki`) is fetched on every CI run alongside PaperMod. The page does not say whether wiki content is intended to be rendered into the site or is only fetched incidentally. The layout shows `wiki/` outside `content/`, which suggests it is not published, but this is not confirmed.
- **`migration/` is described as "regenerable" tooling.** The page does not say what regenerates it or whether it is excluded from the Hugo build. Cross-check against the migration page.

## Internal inconsistencies and drift risks

- **Hugo version is stated in three places with different specificity.** The table says 0.150.0; the pipeline says "Hugo 0.150 (deb)"; the gotchas refer to bumping `HUGO_VERSION` in the workflow. Local installs are at `~/.local/bin/hugo` with no recorded version check against CI. Version skew between local and CI is possible and not guarded against in anything documented here.
- **Hard-coded counts will go stale.** "51 published blog posts (+ 2 drafts)" and "7 project pages" are point-in-time figures. `last_updated` is 2026-05-17, but the page does not say when the counts were taken.
- **PaperMod is "submodule pinned" with no commit or tag recorded.** The Version column does not say which revision is pinned, so the page alone cannot answer "what theme version is deployed?"

## Open questions

1. **Dart Sass via snap in CI.** The build installs Dart Sass with snap, but the page does not say whether any stylesheet actually requires it (PaperMod's default build may not). Undocumented whether this step is necessary.
2. **`https_enforced` timing.** The page warns to verify `https_enforced: true` before deploying after domain changes, but does not give a command or checklist item for verifying it, unlike the `gh api` example given for the CNAME. A matching verification command would make the warning actionable.
3. **Drafts location.** Drafts live under `content/posts/_drafts/`, yet local dev uses `--buildDrafts`. Whether the `_drafts/` directory is excluded from production by front matter (`draft: true`) or by path alone is not stated; the CI command has no draft flag, so exclusion relies on front matter.
4. **TLS row source.** The "Source" for TLS is `https_enforced: true`, which is a Pages setting, not a file. The page does not say where this is recorded or audited.

## Suggested follow-ups

- Record the pinned PaperMod commit and a method for checking local vs. CI Hugo versions.
- Add a verification command for `https_enforced` next to the existing CNAME `gh api` guidance.
- Either date the post/project counts or replace them with a command that derives them.

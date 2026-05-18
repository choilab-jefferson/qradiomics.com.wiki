# Decision Log

## 2026-05-17 — Migration kickoff & first deploy
- Decided: migrate from WordPress.com (paid hosting until Nov 2026) to Hugo + GitHub Pages.
- Chose **Hugo + PaperMod** over Astro (mature WP-migration ecosystem, fast builds, academic-friendly).
- Repo: `choilab-jefferson/qradiomics.com` (private; GitHub Pro covers Pages for private).
- Custom domain: `www.qradiomics.com` for staging; apex `qradiomics.com` to flip after Nov.
- Conversion: `wordpress-export-to-markdown` (npm) → 51 posts, 6 projects, 2 pages, ~90 images.
- HTTPS enforced via Let's Encrypt after domain verification.

## 2026-05-17 — Post-conversion fixes
- Profile icons converted to raw `<img width=32 height=32>` (markdown lost the original WP sizing).
- Downloaded CV PDF locally; removed dependency on WP-hosted asset.
- Removed `/search/` menu entry (no search page configured).
- Replaced default `homeInfoParams` with lab-specific hero + focus areas + quick links.
- Downloaded existing Qualia logo + favicon from the WP site for branding continuity.
- Discovered `--baseURL` from Pages API issues `http://` until `https_enforced` flips → redeployed after enforcing.

## 2026-05-17 — WordPress shortcode rescue
- Created `layouts/shortcodes/slideshare.html` (responsive iframe).
- Converted ~40 inert WP shortcodes (`[slideshare …]`, `[embed]…[/embed]`, `[youtube=…]`) into Hugo shortcodes (custom slideshare + built-in youtube/vimeo).

## 2026-05-17 — Wiki seeded
- Initialized `wiki/` submodule against `choilab-jefferson/qradiomics.com.wiki.git`.
- Seeded Layer-1 entries (`_context.md`, `home.md`, `_sidebar.md`, `log.md`).
- Created `architecture/` and `migration/` categories per Hybrid LLM-Wiki Pattern (bridge page + `_context.md` + topic files).

## 2026-05-18 — Site inventory refresh
- Rechecked the live content tree and aligned wiki summaries with the current site state.
- Current site snapshot: 51 published posts, 7 projects, 2 standalone pages, ~90 image assets.
- Added the `qradiomics` project page to the documented site inventory.

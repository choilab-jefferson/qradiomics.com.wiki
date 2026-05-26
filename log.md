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
- Current site snapshot: 52 published posts, 7 projects, 2 standalone pages, ~90 image assets.
- Added the `qradiomics` project page to the documented site inventory.

## 2026-05-18 — ASTRO 2026 BEST of Physics post + Varian / Pradeep context
- New post: [`/posts/2026-05-18-astro-2026-best-of-physics-oral-acceptance/`](https://www.qradiomics.com/posts/2026-05-18-astro-2026-best-of-physics-oral-acceptance/) — abstract #75557 selected for SS 19 (BEST of Physics), Boston, Sep 28.
- ASTRO 2026 banner downloaded from `astro.confex.com` as cover image; duplicate inline banner removed after PaperMod rendered it twice with TOC sandwiched between.
- Added Pradeep Bhetwal acknowledgement (foundational data-collection + initial-model contributions; departed lab before submission); cited his two 2025 first-author abstracts (AAPM 2025 — *Medical Physics* 52(10):e700597; ASTRO 2025 — *IJROBP* 123(1):e719) as prior work.
- Added Varian funding statement; bidirectional cross-link with the 2023 Varian funding post.
- Created **content-corpus** wiki category to hold publication-level project context (funding, authorship, prior-work chain, boilerplate snippets) — first entry: [`content-corpus/astro-2026-cbct-radiomics`](content-corpus/astro-2026-cbct-radiomics.md).

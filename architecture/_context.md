---
title: Architecture — Agent Index
audience: agent
last_updated: 2026-05-17
---

# Architecture (Layer 2)

Site architecture for [qradiomics.com](../_context.md). Pull this before touching the build, deploy pipeline, or content structure.

## Files
- [site-stack.md](site-stack.md) — Hugo + PaperMod stack, content layout, deploy pipeline

## Quick facts
- **SSG:** Hugo 0.150 extended, theme [PaperMod](https://github.com/adityatelange/hugo-PaperMod) via git submodule
- **Hosting:** GitHub Pages (Actions workflow `.github/workflows/hugo.yml`)
- **Custom domain:** `www.qradiomics.com` (HTTPS enforced, Let's Encrypt auto-issued)
- **Content categories:** `posts/` (51), `projects/` (6 jetpack-portfolio), `profile/` (CV), `cad/` (intro)
- **Page bundles:** every post/project is `<slug>/index.md` + `images/` for portability
- **Shortcodes:** `slideshare` custom + Hugo built-in `youtube`/`vimeo`

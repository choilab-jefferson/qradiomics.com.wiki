---
title: Architecture
audience: user
last_updated: 2026-11-14
---

# Architecture

How the qradiomics.com site is built and deployed.

## Topics
- [Site Stack — Hugo + PaperMod + GitHub Pages](architecture/site-stack.md)

---
*Agent entry point: [_context](_context.md)*


---
## Dream Note - 2026-11-14
## Supplementary Notes

This page is an index with a single child topic, so the notes below are limited to what the page itself implies.

### Scope as currently documented

- The only documented topic is the site stack (Hugo, PaperMod theme, GitHub Pages), linked at `architecture/site-stack.md`. The page's description promises coverage of both "built and deployed", but nothing here indicates whether build and deployment are covered together in that one file or are meant to be split into separate topics.
- No other architecture topics are listed. Areas a reader might expect under this heading (content structure, theming and customization, domain and DNS configuration for qradiomics.com, CI/build pipeline) are undocumented here; whether they are covered inside `site-stack.md` or simply absent cannot be determined from this page.

### Open questions

- **Deployment mechanism:** The page names GitHub Pages but does not state how the site is published to it (for example, a CI workflow versus a manual push). Check `architecture/site-stack.md` before assuming either.
- **Custom domain handling:** The page refers to qradiomics.com, but how the custom domain is mapped to GitHub Pages is not described at this level.
- **Audience:** The front matter sets `audience: user`, yet the content is infrastructure-oriented. Confirm whether "user" here means site maintainers or site visitors, since that affects how much implementation detail belongs on this page.

### Cross-references

- The footer points to `_context.md` as the agent entry point. That file is the natural place to record anything that applies across architecture topics, and it should be kept consistent with this index when topics are added.
- `last_updated: 2026-05-17` applies to this index page only; it does not indicate when `architecture/site-stack.md` was last reviewed.

### Maintenance note

When new architecture topics are added, they should be appended to the Topics list with the same link format, and `last_updated` bumped.

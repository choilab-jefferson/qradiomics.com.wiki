---
title: Migration
audience: user
last_updated: 2026-11-18
---

# Migration

WordPress.com → Hugo on GitHub Pages. The story, the tools used, and the plan for the apex-domain cutover.

## Topics
- [WordPress → Hugo conversion runbook](migration/wordpress-to-hugo.md)
- [Domain cutover plan (Nov 2026)](migration/domain-cutover.md)

---
*Agent entry point: [_context](_context.md)*


---
## Dream Note - 2026-11-18
## Supplementary notes on Migration

### What the page implies but does not state

- **Scope is only partly defined.** The page names a source (WordPress.com) and a target (Hugo on GitHub Pages), but does not say what content types are in scope (posts, pages, media, comments, redirects). Whether anything is deliberately left behind is undocumented.
- **Two phases appear to exist.** The title of the second linked topic ("Domain cutover plan (Nov 2026)") suggests the content conversion and the apex-domain switch are separate events, with the cutover scheduled after the conversion work. The page does not state whether the Hugo site is already live at a temporary address in the meantime.
- **The page is a hub, not a record.** It links to two sub-pages but carries no status, owner, or decision log itself. Current status of either topic is undocumented here.

### Open questions

- Which sub-page owns URL preservation and redirects? Moving from WordPress.com to GitHub Pages changes URL behavior, and neither topic title mentions it. It may be covered in one of the linked pages; confirm and, if so, cross-reference it from this hub.
- Does the cutover depend on anything from the conversion runbook (for example, a content-freeze point)? The dependency direction between the two topics is not stated.
- The `last_updated` value is 2026-05-17 while the cutover is planned for November 2026. If the plan changes, this hub page's description ("the plan for the apex-domain cutover") should be updated alongside `migration/domain-cutover.md`.

### Cross-references

- `migration/wordpress-to-hugo.md`: conversion runbook.
- `migration/domain-cutover.md`: cutover plan.
- `_context.md`: agent entry point for the wiki.

### Suggested follow-ups

- Add a one-line status per topic (not started / in progress / done) so readers can tell where the migration stands without opening each page.
- State the audience boundary: the front matter marks this page `audience: user`, so decide whether operational details (credentials, DNS records) belong only in the sub-pages or are intentionally kept out of the user-facing tree.

---
title: Migration — Agent Index
audience: agent
last_updated: 2026-05-17
---

# Migration (Layer 2)

WordPress.com → Hugo + GitHub Pages migration for [qradiomics.com](../_context.md). Read these before re-running conversion, re-importing content, or planning the final cutover.

## Files
- [wordpress-to-hugo.md](wordpress-to-hugo.md) — one-shot conversion runbook, tooling choices, content corrections, shortcode mapping
- [domain-cutover.md](domain-cutover.md) — Nov 2026 DNS transition plan from WP-hosted apex to GitHub Pages

## State (as of 2026-05-17)
- Conversion **complete**: 51 posts, 6 projects, 2 pages, ~90 image assets
- Staging deploy **live** at https://www.qradiomics.com (HTTPS, custom domain verified)
- Original WP site **still serving** apex `qradiomics.com` until Nov 2026
- Cutover **pending** user decision on domain registrar (keep WP / transfer to Cloudflare)

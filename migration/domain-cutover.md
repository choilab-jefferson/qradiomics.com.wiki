---
title: Domain Cutover Plan
last_updated: 2026-05-17
status: planned
---

# Domain Cutover Plan — apex `qradiomics.com` → GitHub Pages

Trigger: WordPress.com paid hosting expires **November 2026**.

## Current state (as of 2026-05-17)

| Hostname | Serves | DNS |
|---|---|---|
| `qradiomics.com` (apex) | WordPress.com site (legacy) | WP-managed |
| `www.qradiomics.com` | GitHub Pages (new Hugo site) | CNAME → `choilab-jefferson.github.io.` |

Domain registration lives at WordPress.com. GitHub org verified ownership of `qradiomics.com` (TXT challenge passed) so *any* subdomain is settable as a custom Pages domain without re-verification.

## Cutover sequence (run no later than late October 2026)

### Step 1 — Mirror PDFs and rewrite old links
Per [wordpress-to-hugo.md](wordpress-to-hugo.md) sections 4 & 5. Once WP hosting is off, any `https://qradiomics.com/wp-content/...` link 404s. Must be done **before** Step 2.

### Step 2 — Switch GitHub Pages custom domain to apex
```bash
# update CNAME file
echo "qradiomics.com" > static/CNAME
git commit -am "Switch custom domain to apex"
git push
# update Pages config
gh api -X PUT /repos/choilab-jefferson/qradiomics.com/pages -f cname=qradiomics.com
```

### Step 3 — Update DNS at registrar
Replace WordPress.com's apex records with GitHub Pages records:
```
@   A      185.199.108.153
@   A      185.199.109.153
@   A      185.199.110.153
@   A      185.199.111.153
@   AAAA   2606:50c0:8000::153
@   AAAA   2606:50c0:8001::153
@   AAAA   2606:50c0:8002::153
@   AAAA   2606:50c0:8003::153
www CNAME  choilab-jefferson.github.io.   (keep — both apex and www should work)
```

### Step 4 — Wait for Let's Encrypt cert
GitHub auto-provisions a new cert covering the apex. 15–30 min typical; up to 24 h worst case. Verify:
```bash
curl -sSI https://qradiomics.com/ | head -3   # should be HTTP/2 200, GitHub.com server
```

### Step 5 — Enforce HTTPS on apex
```bash
gh api -X PUT /repos/choilab-jefferson/qradiomics.com/pages -F https_enforced=true
```
Then trigger a redeploy so all asset URLs are emitted with `https://qradiomics.com/`:
```bash
gh workflow run "Deploy Hugo site to Pages" --repo choilab-jefferson/qradiomics.com --ref main
```

### Step 6 — Cancel WordPress.com hosting plan
Keep the domain registration (or transfer — see below). Cancel only the hosting/Jetpack add-ons.

## Optional: transfer domain off WordPress.com

If the goal is to drop the WordPress account entirely:

| Target registrar | Annual cost | Notes |
|---|---|---|
| **Cloudflare Registrar** | $9.77 (.com at-cost, no markup) | Free DNS, free TLS, recommended |
| **Porkbun** | ~$10 | Free WHOIS privacy |
| **Namecheap** | ~$15 | Familiar UI |

Process:
1. WordPress.com → Unlock domain + get auth code (EPP).
2. Initiate transfer at new registrar with auth code.
3. Approve email from current registrar.
4. ~5 days to complete (ICANN rule).
5. Re-add the GitHub Pages A/AAAA + `www` CNAME at the new registrar's DNS.

**Do this before** WP cancellation if you want zero-DNS-gap.

## Rollback
If anything breaks during Step 3 (DNS change):
- Revert apex DNS to WordPress.com's old records (have them screenshot/copied beforehand).
- `gh api -X PUT /repos/.../pages -f cname=www.qradiomics.com` (back to staging).
- Site continues to serve from `www.qradiomics.com` while problem is diagnosed.

## Pre-cutover checklist
- [ ] All PDFs mirrored into page bundles
- [ ] All `qradiomics.wordpress.com` and bare `qradiomics.com/wp-content/...` links rewritten
- [ ] Content review pass complete (no draft material, no broken images)
- [ ] WordPress.com export taken again (final snapshot, archived locally)
- [ ] DNS TTL lowered to 300s ~24 h before cutover
- [ ] Cert provisioning verified working on `www.` (proves Pages can issue for the zone)

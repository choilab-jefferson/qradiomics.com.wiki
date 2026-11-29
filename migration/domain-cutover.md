---
title: Domain Cutover Plan
last_updated: 2026-11-29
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
Per [wordpress-to-hugo](wordpress-to-hugo.md) sections 4 & 5. Once WP hosting is off, any `https://qradiomics.com/wp-content/...` link 404s. Must be done **before** Step 2.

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


---
## Dream Note - 2026-11-29
## Supplementary notes: Domain Cutover Plan

### Cross-references implied by the plan

- **[wordpress-to-hugo](wordpress-to-hugo.md), sections 4 and 5** are a hard prerequisite for Step 1. The plan cites those sections for PDF mirroring and link rewriting, but does not say where the mirrored files live beyond "page bundles." Confirm the bundle layout there before starting, since the apex switch makes any missed `wp-content` URL a permanent 404.
- The deploy workflow named in Step 5 is **"Deploy Hugo site to Pages"** in `choilab-jefferson/qradiomics.com`. If that workflow is renamed, the `gh workflow run` command in Step 5 breaks silently with a "workflow not found" error.

### Ordering and risk observations

- **Step 2 precedes Step 3, so there is a window where the repo claims the apex but DNS still points at WordPress.** Pages will report a DNS-check failure for the custom domain during that interval. The plan does not say whether this is harmless; it is undocumented what the live `www.` site does in that window (whether it keeps serving or redirects to a not-yet-resolving apex). Worth testing on a throwaway repo before the real cutover.
- **The CNAME file location is unverified here.** Step 2 writes `static/CNAME`, which assumes Hugo copies `static/` to the site root. The plan does not state whether the current deploy already uses this file for `www.qradiomics.com`.
- **Step 5's redeploy exists because asset URLs embed the base URL.** This implies the Hugo `baseURL` (or equivalent) must also be changed from `www.` to the apex. The plan never lists that config change as a step; it is undocumented where `baseURL` is set or when it is updated. Treat this as a likely gap.
- **The pre-cutover checklist's last item** (cert verified on `www.`) is a sanity check on Pages issuance, but it does not prove the apex cert will issue, because apex issuance requires the A/AAAA records to resolve first.

### Open questions

- **Who holds the WordPress.com account credentials and the EPP/auth code?** The transfer path depends on unlocking the domain; nothing in the page names an owner.
- **Transfer vs. stay:** the page recommends Cloudflare but does not record a decision. If transfer is chosen, the ~5-day ICANN window must finish before the November expiry, which pushes the real deadline earlier than "late October." Under that plan, start the transfer well ahead of Step 1.
- **Does the transfer interact with hosting expiry?** The page says to transfer before cancelling hosting for zero DNS gap, but does not state whether the registration itself renews or lapses independently of the hosting plan. Verify in the WordPress.com account.
- **Email:** the page covers web records only. If `qradiomics.com` receives mail (MX records), replacing the apex records or changing DNS provider could disrupt it. MX/SPF/DKIM status is undocumented; check before Step 3.
- **Redirect behavior:** the plan says "both apex and www should work," but does not specify which is canonical or whether one redirects to the other. GitHub Pages handles this automatically for the configured custom domain; the intended canonical host is undocumented.

### Housekeeping

- The page is marked `status: planned` with `last_updated: 2026-05-17`. Update both when any step is executed, and record the actual cutover date and the old WordPress apex records (the rollback section depends on having them saved, but the page does not record where).

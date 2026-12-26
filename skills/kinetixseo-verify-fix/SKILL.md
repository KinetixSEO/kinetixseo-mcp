---
name: kinetixseo-verify-fix
description: After an SEO fix is deployed, re-run the KinetixSEO check that covers it and give a verdict - fixed, not fixed or cannot tell - with the before and after values. Use when someone says they fixed, changed or deployed something on their site and wants to know if it worked. No account and no credits needed.
---

# Verify a fix

Needs the KinetixSEO MCP server connected (see the pack's README). No account, no credits.

## Data it needs

- The domain.
- What was changed, in the user's words ("added a meta description", "unblocked GPTBot").
- The value before the change, if it is in this conversation or a file the user points to. If there is none, say the verdict compares against what the fix should produce, not against a measured before.

## Steps

1. Pick the one check that covers the change:
   - title, meta description, canonical, meta robots or H1: `check_meta_tags`
   - JSON-LD or schema: `check_structured_data`
   - robots.txt, AI crawlers or sitemap: `check_robots_and_sitemap`
   - redirects, http to https, www: `check_redirects`
   - security headers: `check_security_headers`
   - certificate or TLS: `check_ssl_certificate`
   - broken links: `check_broken_links`
   - SPF, DKIM, DMARC or nameservers: `check_dns_health`
   - answer structure, entity consistency or AI crawler access: `check_ai_search_readiness`
   - several of these at once: `start_website_check`, then `get_website_check`
2. Call it with the domain and read the field the fix should have changed.
3. Compare with the before value, or with what the fix should produce.

## Report

One verdict on the first line:

- **Fixed**: the field now shows the intended value. Quote it.
- **Not fixed**: quote what the check still sees, and name the most likely cause (a cache or CDN still serving the old page, the change on a different URL, a plugin overriding it).
- **Cannot tell**: the check failed or does not cover this change. Say which and what would settle it.

Then the before and after values side by side.

## Rules

- These checks read the home page, except `check_redirects`, which takes any URL. For a fix on another page, say so and offer the `kinetixseo-page-audit` skill, which spends credits.
- A cached page is the usual reason for "not fixed" straight after a deploy. Suggest purging the cache and checking again before anyone rewrites the fix.
- Fail closed. An error or empty field is "cannot tell", never "fixed".
- Never call a fix done because the user says it was deployed. The check decides.

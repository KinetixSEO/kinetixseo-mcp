---
name: kinetixseo-site-health
description: Run a free KinetixSEO website check on a domain and turn it into the three fixes that matter most, each with the reason and the exact change. Use when someone asks to check, audit or review a website's SEO or AI search readiness. No account and no credits needed.
---

# Site health: the three fixes that matter most

Needs the KinetixSEO MCP server connected (see the pack's README). No account, no credits.

## Data it needs

- A domain, such as `example.com`. Ask for it if the user did not give one. Do not guess it from the project folder.

## Steps

1. Call `start_website_check` with the domain. It returns a check ID.
2. Call `get_website_check` with that ID. If it is still running, wait about 20 seconds and call it again. Stop after 10 tries and tell the user the check is still running, with the ID, so they can ask again later. If `status` is `failed`, report the `error` it gives and stop; do not start a new check on your own.
3. When it is done, read the SEO health score, the AI search readiness score and the open findings in the order the tool ranks them.
4. For the top three findings, go one level deeper with the matching single check, so the fix names the real value on the page:
   - title, meta description, canonical or H1: `check_meta_tags`
   - JSON-LD: `check_structured_data`
   - robots.txt, AI crawler access or sitemaps: `check_robots_and_sitemap`
   - redirects or http/https/www versions: `check_redirects`
   - HTTPS headers: `check_security_headers`
   - certificate: `check_ssl_certificate`
   - links: `check_broken_links`
   - DNS, SPF, DKIM or DMARC: `check_dns_health`
   - quotability for AI answers: `check_ai_search_readiness`

## Report

Lead with the two scores, then exactly three fixes, most important first. For each fix:

- **What is wrong**, quoting the value the tool found.
- **Why it matters**, in one sentence.
- **The change**, concrete enough to paste: the new tag, the robots.txt line, the redirect rule.

End with one line on how many other findings are open, and offer the `kinetixseo-verify-fix` skill once the user has made a change.

## Rules

- These checks read the home page only. Say so if the user asked about another page, and offer the `kinetixseo-page-audit` skill, which audits any URL but spends credits.
- Fail closed. If a tool returns an error, a timeout or an empty field, write "unknown" for that item and say which tool failed. Never fill a gap with a guess or a typical value.
- `check_ai_search_readiness` measures readiness, not whether AI assistants cite the site. Never present it as a citation rate.
- Propose changes; do not apply them. robots.txt, redirects, canonical tags and DNS records can take a site out of search. Edit those only after the user approves each change.

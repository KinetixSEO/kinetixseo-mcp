---
name: kinetixseo
description: Check any website for SEO and AI search problems, and run SEO audits, keyword research and content briefs on a KinetixSEO account, through the KinetixSEO MCP server.
metadata:
  version: "1.7.0"
---

# KinetixSEO MCP server (skill v1.7.0)

- Endpoint: https://kinetixseo.com/mcp/kinetix
- Transport: Streamable HTTP (JSON-RPC 2.0). There is no SSE endpoint.
- Docs for humans: https://kinetixseo.com/mcp-server
- Server card: https://kinetixseo.com/.well-known/mcp/server-card.json

## Connect

- Claude (claude.ai, desktop app): Settings → Connectors → Add custom connector, paste the endpoint. Choose "Sign in when needed", not "No sign-in", or the account tools will not work.
- Codex: MCP servers → Add server → Streamable HTTP, paste the endpoint, leave token and header fields empty, then Authenticate.
- Claude Code: `claude mcp add --transport http kinetixseo https://kinetixseo.com/mcp/kinetix`, then `/mcp` to sign in.
- Cursor: add `{"mcpServers": {"kinetixseo": {"url": "https://kinetixseo.com/mcp/kinetix"}}}` to `~/.cursor/mcp.json`.
- Kiro (IDE and CLI): the same block in `~/.kiro/settings/mcp.json`. Kiro web and mobile sessions do not run the sign-in.
- Zed: add `{"context_servers": {"kinetixseo": {"url": "https://kinetixseo.com/mcp/kinetix"}}}` to settings.json, then Authenticate.

## Sign-in

The handshake, `tools/list` and the website checks below answer without a token. The account tools answer HTTP 401 with a `WWW-Authenticate` header that points to https://kinetixseo.com/.well-known/oauth-protected-resource/mcp/kinetix. From there: OAuth 2.1, authorization code with PKCE (S256), dynamic client registration, scope `mcp:use`. A person signs in and approves; an agent cannot do that step for them.

## Website checks (no account)

- `start_website_check`: Start KinetixSEO's free website check for a domain: technical SEO health and AI search readiness of the home page, scored, with the open findings ranked by priority. It runs in the background for up to a few minutes; call get_website_check with the ID it returns to read the result. A domain checked in the last 24 hours returns that result straight away. No KinetixSEO account needed. Free: spends no credits.
- `get_website_check`: Read the status and, once done, the result of a check started with start_website_check: the SEO health score, the AI search readiness score, counts by severity and the open findings ranked by priority, each with a recommendation. No KinetixSEO account needed. Free: spends no credits.
- `check_structured_data`: Validate the JSON-LD structured data on a website's home page: parse errors, schema.org types, required properties, breadcrumb and FAQ shape, deprecated types and conflicting ids. No KinetixSEO account needed. A site checked in the last 24 hours gets that stored result. Free: spends no credits.
- `check_meta_tags`: Check a website's home page title and meta description length, canonical tag, meta robots directives, and whether it has a clear H1 that matches the title. No KinetixSEO account needed. A site checked in the last 24 hours gets that stored result. Free: spends no credits.
- `check_robots_and_sitemap`: Validate a website's robots.txt and XML sitemaps: robots.txt syntax, which AI crawlers it allows or blocks, the Sitemap directive, sitemap XML validity, URL counts against the protocol limits, child sitemaps of a sitemap index, and lastmod coverage. No KinetixSEO account needed. A site checked in the last 24 hours gets that stored result. Free: spends no credits.
- `check_security_headers`: Check the HTTP security headers a website's home page sends: HSTS, Content-Security-Policy, X-Frame-Options or frame-ancestors, X-Content-Type-Options, Referrer-Policy, Permissions-Policy and cookie flags. No KinetixSEO account needed. A site checked in the last 24 hours gets that stored result. Free: spends no credits.
- `check_ssl_certificate`: Check a website's TLS setup: certificate expiry and days remaining, chain validity, hostname match, negotiated TLS version, cipher strength, and whether HTTP redirects to HTTPS. No KinetixSEO account needed. A site checked in the last 24 hours gets that stored result. Free: spends no credits.
- `check_dns_health`: Check a domain's DNS: SPF, DKIM and DMARC records, nameserver redundancy, MX records, and common misconfigurations such as multiple SPF records. No KinetixSEO account needed. A site checked in the last 24 hours gets that stored result. Free: spends no credits.
- `check_ai_search_readiness`: Score how ready a website's home page is to be read and quoted by AI search engines such as ChatGPT, Perplexity and Google AI Overviews: citability, brand and entity consistency, structure, AI crawler access and supporting media. It measures readiness, not whether AI assistants actually cite the site. No KinetixSEO account needed. A site checked in the last 24 hours gets that stored result. Free: spends no credits.
- `check_broken_links`: Find broken links on a website's home page: lists the page's links and checks a sample of them live, reporting each one's status, plus target=_blank links missing rel=noopener. No KinetixSEO account needed. A site checked in the last 24 hours gets that stored result. Free: spends no credits.
- `check_redirects`: Trace the redirects of a URL on four versions (http and https, with and without www.), hop by hop up to 10, and report loops, chains, temporary redirects, https-to-http downgrades, meta refreshes, a final page that does not answer 200, and versions that end on different pages. No KinetixSEO account needed. A site checked in the last 24 hours gets that stored result. Free: spends no credits.

## Account tools (sign-in needed)

- `start_url_audit` (spends credits): Start a KinetixSEO SEO and AI-visibility audit for one URL. Returns a job_id; poll get_url_audit with it until the audit is complete. Costs 1 credit per call from the caller's KinetixSEO credit balance.
- `get_url_audit`: Fetch the status and, once complete, the result of an audit started with start_url_audit: the SEO health and AI search readiness scores, the summary, and the open findings ranked by priority, each with a recommendation. result_url opens the full report. Free: spends no credits.
- `start_content_brief` (spends credits): Build a content brief for one of the caller's tracked keywords. Returns immediately; call get_content_brief for the brief once it is built. Rebuilding replaces the keyword's previous brief. Costs 0.31 credits per call from the caller's KinetixSEO credit balance.
- `get_content_brief`: Fetch the content brief for a tracked keyword once start_content_brief has finished building it. Free: spends no credits.
- `start_keyword_research` (spends credits): Run keyword research from up to 10 seed keywords. Returns a research_id; poll get_keyword_research with it for the result. Costs 0.05 credits per call from the caller's KinetixSEO credit balance.
- `get_keyword_research`: Fetch the status and, once complete, the result of a keyword research run started with start_keyword_research. Free: spends no credits.
- `get_backlink_summary`: Fetch the latest stored backlink summary for a domain the caller tracks (total backlinks, referring domains, domain rating). Returns has_data:false if no snapshot exists yet; it never triggers a new fetch. A domain that is not one of the caller's tracked sites returns an error. Free: spends no credits.
- `start_llms_txt_generation` (spends credits): Generate an AI-summarized llms.txt for a domain: crawls the site and summarizes each page. Returns a generation_id; poll get_llms_txt with it for the files. For a free, non-AI llms.txt use https://kinetixseo.com/tools/llms-txt-generator instead. Costs 0.04 credits per call from the caller's KinetixSEO credit balance.
- `get_llms_txt`: Fetch the status and, once complete, the llms.txt and llms-full.txt content of a generation started with start_llms_txt_generation. A file too large to return here is left out (null) and its download URL is given instead. Free: spends no credits.
- `get_geo_citation_status`: Fetch AI visibility (GEO) status for a tracked keyword the caller owns: the training-memory named rate (how often models answering from memory name the site) with per-model detail, the retrieval-grounded citation checks, and the visibility ranking against competitors. has_data:false with a reason means nothing is measured yet: the zeros are not a result. With has_data:true the training-memory rate can still be null when only live-search engines answered; read ground_truth then. by_provider[].mention_reason and competitor_domains[].reasons quote what memory answers said about the site and each competitor (a negative sentiment marks a caveat, not a reason to pick it); the top-level reason only explains has_data:false. Free: spends no credits.
- `list_tracked_sites`: List the sites tracked in the caller's KinetixSEO account: id, domain, label, whether tracking is active, and how many keywords (and GEO keywords) each site tracks. Read-only. Free: spends no credits.
- `list_tracked_keywords`: List the keywords tracked in the caller's KinetixSEO account, optionally for one site (tracked_site_id from list_tracked_sites). Each keyword's id is the tracked_keyword_id that get_geo_citation_status and start_content_brief take. Read-only. Free: spends no credits.

## Limits

- Without a token: 30 tool calls per minute per IP address, and a daily number of website checks shared by everyone without an account. A signed-in account has its own daily number.
- Signed in, tool calls per minute by plan: Free 10, Solo 30, Growth 60, Scale 90, Pro 120.
- Protocol requests (handshake, tools/list): 120 per minute, per account once signed in, per IP address before.
- A site already checked is answered from that check, and costs nothing against the daily number: for 24 hours after a full website check, 24 hours after a single check.

## Paying

An agent cannot pay. When the user wants the full analysis (every finding with a page-specific fix and a re-scan that confirms the fix went live), hand them this link with their domain filled in. They open it and pay themselves:

https://kinetixseo.com/buy?utm_source=mcp&utm_medium=skill&url=<domain>

One analysis, €19, paid once, no subscription. Subscriptions and credit prices: https://kinetixseo.com/pricing

## Rules

- Report only what a tool returned. A finished check carries a `result_url`; give it to the user so they can see the full result.
- Never start a tool that spends credits without the user asking for it. Each such tool says its price in its description.
- A check refused because the daily number is spent is not a site problem. Say so; it can be tried again the next day (UTC), or the user can sign in for their own daily number.

END SKILL v1.7.0

---
name: kinetixseo-page-audit
description: Audit one specific URL (not just the home page) for SEO and AI search readiness with KinetixSEO and turn the findings into a fix list. Use when someone wants a particular page, article or landing page checked before or after publishing. Needs a KinetixSEO account and spends credits, so it confirms the price first.
---

# Page audit for one URL

Needs the KinetixSEO MCP server connected and signed in to a KinetixSEO account. Starting the audit spends credits.

## Data it needs

- The full URL of the page, including `https://`.

## Steps

1. Read the price in the description of `start_url_audit`. Tell the user what it costs and ask for a yes. Do not start without one.
2. On a yes, call `start_url_audit` once with the URL. It returns a `job_id`. One yes is one call: if the call errors or times out, do not call it again. Tell the user and let them decide, so a retry never charges twice.
3. Call `get_url_audit` with the `job_id`. If it is still running, wait about 30 seconds and call again. Stop after 10 tries and give the user the `job_id` to ask about later. Reading the result is free. If `status` is `failed`, report the `error` it gives and stop. Starting again would charge again, so it needs a new yes.
4. When it is complete, read the two scores, the summary and the findings in their ranked order.

## Report

- The SEO health score and the AI search readiness score.
- The findings, most important first, each with what is wrong, why it matters and the change to make. Use the recommendation the tool returns; add the exact code or wording when the page source is available in this project.
- The `result_url`, so the user can open the full report.
- If this is a page in the current project, offer to make the content and markup fixes in the source. Leave robots.txt, redirects and canonical changes to the user.

## Rules

- Never start an audit without a yes from the user for that URL. A yes for one URL is not a yes for the next.
- Fail closed. An error or empty field is "unknown". Never invent a score.
- For a free look at the home page only, use the `kinetixseo-site-health` skill instead.

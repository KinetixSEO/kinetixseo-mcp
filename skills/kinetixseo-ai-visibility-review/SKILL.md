---
name: kinetixseo-ai-visibility-review
description: Weekly review of how often AI models name your site from memory, how often live-search AI engines cite it, and which competitors they name instead and why, from your KinetixSEO account. Use when someone asks whether ChatGPT, Claude, Gemini, Perplexity or Google AI mention or cite their site, or wants their weekly AI visibility update. Needs a KinetixSEO account; spends no credits.
---

# Weekly AI visibility review

Needs the KinetixSEO MCP server connected and signed in to a KinetixSEO account with at least one keyword tracked for AI visibility. Every tool here is free to call.

## Data it needs

- Which site, if the account tracks more than one. Ask; do not pick one.

## Steps

1. Call `list_tracked_sites`. If the account tracks several sites, ask which one.
2. Call `list_tracked_keywords` with that site's `tracked_site_id`. Keep only keywords with `track_geo: true`, `is_active: true` and `parent_keyword_id: null`. The others are not tracked for AI visibility, are paused, or are sub-queries of a keyword you already have.
3. If more than 10 are left, ask whether to review all of them or the 10 the user cares about most.
4. For each keyword, call `get_geo_citation_status` with its `tracked_keyword_id` and read:
   - `has_data`. When it is false, the keyword is not measured yet: report its `reason` and skip it. Its zeros are not a result.
   - `citation_presence_rate`: how often models answering from memory name the site, with per-model detail in `by_provider`. It can be null when only live-search engines answered.
   - `ground_truth`: one entry per live-search engine. For each, the cited share is `window_counts.n_cited` out of `window_counts.n_valid`.
   - `competitor_domains` and their `reasons`: who gets named instead and what the answers said about them.

## Report

- One block per keyword:
  - **Named from memory**: `citation_presence_rate`, or "not measured" when it is null.
  - **Cited by live search**: one line per engine, as "n_cited of n_valid answers". Keep the engines separate, and show n so a 1-of-2 is not read as 50% of a real sample.
  - **Named instead**: the competitor named most often.
- Then the pattern across keywords: the competitor that keeps winning, and the reasons the answers give for picking it, quoted.
- Then up to three actions, each tied to a quoted reason. If answers praise a competitor for published pricing, the action is to publish pricing, not a generic "create better content".
- If the user ran this review before in this conversation or keeps notes in a file, put last week's numbers beside this week's.

## Rules

- Named (from memory) and cited (live search) are different measurements, and each live-search engine is its own measurement. Never add them up or average them into one number.
- A negative sentiment in a reason marks a caveat about that competitor, not a reason the answer picked it.
- Fail closed. A null rate is "not measured", never 0%.
- Do not promise that a change will raise a rate. Say what the answers said and what would address it.

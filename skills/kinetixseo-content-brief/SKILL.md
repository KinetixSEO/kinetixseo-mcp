---
name: kinetixseo-content-brief
description: Build a KinetixSEO content brief for one of your tracked keywords and turn it into an article outline you can write from. Use when someone wants to write or rewrite a page for a keyword they track in KinetixSEO. Needs a KinetixSEO account and spends credits, so it confirms the price first.
---

# Content brief to outline

Needs the KinetixSEO MCP server connected and signed in to a KinetixSEO account with the keyword tracked. Building the brief spends credits; reading it is free.

## Data it needs

- The keyword. It must be one the account tracks: the brief tools take a `tracked_keyword_id`, not free text.

## Steps

1. Call `list_tracked_keywords` and find the keyword. If it is not tracked, say so: the user adds it in KinetixSEO first. Do not pick a near match on their behalf.
2. Call `get_content_brief` with its `tracked_keyword_id`.
   - `status: done`: a brief exists. Note its `fetched_at` and use it. Skip to step 5 unless the user asks for a fresh one: rebuilding costs credits and replaces it.
   - `status: not_built`: there is no brief yet. Go to step 3.
3. Read the price in the description of `start_content_brief`, tell the user and ask for a yes. When a brief exists, say that a rebuild replaces it.
4. On a yes, call `start_content_brief` once. One yes is one call: if it errors, tell the user instead of calling it again. If it answers `reused: true`, a build was already running and nothing was charged; say so. Then call `get_content_brief` about every 20 seconds, at most 10 times, until the brief is new:
   - no brief before: until `status` is `done`
   - a rebuild: until `fetched_at` differs from the one you noted. Until then the tool still returns the old brief with `status: done`; do not present that as the new one.
   If it is not there after 10 tries, say it is still building and stop.
5. Read the brief.

## Report

Build it from these fields only:

- **Verdict first**: `verdict` (pursue, narrow or skip) with the numbers it gives. If it says skip, say so before the outline and ask whether to go on.
- **Format and length**: `suggested_format` and `word_count_target`.
- **Outline**: an H1, then one H2 or H3 per item in `must_cover_topics`, each with one line on what it must answer. Put the direct answer to the main question in the first paragraph under the H1.
- **Questions to answer**: `people_also_ask` and `open_questions` (the questions no ranking page has a heading for). Give each one a heading or a paragraph in the outline.
- **Ways to stand out**: `unique_angles`, with the tool's note that each one is a candidate, not a recommendation.
- **What AI engines search for**: `ai_sub_queries`, when the list is not empty.
- **Evidence to add**: `original_evidence`.
- **Pages analysed**: `serp_urls_analyzed`.

If the user has a page for this keyword in the project, compare it with the outline and list what is missing.

## Rules

- Never build a brief without a yes for that keyword.
- Keep to what the brief says. Do not add statistics or sources that are not in it; mark any place that needs one as "[source needed]".
- Fail closed. A field that is null or empty stays out of the report, with one line saying it is missing. A null field on an older brief fills in when the brief is rebuilt.

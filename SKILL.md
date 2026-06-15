---
name: better-web-search
description: Higher-recall web search workflow for current or hard-to-find web information. Use when the user says to search, Google, look up, browse, verify online, or when built-in web search may miss fresh Chinese pages, product sites, small websites, finance/forum pages, or exact entity combinations. Runs built-in web search, DuckDuckGo, and Chrome Google Search in parallel, then merges and verifies the strongest sources.
---

# Better Web Search

Use this skill to avoid over-trusting one search backend. It is especially important for fresh Chinese web pages, small product sites, exact entity combinations, investment rumors, new product launches, and cases where a normal search engine can find something that built-in search missed.

## Source Configuration

Use `config.yaml` in this skill directory as the default source configuration.

Default source switches:

```yaml
sources:
  builtin_web:
    enabled: true
  duckduckgo:
    enabled: true
  chrome_google:
    enabled: true
```

Respect these switches before starting searches. If a source is disabled, do not use it and do not treat that as a failed search.

Per-request user instructions override `config.yaml`. Examples:

- "Do not use Google" disables `chrome_google` for that request.
- "Only use built-in search and DuckDuckGo" disables `chrome_google` for that request.
- "Use all three sources" enables all configured sources for that request unless a source is technically unavailable.

## Default Workflow

1. Read the configured source switches from `config.yaml`.
2. Apply any per-request source overrides from the user.
3. Start all enabled and allowed sources as parallel discovery paths.
4. Do not wait for one source to fail before starting another. Treat each search backend as an incomplete, independent signal source.
5. If a configured source is unavailable because a tool is not connected, a site blocks automation, or the user forbids that source, record that limitation and continue with the remaining enabled sources.
6. Extract only bounded results from each backend: top 5-10 result titles, URLs, and snippets.
7. Merge and deduplicate result sets by canonical URL and source identity.
8. Rank merged candidates by source quality and cross-source corroboration before opening pages.
9. Open and verify the strongest source pages directly.
10. Clearly label source quality: official/company site, exchange filing, credible media, sell-side report, forum/community, or unverified rumor.
11. If sources conflict, state the conflict and prefer official/company/exchange sources over forum summaries.

## DuckDuckGo Search

Use DuckDuckGo as a parallel search path because it usually does not require a logged-in browser profile.

Procedure:

1. Use an in-app browser or another stateless browser tab; do not require the user's Chrome profile.
2. Navigate to `https://duckduckgo.com/?q=<encoded query>` or `https://duckduckgo.com/html/?q=<encoded query>`.
3. Wait briefly for rendering, usually 1-3 seconds.
4. Extract only bounded results: top 5-10 result titles, URLs, and snippets. Do not dump the whole page.
5. Open promising source pages directly before treating the claim as verified.
6. If DuckDuckGo blocks automation, shows unusual traffic checks, or returns obviously thin results, record the limitation and continue with the other search paths.

## Chrome Google Search

Use Chrome Google Search as a parallel search path with strong recall but higher state dependence. Prefer reusing an existing Google Search tab in Chrome.

Procedure:

1. Use the Chrome skill, not shell `curl`, for Google Search.
2. Connect to Chrome through the Codex Chrome Extension.
3. Look for an existing tab whose title or URL contains Google Search.
4. If found, claim and reuse it by navigating to `https://www.google.com.hk/search?q=<encoded query>&hl=zh-CN&num=10`.
5. If not found, create one Chrome tab and keep it for future search reuse.
6. Wait briefly for rendering, usually 1-3 seconds.
7. Extract only bounded results: top 5-10 result titles, URLs, and snippets. Do not dump the whole page.
8. If Google shows CAPTCHA, unusual traffic, sign-in blocking, or a consent/settings prompt that cannot be handled safely, stop and report it.

Empirical guidance from local testing:

- Chrome extension setup is normally under 1 second once installed.
- Reusing an existing Google tab can complete in roughly 1.5-4 seconds.
- Creating a new Google tab can take roughly 6-9 seconds.
- Pages with AI Overview, settings prompts, or heavy rendering may take longer.
- `curl` to Google Search is not reliable because Google returns JS/security retry pages such as `SG_REL`, `SG_SS`, or `enablejs` instead of normal results.

## Query Strategy

For exact entities, do not only search the listed company name. Expand by entity layer:

- company name and ticker
- product/platform name
- project or asset name
- English and Chinese names
- domain clues
- partner names
- exact phrase variants

Example for a documentation or product-feature link:

- `Claude Code hooks settings.json`
- `site:docs.anthropic.com Claude Code hooks`
- `OpenAI Agents SDK MCP server`
- `site:openai.github.io/openai-agents-python MCP server`
- `GitHub MCP Registry changelog`
- `site:github.blog/changelog MCP Registry`

## Answer Discipline

- Do not treat search snippets as final proof. Use snippets for discovery, then open the source page when the claim matters.
- Distinguish verified facts from forum claims and market rumors.
- When a claim affects investment analysis, report what is confirmed, what is implied, and what still needs verification.
- Provide source links used in the answer.
- If one backend misses a source that another backend finds, mention the discrepancy only when it matters to the answer or to search reliability.

## Do Not

- Do not install third-party Chrome extensions with similar names.
- Do not use DuckDuckGo or Chrome Google Search for high-frequency scraping or many pages of results.
- Do not bypass CAPTCHA or Google safety interstitials.
- Do not rely on forum posts as company confirmation unless no better source exists and the uncertainty is explicitly stated.

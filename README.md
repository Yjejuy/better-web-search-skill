# Better Web Search

## Why This Exists

Built-in web search is convenient, but it can miss pages that ordinary search engines can find. The practical failure mode is usually search-index coverage or freshness, especially for documentation subpages, changelogs, Chinese product docs, and precise `site:` queries.

Observed examples from a small public probe on 2026-06-15:

| Query | Built-in web search | Other search paths found |
| --- | --- | --- |
| `site:docs.anthropic.com Claude Code hooks settings.json` | No visible results in the probe | Claude Code hooks and settings docs |
| `site:openai.github.io/openai-agents-python MCP server` | No visible results in the probe | OpenAI Agents SDK MCP docs |
| `site:github.blog/changelog 2026 MCP Registry` | No visible results in the probe | GitHub Changelog entries about MCP Registry |
| `site:developers.weixin.qq.com miniprogram skyline rendering engine` | No visible results in the probe | WeChat Mini Program Skyline Rendering Engine docs |
| `site:help.aliyun.com bailian MCP` | No visible results in the probe | Alibaba Cloud Model Studio MCP docs |

These examples are not a permanent benchmark. Search results change over time. The point is operational: when the answer depends on fresh docs, smaller sites, Chinese documentation, or exact entity combinations, one search backend is not enough.

A Codex skill for higher-recall parallel web search.

This skill tells Codex to avoid trusting a single search backend. It runs built-in web search, DuckDuckGo, and Chrome Google Search as parallel discovery paths when available, compares and deduplicates the result sets, opens the strongest sources, and labels source quality before answering.

It is especially useful for:

- fresh Chinese web pages
- small product or company sites
- exact entity combinations
- finance and forum discovery
- investment rumors that need source-quality labels
- cases where built-in search misses pages that normal search engines can find

## Install

Copy this directory into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills/better-web-search
cp -R ./* ~/.codex/skills/better-web-search/
```

Then restart Codex or reload skills if your environment supports it.

## Usage

Ask Codex to search, browse, verify online, or look something up. The skill frontmatter is designed to trigger automatically for web-search tasks.

Example:

```text
Search the web and verify whether this company actually announced the product partnership.
```

## What It Does

- Runs built-in web search for broad discovery.
- Runs DuckDuckGo Search as a low-state parallel source.
- Runs Chrome Google Search as a parallel source when Chrome/Google is available and allowed.
- Merges and deduplicates result sets.
- Opens and verifies the strongest sources directly.
- Labels source quality, such as official site, exchange filing, credible media, forum/community, or unverified rumor.
- States conflicts and prefers official/company/exchange sources over forum summaries.

## Configuration

`config.yaml` controls which sources participate in parallel search:

```yaml
sources:
  builtin_web:
    enabled: true
  duckduckgo:
    enabled: true
  chrome_google:
    enabled: true
```

All three sources are enabled by default. Per-request user instructions override the config, for example "do not use Google" or "only use built-in search and DuckDuckGo".

## Safety

The skill does not include API keys, credentials, cookies, or local user paths. It also instructs Codex not to bypass CAPTCHA, not to scrape search engines at high frequency, and not to treat search snippets as final proof.

## License

MIT

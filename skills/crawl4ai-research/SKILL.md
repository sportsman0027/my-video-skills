---
name: crawl4ai-research
description: Bulk-crawl public web pages into clean Markdown/JSON with Crawl4AI for research — competitor/channel/topic research, collecting many pages at once. Use when browser.search/open one-by-one is too slow. Respect robots/ToS, public pages only, no login-wall scraping.
---
# Crawl4AI Research
- Tool: `~/workspace/tools-venv/bin/python -m crawl4ai` / `from crawl4ai import AsyncWebCrawler` (unclecode/crawl4ai, Apache-2.0 + attribution; fork sportsman0027/crawl4ai)
- Public use must credit UncleCode's Crawl4AI project (licence attribution clause).
- Use for: topic research batches, reference-page collection, documentation mirrors. Not for logged-in accounts or bypassing bot walls.
- Installed 2026-12-30 (crawl4ai 0.9.7 + Playwright Chromium in tools-venv). KNOWN FLAW: live crawl test failed in this VM — Chromium navigation dies at the egress proxy tunnel (ERR_TUNNEL_CONNECTION_FAILED) even with proxy_config set; import OK. Re-test before relying on it; browser.search/open remain the working research route.

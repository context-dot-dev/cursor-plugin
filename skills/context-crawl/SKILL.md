---
name: context-crawl
description: Discover URLs or read several linked pages of one site using the signed-in Context.dev extended profile.
---

# Research one site

1. If the relevant URLs are already known, use `scrape` on those pages. Group up to five in `urls`.
2. To discover URLs, call `map` with a bare domain and a small limit, for example `{"domain":"example.org","limit":10}`. Optional `query` ranking costs extra.
3. To read linked pages, call `crawl` with a starting URL and an explicit page budget, for example `{"url":"https://example.org/","limit":5,"depth":2}`. Credits scale with pages. A crawl accepts up to 500 pages. Use a small limit to fit the response budget.
4. Cite the returned page URLs. Read a shortened page with `scrape` only if it lacks a needed detail. Report partial coverage and page failures.

If `map` or `crawl` is missing, sign in and refresh the plugin's tools. For large asynchronous collections or recurring checks, use `context-jobs` to inspect an existing batch or monitor.

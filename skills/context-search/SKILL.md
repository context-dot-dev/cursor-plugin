---
name: context-search
description: Find reliable sources, recent news, research papers, companies or professionals with Context.dev when a page URL is unknown.
---

# Find sources

Call `search` with a focused query. Include important entities and constraints. For an official source, try `{"query":"host parameter limits","site":"sqlite.org","limit":3}`.

- Omit `index` for web results. Sign in for `news`, `scholar`, `people` or `companies`. Use a string like `"index":"news"`.
- Use `since` and `until` only for web, news or papers. Try `"since":"7d"` for the past week. Use `site` for web or news.
- For non-web indexes reuse the query and index with `next_cursor` as `cursor` if more results are needed.
- In the extended profile, use `variants` for up to two alternate wordings of one web query. Each distinct query counts as a request. For sourced research across unknown pages, `answer` accepts a `task` and optional example `shape`. Use the default fast mode unless the user requests Ultra and accepts the cost.

Stop when the evidence is sufficient. Use `scrape` with `focus` for missing details from known URLs. Cite the original pages, distinguish publication dates from event dates and flag disagreements.

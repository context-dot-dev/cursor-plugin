---
name: extract-web-data
description: Extract schema-shaped JSON from a known public page with Context.dev.
---

# Extract web data

1. Identify the URL and fields the user needs. Build the smallest useful object JSON Schema.
2. Sign in and call `scrape` with `url` and `schema`. This selects JSON extraction, which costs extra.
3. Return the supported fields with a source URL. Explain missing values or extraction errors.

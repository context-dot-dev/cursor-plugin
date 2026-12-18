---
name: context-extract
description: Extract selected fields from known webpages as structured JSON using a task-specific schema and Context.dev MCP.
---

# Extract structured fields

Sign in and use `scrape` with the public URL and an object JSON Schema in `schema`. This selects JSON extraction and costs additional credits.

```json
{
  "url": "https://example.org/",
  "schema": {
    "type": "object",
    "properties": { "heading": { "type": "string" } },
    "required": ["heading"]
  }
}
```

Keep the schema small. Specify units and describe ambiguous fields. Require only fields the source should contain. If you also need supporting text, add `"formats":["json","markdown"]` to the same call.

Check the returned fields and format errors. Report missing or ambiguous values and cite the page. Never invent data to satisfy a schema.

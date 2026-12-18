---
name: context-brand
description: Retrieve a company's brand colors, logo and available profile from its domain. Find companies by description or look up a supplied work email on request.
---

# Retrieve a company's brand

For a known domain, call `brand` with a bare domain, for example `{"domain":"linear.app"}`. This requires sign-in and the extended profile bundled with the plugin.

If the domain is missing, pass one known name, ticker, email, page URL or merchant transaction to `brand`. For ambiguous matches, use `search` with `index` set to `companies` and verify the company. For an explicit professional lookup, `enrich` accepts a work email, profile URLs or a name plus employer, location or education. Never guess addresses.

Return only the requested fields. Preserve original color values and asset URLs. Flag missing fields and distinguish detected styling from official guidelines. For rendering many logos in an application, consult the `logolink` skill.

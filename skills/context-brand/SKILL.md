---
name: context-brand
description: Retrieve a company's brand colors, logo and available profile from its domain. Find companies by description or look up a supplied work email on request.
---

# Retrieve a company's brand

For a known domain, call `brand` with a bare domain, for example `{"domain":"linear.app"}`. This requires sign-in and the extended profile bundled with the plugin.

If the domain is missing, use `search` with `index` set to `companies` and verify the company before looking up its brand. Ask for clarification when several companies match. For an explicit professional lookup, `enrich` accepts one supplied work email. Never guess addresses.

Return only the requested fields. Preserve original color values and asset URLs. Flag missing fields and distinguish detected styling from official guidelines. For rendering many logos in an application, consult the `logolink` skill.

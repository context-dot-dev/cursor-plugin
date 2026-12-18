---
name: brand-colors
description: Retrieve brand colors and hex values from a company domain with Context.dev.
---

# Brand colors

1. Take the bare domain from the request. Clarify the company if ambiguous.
2. Call `brand` with the domain, for example `{"domain":"linear.app"}`. If unavailable, use `connect-context-dev` to sign in and refresh the extended profile.
3. Show the returned hex values and source domain. Mark detected colors as estimates. Leave missing colors unknown.

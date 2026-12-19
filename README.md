# [![Context.dev Cursor Plugin](docs/assets/context-dev-cursor.png)](https://www.context.dev/)

<p>
  <a href="https://link.context.dev/xgh"><picture>
    <source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=x">
    <img alt="Follow us on X" src="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;logoColor=fff&amp;logo=x">
  </picture></a>
  <a href="https://link.context.dev/linkedingh"><picture>
    <source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=ri:FaLinkedin">
    <img alt="Follow us on LinkedIn" src="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;logoColor=fff&amp;logo=ri:FaLinkedin">
  </picture></a>
  <a href="https://link.context.dev/contextgh"><picture>
    <source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Go_to_Context.dev-2563EB.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D">
    <img alt="Go to Context.dev" src="https://shieldcn.dev/badge/Go_to_Context.dev-2563EB.svg?size=xs&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D">
  </picture></a>
</p>

Use the [Context.dev](https://context.dev) plugin to find sources, read pages, extract structured data and look up company brands in Cursor.

## Install and connect

1. Install [Context.dev](https://cursor.com/marketplace/context.dev) or run `/add-plugin context-dev` in Cursor Agent.
2. Open **Customize → MCPs** and enable `context`. Start a new Agent chat. You can search and read public pages before signing in.
3. For account features, choose **Connect** or **Authenticate**, complete OAuth and refresh the tools. Verify the connection with a free `usage` call.

The plugin connects to `https://mcp.context.dev/mcp?profile=full&read_only=true` over Streamable HTTP. Keep credentials out of the plugin configuration. If you see `MCP_UPGRADE_REQUIRED`, update the plugin, reconnect, refresh tools and start a new chat. Check [saved tool filters](https://docs.context.dev/install-mcp#upgrade-an-existing-connection) and avoid duplicate manual connections.

## Try it

Ask Cursor:

```text
Use Context.dev to search for Stripe's latest official product announcements and cite the source URLs.
```

```text
Use Context.dev to scrape https://www.context.dev/pricing and summarize the plans.
```

```text
Use Context.dev to retrieve the brand profile for linear.app, including its logo, colors, fonts, and social profiles.
```

## What's included

| Command | What it does |
| --- | --- |
| `/search-web` | Find sources and cite links |
| `/scrape-url` | Read a known page |
| `/extract-web-data` | Extract schema-shaped JSON after sign-in |
| `/brand-colors` | Find a company's colors by domain after sign-in |

The plugin includes nine skills and two rules. The connection skill covers setup, five research skills guide tool selection, the jobs skill covers batches and monitors, and the developer skills cover the API and Logo Link.

## MCP tools

| Connection | Tools |
| --- | --- |
| Before sign-in | `search` and `scrape` for basic public web results and page reads |
| Signed in with the bundled extended profile | `search`, `scrape`, `enrich`, `usage`, `map`, `crawl`, `answer`, `brand`, `batch`, `monitor`, `logs` and `webhooks` |
| Optional manual connection with write access | `manage_batch`, `manage_monitor`, `feedback`, `retry_webhook` and `interact` for approved actions |

Start with `scrape` for a known URL or `search` to discover sources. Signed-in searches support the web, news, papers, people and companies. Use the [jobs skill](skills/context-jobs/SKILL.md) for asynchronous work and recurring checks. Review the target, schedule and cost before changing a job.

The plugin keeps writes disabled, even if the account already has write access. To enable changes deliberately, disable the bundled connection and manually configure one `context` server at `https://mcp.context.dev/mcp?profile=full&auth=required`. Sign in with `api.read` and `api.write`, keep approvals on for each write and refresh the tools. Use the bundled connection for unattended work.

## Building with the Context.dev API

OAuth connects Cursor to the MCP server. If you are writing application code that calls the Context.dev REST API or SDK directly, create an API key in the [Context.dev dashboard](https://context.dev) and keep it in a server-side `CONTEXT_DEV_API_KEY` environment variable. Never put a private API key in browser code or commit it to source control.

The bundled `context-dev` API reference is synchronized from [docs.context.dev/skill.md](https://docs.context.dev/skill.md). The sync script adapts the activation description and sends MCP tasks to the bundled connection skill so interactive and REST instructions stay separate.

## Local development

Validate the repository and confirm that the bundled API skill matches the published documentation:

```bash
node scripts/validate-plugin.mjs
node scripts/sync-skill.mjs --check
node scripts/check-mcp-oauth.mjs
```

Release only after `node scripts/check-mcp-oauth.mjs --require-v2` passes against production. The previous server ignores the read-only setting.

Load the plugin from this checkout using Cursor's documented local-plugin directory:

```bash
mkdir -p ~/.cursor/plugins/local
rsync -a --delete --exclude '.git/' ./ ~/.cursor/plugins/local/context-dev/
```

Then run **Developer: Reload Window** in Cursor and verify that the `context` MCP server, four commands, nine skills, and two rules appear. A copied directory is used because current Cursor builds reject local-plugin symlinks whose targets are outside `~/.cursor/plugins/local`.

## Links

- [Context.dev documentation](https://docs.context.dev)
- [Context.dev API reference](https://docs.context.dev/llms.txt)
- [Cursor plugin documentation](https://cursor.com/docs/plugins)
- [Support](mailto:support@context.dev)

## License

MIT — see [LICENSE](LICENSE).

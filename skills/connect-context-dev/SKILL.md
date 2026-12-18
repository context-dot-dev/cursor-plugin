---
name: connect-context-dev
description: Install, sign in to or troubleshoot Context.dev MCP in Cursor. Use for missing tools, stale names, MCP_UPGRADE_REQUIRED or authentication errors.
---

# Connect Context.dev in Cursor

1. Enable the plugin's `context` server in **Customize → MCPs** or **Cursor Settings → Tools & MCP**.
2. In a new Agent chat, try `scrape` on `https://example.org/`. A page read or `search` can work before sign-in.
3. To use account features, select **Connect** or **Authenticate**, complete the browser flow and refresh the tools.
4. Ask Cursor to check your remaining credits with `usage`. This verifies account access and costs no credits.

The plugin uses `https://mcp.context.dev/mcp?profile=full`. Expect two tools before sign-in, ten with read access and twelve with read and write access. Request `api.write` only when authorized to change jobs. For manual configuration that needs immediate OAuth, use `https://mcp.context.dev/mcp?profile=full&auth=required`. Keep only one connection.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| No tools | Enable the server, reload the Cursor window and start a new chat. |
| `MCP_UPGRADE_REQUIRED` | Stop the old call. Update the plugin, reconnect, refresh tools and start a fresh chat. Update any [saved filters](https://docs.context.dev/install-mcp#upgrade-an-existing-connection). |
| Only four tools after sign-in | Check for an old manual server without `?profile=full`. Use the plugin's connection. |
| 401 | Reconnect and sign in again. |
| Insufficient credits | Call `usage` to check the balance and next refill. Wait for sufficient credits before retrying. |
| Rate limited | Respect the retry delay and let in-flight calls finish. |

Never ask for keys or tokens in chat. Keep credentials out of `mcp.json`. Use the separate `context-dev` developer skill when writing application code.

---
name: connect-context-dev
description: Install, sign in to or troubleshoot Context.dev MCP in Cursor. Use for missing tools, stale names, MCP_UPGRADE_REQUIRED or authentication errors.
---

# Connect Context.dev in Cursor

1. Enable the plugin's `context` server in **Customize → MCPs** or **Cursor Settings → Tools & MCP**.
2. In a new Agent chat, try `scrape` on `https://example.org/`. A page read or `search` can work before sign-in.
3. To use account features, select **Connect** or **Authenticate**, complete the browser flow and refresh the tools.
4. Ask Cursor to check your remaining credits with `usage`. This verifies account access and costs no credits.

The plugin uses `https://mcp.context.dev/mcp?profile=full&read_only=true`. Expect two tools before sign-in and 12 after OAuth. This connection blocks writes. Leave it in place unless the user chooses to switch to a manual connection with write access. Do not edit permissions or remove `read_only=true` on the user's behalf.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| No tools | Enable the server, reload the Cursor window and start a new chat. |
| `MCP_UPGRADE_REQUIRED` | Stop the old call. Update the plugin, reconnect, refresh tools and start a fresh chat. Update any [saved filters](https://docs.context.dev/install-mcp#upgrade-an-existing-connection). |
| Only six or seven tools after sign-in | Check for an old manual server without `?profile=full`. Use the plugin's connection. |
| Changes unavailable | The plugin is read-only. If the user wants job management, point them to the [manual setup](https://docs.context.dev/install-mcp#batches-and-monitors). |
| 401 | Reconnect and sign in again. |
| Insufficient credits | Call `usage` to check the balance and next refill. Wait for sufficient credits before retrying. |
| Rate limited | Respect the retry delay and let in-flight calls finish. |

Never ask for keys or tokens in chat. Keep credentials out of `mcp.json`. Use the separate `context-dev` developer skill when writing application code.

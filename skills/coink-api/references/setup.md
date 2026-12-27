# Client setup · 客户端接入

Check the existing client configuration first. Use the official OAuth flow. Only run setup when the user requests it.

## Codex

Check with `codex mcp get coink`. If absent, run:

~~~sh
codex mcp add coink --url https://api.coink.si/api/v1/mcp
~~~

If sign-in did not start, run `codex mcp login coink`. Reopen the session if needed and verify available tools. To disconnect, use `codex mcp logout coink` then `codex mcp remove coink`.

## Claude Code

Check `claude mcp get coink`. Add with:

~~~sh
claude mcp add --transport http --scope user coink https://api.coink.si/api/v1/mcp
~~~

Use /mcp → coink → Authenticate. Remove with `claude mcp remove --scope user coink`.

## Cursor

Merge this named entry in the MCP settings. Connect and complete browser approval. To uninstall remove only this entry.

~~~json
{"mcpServers":{"coink":{"url":"https://api.coink.si/api/v1/mcp"}}}
~~~

## ChatGPT and Claude web

Use a custom app in ChatGPT Settings → Apps (developer mode) or Claude Settings → Connectors. Enter the MCP URL and select OAuth. This requires a compatible account and workspace permissions. A desktop skill installation is optional for web clients.

## Revoke

Open https://coink.si/?view=developer and select Connections / 智能体连接 to remove an app's grant. A parent key can serve multiple apps. Do not revoke the entire parent to unlink a single app.

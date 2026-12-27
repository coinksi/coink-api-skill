# Query guide · 查询约定

Inspect the tools and input schemas exposed to the current account. Use MCP tools/list once per connection. Refresh discovery after an access change. Use https://coink.si/reference/index.html for REST and parameter details.

- **News / 新闻**: news:read. Start with news_latest or a specific channel such as news_assets. Use uppercase symbols and the shortest useful time window. For continuing updates, start with a snapshot then use since_cursor with the same filters. Preserve the cursor from an empty response. Deduplicate revisions by event ID. Include publication time, time zone, sources and coverage gaps.
- **Markets / 行情**: market:read. Check coink_market and coink_derivatives. Match time windows before comparing prices, funding and open interest. Use news_market for available liquidation observations. Clearly label observed coverage.
- **DataHub / 数据**: discover datasets and schemas, check access, and request a bounded time window with data:query. Use the next cursor for additional pages only when necessary. Never silently substitute unavailable data.
- **Research / 研究**: analysis:run consumes model allowance. Run only on explicit user request. Save the request ID and recover receipts rather than repeating a call after an uncertain response.
- Use the smallest result page that answers the question and reuse previously fetched results in the same task. Daily news queries are shared across keys and apps. Empty updates are rate limited but exempt from daily query counts. Monthly transfer also applies to Pro streams. Report quota only when the tool provides it, otherwise refer the user to the developer console.

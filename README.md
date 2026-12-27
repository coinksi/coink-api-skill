# CoinK API Skill

[English](README.en.md) · [开发者首页](https://coink.si/developers) · [API 文档](https://coink.si/reference/index.html)

在本机 AI 助手中连接 CoinK，使用聚合新闻、行情、数据集和研究工具。工具范围由账户权益和用户勾选的权限决定。

## 安装

~~~sh
npx skills add coinksi/coink-api-skill
~~~

选择客户端和安装范围。也可从官网下载安装包，核对 SHA256，将 coink-api 目录解压到项目的 .agents/skills/，或 Claude Code 的 .claude/skills/。重新打开助手，输入「帮我连接 CoinK，列出我有权限使用的工具」。

在官网登录后选择主密钥，也可创建新密钥。勾选任务需要的权限，确认应用和回调地址后授权。密钥留在本机，使用 OAuth 时由客户端保管令牌。网页助手使用自定义 MCP 连接器，具体取决于套餐和工作区权限。

[配置与断开](skills/coink-api/references/setup.md) · [查询和额度](skills/coink-api/references/usage.md)

## 例子

- 查询过去 24 小时的 BTC 新闻，按事件去重，标注来源与时间。
- 汇总 ETH 最近 4 小时的价格、资金费率、持仓量和强平观测，明确覆盖范围。

## 更新与卸载

更新时重新运行安装命令，选择覆盖 coink-api。卸载使用 npx skills remove coink-api，手动安装时只移除对应的 coink-api 目录。在开发者中心「智能体连接」解除授权，并按客户端说明移除 MCP 连接。

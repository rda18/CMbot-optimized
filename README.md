# CMbot Optimized

Telegram 私聊转发机器人托管平台（Cloudflare Workers + KV + Turnstile），基于 rda18/CMbot 优化版。

## P0 修复
- `/registerWebhook?key=<ENV_BOT_SECRET>` 需鉴权（或 X-Admin-Key 头），防未授权重设 webhook
- routeId/secret/nonce 改 `crypto.randomUUID()`
- 诈骗库按行 Set 精确匹配，防子串误判
- `update_id` KV 去重（24h），防 Telegram 重试重复转发/计数；JSON 解析容错
- 仅私聊处理，callback 空消息防护
- Telegram API 10s 超时、429 retry_after / 5xx 重试、安全 JSON 解析
- 用户名/错误信息 Markdown 转义；secret 常量时间比较

## 部署
1. Cloudflare 创建 KV，填入 `wrangler.toml` 的 namespace id（绑定名 PMBOT）
2. `wrangler secret put ENV_BOT_TOKEN` 等 5 个变量（见 wrangler.toml 注释）
3. `wrangler deploy`
4. 注册 webhook：`https://<worker域名>/registerWebhook?key=<ENV_BOT_SECRET>`

原项目鸣谢：LloydAsp/nfd、3915610/PMBOT

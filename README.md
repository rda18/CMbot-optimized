# CMbot Optimized

Telegram 私聊转发机器人托管平台（Cloudflare Workers + KV + Turnstile），基于 rda18/CMbot 优化版。当前版本 **v4.3**（与 worker.js 根路径返回一致）。

## P0 修复
- `/registerWebhook?key=<ENV_BOT_SECRET>` 需鉴权（或 X-Admin-Key 头），防未授权重设 webhook
- routeId/secret/nonce 改 `crypto.randomUUID()`
- 诈骗库按行 Set 精确匹配（解析一次、isolate 内缓存 1h），防子串误判
- `update_id` 去重（内存先行 + KV 24h），防 Telegram 重试重复转发/计数；JSON 解析容错
- 仅私聊处理，callback 空消息防护
- Telegram API 10s 超时、429 retry_after / 5xx 重试、安全 JSON 解析
- 用户名/错误信息 Markdown 转义；secret 常量时间比较

## P1 优化（v4.3）
- **KV 写入削减**：消息映射不再新旧双写（旧 Key 仅读取回退）；访客资料 isolate 缓存、5 分钟/资料变化/每 10 条才落盘；统计计数 isolate 累积、满 10 或 60 秒才读写 KV（近似统计）；屏蔽状态与机器人配置 30 秒~5 分钟内存缓存；旧用户索引不再重复存 Bot Token
- **访客资料卡节流**：同一访客每小时最多一张（`NOTIFY_INTERVAL`），回复原始转发消息不受影响
- **管理后台并发读**：机器人列表/用户封禁标记/访客计数/访客列表/访客搜索/删除清理均有限并发（10~20），不再逐条串行读 KV
- **安全响应头**：所有响应统一 `nosniff` / `Referrer-Policy: no-referrer` / `Cache-Control: no-store` / Permissions-Policy；验证页加 CSP 与 `charset=utf-8`，sitekey/昵称转义，uid 数字校验
- **nonce 防重放**：有效期 10 分钟 → 5 分钟；Turnstile 通过后同 isolate 内同步 check-and-set 原子消费并立即删 KV 键。注意 KV 无 CAS，跨 isolate 严格原子需 Durable Object，目前靠 Turnstile token 单次有效 + 立即删除收窄窗口
- 转发失败时提示访客重试；删除未用 `forwardMessage` 与重复的 verified key 函数

## 部署
1. Cloudflare 创建 KV，填入 `wrangler.toml` 的 namespace id（绑定名 PMBOT，Worker 名 `cmbot-optimized`）
2. `wrangler secret put` 设置 5 个变量：`ENV_BOT_TOKEN`、`ENV_BOT_SECRET`、`ENV_ADMIN_UID`、`ENV_TURNSTILE_SITE_KEY`、`ENV_TURNSTILE_SECRET_KEY`
3. `wrangler deploy`
4. 注册 webhook：`https://<worker域名>/registerWebhook?key=<ENV_BOT_SECRET>`

原项目鸣谢：LloydAsp/nfd、3915610/PMBOT

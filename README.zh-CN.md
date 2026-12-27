# Cloudflare Chat App

[English](README.md) · 简体中文

基于 Cloudflare Agents、Workers、Durable Objects、D1、KV 的 AI 聊天应用。React/Vite 前端支持注册、登录和会话历史；服务端处理 AI 流式回复、工具调用和计划任务。本仓库来自 [innovatorved/chat-cloudflare-stack](https://github.com/innovatorved/chat-cloudflare-stack)，[chat.vedgupta.in](https://chat.vedgupta.in) 是原作者演示地址，并非本分支部署保证。

## 本地运行

建议 Node.js 22、npm；正式托管需要 Cloudflare 账户。仓库 Wrangler 配置引用上游资源及自定义域名，准备部署时换成自己拥有的资源 ID，并移除原作者域名路由。保留绑定名、类名和迁移配置。

```bash
git clone https://github.com/NornsInteractive/chat-cloudflare-stack.git
cd chat-cloudflare-stack
npm install
npx wrangler d1 execute chat-user-id-db --local --file=./schema.sql
npx wrangler kv key put auth-policies --binding CACHE_CHAT --path auth-policies.json --local
npm start
```

打开 Vite 显示的地址，注册符合密码和域名政策的测试账号，登录、新建聊天并发送消息。AI 调用需要在 Git 忽略的本地 `.dev.vars` 设置独立的 `GOOGLE_GENERATIVE_AI_API_KEY`。只用已授权密钥；调用可能产生费用。本地数据库和 KV 与远程独立。

**警告：** `schema.sql` 首先 DROP Chats、Users 表，只能初始化全新或可丢弃的数据库。已有数据先备份并增量迁移，不得在活跃数据库重新执行初始化脚本。

## 配置

| 项目 | 用途 |
|---|---|
| `wrangler.jsonc` | Worker 入口 `src/server.ts`、静态资源、绑定和迁移 |
| `Chat` | Durable Object / agent 状态及聊天消息 |
| `DB` | D1 用户、会话元数据 |
| `CACHE_CHAT` | KV 缓存及 auth-policies |
| `auth-policies.json` | 密码长度和字符、注册域名、失败登录次数限制 |
| `GOOGLE_GENERATIVE_AI_API_KEY` | AI 服务密钥 |

公开使用前审查注册域名（示例有通配符）、会话 Cookie、聊天路由授权和日志。登录界面不等于生产级认证或隔离；Worker 函数会解码会话 Cookie，需审核身份及房间归属检查。不要提交真实密钥。

## 云端实例

在自己账户中新建 D1 和 KV（`npx wrangler d1 create chat-user-id-db`、`npx wrangler kv namespace create CACHE_CHAT`），把生成的 ID 填入自己的 Wrangler 配置并使用自有域名。仅首次对新库初始化：

```bash
npx wrangler d1 execute chat-user-id-db --remote --file=./schema.sql
npx wrangler kv key put auth-policies --binding CACHE_CHAT --path auth-policies.json --remote
npx wrangler secret put GOOGLE_GENERATIVE_AI_API_KEY
npm run deploy
```

以上将发布到所选账户，先核对项目、绑定和账号；更新保留已有 D1 和 Durable Objects。`npm run types` 生成类型，`npm run check` 检查格式/静态分析/TypeScript，`npm test` 运行 Vitest。云端部署和计费与本地检查独立。

## 许可与致谢

基于 [cloudflare/agents-starter](https://github.com/cloudflare/agents-starter)，感谢 Ved Gupta（[vedgupta.in](https://vedgupta.in)）。[MIT 许可证](LICENSE)。

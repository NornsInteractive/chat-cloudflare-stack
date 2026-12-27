# Cloudflare Chat App

English · [简体中文](README.zh-CN.md)

An AI chat application based on Cloudflare Agents, Workers, Durable Objects, D1 and KV. The React/Vite frontend supports account registration, login and chat history; the backend streams AI responses and handles tool calls and scheduled tasks. This is a fork of [innovatorved/chat-cloudflare-stack](https://github.com/innovatorved/chat-cloudflare-stack). The original author's hosted demo is [chat.vedgupta.in](https://chat.vedgupta.in), not necessarily this fork.

## Run locally

Use Node.js 22, npm and a Cloudflare account for hosted deployment. The included Wrangler config references upstream resources and a custom domain. Replace resource IDs with your own when preparing a deployment and remove the upstream domain route. Keep the binding names, class and migration intact.

```bash
git clone https://github.com/NornsInteractive/chat-cloudflare-stack.git
cd chat-cloudflare-stack
npm install
npx wrangler d1 execute chat-user-id-db --local --file=./schema.sql
npx wrangler kv key put auth-policies --binding CACHE_CHAT --path auth-policies.json --local
npm start
```

Open the URL printed by Vite, register a test account satisfying the password/domain policy, sign in, create a chat and send a message. Set a locally scoped `GOOGLE_GENERATIVE_AI_API_KEY` in an ignored `.dev.vars` file for AI calls. Use only your own authorized key; requests may incur provider charges. The local database and KV are distinct from remote storage.

**Warning:** `schema.sql` starts with DROP TABLE statements for Chats and Users. Use it only on a fresh, disposable database. Back up and migrate existing data instead; never rerun the initialization schema on an active database.

## Configuration

| Item | Purpose |
|---|---|
| `wrangler.jsonc` | Worker entry `src/server.ts`, assets, bindings and migrations |
| `Chat` | Durable Object / agent state, including chat messages |
| `DB` | D1 user records and chat metadata |
| `CACHE_CHAT` | KV, including auth-policies key |
| `auth-policies.json` | Password length/character rules, registration domains, failed-login limits |
| `GOOGLE_GENERATIVE_AI_API_KEY` | AI provider key |

Review registration domains (the sample includes a wildcard), cookie/session handling, authorization for chat routes and logging before exposing the app to untrusted users. A login form does not prove production-grade authentication or isolation. This code decodes a session cookie in the Worker; audit authentication and room ownership enforcement. Do not store secrets in the repository.

## Hosted instance

In your own account, create a fresh D1 database and KV namespace (`npx wrangler d1 create chat-user-id-db`, `npx wrangler kv namespace create CACHE_CHAT`), copy the generated IDs into your own Wrangler configuration and use your own domain. Only on the new database:

```bash
npx wrangler d1 execute chat-user-id-db --remote --file=./schema.sql
npx wrangler kv key put auth-policies --binding CACHE_CHAT --path auth-policies.json --remote
npx wrangler secret put GOOGLE_GENERATIVE_AI_API_KEY
npm run deploy
```

This deploys to the selected Cloudflare account; verify account, project and bindings beforehand. Preserve existing database and Durable Objects when updating. `npm run types` generates binding types; `npm run check` runs formatting/lint/TypeScript checks; `npm test` runs Vitest. Hosted deployment and billing are separate from local checks.

## Attribution

Built atop [cloudflare/agents-starter](https://github.com/cloudflare/agents-starter), with work by Ved Gupta ([vedgupta.in](https://vedgupta.in)). [MIT license](LICENSE).

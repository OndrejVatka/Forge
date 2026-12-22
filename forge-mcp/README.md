# @forge/mcp

The Forge MCP server — a stateless **Streamable HTTP** MCP server (Node + Express) that lets Claude Code / Codex / Hermes create and manage tickets. Backed by Supabase via the service-role key; secured with a Bearer API key.

## Tools

| Tool | Purpose |
|---|---|
| `list_projects` | List all projects (id, name, prefix, color, …) |
| `create_ticket` | Create a backlog ticket; returns the computed ref (e.g. `PI-42`) |
| `list_tickets` | List tickets with filters (project, status, priority, tags) |
| `get_ticket` | Get one ticket by ref with tags + full activity log |
| `update_ticket` | Update title/description/acceptance/priority/tags (logs a diff comment) |
| `update_ticket_status` | Move a ticket between columns (status change logged by DB trigger) |
| `add_comment` | Append a comment to a ticket's activity log |

## Local development

```bash
cp .env.example .env     # fill in SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, FORGE_API_KEY_<AGENT>
npm run dev              # tsx watch, from repo root or this package
```

Give each agent its own local key (`FORGE_API_KEY_CLAUDE_CODE`, `_CODEX`, `_HERMES`) so writes made against localhost are attributed the same way as in production. Local keys must differ from the Railway ones. `tsx watch` doesn't reload on `.env` edits, since dotenv reads it once at boot, so restart the server after changing a key.

Server endpoints:
- `GET /health` — unauthenticated health check (used by Railway)
- `POST /mcp` — MCP endpoint; requires `Authorization: Bearer <api key>`. Every rejection is an identical generic 401, so the response can't be used to probe for a valid key.

### Quick manual check

```bash
curl -s localhost:3000/health
# {"status":"ok"}

curl -s -X POST localhost:3000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "Authorization: Bearer $FORGE_API_KEY_CLAUDE_CODE" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Connecting Claude Code

```bash
claude mcp add --transport http forge https://<your-railway-url>/mcp \
  --header "Authorization: Bearer <FORGE_API_KEY>"
```

## Environment

| Var | Description |
|---|---|
| `PORT` | Listen port (default 3000) |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Service-role key (server-side only; bypasses RLS) |
| `FORGE_API_KEY` | Single Bearer secret; the caller writes as `claude-code` |
| `FORGE_API_KEY_<AGENT>` | One secret per agent: `_CLAUDE_CODE`, `_CODEX`, `_HERMES` |

At least one key must be set. The key a request presents resolves to an agent identity (`claude-code`, `codex`, `hermes`), and that identity — not any caller-supplied field — is written to `created_by` and `author`.

## Build & deploy (Railway)

`npm run build` bundles to `dist/index.js` with tsup (the `@forge/shared` workspace is inlined, so only external deps are needed at runtime). Set the env vars in the Railway dashboard.

These settings are stored on the Railway service (**Settings** in the dashboard). Nothing in the repo overrides them, so update this table when you change one:

| Setting | Value |
|---|---|
| Builder | Railpack |
| Root directory | `/` |
| Build command | `npm run build --workspace=@forge/mcp` |
| Start command | `node forge-mcp/dist/index.js` |
| Healthcheck path | `/health` |
| Restart policy | On failure, 10 retries |
| Watch paths | `/forge-mcp/**`, `/forge-shared/**`, `/package.json`, `/package-lock.json` |

Railpack takes the Node version from `.nvmrc`; keep it in step with `engines.node` in the root `package.json`. `forge-shared` is watched because its code is bundled into the server.

## Architecture notes

- **Stateless transport**: a fresh `McpServer` + `StreamableHTTPServerTransport` (`sessionIdGenerator: undefined`, `enableJsonResponse: true`) is created per request.
- **Repository pattern**: tool handlers depend on the `ForgeRepository` interface, not Supabase directly, so they're unit-tested against an in-memory fake (`tests/fake-repository.ts`).
- **Error policy**: 4xx `AppError`s (not-found, validation) surface their message to the agent; 5xx/unknown errors are logged server-side and returned as a generic message.

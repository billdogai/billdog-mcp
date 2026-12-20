# BillDog MCP Server — Automated Client Setup (`llms-install.md`)

BillDog hosts two remote **Streamable HTTP** MCP servers. Nothing needs to be cloned, built, or run locally.

## 1. Project MCP Server (64 tools, OAuth 2.1 or read-only key)

Use this server to inspect and configure a BillDog project (paywalls, StoreKit / Google Play Billing / Stripe subscriptions, offerings, placements, A/B tests, feature flags, CortX AI journeys, surveys, analytics, and `search_docs`):

- **Transport:** `streamable-http` (HTTP POST JSON-RPC 2.0)
- **URL:** `https://api.billdog.io/mcp`
- **Auth:** OAuth 2.1 with PKCE and Dynamic Client Registration (**Sign in with BillDog**, works on every plan including Free).

### Client config (Cline, Cursor, Windsurf, etc.)

For clients that support remote Streamable HTTP directly:

```json
{
  "mcpServers": {
    "billdog": {
      "url": "https://api.billdog.io/mcp"
    }
  }
}
```

For clients that use `serverUrl` (Antigravity, Windsurf):

```json
{
  "mcpServers": {
    "billdog": {
      "serverUrl": "https://api.billdog.io/mcp"
    }
  }
}
```

For clients that only launch local `stdio` servers (bridged via `mcp-remote`):

```json
{
  "mcpServers": {
    "billdog": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.billdog.io/mcp"]
    }
  }
}
```

### Optional: read-only API key (clients without OAuth)

Ask the user to create a `bd_mcp_` key at https://billdog.io/dashboard/mcp-keys (do **not** use `bd_public_` or `bd_secret_` SDK keys). Pass it via `Authorization: Bearer <key>` (with `mcp-remote`, use `"--header", "Authorization:${AUTH_HEADER}"` with no space after `Authorization:` and `env.AUTH_HEADER = "Bearer bd_mcp_..."`).

## 2. Public Documentation MCP Server (no account required)

Use this server to search BillDog's live SDK guides, store setup docs, webhooks, REST API contract, error codes, and troubleshooting fixes with **zero authentication**:

- **Transport:** `streamable-http`
- **URL:** `https://docs.billdog.io/mcp`
- **Auth:** None (public read-only, exposes `search_docs` and documentation resources)

```json
{
  "mcpServers": {
    "billdog-docs": {
      "url": "https://docs.billdog.io/mcp"
    }
  }
}
```

## Verify connection

1. Call `get_setup_status` (on `api.billdog.io/mcp`) or `search_docs` with `query: "quickstart"` (on either server).
2. On the first call to `api.billdog.io/mcp` with OAuth, the browser opens **Sign in with BillDog** so the user can pick one project and grant read, write, or publish permissions.

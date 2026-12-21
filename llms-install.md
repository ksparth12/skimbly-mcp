# Installing the Skimbly MCP server

Skimbly is a hosted (remote) MCP server. There is nothing to clone, build or run. Add the address below to the MCP client.

- Address: `https://skimbly.com/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth (Sign in with Skimbly), or an API key sent as a Bearer token

## What the user needs

1. A Skimbly account. Sign up at https://skimbly.com/signup (7-day free trial, no card).
2. For clients that use a key: an API key from Skimbly, under Settings, API keys. It starts with `skm_`. Ask the user for it; never invent one.

## Cline

Add this to `cline_mcp_settings.json`, with the user's key in place of `skm_your_key`:

```json
{
  "mcpServers": {
    "skimbly": {
      "type": "streamableHttp",
      "url": "https://skimbly.com/mcp",
      "headers": {
        "Authorization": "Bearer skm_your_key"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## Claude Code

```bash
claude mcp add --transport http skimbly https://skimbly.com/mcp \
  --header "Authorization: Bearer skm_your_key"
```

## Check that it works

Call `get_profile`. It returns the user's plan, timezone and this month's usage. Then `list_accounts` shows the connected social accounts.

## Rules for the assistant

- Prefer a draft, a scheduled time or the queue. Publish right now, or delete a post, only when the user clearly asks.
- To add a social account use `connect_account`, which returns a link for the user to open. Never ask for a network password in the chat.

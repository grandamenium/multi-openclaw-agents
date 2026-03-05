# OpenClaw Routing and Bindings Reference

How inbound messages are routed to the correct agent.

## Binding Precedence

When a message arrives, OpenClaw evaluates bindings in this order (first match wins):

| Priority | Match Type | Example |
|----------|-----------|---------|
| 1 (highest) | Peer match (exact DM/group ID) | `peer: { kind: "direct", id: "+15551234567" }` |
| 2 | Parent peer match (thread inheritance) | Thread in a bound group |
| 3 | Guild ID + roles (Discord) | `guildId: "123", roles: ["admin"]` |
| 4 | Guild ID (Discord) | `guildId: "123456"` |
| 5 | Team ID (Slack) | `teamId: "T01234"` |
| 6 | Account ID | `accountId: "content-bot"` |
| 7 | Channel-level (`accountId: "*"`) | `channel: "telegram", accountId: "*"` |
| 8 (lowest) | Default agent fallback | First agent with `default: true` or first in list |

## AND Semantics

When a binding has multiple fields, ALL must match:

```json
{
  "agentId": "vip",
  "match": {
    "channel": "telegram",
    "accountId": "default",
    "peer": { "kind": "direct", "id": "123456789" }
  }
}
```

This only matches messages from Telegram user 123456789 on the default account. All three conditions must be true.

## Binding Configuration Examples

### Route by channel account

```json
{
  "bindings": [
    { "agentId": "main", "match": { "channel": "telegram", "accountId": "default" } },
    { "agentId": "content", "match": { "channel": "telegram", "accountId": "content-bot" } }
  ]
}
```

### Route by channel (all accounts)

```json
{
  "bindings": [
    { "agentId": "chat", "match": { "channel": "whatsapp" } },
    { "agentId": "deep", "match": { "channel": "telegram" } }
  ]
}
```

### Route specific person to specific agent

```json
{
  "bindings": [
    {
      "agentId": "vip-agent",
      "match": {
        "channel": "whatsapp",
        "peer": { "kind": "direct", "id": "+15551234567" }
      }
    },
    { "agentId": "general", "match": { "channel": "whatsapp" } }
  ]
}
```

Peer match (priority 1) wins over channel match (priority 7).

### Route Telegram group to agent

```json
{
  "bindings": [
    {
      "agentId": "community",
      "match": {
        "channel": "telegram",
        "peer": { "kind": "group", "id": "-1001234567890" }
      }
    }
  ]
}
```

### Route Discord guild to agent

```json
{
  "bindings": [
    {
      "agentId": "gaming",
      "match": {
        "channel": "discord",
        "guildId": "123456789012345678"
      }
    }
  ]
}
```

## CLI Commands for Bindings

```bash
# Add a binding
openclaw agents bind --agent content --bind telegram:content-bot

# List all bindings
openclaw agents bindings
openclaw agents bindings --json

# Filter bindings by agent
openclaw agents bindings --agent content

# Remove a specific binding
openclaw agents unbind --agent content --bind telegram:content-bot

# Remove all bindings for an agent
openclaw agents unbind --agent content --all
```

## Omitting accountId

A binding that omits `accountId` matches **only the default account** for that channel. To match ALL accounts for a channel, use `accountId: "*"`.

```json
// Only matches default Telegram account
{ "agentId": "main", "match": { "channel": "telegram" } }

// Matches ANY Telegram account
{ "agentId": "main", "match": { "channel": "telegram", "accountId": "*" } }
```

## Multi-Account Channels

These channels support multiple accounts:

WhatsApp, Telegram, Discord, Slack, Signal, iMessage, IRC, Line, Google Chat, Mattermost, Matrix, Nextcloud Talk, BlueBubbles, Zalo, Nostr, Feishu

Set `channels.<channel>.defaultAccount` when using multiple accounts:

```json
{
  "channels": {
    "telegram": {
      "defaultAccount": "main",
      "accounts": {
        "main": { "botToken": "TOKEN_1" },
        "alerts": { "botToken": "TOKEN_2" }
      }
    }
  }
}
```

## Debugging Routing

If messages aren't reaching the right agent:

1. **Check bindings:** `openclaw agents bindings --json`
2. **Check which agent is default:** `openclaw agents list`
3. **Check logs:** `openclaw logs --follow` - look for routing decisions
4. **Remember precedence:** More specific bindings must be listed before general ones
5. **Restart gateway:** `openclaw gateway restart` after config changes

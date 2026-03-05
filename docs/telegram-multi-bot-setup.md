# Setting Up Multiple Telegram Bots for Multi-Agent OpenClaw

This guide covers creating and configuring separate Telegram bots for each OpenClaw agent.

## Why Separate Bots?

Each OpenClaw agent can share a single Telegram bot (using peer-based routing), but separate bots provide:

- Clean separation - each agent has its own chat window in Telegram
- Independent access control - different allowlists per bot
- Clearer identity - each bot has its own name and avatar in Telegram
- Simpler routing - account-based binding instead of peer-based

## Creating a New Telegram Bot

### Step 1: Talk to BotFather

1. Open Telegram
2. Search for **@BotFather** and start a conversation
3. Send `/newbot`
4. Enter a **display name** (e.g., "My Content Agent")
5. Enter a **username** - must end in `bot` (e.g., `content_agent_bot`)
6. BotFather returns your bot token: `123456789:ABCdefGhIjKlMnOpQrStUvWxYz`

### Step 2: Configure Bot Settings in BotFather

**Disable privacy mode** (required for group messages):
```
/setprivacy
Select your bot
Choose "Disable"
```

After disabling privacy mode, remove and re-add the bot to any existing groups.

**Set bot description** (optional):
```
/setdescription
Select your bot
Enter description
```

**Set bot about text** (optional):
```
/setabouttext
Select your bot
Enter about text
```

### Step 3: Add the Account to OpenClaw

```bash
openclaw channels add \
  --channel telegram \
  --account content-bot \
  --token "YOUR_BOT_TOKEN"
```

### Step 4: Bind to Your Agent

```bash
openclaw agents bind \
  --agent content \
  --bind telegram:content-bot
```

### Step 5: Configure Access

In `openclaw.json`, configure per-account settings:

```json
{
  "channels": {
    "telegram": {
      "defaultAccount": "default",
      "accounts": {
        "default": {
          "botToken": "MAIN_BOT_TOKEN"
        },
        "content-bot": {
          "botToken": "CONTENT_BOT_TOKEN",
          "dmPolicy": "pairing",
          "groups": {
            "*": { "requireMention": true }
          }
        }
      }
    }
  }
}
```

### Step 6: Approve Users

After starting the gateway, users who message the new bot need approval:

```bash
# List pending pairings
openclaw pairing list telegram

# Approve a user
openclaw pairing approve telegram <CODE>
```

Pairing codes expire after 1 hour.

### Step 7: Verify

```bash
# Check channel status
openclaw channels status --probe

# Check bindings
openclaw agents bindings

# Test by sending a message to the new bot
```

## Multi-Account Configuration Reference

Full example with two Telegram bots routing to two agents:

```json
{
  "agents": {
    "list": [
      {
        "id": "main",
        "workspace": "~/.openclaw/workspace",
        "identity": { "name": "MainAgent", "emoji": "🧠" }
      },
      {
        "id": "content",
        "workspace": "~/.openclaw/workspace-content",
        "identity": { "name": "ContentBot", "emoji": "🎬" },
        "model": "anthropic/claude-sonnet-4-5"
      }
    ]
  },
  "bindings": [
    {
      "agentId": "main",
      "match": { "channel": "telegram", "accountId": "default" }
    },
    {
      "agentId": "content",
      "match": { "channel": "telegram", "accountId": "content-bot" }
    }
  ],
  "channels": {
    "telegram": {
      "defaultAccount": "default",
      "accounts": {
        "default": {
          "botToken": "MAIN_BOT_TOKEN",
          "dmPolicy": "pairing",
          "allowFrom": ["YOUR_TELEGRAM_ID"]
        },
        "content-bot": {
          "botToken": "CONTENT_BOT_TOKEN",
          "dmPolicy": "pairing",
          "allowFrom": ["YOUR_TELEGRAM_ID"]
        }
      }
    }
  }
}
```

## Per-Topic Routing in Telegram Forums

If your Telegram group uses forum topics, you can route different topics to different agents:

```json
{
  "channels": {
    "telegram": {
      "groups": {
        "-1001234567890": {
          "topics": {
            "3": { "agentId": "content" },
            "5": { "agentId": "coding" }
          }
        }
      }
    }
  }
}
```

Each topic maintains its own isolated session and agent memory.

## Finding Your Telegram ID

To find your numeric Telegram user ID:

1. Message your bot
2. Run `openclaw logs --follow`
3. Look for `from.id` in the log output

Or use the directory command:
```bash
openclaw directory self --channel telegram
```

## Troubleshooting

**Bot doesn't respond in groups:**
- Verify privacy mode is disabled via BotFather (`/setprivacy`)
- Remove and re-add the bot to the group after changing privacy settings
- Check `requireMention` setting - if true, you must @mention the bot

**Bot ignores messages:**
- Check pairing status: `openclaw pairing list telegram`
- Verify the bot token is correct
- Check `allowFrom` includes the sender's numeric ID

**Network issues:**
Some hosts have IPv6 issues with Telegram. Force IPv4:
```json
{
  "channels": {
    "telegram": {
      "accounts": {
        "content-bot": {
          "network": { "autoSelectFamily": false }
        }
      }
    }
  }
}
```

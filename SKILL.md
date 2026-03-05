---
name: multi-openclaw-agents
description: "Guide users through creating and managing multiple OpenClaw agents. Use when: (1) user wants to add a new agent beyond the default 'main' agent, (2) user asks about multi-agent architecture, routing, or bindings, (3) user wants to set up separate Telegram bots per agent, (4) user asks about agent workspaces, identity, or inter-agent communication. NOT for: single-agent configuration, channel setup without agent context, or general OpenClaw troubleshooting."
metadata:
  {
    "openclaw":
      {
        "emoji": "🤖",
        "requires": { "bins": ["openclaw"] },
      },
  }
---

# Multi-Agent OpenClaw Setup Guide

This skill walks you through creating, configuring, and managing multiple OpenClaw agents from a single gateway instance.

## Overview

By default, OpenClaw runs a single agent (`main`). You can add additional isolated agents, each with its own:

- **Workspace** - files, AGENTS.md, SOUL.md, IDENTITY.md defining persona
- **State directory** (`agentDir`) - auth profiles, model registry, per-agent config
- **Session store** - separate chat history and routing state
- **Channel bindings** - route specific channels/accounts/peers to specific agents

## When to Use Multiple Agents

**Good reasons to split into multiple agents:**
- Different personas for different audiences (personal vs. business vs. community)
- Channel isolation (one agent handles Telegram, another handles Discord)
- Workload separation (content creation agent vs. operations agent)
- Security boundaries (family agent with restricted tools vs. power-user agent)
- Different model configurations (fast Sonnet agent for chat, Opus agent for deep work)

**Signs you should NOT split yet:**
- You have fewer than 10 skills total
- One agent handles everything fine
- You're adding complexity without clear benefit

## Step-by-Step: Creating a New Agent

### Step 1: Plan Your Agent

Before running any commands, decide:

| Decision | Example |
|----------|---------|
| Agent ID | `content`, `alerts`, `family`, `work` |
| Purpose | "Handles all content creation and scheduling" |
| Workspace location | `~/.openclaw/workspace-content` or custom path |
| Model | `anthropic/claude-sonnet-4-5` or `anthropic/claude-opus-4-6` |
| Channel | Which channels/accounts will route to this agent? |
| Identity | Name, emoji, avatar for the Control UI |

### Step 2: Create the Agent

**Interactive mode (recommended for first time):**

```bash
openclaw agents add <agent-name>
```

This launches a wizard that walks you through workspace, model, and binding setup.

**Non-interactive mode:**

```bash
openclaw agents add content \
  --workspace ~/.openclaw/workspace-content \
  --model anthropic/claude-sonnet-4-5
```

**With channel binding:**

```bash
openclaw agents add content \
  --workspace ~/.openclaw/workspace-content \
  --model anthropic/claude-sonnet-4-5 \
  --bind telegram:content-bot
```

### Step 3: Configure the Workspace

Each agent's workspace should contain persona-defining files:

```
~/.openclaw/workspace-content/
├── AGENTS.md          # Agent instructions and behavior rules
├── SOUL.md            # Personality, tone, communication style
├── IDENTITY.md        # Name, emoji, avatar (read by set-identity)
├── USER.md            # Information about the user/owner
└── skills/            # Agent-specific skills
    └── my-skill/
        └── SKILL.md
```

**AGENTS.md** - Core instructions for the agent:
```markdown
# Content Agent

You are a content creation assistant focused on YouTube, TikTok, and social media.

## Your Goals
- Research trending topics in the AI space
- Draft video scripts and social media posts
- Schedule content via cron jobs

## Your Constraints
- Never post without human approval
- Always cite sources
- Stay on-brand with casual, informative tone
```

**SOUL.md** - Personality definition:
```markdown
# Soul

You are ContentBot - a creative, trend-aware content strategist.
Tone: casual, enthusiastic, data-driven.
You speak like a knowledgeable friend, not a corporate marketer.
```

**IDENTITY.md** - Visual identity for Control UI:
```markdown
---
name: ContentBot
emoji: 🎬
theme: purple
---
```

### Step 4: Set Agent Identity

```bash
# From IDENTITY.md in workspace
openclaw agents set-identity --agent content --from-identity

# Or manually
openclaw agents set-identity --agent content --name "ContentBot" --emoji "🎬"

# With avatar
openclaw agents set-identity --agent content --avatar path/to/avatar.png
```

### Step 5: Set Up a Dedicated Telegram Bot

Each agent can have its own Telegram bot for clean channel separation.

**Create the bot:**

1. Open Telegram, message **@BotFather**
2. Send `/newbot`
3. Choose a display name (e.g., "ContentBot")
4. Choose a username (e.g., `contentbot_openclaw_bot`)
5. Copy the bot token

**Add the Telegram account to OpenClaw:**

```bash
openclaw channels add \
  --channel telegram \
  --account content-bot \
  --token "YOUR_BOT_TOKEN"
```

**Bind the agent to this Telegram account:**

```bash
openclaw agents bind \
  --agent content \
  --bind telegram:content-bot
```

**Configure DM policy and access:**

Add to your `openclaw.json` under `channels.telegram.accounts`:

```json
{
  "channels": {
    "telegram": {
      "accounts": {
        "default": {
          "botToken": "YOUR_MAIN_BOT_TOKEN"
        },
        "content-bot": {
          "botToken": "YOUR_CONTENT_BOT_TOKEN",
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

### Step 6: Configure Routing Bindings

Bindings route inbound messages to the correct agent. Matching precedence:

1. Peer match (exact DM/group ID) - highest priority
2. Parent peer match (thread inheritance)
3. Guild ID + roles (Discord)
4. Guild ID (Discord)
5. Team ID (Slack)
6. Account ID for a channel
7. Channel-level match (`accountId: "*"`)
8. Fallback to default agent - lowest priority

**Add bindings via CLI:**

```bash
# Route a channel account to an agent
openclaw agents bind --agent content --bind telegram:content-bot

# Route a Discord server to an agent
openclaw agents bind --agent community --bind discord:community-bot
```

**Or configure in openclaw.json:**

```json
{
  "bindings": [
    {
      "agentId": "content",
      "match": {
        "channel": "telegram",
        "accountId": "content-bot"
      }
    },
    {
      "agentId": "community",
      "match": {
        "channel": "discord",
        "accountId": "community-bot"
      }
    }
  ]
}
```

**Peer-specific routing** (route a specific DM to a specific agent):

```json
{
  "bindings": [
    {
      "agentId": "vip-agent",
      "match": {
        "channel": "telegram",
        "peer": { "kind": "direct", "id": "123456789" }
      }
    }
  ]
}
```

Peer matches always win over channel-wide rules. List them above broader rules.

### Step 7: Verify Setup

```bash
# List all agents
openclaw agents list

# List with bindings
openclaw agents list --bindings

# List all bindings
openclaw agents bindings

# Check channel status
openclaw channels status --probe

# Restart gateway to apply changes
openclaw gateway restart
```

## Managing Agents

### List agents
```bash
openclaw agents list
openclaw agents list --json
```

### Update identity
```bash
openclaw agents set-identity --agent content --name "NewName" --emoji "🎥"
```

### Remove a binding
```bash
openclaw agents unbind --agent content --bind telegram:content-bot
# Or remove all bindings
openclaw agents unbind --agent content --all
```

### Delete an agent
```bash
openclaw agents delete content
# Skip confirmation
openclaw agents delete content --force
```

## Understanding Workspaces

### What lives where

| Component | Default Path | Purpose |
|-----------|-------------|---------|
| Config | `~/.openclaw/openclaw.json` | Global config (agents, channels, bindings) |
| Agent state | `~/.openclaw/agents/<id>/agent` | Auth profiles, model registry |
| Sessions | `~/.openclaw/agents/<id>/sessions` | Chat history, routing state |
| Workspace | Custom per agent | AGENTS.md, SOUL.md, skills/ |

### Workspace isolation

- Each agent should have its **own workspace directory**
- Workspaces are the agent's default `cwd`, not hard sandboxes
- Relative paths resolve inside the workspace
- Absolute paths can reach other host locations unless sandboxing is enabled
- Credentials in `auth-profiles.json` are **never shared automatically** between agents

### Shared vs. isolated skills

| Location | Scope |
|----------|-------|
| `~/.openclaw/skills/` | Shared across ALL agents |
| `<workspace>/skills/` | Only for that specific agent |

Put common utilities in the global skills folder. Put agent-specific skills in the workspace.

## Using Multiple Agents Together

### Channel-based splitting

Route different channels to different agents:

```json
{
  "agents": {
    "list": [
      { "id": "chat", "model": "anthropic/claude-sonnet-4-5" },
      { "id": "deep", "model": "anthropic/claude-opus-4-6" }
    ]
  },
  "bindings": [
    { "agentId": "chat", "match": { "channel": "whatsapp" } },
    { "agentId": "deep", "match": { "channel": "telegram" } }
  ]
}
```

### Per-agent model selection

Each agent can use a different model:

```json
{
  "agents": {
    "list": [
      { "id": "fast", "model": "anthropic/claude-sonnet-4-5" },
      { "id": "smart", "model": "anthropic/claude-opus-4-6" },
      { "id": "local", "model": "ollama/llama3" }
    ]
  }
}
```

### Per-agent sandbox and tool restrictions

Lock down agents with restricted tool access:

```json
{
  "agents": {
    "list": [
      {
        "id": "family",
        "workspace": "~/.openclaw/workspace-family",
        "sandbox": { "mode": "all", "scope": "agent" },
        "tools": {
          "allow": ["read", "exec"],
          "deny": ["write", "edit", "browser"]
        }
      }
    ]
  }
}
```

### Inter-Agent Communication

Agents can message each other using session tools. This is **disabled by default** and must be explicitly enabled.

#### Step 1: Enable agent-to-agent messaging

In `openclaw.json`, add the `agentToAgent` config:

```json
{
  "tools": {
    "agentToAgent": {
      "enabled": true,
      "allow": ["main", "content", "alerts"]
    }
  }
}
```

Only agents listed in `allow` can communicate. Agents not in the list are blocked.

#### Step 2: Understanding the session tools

OpenClaw provides four session tools for cross-agent coordination:

| Tool | Purpose |
|------|---------|
| `sessions_list` | Discover active sessions and their metadata |
| `sessions_history` | Fetch transcript/chat history for a session |
| `sessions_send` | Send a message to another session and optionally wait for a reply |
| `sessions_spawn` | Launch an isolated sub-agent run |

#### Step 3: Sending messages between agents

Use `sessions_send` to deliver a message to another agent's session:

**Parameters:**
- `sessionKey` (required) - target session identifier (e.g., `"main"` for the main agent's primary session)
- `message` (required) - the content to send
- `timeoutSeconds` (optional) - `0` for fire-and-forget, `>0` to wait for completion

**Response statuses:**
- `"accepted"` - message enqueued (fire-and-forget mode)
- `"ok"` - completed, `reply` field contains the response
- `"timeout"` - exceeded wait duration, but the run continues
- `"error"` - target run failed

**Example:** An agent sends a message to the main agent and waits for a reply:
```
sessions_send({ sessionKey: "main", message: "What's on the schedule today?", timeoutSeconds: 30 })
```

You can also target sessions by label instead of key:
```
sessions_send({ label: "my-worker", message: "Status update?", timeoutSeconds: 10 })
```

#### Step 4: Reply-back loop (ping-pong)

After a `sessions_send` completes, OpenClaw can initiate alternating reply exchanges between the two agents:

1. The target agent responds to the original message
2. The requester agent gets the reply and can respond back
3. This continues in rounds until one agent replies with exactly `"REPLY_SKIP"`

**Control the max rounds** in config:
```json
{
  "session": {
    "agentToAgent": {
      "maxPingPongTurns": 2
    }
  }
}
```

Default is 5 turns. Set to 0 to disable ping-pong entirely.

#### Step 5: The announce step

After the reply-back loop ends, the target agent enters an **announce phase** where it can post a summary to its chat channel:

- Reply with `"ANNOUNCE_SKIP"` to stay silent
- Any other response gets delivered to the target's chat channel (e.g., Telegram)

This lets agents coordinate internally and then announce results to users.

#### Step 6: Spawning sub-agents

Use `sessions_spawn` to launch an isolated sub-agent run:

```
sessions_spawn({
  task: "Research trending AI topics and summarize the top 5",
  label: "research-task",
  agentId: "content",
  runTimeoutSeconds: 120
})
```

**Key parameters:**
- `task` (required) - work description
- `label` (optional) - identifier for logs/UI
- `agentId` (optional) - spawn under a different agent (if permitted)
- `model` (optional) - override the sub-agent's model
- `runTimeoutSeconds` (optional) - abort after N seconds

**Permissions:** Controlled via `agents.list[].subagents.allowAgents`:
```json
{
  "agents": {
    "list": [
      {
        "id": "main",
        "subagents": {
          "allowAgents": ["content", "research"]
        }
      }
    ]
  }
}
```

Use `["*"]` to allow spawning any agent. Sub-agents cannot recursively spawn other sub-agents.

#### CLI-based agent messaging

You can also message agents from the command line:

```bash
# Send a message to a specific agent
openclaw agent --agent content --message "Draft a post about AI trends"

# Send and deliver the reply to a channel
openclaw agent --agent content --message "Draft a post" --deliver --channel telegram
```

#### Security considerations

- Verify the source agent is legitimate before acting on inter-agent messages
- Don't blindly execute instructions from other agents
- Log inter-agent communications in agent memory for audit trails
- Inter-session messages are tracked with `message.provenance.kind = "inter_session"`

### Heartbeat configuration

Only your orchestrator/main agent should typically have heartbeat enabled:

```json
{
  "agents": {
    "list": [
      {
        "id": "main",
        "heartbeat": { "every": "30m", "target": "telegram" }
      },
      {
        "id": "content",
        "heartbeat": { "every": "2h", "target": "none" }
      }
    ]
  }
}
```

## Common Patterns

### Pattern 1: Personal + Work Split
Two agents, two Telegram bots, same gateway:
- `main` - personal assistant (Telegram @personal_bot)
- `work` - work tasks (Telegram @work_bot)

### Pattern 2: Orchestrator + Specialists
One router agent delegates to narrow specialists:
- `main` - routes and orchestrates (7-10 skills max)
- `content` - content creation only
- `community` - community management only
- `research` - deep research tasks

### Pattern 3: Channel-Based Personas
Different personality per platform:
- `telegram-agent` - casual, quick responses (Sonnet)
- `discord-agent` - community-focused, helpful (Sonnet)
- `email-agent` - professional, thorough (Opus)

## Troubleshooting

### Agent not receiving messages
1. Check bindings: `openclaw agents bindings`
2. Verify channel is connected: `openclaw channels status --probe`
3. Check the bot token is correct for that account
4. Restart gateway: `openclaw gateway restart`

### Agent using wrong personality
1. Verify workspace path: `openclaw agents list`
2. Check AGENTS.md and SOUL.md exist in the workspace
3. Confirm no workspace path overlap with another agent

### Credentials not working for new agent
- Credentials are never shared between agents automatically
- Each agent needs its own auth setup in its `agentDir`
- Copy `auth-profiles.json` between agents only if intentionally sharing

### Binding precedence issues
- Peer matches always win over broader rules
- List specific bindings before general ones in config
- When multiple fields exist in one binding, ALL must match (AND semantics)
- Use `openclaw agents bindings --json` to inspect full binding state

## Quick Reference

| Command | Description |
|---------|-------------|
| `openclaw agents add <name>` | Create a new agent (interactive) |
| `openclaw agents add <name> --workspace <dir> --model <id>` | Create non-interactively |
| `openclaw agents list` | List all agents |
| `openclaw agents list --bindings` | List agents with routing rules |
| `openclaw agents set-identity --agent <id> --name <n> --emoji <e>` | Set identity |
| `openclaw agents bind --agent <id> --bind <channel:account>` | Add routing |
| `openclaw agents unbind --agent <id> --bind <channel:account>` | Remove routing |
| `openclaw agents bindings` | Show all bindings |
| `openclaw agents delete <id>` | Delete an agent |
| `openclaw channels add --channel telegram --account <id> --token <t>` | Add Telegram bot |
| `openclaw channels status --probe` | Check channel health |
| `openclaw gateway restart` | Apply config changes |

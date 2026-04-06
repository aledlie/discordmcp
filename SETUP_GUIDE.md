# Discord MCP Server Setup Guide

**Extended with Channel & Webhook Creation** - Created: 2025-11-23

This guide will help you set up the Discord MCP server with the new channel and webhook creation capabilities.

## Prerequisites

- Discord account
- Access to a Discord server where you have admin permissions
- Claude Code installed

## Step 1: Create a Discord Bot

### 1.1 Go to Discord Developer Portal

Visit: https://discord.com/developers/applications

### 1.2 Create New Application

1. Click **"New Application"** button
2. Name it: `Claude-MCP-Bot` (or your preferred name)
3. Click **"Create"**

### 1.3 Configure Bot

1. Go to the **"Bot"** tab in the left sidebar
2. Click **"Add Bot"** → **"Yes, do it!"**
3. Under **"Privileged Gateway Intents"**, enable:
   - ✅ **MESSAGE CONTENT INTENT** (required for reading messages)
   - ✅ **SERVER MEMBERS INTENT** (recommended)
   - ✅ **PRESENCE INTENT** (optional)

### 1.4 Get Bot Token

1. Under **"Token"** section, click **"Reset Token"**
2. Click **"Copy"** to copy your bot token
3. **⚠️ IMPORTANT:** Save this token securely - you won't be able to see it again!

### 1.5 Set Bot Permissions

1. Go to the **"OAuth2"** → **"URL Generator"** tab
2. Under **"Scopes"**, select:
   - ✅ `bot`
3. Under **"Bot Permissions"**, select:
   - ✅ **Manage Channels** (to create channels)
   - ✅ **Manage Webhooks** (to create webhooks)
   - ✅ **Send Messages**
   - ✅ **Read Messages/View Channels**
   - ✅ **Read Message History**

### 1.6 Invite Bot to Your Server

1. Copy the generated URL at the bottom
2. Paste it into your browser
3. Select your Discord server
4. Click **"Authorize"**
5. Complete the CAPTCHA

Your bot should now appear in your Discord server! 🎉

## Step 2: Store Bot Token in Doppler

```bash
# Store Discord bot token in Doppler
doppler secrets set DISCORD_BOT_TOKEN="paste-your-bot-token-here"

# Verify it's stored
doppler secrets get DISCORD_BOT_TOKEN --plain
```

## Step 3: Configure Discord MCP in Claude Code

### Option A: Using settings.json (Recommended)

1. Open your Claude Code settings file:
   ```bash
   code ~/.claude/settings.json
   ```

2. Add the Discord MCP server configuration to the `mcpServers` section:

```json
{
  "mcpServers": {
    "discord": {
      "command": "doppler",
      "args": [
        "run",
        "--command",
        "node /Users/alyshialedlie/code/ISInternal/discordmcp/build/index.js"
      ]
    }
  }
}
```

**Note:** This uses Doppler to automatically inject the `DISCORD_BOT_TOKEN` environment variable.

### Option B: Direct Configuration (Alternative)

If you prefer to specify the token directly (not recommended for security):

```json
{
  "mcpServers": {
    "discord": {
      "command": "node",
      "args": ["/Users/alyshialedlie/code/ISInternal/discordmcp/build/index.js"],
      "env": {
        "DISCORD_BOT_TOKEN": "your-bot-token-here"
      }
    }
  }
}
```

### 3. Restart Claude Code

After updating settings, restart Claude Code for changes to take effect.

## Step 4: Verify MCP Server is Loaded

After restarting Claude Code, you should see the Discord MCP tools available:

- `send-message` - Send messages to channels
- `read-messages` - Read recent messages
- `create-channel` - Create new text channels ✨ NEW
- `create-webhook` - Create webhooks for channels ✨ NEW

## Available Tools

### create-channel

Create a new text channel in your Discord server.

**Parameters:**
- `name` (required): Channel name (e.g., "alerts-critical")
- `topic` (optional): Channel description
- `server` (optional): Server name or ID (only needed if bot is in multiple servers)

**Example:**
```json
{
  "name": "alerts-critical",
  "topic": "Critical error alerts from Sentry"
}
```

### create-webhook

Create a webhook for a Discord channel.

**Parameters:**
- `channel` (required): Channel name or ID
- `webhookName` (required): Name for the webhook (e.g., "Sentry Alerts")
- `avatarUrl` (optional): Avatar URL for the webhook
- `server` (optional): Server name or ID (only needed if bot is in multiple servers)

**Example:**
```json
{
  "channel": "alerts-critical",
  "webhookName": "Sentry Alerts Critical",
  "avatarUrl": "https://sentry-brand.storage.googleapis.com/sentry-logo-black.png"
}
```

**⚠️ IMPORTANT:** The webhook URL is returned ONCE and cannot be retrieved again. Store it immediately in Doppler!

## Usage Examples for Sentry Alerts Setup

### 1. Create Channels

```
Create three channels:
- name: "alerts-critical", topic: "Critical errors requiring immediate attention"
- name: "alerts-high", topic: "High priority errors"
- name: "alerts-medium", topic: "Medium priority warnings"
```

### 2. Create Webhooks

```
For each channel, create a webhook named "Sentry Alerts [Level]"
Use this avatar: https://sentry-brand.storage.googleapis.com/sentry-logo-black.png
```

### 3. Store Webhooks in Doppler

After creating each webhook, immediately store the URL:

```bash
doppler secrets set DISCORD_WEBHOOK_CRITICAL="webhook-url-here"
doppler secrets set DISCORD_WEBHOOK_HIGH="webhook-url-here"
doppler secrets set DISCORD_WEBHOOK_MEDIUM="webhook-url-here"
```

## Troubleshooting

### "DISCORD_BOT_TOKEN environment variable is not set"

**Solution:** Ensure bot token is set in Doppler:
```bash
doppler secrets get DISCORD_BOT_TOKEN --plain
```

If not set:
```bash
doppler secrets set DISCORD_BOT_TOKEN="your-token"
```

### "Bot is not in any servers"

**Solution:** Invite the bot to your server using the OAuth2 URL from Discord Developer Portal.

### "Missing Permissions"

**Solution:** Ensure your bot has these permissions:
- Manage Channels
- Manage Webhooks
- Send Messages
- Read Messages/View Channels

Reinvite the bot with the correct permissions if needed.

### "Multiple servers found"

**Solution:** Specify the server name or ID when using the tools:
```json
{
  "server": "Your Server Name",
  "name": "alerts-critical"
}
```

### MCP Server Not Loading

1. Check Claude Code logs for errors
2. Verify build exists: `ls -la /Users/alyshialedlie/code/ISInternal/discordmcp/build/index.js`
3. Test manually:
   ```bash
   doppler run -- node /Users/alyshialedlie/code/ISInternal/discordmcp/build/index.js
   ```
4. Restart Claude Code after configuration changes

## Security Best Practices

1. **Never commit bot tokens to git**
2. **Use Doppler for token management**
3. **Limit bot permissions** to only what's needed
4. **Store webhook URLs securely** in Doppler
5. **Rotate tokens periodically**
6. **Monitor bot activity** in Discord audit logs

## File Locations

- **MCP Server Source:** `/Users/alyshialedlie/code/ISInternal/discordmcp/src/index.ts`
- **Built Server:** `/Users/alyshialedlie/code/ISInternal/discordmcp/build/index.js`
- **Settings:** `~/.claude/settings.json`
- **Test Script:** `/Users/alyshialedlie/code/jobs/tests/scripts/test-multi-channel-discord.js`

## Next Steps

After setup:

1. ✅ Create Discord bot and get token
2. ✅ Store token in Doppler
3. ✅ Configure MCP server in Claude Code
4. ✅ Restart Claude Code
5. ⏳ Create 3 alert channels
6. ⏳ Create webhooks for each channel
7. ⏳ Store webhooks in Doppler
8. ⏳ Test webhooks with test script
9. ⏳ Configure Sentry alerts

## Support

If you encounter issues:
1. Check the troubleshooting section above
2. Review Discord bot permissions
3. Check Claude Code logs
4. Verify Doppler configuration
5. Test bot token manually with Discord.js

---

**Version:** 2.0.0 (Extended)
**Last Updated:** 2025-11-23
**Features:** Channel creation, Webhook creation, Message sending, Message reading

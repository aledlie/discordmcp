# Discord MCP Quick Start

## ✅ Completed

- [x] Extended Discord MCP with `create-channel` and `create-webhook` tools
- [x] Built the MCP server successfully
- [x] Created `.mcp.json` configuration file

## 🎯 Next Steps (Complete These Now)

### 1. Create Discord Bot (5 minutes)

**Visit:** https://discord.com/developers/applications

1. Click **"New Application"** → Name: `Claude-MCP-Bot`
2. Go to **"Bot"** tab → **"Add Bot"**
3. Enable **"MESSAGE CONTENT INTENT"** and **"SERVER MEMBERS INTENT"**
4. Click **"Reset Token"** → **Copy the token**
5. Go to **"OAuth2"** → **"URL Generator"**:
   - Scopes: `bot`
   - Permissions:
     - ✅ Manage Channels
     - ✅ Manage Webhooks
     - ✅ Send Messages
     - ✅ Read Messages/View Channels
6. Copy generated URL, open in browser, invite bot to your server

### 2. Store Token in Doppler

```bash
cd /Users/alyshialedlie/code/ISInternal/discordmcp

# Store the bot token
doppler secrets set DISCORD_BOT_TOKEN="paste-your-bot-token-here"

# Verify
doppler secrets get DISCORD_BOT_TOKEN --plain
```

### 3. Enable MCP Server in Claude Code

1. **Start Claude Code in the discordmcp directory:**
   ```bash
   cd /Users/alyshialedlie/code/ISInternal/discordmcp
   ```

2. Claude Code will detect `.mcp.json` and prompt you to enable the "discord" MCP server

3. **Approve the MCP server** when prompted

### 4. Test the New Tools

Once enabled, try these commands in Claude Code:

#### Create Channels:
```
Create three Discord channels:
- "alerts-critical" with topic "Critical errors requiring immediate attention"
- "alerts-high" with topic "High priority errors"
- "alerts-medium" with topic "Medium priority warnings"
```

#### Create Webhooks:
```
For the "alerts-critical" channel, create a webhook named "Sentry Alerts Critical"
with avatar URL: https://sentry-brand.storage.googleapis.com/sentry-logo-black.png
```

**⚠️ IMPORTANT:** Immediately store each webhook URL in Doppler:

```bash
doppler secrets set DISCORD_WEBHOOK_CRITICAL="webhook-url-here"
```

## 📂 File Locations

- **MCP Server:** `/Users/alyshialedlie/code/ISInternal/discordmcp/build/index.js`
- **Configuration:** `/Users/alyshialedlie/code/ISInternal/discordmcp/.mcp.json`
- **Setup Guide:** `/Users/alyshialedlie/code/ISInternal/discordmcp/SETUP_GUIDE.md`
- **Test Script:** `/Users/alyshialedlie/code/jobs/tests/scripts/test-multi-channel-discord.js`

## 🔧 Available MCP Tools

Once enabled, you'll have access to:

1. **create-channel** - Create new Discord text channels
2. **create-webhook** - Create webhooks for channels
3. **send-message** - Send messages to channels
4. **read-messages** - Read recent messages from channels

## 🎉 Final Test

After setting up webhooks, test them:

```bash
cd ~/code/jobs
doppler run -- node tests/scripts/test-multi-channel-discord.js
```

This will send test messages to all three channels!

## ❓ Troubleshooting

**Bot not appearing in server?**
- Re-invite using OAuth2 URL with correct permissions

**MCP Server not loading?**
- Ensure bot token is in Doppler
- Check: `doppler secrets get DISCORD_BOT_TOKEN --plain`
- Restart Claude Code in the discordmcp directory

**"Bot is not in any servers" error?**
- Invite bot to your Discord server using OAuth2 URL

---

**Ready?** Start with Step 1: Create the Discord bot!

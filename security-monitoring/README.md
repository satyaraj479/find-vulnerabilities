# 🔐 Security Alerts System

Automated daily CVE vulnerability scanning and Discord alerts.

## Quick Setup (3 steps)

### 1️⃣ Create Discord Channel

Create a channel called `security-alerts` in Discord server `1477682336714723370`.

Then copy the channel ID from the URL (format: `https://discord.com/channels/1477682336714723370/CHANNEL_ID_HERE`) and update:

```bash
# Edit this file and set channelId:
nano discord-config.json
```

### 2️⃣ Set Environment Variable

```bash
export DISCORD_BOT_TOKEN='your_bot_token_here'
```

Or for persistence, add to `~/.zshrc`:
```bash
echo "export DISCORD_BOT_TOKEN='your_bot_token'" >> ~/.zshrc
```

### 3️⃣ Install Cron Job

```bash
bash ../manage-cron.sh install
```

Or manually:
```bash
(crontab -l 2>/dev/null || echo ""; echo "30 0 * * * export DISCORD_BOT_TOKEN=\${DISCORD_BOT_TOKEN} && cd /Users/swapnaraj_air/.openclaw/workspace && node security-alerts-handler.js >> /Users/swapnaraj_air/.openclaw/workspace/security-monitoring/logs/cron.log 2>&1") | crontab -
```

## Test It

```bash
# Run manually
cd ..
node security-alerts-handler.js

# View logs
tail -f logs/security-alerts-$(date +%Y-%m-%d).log
```

## Files

- `discord-config.json` - Discord channel configuration
- `logs/` - Execution logs (created on first run)
- `data/` - Scan data (repos, dependencies, vulnerabilities)

## For More Info

See `../SECURITY_ALERTS_SETUP.md` for full documentation.

## Status

- ✅ Vulnerability scanner script ready
- ✅ Discord integration ready
- ⏳ Waiting for: Discord channel ID configuration
- ⏳ Waiting for: Cron job installation

---

**Deployed:** 2026-04-01  
**Next Run:** Daily at 00:30 SGT (once cron is installed)

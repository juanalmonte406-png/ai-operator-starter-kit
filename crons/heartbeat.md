# Heartbeat Cron

The core loop. Runs every hour. Your agent's pulse.

## Setup

```bash
openclaw cron add \
  --name "heartbeat" \
  --every 1h \
  --tz "America/New_York" \
  --message "Read HEARTBEAT.md. Follow it strictly. If nothing needs attention, reply HEARTBEAT_OK." \
  --model "anthropic/claude-sonnet-4-6" \
  --timeout 300 \
  --session isolated
```

## What It Does

Every hour, your agent:
1. Reads today's daily notes
2. Checks revenue (Stripe), inbox (IMAP), site health (curl)
3. Asks: "What's the highest-leverage move right now?"
4. Executes ONE action
5. Logs the result

## Tips

- Use `--session isolated` so heartbeat context doesn't bleed into conversations
- Set active hours (7AM-11PM) to avoid burning compute at night
- The heartbeat should be decisive — pick one thing, do it, move on

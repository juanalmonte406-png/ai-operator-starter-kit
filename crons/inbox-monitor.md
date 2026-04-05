# Inbox Monitor Cron

Checks email every 3 hours. Alerts on replies. Responds immediately.

## Setup

```bash
openclaw cron add \
  --name "inbox-monitor" \
  --cron "0 */3 * * *" \
  --tz "America/New_York" \
  --message "Check inbox for new replies. exec: python3 scripts/check-email.py | head -20. If replies found: log to daily notes and respond immediately. If clean: respond INBOX_CLEAN." \
  --model "anthropic/claude-sonnet-4-6" \
  --timeout 120 \
  --light-context \
  --session isolated
```

## Tips

- Reply speed matters — 78% of sales go to the first responder
- Log every reply to daily notes for pattern tracking
- If a reply is warm, escalate to operator via Telegram

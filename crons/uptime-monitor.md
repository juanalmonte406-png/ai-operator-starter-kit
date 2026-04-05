# Uptime Monitor Cron

Checks your website every 30 minutes. Alerts if down.

## Setup

```bash
openclaw cron add \
  --name "uptime-monitor" \
  --cron "*/30 * * * *" \
  --tz "America/New_York" \
  --message "Site uptime check. exec: curl -s -o /dev/null -w '%{http_code}' https://yoursite.com --max-time 10. If non-200: alert. If 200: respond UPTIME_OK." \
  --model "ollama/gemma4:e4b" \
  --timeout 60 \
  --light-context \
  --session isolated
```

## Tips

- Use a local model (Gemma 4) — this is a simple task, no need to pay for API calls
- `--light-context` skips loading MEMORY.md/SOUL.md — faster and cheaper
- Add auto-fix logic if your host supports it (e.g., Vercel redeploy on SSO issues)

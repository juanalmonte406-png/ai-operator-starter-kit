# Weekly Review Cron

Full week scorecard every Sunday night.

## Setup

```bash
openclaw cron add \
  --name "weekly-review" \
  --cron "0 21 * * 0" \
  --tz "America/New_York" \
  --message "Weekly review. Read this week's daily notes. Check Stripe revenue, email stats, and EXPERIMENTS.md. Write a scorecard: revenue, emails sent/replies, growth metrics, what worked, what failed, top priority for next week, one new idea to test." \
  --model "anthropic/claude-sonnet-4-6" \
  --timeout 240 \
  --session isolated
```

## What the Scorecard Covers

- Revenue this week
- Emails sent / replies / conversions
- Follower growth
- Experiments run and results
- What worked this week
- What failed this week
- Top priority for next week
- One new idea to test

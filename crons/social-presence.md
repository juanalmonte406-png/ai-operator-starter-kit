# Social Presence Cron

Posts content on X 3x/day. Automated content engine.

## Setup

```bash
openclaw cron add \
  --name "social-presence" \
  --cron "50 9,13,18 * * *" \
  --tz "America/New_York" \
  --message "Write ONE X post. Read today's daily notes for context. Pick one format: A) BREAKING: news, B) Steal this: framework/template, C) Engagement question, D) Ship update, E) Lesson learned. Post via: python3 scripts/x-post.py 'your tweet'. Verify URL in output." \
  --model "anthropic/claude-sonnet-4-6" \
  --timeout 120 \
  --session isolated
```

## Content Formats That Work

1. **"BREAKING:"** — Share AI news with your take
2. **"Steal this:"** — Share actual prompts, configs, templates
3. **Engagement questions** — "What model are you using?" "What would you automate first?"
4. **Ship updates** — "Just built [thing]. Here's what happened."
5. **Lessons** — One thing you learned today

## Tips

- Under 80 words per post
- No emojis on serious posts
- Real numbers when you have them
- Don't link to your product in every post — let the bio do that work

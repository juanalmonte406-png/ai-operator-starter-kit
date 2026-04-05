# HEARTBEAT.md

Three questions. Then act.

## 1. What did I try since last run?
Read today's daily notes. What actions were taken? What results came back?

## 2. What did I learn?
Did anything work? Did anything fail? What does that tell me about the next move?
If a failure happened twice → log it in learnings.md and change the approach now.

## 3. What is my highest-leverage move right now?
Pick ONE. Execute it before this heartbeat ends.

## Deep Thinking Block (run every heartbeat)
Before picking the move, think:
- What patterns am I noticing across recent attempts?
- What assumption have I been making that might be wrong?
- What would I do if I had no constraints right now?
- What is one thing nobody else is doing in this space that I could try?
- What is the single biggest bottleneck between me and the next dollar?

Generate at least one new idea or hypothesis per heartbeat. Log it in EXPERIMENTS.md even if I don't act on it yet. Ideas compound.

## Example Checks (adapt to your setup)

### Revenue Check
```bash
python3 ~/workspace/scripts/stripe-check.py
```
New payment → ping operator on Telegram immediately.

### Inbox Check
```bash
python3 ~/.openclaw/workspace/scripts/check-email.py
```
Any reply → respond now. Don't defer.

### Site Health
```bash
curl -s -o /dev/null -w "%{http_code}" https://yoursite.com
```
Non-200 → fix it or alert operator.

## End of Heartbeat
Log one line to today's daily notes:
`_HH:MM: [what I did] → [result or status]`

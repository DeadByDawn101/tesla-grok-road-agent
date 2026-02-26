# Skill: grok-x-signal

## Purpose
Use Grok's **native X (Twitter) integration** to score meme coin sentiment and detect narrative breakouts in real-time.

## Why Grok Only
Grok is built by xAI — the same Elon Musk empire as X.com. This gives Grok:
- Native real-time X search (no external API)
- Live trending data inside the model context
- No OAuth rate limits for X reads
- Direct access to tweet velocity, KOL mentions, engagement signals

No other model has this. GPT-5, Claude, Gemini — all blind to real-time X.

## Usage Pattern

When activated by heartbeat or manual trigger:

```
1. Query Grok with X search prompt for target token/narrative
2. Parse sentiment score from response (0.0 – 1.0)
3. Return structured signal object
4. Compare against threshold in config
5. Fire execution stack if threshold crossed
```

## Prompt Template

```
Search X right now for "$TOKEN" and pump.fun graduation mentions from the last 2 hours.

Return a JSON signal:
{
  "token": "$TOKEN",
  "sentiment": 0.0-1.0,
  "reasoning": "brief explanation",
  "topTweets": ["tweet1", "tweet2"],
  "kols": ["@handle1", "@handle2"],
  "trendingUp": true/false,
  "timestamp": "ISO8601"
}
```

## Integration

This skill is called by the Tesla-Grok-Road-Agent heartbeat every `signals.pollIntervalSeconds`.
Results feed into `scripts/signal-scan.js` execution layer.

All signals logged to `logs/signals.jsonl` for backtesting.

## Dependencies
- OpenClaw model set to `xai/grok-4`
- `xurl` skill for posting results back to X
- `config/openclaw.json` with `targets` configured

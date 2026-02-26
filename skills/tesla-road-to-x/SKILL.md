# Skill: tesla-road-to-x

## Goal
Turn any Tesla/Grok road-brainstorm into a live X thread from @DeadByDawn101.
Ideas born on the road → posted to the world before you park.

## Trigger Phrases
"post to X", "ship this idea", "tweet the roadmap", "X thread", "publicize the app idea", "AUTO-POST"

## Workflow (Grok-4 powered)
1. Pull last N messages from Grok chat history (xAI API or local export)
2. Summarize: key insights, action items, energy
3. Generate thread: hook + 3-5 tweets + call-to-action
4. Optional: attach generated image (Grok image gen for app mockups)
5. Post via `xurl` skill as @DeadByDawn101
6. Reply to user: post link + engagement snapshot
7. Log to GitHub issues on `tesla-grok-road-agent` repo

## Guardrails
- Ask for confirmation on first use of day
- Never AUTO-POST without explicit "AUTO-POST" prefix in message
- Rate limit: max 5 posts/day via this skill
- Never post personal/sensitive info from car conversations

## Thread Template
```
Tweet 1: Hook — the idea in one sentence, make it visceral
Tweet 2: The problem it solves / why it matters
Tweet 3: The stack / how it works
Tweet 4: GitHub link + call to action
Tweet 5: Tags — @grok @xai @elonmusk if warranted
```

## Dependencies
- `xurl` skill (authenticated as @DeadByDawn101)
- `grok-4` as primary model (X native access for trending context)
- `github` skill (for issue logging)

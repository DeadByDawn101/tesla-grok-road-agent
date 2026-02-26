# Skill: tesla-memory-sync

## Goal
Turn raw Grok car conversations into a production mobile app.

## Trigger Phrases
"road idea", "Tesla app", "memory sync", "while driving", "recall our drive"

## Workflow (Grok-4 powered)
1. Pull last N messages from Grok chat history (via xAI API or local export)
2. Summarize key insights, action items, and excitement
3. Generate React Native + Firebase/Supabase starter code
4. Write tests (min 5 per feature)
5. `git add / commit / push` + open PR
6. Notify user on WhatsApp/Telegram with PR link

## Why Grok-4
131k context window = full conversation recall.
Native X access = cross-ref what's trending before drafting code.

## Output
- `src/` — React Native scaffold
- `backend/` — Supabase/Firebase functions
- `tests/` — Jest unit tests
- PR opened on `tesla-grok-road-agent` repo automatically

## Dependencies
- xAI API key configured
- GitHub CLI authenticated
- `xurl` skill for X read access

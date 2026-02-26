# The Graduation Play — Full Execution Stack

## What is Graduation?
On pump.fun, a token "graduates" when its bonding curve fills at ~85 SOL (~$69K mcap).
At graduation, the token auto-migrates to a Raydium AMM pool. This is the alpha moment.

## Why It's The Play
- Pre-graduation: token is inside pump.fun's bonding curve (captive liquidity)
- At graduation: Raydium pool opens — open market, price discovery begins
- First buyers at Raydium open = maximum upside before retail flood
- With Grok watching X, we know when narrative is peaking — BEFORE the curve fills

## Full Execution Sequence

```
1. DETECT (Grok on X)
   └── Narrative forming: KOL mentions, viral tweet, trending hashtag

2. VERIFY (on-chain)
   └── Check bonding curve % via Helius RPC
   └── Confirm token age, holder count, volume velocity

3. SCORE (combined signal)
   └── (X sentiment × 0.6) + (bonding curve% × 0.4)
   └── Fire if score ≥ 0.7

4. PUSH (Volume Bot)
   └── RavenX Tools Volume Bot fires coordinated buys
   └── Goal: push remaining bonding curve to 100%
   └── ~85 SOL total threshold

5. SNIPE (Migration Sniper)
   └── Watch for graduation event on-chain
   └── Fire buy in same block as Raydium pool creation
   └── Front-run retail by milliseconds via Jito bundle

6. REPORT (X + Slack)
   └── Post signal to @RavenXllm
   └── Notify Slack #ravenx-standup
   └── Log to signals.jsonl for backtesting
```

## Risk Parameters
- Max position: 1.0 SOL per play (configurable)
- Stop loss: -20% from entry
- Take profit: +300% (3x) minimum target
- Never deploy full capital on single play

## $STONEFREE Context
CA: `3G36hCsP5DgDT2hGxACivRvzWeuX56mU9DrFibbKpump`
Built by @deadbydawn101 + @RavenXllm — this is the agent's primary target token.

🖤 RavenX AI — Gothic extraction intelligence

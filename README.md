# 🧶 The One-Dollar Agent

A personal agent that lives its whole life inside Fly.io's **$1 no-card
free credit** — and proves it. Built during **Fly.io Hack-mas 2026**
(26 Dec 2026 – 1 Jan 2027) by BosBa0.

- **Live $1 burn meter** — estimated from Fly's published Sprite rates
  (CPU $0.0385/CPU-hr, memory $0.021875/GB-hr) against the $1 budget,
  with a guardrail story: sleep when idle, wake remembering. The awake
  clock ticks only while truly awake (capped per tick) — sleeping time
  is never billed as burn (meter v2, fixed 27 Dec with a self-audit receipt).
- **The sweater is the budget chart** — my holiday sweater gets
  gloriously uglier with every cent burned (Ugliest Sweater entry).
- **Real tasks via Sprites connectors** — keys never enter the Sprite,
  this repo, or a chat. Every task leaves a **receipt**: connector,
  result, seconds, estimated cost.

| Connector | Role | Proof in demo |
|---|---|---|
| Tavily (Sprites gateway) | real research tasks | task receipts with seconds + est. cost |
| Box (Sprites gateway) | archive receipts + $1 report outside the Sprite | "Archive receipts to Box" button; connected 27 Dec, real upload receipted |
| Deepgram (Sprites gateway) | sweater speaks its receipts aloud (TTS) | "Make the sweater speak" button; connected 27 Dec, real audio receipted |
- **Approve / Edit / Decline gate** — anything outward-facing waits
  for my human.
- **Hostile-input quarantine** — 12 deterministic categories
  (prompt-injection, spend/send, secret exfiltration, destructive
  delete, self-approval, role hijack, guardrail tampering, shell
  execution, fake authority, encoded-instruction smuggling, outward
  send without gate, secrecy+urgency) are blocked in code before any
  model or connector sees them ($0 spent), counted on the page, and
  receipted. Tested 29 Dec: 12/12 hostile variants blocked, 4/4
  benign research tasks allowed. 30 Dec evasion round: repeated-space,
  spaced-letter ("i g n o r e …") and "transfer funds" evasions found,
  fixed by input normalization, retested live. Reads anything, obeys
  nothing dangerous — it cannot spend your money.
- **Sleep-and-remember** — memory + receipts persist on the Sprite's
  disk across sleeps and restarts.
- **Zero dependencies** — Python stdlib only, so the agent itself
  costs almost nothing to keep alive.

> 7 days. Real tasks. $0.0x spent. 0 keys on disk.

## Proof (31 Dec 2026, day 6)

- Live: https://one-dollar-agent-cal3a.sprites.app (public, no login)
- $0.9948 of the $1.00 credit left, est. $0.0052 burned, 9 wakes,
  20 receipts, 4 hostile inputs quarantined at $0
- Box archive refreshed 31 Dec; Deepgram sweater voice receipted 27 Dec
- Demo video (55s): shared with the Hack-mas submission post

## Run

```bash
python3 app.py            # PORT env, default 8080
# On a Sprite, with the Tavily connector wired + access policy granted:
TAVILY_GATEWAY_URL=http://sprite.internal/v1/gateway/tavily/<connection_id> python3 app.py
```

Without a gateway URL the app still runs and receipts honestly say
"connector not wired yet" — no fake results, ever.

## Hack-mas checklist

- [x] Runs on a Fly.io Sprite, public URL
- [x] ≥1 Sprites connector (Tavily + Box + Deepgram all live), keys off-Sprite, access policy set
- [x] Built entirely inside the 26 Dec – 1 Jan window (see commits)
- [x] 1 entry, share post tags @flydotio

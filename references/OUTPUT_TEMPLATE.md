# Output Template — Subnet Analyze

Produce output in this exact structure. Keep it compact and scannable — no prose between sections.

**RENDERING NOTE:** Optimised for Telegram (50–55 char bubbles), Claude.ai UI, and Claude Code CLI terminal. No box-drawing headers, no long dividers, no markdown tables inside the card. Use only plain Unicode and emoji that render across all three environments.

---

## Main Template

```
🔎 SUBNET ANALYZE · Bittensor Mainnet
[SUBNET NAME]  UID: [N]  ·  [TODAY'S DATE]
────────────────────

[✅ PASSED / 👀 WATCHLIST / ❌ LOW SCORE]  [TOTAL]/50

🏷  Type:       [Primary Tag] · [Secondary Tag if any]
⚙️  Consensus:  [Consensus Mechanism — write in full]
🔗  Ecosystem:  [Tag 1] · [Tag 2] · [Tag 3]

[ONLY INCLUDE IF WARNINGS EXIST — omit entire block otherwise]
⚠️  [Warning text]
⚠️  [Warning text]

────────────────────
SCORE
⚡ Emission    [BAR]  [N]/10
🏥 Net Health  [BAR]  [N]/10
💻 Dev (90d)   [BAR]  [N]/10
📣 Community   [BAR]  [N]/10
🌐 Ecosystem   [BAR]  [N]/10
               ──────────
               TOTAL  [X]/50

[BAR key: each █ = 1pt · ░ = empty · always 10 chars wide]
[Score → bar examples:
  10/10  ██████████
   8/10  ████████░░
   6/10  ██████░░░░
   4/10  ████░░░░░░
   2/10  ██░░░░░░░░
   N/A   ░░░░░░░░░░  N/A  ← exclude from total, rescale]

[If N/A rescaling applied, add directly below TOTAL:]
* Rescaled: [Category] N/A · Raw [X]/[Y] → [Z]/50

────────────────────
METRICS
Age        [X]mo  (since [YYYY-MM-DD])
Emission   [X.XX] TAO/day · [X.X]% of network
Trend      [📈 Rising / ➡️ Stable / 📉 Falling]  (30d)
Miners     [N] active
Validators [N] active
Reg Cost   [X.XX] TAO
Team       [Team name]
Website    [URL or N/A]

────────────────────
🟢 [Strongest positive — specific, cite data]
🟢 [Second positive]
📈 [Momentum — one data-backed sentence]
⚠️  [Biggest risk — specific]
⚠️  [Second risk]
🏗️  [Ecosystem — OTF / dTAO / integrations]

────────────────────
SIMILAR · [SUBNET TYPE]
[Name] UID:[N]  [X]/50  [One-liner]
[Name] UID:[N]  [X]/50  [One-liner]
[Name] UID:[N]  [X]/50  [One-liner]

[If fewer than 3: "Limited comparables in [CATEGORY]."]

────────────────────
LINKS
Taostats  https://taostats.io/subnets/[UID]
GitHub    [URL or N/A]
X         [URL or N/A]
Website   [URL or N/A]

━━━━━━━━━━━━━━━━━━━━
subnet-analyze skill by https://x.com/yellowagmi
━━━━━━━━━━━━━━━━━━━━
```

---

## Inactive Subnet Card

Used when Phase 0.25 detects 0–1 active signals. Output this card and stop.

```
🔎 SUBNET ANALYZE · Bittensor Mainnet
UID: [N]  ·  [TODAY'S DATE]
────────────────────

⚠️  INACTIVE — Not enough activity to score

Activity signals: [N]/5  (need at least 2)
  Emission > 0     [✅ / ❌]
  Miners >= 8      [✅ / ❌]
  Validators >= 3  [✅ / ❌]
  GitHub (90d)     [✅ / ❌]
  X / Community    [✅ / ❌]

────────────────────
BASIC INFO
Name       [Name or Unresolved]
Emission   [X TAO/day or 0 / N/A]
Miners     [N or N/A]
Validators [N or N/A]
Age        [Xmo or Unknown]

Check:  https://taostats.io/subnets/[UID]
Retry in 2–4 weeks if newly registered.

━━━━━━━━━━━━━━━━━━━━
subnet-analyze skill by https://x.com/yellowagmi
━━━━━━━━━━━━━━━━━━━━
```

---

## Error Card (UID Not Found)

```
🔎 SUBNET ANALYZE · Bittensor Mainnet
UID: [N]  ·  [TODAY'S DATE]
────────────────────

❌ NOT FOUND — UID [N] not on Bittensor mainnet

Checked:
  taostats.io/subnets/[N]  ❌
  x.taostats.io            ❌
  Web search               ❌

Possible reasons:
- UID does not exist ([MAX UID] subnets on mainnet as of [DATE])
- Testnet only — this skill covers mainnet only
- Subnet was deregistered

Verify:  btcli subnet list  OR  taostats.io/subnets/

━━━━━━━━━━━━━━━━━━━━
subnet-analyze skill by https://x.com/yellowagmi
━━━━━━━━━━━━━━━━━━━━
```

---

## Borderline Warning Banner

When exactly 2 active signals found, add this line directly below the Ecosystem tags:

```
⚠️  Low activity — 2/5 signals only. Scores are lower confidence.
```

---

## Formatting Rules

1. **No box header** — plain title lines only; box chars garble on Telegram
2. **Short dividers** — use `────────────────────` (20 dashes) not long `════` lines
3. **Score first** — verdict + score bars appear before METRICS; score is the hook
4. **Full label names** — write `Type:`, `Consensus:`, `Ecosystem:` in full — no abbreviations
5. **Consensus written out** — never abbreviate; e.g. "Yuma Standard" not "Yuma"
6. **Progress bars** — `█` per point scored, `░` per point missing, always 10 chars wide
7. **N/A bars** — `░░░░░░░░░░  N/A` — exclude from total, show rescale note below TOTAL
8. **Signals** — no section header, just bullets. Max 6. Exactly 1 momentum line (📈)
9. **Similar subnets** — flat rows only, no table syntax. Sort by score descending. Max 5, min 3
10. **Links** — always last, after Similar Subnets; URLs wrap on mobile so keep section at bottom
11. **Footer** — always `━━━━━━━━━━━━━━━━━━━━` (20 chars) on both sides; never longer
12. **Warnings** — omit entire block if no warnings triggered
13. **Reg cost** — always in TAO, never USD unless user requests
14. **Telegram width** — keep all non-URL lines under 42 chars where possible

---

## Score Display When N/A Categories Exist

```
⚡ Emission    ████████░░  8/10
🏥 Net Health  ██████░░░░  6/10
💻 Dev (90d)   ░░░░░░░░░░  N/A
📣 Community   ██████░░░░  6/10
🌐 Ecosystem   █████░░░░░  5/10
               ──────────
               TOTAL  33/50*
* Rescaled: GitHub N/A · Raw 25/40 → 33/50
```

---

## Example Output (Reference)

```
🔎 SUBNET ANALYZE · Bittensor Mainnet
Apex  UID: 18  ·  2025-03-17
────────────────────

✅ PASSED  39/50

🏷  Type:       LLM Inference · AI Agent
⚙️  Consensus:  Yuma Standard
🔗  Ecosystem:  OTF-funded · dTAO enabled · Community-launched

────────────────────
SCORE
⚡ Emission    ████████░░  8/10
🏥 Net Health  ████████░░  8/10
💻 Dev (90d)   █████████░  9/10
📣 Community   ██████░░░░  6/10
🌐 Ecosystem   ████████░░  8/10
               ──────────
               TOTAL  39/50

────────────────────
METRICS
Age        19mo  (since 2023-08-14)
Emission   1.84 TAO/day · 1.8% of network
Trend      ➡️ Stable  (30d)
Miners     48 active
Validators 12 active
Reg Cost   1.23 TAO
Team       Macrocosmos
Website    macrocosmos.ai

────────────────────
🟢 213 GitHub commits in 90d · 8 contributors · v2.1.0 Feb 2025
🟢 OTF-funded · participates in dTAO dynamic emission
📈 Reg cost up 38% in 30d — strong miner demand signal
⚠️  X community small vs emission rank — awareness gap
⚠️  Single team dependency (Macrocosmos)
🏗️  Referenced in multiple OTF research posts

────────────────────
SIMILAR · LLM Inference
Text Prompting  UID:1   42/50  Original TAO subnet; open LLM prompts
MyShell         UID:3   36/50  Personalised AI assistant inference
Targon          UID:4   34/50  Verifiable LLM inference with proofs

────────────────────
LINKS
Taostats  https://taostats.io/subnets/18
GitHub    https://github.com/macrocosm-os/apex
X         https://x.com/MacrocosmOS
Website   https://macrocosmos.ai

━━━━━━━━━━━━━━━━━━━━
subnet-analyze skill by https://x.com/yellowagmi
━━━━━━━━━━━━━━━━━━━━
```

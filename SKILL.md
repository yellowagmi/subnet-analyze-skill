---
name: subnet-analyze
description: >
  Looks up a specific Bittensor TAO subnet by UID number or name and produces a
  scored summary card. Use this skill whenever the user provides a subnet UID
  (e.g. "netuid 1", "subnet 18", "SN18") or a subnet name (e.g. "Apex",
  "Text Prompting", "MyShell") and wants to know what the subnet does, how it
  scores, and what similar subnets exist. Also trigger when the user asks
  "what is this subnet", "scan subnet X", "check netuid Y", "is subnet Z worth
  watching", or pastes a Taostats URL. 
---

# Subnet Analyze

## Overview

This skill takes a subnet UID or name, resolves it to full subnet metadata,
scores it across 5 Bittensor-native categories, and produces a compact summary
card — including a similar subnets section at the end.

```
INPUT:  Subnet UID (e.g. 18) or subnet name (e.g. "Apex")
OUTPUT: Category tags → Warnings → Metrics → Score → Key signals → Similar subnets
```

**Output compatibility:** This skill is designed to render correctly in Telegram (OpenClaw), Claude.ai UI, and Claude Code CLI terminal. Output uses plain Unicode, short `────` dividers (20 chars), and `█`/`░` progress bars — no box headers, no long dividers, no markdown tables inside the card. Keep all non-URL lines under 42 chars where possible to prevent Telegram bubble wrapping.

**Before starting, read reference files in this order:**
1. `references/UID_RESOLUTION.md`      — How to resolve a UID or name to subnet metadata
2. `references/CATEGORY_TAXONOMY.md`   — Category tag detection logic
3. `references/SCORING_RUBRIC.md`      — Anchored scoring criteria (5 categories, 50 pts)
4. `references/DATA_SOURCES.md`        — API endpoints, fallbacks, query methods
5. `references/OUTPUT_TEMPLATE.md`     — Exact output format to produce

---

## Workflow

### PHASE 0 — UID RESOLUTION

Read `references/UID_RESOLUTION.md` for full details.

Given the input (UID number or subnet name):
1. Resolve to: subnet name, UID, description, owner hotkey, registered miners,
   registered validators, emission (TAO/day), registration cost, launch block/date
2. If the UID does not exist on the Bittensor mainnet → stop, return an error card
3. Confirm this is mainnet (not testnet)

Surface after resolution:
- Subnet name + UID
- Owner / team name (if known)
- Launch date + age in months
- Emission (TAO/day + % of total network emissions)
- Registration cost (TAO)
- Active miners count
- Active validators count
- 30-day registration cost trend (rising / stable / falling)

---

### PHASE 0.25 — ACTIVE SUBNET GATE

Before proceeding, confirm the subnet is active and purposeful. Unlike Base chain
tokens, nearly all Bittensor subnets are AI-related — so the gate checks
**activity**, not AI classification.

**Activity signals to check (need at least 2):**
- Emission > 0 TAO/day (subnet is earning)
- At least 8 registered miners
- At least 3 registered validators
- GitHub repo with commits in the last 90 days
- Active X/Twitter account or Discord community

**Decision logic:**

| Signals found | Action |
|---------------|--------|
| 3+ active signals | ✅ Proceed to Phase 0.5 |
| 2 active signals   | ⚠️ Borderline — proceed with yellow warning in card |
| 0–1 active signals | 🛑 Stop — return Inactive Subnet Card (see OUTPUT_TEMPLATE.md) |

---

### PHASE 0.5 — CATEGORY DETECTION

Read `references/CATEGORY_TAXONOMY.md` for tag definitions and detection logic.

Detect and assign:
- **Subnet Type tag** (one primary, one secondary allowed)
- **Consensus Mechanism tag**: Yuma standard / Custom PoW / Hybrid / Unknown
- **Ecosystem tags** (1–3 max): e.g. `OTF-funded` / `Cross-chain bridge` /
  `Validator DAO` / `Enterprise partner` / `Community-launched`

Tags are displayed at the very top of the output card.

---

### PHASE 1 — SOFT FILTER CHECK

Unlike a scanner skill, do NOT reject the subnet — the user explicitly asked
about it. Instead, flag any concern as a warning in the output card.

| Check | Criterion | If failed |
|-------|-----------|-----------|
| Emission | > 0 TAO/day | ⚠️ "Subnet currently earning zero emissions" |
| Age | Registered > 14 days ago | ⚠️ "Very new subnet — limited track record" |
| Miners | ≥ 8 active miners | ⚠️ "Low miner count — subnet may be understaffed" |
| Validators | ≥ 3 active validators | ⚠️ "Low validator count — consensus risk" |
| Reg cost | < 50,000 TAO | ⚠️ "Extremely high registration cost — may signal low demand" |
| Mainnet | Must be mainnet | 🛑 Stop — return error card |

Warnings are shown inline in the output card below the category tags.

---

### PHASE 2 — SCORE

Score the subnet across 5 Bittensor-native categories. **Read
`references/SCORING_RUBRIC.md` before scoring.**

| # | Category | Max Points | Primary Data Source |
|---|----------|-----------|---------------------|
| 1 | Emission & network demand | 10 | Taostats, bittensor.org |
| 2 | Network health | 10 | Taostats (miners, validators, uptime) |
| 3 | GitHub / dev activity | 10 | GitHub (commits, PRs, releases — 90d) |
| 4 | X / community mindshare | 10 | Web search, X profile |
| 5 | Ecosystem integration | 10 | OTF grants, dApps, bridges, partners |

**Total: 50 points**

Score thresholds (used only to label the card — no rejection):

| Score | Label |
|-------|-------|
| 36–50 | ✅ PASSED |
| 25–35 | 👀 WATCHLIST |
| 0–24  | ❌ LOW SCORE |

**N/A handling:** If a data source is unavailable, mark the category N/A.
Exclude N/A categories from the denominator and rescale to /50.
Never assign 0 simply because data is unavailable.
Spend at least 2–3 tool calls per scoring category on top candidates.

---

### PHASE 3 — SIMILAR SUBNETS

After scoring, surface 3–5 subnets in the same **Subnet Type** category.

**Source priority:**
1. Check if a prior scan was run in this conversation session — if so, pull
   matching subnets from that scan's PASSED list filtered by the same category.
2. If no prior scan exists, run a targeted mini-scan:
   - Fetch Taostats subnet list
   - Filter by same category tag
   - Score top 3–5 candidates using 1–2 tool calls each (lighter than full scan)
   - Only surface subnets that would score ≥ 25 (WATCHLIST or above)

**Output format:** Compact — name, UID, emission, score, one-liner only.
No full key signals block.

---

### PHASE 4 — OUTPUT

Follow the **exact** format in `references/OUTPUT_TEMPLATE.md`. Do not use markdown tables, headers, or prose paragraphs — the output must match the template structure precisely.

**Screenshottable + CLI rules (non-negotiable):**
- Always open with the `┌─┐` box header — this is the screenshot boundary
- Always show the verdict (`✅ PASSED / 👀 WATCHLIST / ❌ LOW SCORE — X/50`) immediately below the box, followed by `════` divider
- Score breakdown MUST use `█` / `░` progress bars (10 chars wide) — never a table
- Signals section: flat bullet rows only — no sub-bullets, no bold, no markdown headers
- Similar subnets: flat rows only — no markdown tables
- Always close with the `━━━` brand footer on both sides
- Use only plain Unicode (`█ ░ ┌ ─ ┐ └ ┘ │ ════ ━━━`) — renders in Claude.ai UI and Claude Code CLI terminal
- Never use HTML, markdown tables, or `**bold**` inside the card — breaks CLI rendering

**Data rules:**
- Never fabricate metrics — if unavailable, write `N/A`
- All emission figures must include the date of retrieval
- Scores must be integers (no decimals)
- N/A rescaling footnoted directly below the TOTAL line
- Registration cost always in TAO — never convert to USD unless user requests

---

## Error Handling

| Failure | Action |
|---------|--------|
| UID not found on mainnet | Return error card: "Subnet UID [X] not found on Bittensor mainnet." |
| Name resolves to multiple UIDs | List candidates and ask user to confirm which UID |
| Taostats unreachable | Fallback: bittensor.org explorer or web search `taostats.io subnet [UID]` |
| GitHub not findable | Mark Category 3 as N/A, rescale |
| Zero emission subnet | Flag as warning, still score remaining categories |
| Similar subnets mini-scan < 3 results | Show what's found, note "Limited comparables in [CATEGORY]" |

---

## Important Constraints

- **Score is comparable across subnets** — same rubric, same scale every time
- **Do not invent or extrapolate metrics.** If unavailable, say N/A
- **Date windows:** Emission/network = current snapshot. GitHub = last 90 days.
  X mindshare = last 30 days. Registration cost trend = last 30 days.
- **The card is a summary, not a full report.** Key Signals: 4–6 bullets max
- **Mainnet only.** Never score testnet subnets without explicitly noting it
- **Registration cost is in TAO, not USD** — never convert unless user requests it

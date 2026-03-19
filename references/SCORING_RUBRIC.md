# Scoring Rubric — Subnet Analyze

All five categories use a 0–10 integer scale. Total is out of 50.
If a category's data is unavailable after all fallbacks, mark as N/A and rescale.

The rubric is designed to be **comparable across all subnets**. A subnet scoring
38 here is genuinely stronger than one scoring 28 — use the anchors consistently.

---

## Category 1 — Emission & Network Demand (0–10)

**What it measures:** How much of the Bittensor network's total emissions this
subnet is earning, and whether that share is growing or declining. This is the
closest equivalent to trading volume in the token world.

**Primary source:** Taostats subnet emission panel (current snapshot)
**Secondary source:** Taostats 30-day emission history chart

| Score | Anchor |
|-------|--------|
| 10 | Top 5 subnets by emission share; share stable or growing over 30 days |
| 8–9 | Top 10 subnets; emission ≥ 1.5 TAO/day; share stable |
| 6–7 | Top 20 subnets; emission ≥ 0.5 TAO/day; no major decline |
| 4–5 | Earning emissions but below median; or recent decline > 30% in 30 days |
| 2–3 | Minimal emissions (< 0.1 TAO/day); or newly registered with no track record |
| 0–1 | Zero or near-zero emissions; subnet appears dormant |
| N/A | Taostats and all fallbacks unreachable; cannot retrieve emission data |

**Signals to collect:**
- Current TAO/day
- % of total network emissions
- 30-day trend (rising / stable / falling > 20%)
- Rank among all subnets by emission

---

## Category 2 — Network Health (0–10)

**What it measures:** The quality and stability of the subnet's validator and
miner ecosystem. A subnet with many active validators and miners has robust
consensus and genuine demand for participation.

**Primary source:** Taostats subnet network stats panel
**Secondary source:** Web search for known validator teams on the subnet

| Score | Anchor |
|-------|--------|
| 10 | ≥ 64 active miners, ≥ 16 validators, registration cost stable or rising, low deregistration rate |
| 8–9 | ≥ 32 miners, ≥ 8 validators, healthy reg cost, no major deregistrations in 30d |
| 6–7 | 16–32 miners, 4–8 validators, reg cost in normal range, minor churn acceptable |
| 4–5 | 8–16 miners, 3–4 validators, some churn, reg cost declining |
| 2–3 | < 8 miners or < 3 validators, high churn, very low or very high reg cost |
| 0–1 | Near-empty subnet (< 4 miners, < 2 validators) or mass deregistration event |
| N/A | Network stats unavailable after all fallbacks |

**Signals to collect:**
- Active miners count
- Active validators count
- Registration cost (TAO) + 30-day trend
- Any known deregistration events or validator exits

---

## Category 3 — GitHub / Dev Activity (0–10)

**What it measures:** How actively the subnet's codebase is being developed.
Fresh commits, open PRs, and recent releases signal an engaged engineering team.

**Primary source:** GitHub repository (identified in UID Resolution Step 4)
**Date window:** Last 90 days only

| Score | Anchor |
|-------|--------|
| 10 | ≥ 100 commits in 90d, ≥ 5 contributors, release in last 30d, open PRs being reviewed |
| 8–9 | 50–100 commits, ≥ 3 contributors, release in last 60d |
| 6–7 | 20–50 commits, active PRs, last release within 90d |
| 4–5 | 5–20 commits, low contributor count, no recent release |
| 2–3 | < 5 commits in 90d, single contributor, last release > 90d ago |
| 0–1 | No commits in 90d, repo appears abandoned |
| N/A | No GitHub repo found after all detection methods; or repo is private |

**Signals to collect:**
- Commit count (90d)
- Contributor count (unique authors in 90d)
- Most recent release / tag date
- Open PR count
- Repo stars / forks (as proxy for developer interest)

---

## Category 4 — X / Community Mindshare (0–10)

**What it measures:** How much organic attention the subnet is receiving on X
(Twitter) and in the broader Bittensor community. Strong mindshare indicates
growing awareness and potential validator/miner recruitment.

**Primary source:** Web search for subnet name + X mentions (30-day window)
**Secondary source:** Subnet's own X account engagement

| Score | Anchor |
|-------|--------|
| 10 | Official X account with ≥ 10k followers, frequent mentions by major Bittensor accounts, trending within TAO community in last 30d |
| 8–9 | Official X account with ≥ 2k followers, regular posting, mentions by ≥ 5 notable accounts |
| 6–7 | Active X account with ≥ 500 followers, some community mentions, occasional posts |
| 4–5 | Small X account (< 500 followers) or infrequent posts, limited community mention |
| 2–3 | Minimal X presence, mostly ignored outside core team |
| 0–1 | No X account found, no community discussion in 30d |
| N/A | Cannot find any X or community presence after extensive search |

**Signals to collect:**
- Official X handle and follower count
- Post frequency in last 30 days
- Notable mentions (e.g. Taostats, major validators, TAO influencers)
- Discord / Telegram activity if available

---

## Category 5 — Ecosystem Integration (0–10)

**What it measures:** How embedded the subnet is in the broader Bittensor and
Web3 ecosystem — OTF support, dApps built on it, bridges to other chains,
enterprise partnerships, and dTAO participation.

**Primary source:** Web search + subnet website / docs
**Secondary source:** OTF blog, Bittensor ecosystem maps

| Score | Anchor |
|-------|--------|
| 10 | OTF grant received, ≥ 3 dApps or integrations built on the subnet, active cross-chain bridge, enterprise partner disclosed |
| 8–9 | OTF-funded OR 2 integrations, active in dTAO, known validator teams publicly committed |
| 6–7 | 1 notable integration or dApp, mentioned in OTF communications, some cross-ecosystem activity |
| 4–5 | Limited integrations, subnet is self-contained, no OTF connection found |
| 2–3 | No integrations, no OTF mention, isolated subnet with no ecosystem presence |
| 0–1 | Completely isolated, no evidence of any external connections |
| N/A | Cannot find any ecosystem information after extensive search |

**Signals to collect:**
- OTF grant status (check opentensor.ai/grants)
- dApps or products built using the subnet's output
- Cross-chain bridges or token connections
- Enterprise or research partnerships
- dTAO participation (if applicable)

---

## N/A Rescaling Formula

When one or more categories are N/A:

```
rescaled_score = (raw_points / available_max) × 50
```

Example: 3 categories scored (30 pts max available), raw score = 22
→ rescaled = (22 / 30) × 50 = 36.7 → round to 37

Always footnote the rescaling below the score table in the output card.

---

## Score Comparability Note

This rubric is designed to produce scores comparable across all subnets. A
score of 38 here reflects the same relative quality as a 38 in the
crypto-ai-scanner-base rubric — strong on most dimensions, with some gaps.

Do not inflate scores. Use the anchors literally. If a subnet scores a 4 on
network health because it has only 6 miners, write 4 — not 6.

# UID Resolution — Subnet Analyze

Given a raw UID number or subnet name, resolve it to full subnet metadata before scoring.

---

## Step 1 — Input Normalisation

The user may provide the subnet in several forms. Normalise before querying:

| Input form | Example | Normalise to |
|------------|---------|--------------|
| Raw number | `18` | UID: 18 |
| "netuid" prefix | `netuid 18` | UID: 18 |
| "SN" prefix | `SN18` | UID: 18 |
| "subnet" prefix | `subnet 18` | UID: 18 |
| Name (exact) | `"Apex"` | Look up UID by name |
| Name (partial) | `"text prompt"` | Fuzzy-match to closest subnet name |
| Taostats URL | `taostats.io/subnets/18` | Extract UID: 18 |

If a name is provided, perform a name→UID resolve in Step 2 before proceeding.

---

## Step 2 — Primary Resolution (Taostats)

**Endpoint:**
```
https://taostats.io/subnets/[UID]
```

Web-fetch this page. Extract the following fields:

| Field | Location on page | Notes |
|-------|-----------------|-------|
| Subnet name | Page title / header | e.g. "Apex", "Text Prompting" |
| UID | URL + page header | Integer |
| Description | About section | May be short or absent |
| Owner hotkey | Subnet info panel | SS58-format address |
| Team / project name | About / links section | May need cross-referencing X or GitHub |
| Launch block | Subnet info panel | Convert to approximate date |
| Active miners | Network stats panel | Integer |
| Active validators | Network stats panel | Integer |
| Emission (TAO/day) | Emission panel | Float — note retrieval date |
| Emission (% of total) | Emission panel | Float |
| Registration cost (TAO) | Registration panel | Float |
| 30d reg cost trend | Registration chart | Rising / Stable / Falling |
| Subnet GitHub link | Links section | URL or null |
| Subnet X/Twitter link | Links section | URL or null |
| Subnet website | Links section | URL or null |

**Name → UID Resolve:**
If user provided a name, fetch:
```
https://taostats.io/subnets/
```
Scan the subnet list for a name match. If multiple partial matches, list them
and ask the user to confirm the correct UID before proceeding.

---

## Step 3 — Fallback Resolution

If Taostats is unreachable or the page fails to load:

**Fallback A — bittensor.org explorer:**
```
https://x.taostats.io/subnet/[UID]
```
or
```
https://bittensor.org/explorer
```
Search for the UID in the explorer interface.

**Fallback B — Web search:**
```
"subnet [UID]" site:taostats.io
```
or
```
bittensor netuid [UID] subnet name miners validators
```
Extract what's available from search snippets and cached pages.

**Fallback C — Subtensor RPC (advanced):**
If web sources fail entirely, note to the user that direct RPC query is possible
via `btcli subnet list` but cannot be executed in this environment. Suggest the
user verify via `btcli` and paste the output.

---

## Step 4 — GitHub Repository Identification

The GitHub repo is needed for Category 3 scoring (dev activity).

**Detection method (in order):**
1. Check the Taostats subnet page links section for a direct GitHub URL
2. Web search: `bittensor subnet [UID] [SUBNET NAME] github`
3. Search GitHub directly: `github.com/search?q=bittensor+[SUBNET NAME]`
4. Check the subnet owner's hotkey social profiles for a linked repo

Once found, record:
- Repo URL
- Primary language
- Stars / forks
- Last commit date
- Commit count (last 90 days) — use GitHub API or web search

If no repo is found after all steps, mark GitHub as `N/A`.

---

## Step 5 — Age Calculation

Convert the launch block number to an approximate date:

- Bittensor mainnet produces ~1 block every 12 seconds
- Formula: `launch_date ≈ genesis_date + (launch_block × 12s)`
- Bittensor mainnet genesis: ~March 2023 (block 0)
- For a more precise date, use: web search `bittensor subnet [UID] launch date`
  or check Taostats block explorer for the block timestamp

Express age as:
- `Xmo` if < 24 months (e.g. `18mo`)
- `Xyr Ymo` if ≥ 24 months (e.g. `2yr 1mo`)

---

## Resolution Output (pass to next phases)

After completing Steps 1–5, you should have:

```
resolved_subnet = {
  name:              "...",
  uid:               N,
  description:       "...",
  owner_hotkey:      "5F...",
  team_name:         "..." or null,
  launch_date:       "YYYY-MM-DD (approx)",
  age:               "Xmo",
  emission_per_day:  X.XX,        ← TAO/day, as of [DATE]
  emission_pct:      X.X%,        ← % of total network emissions
  reg_cost_tao:      X.XX,        ← TAO
  reg_cost_trend:    "Rising / Stable / Falling",
  active_miners:     N,
  active_validators: N,
  github_url:        "https://github.com/..." or null,
  x_url:             "https://x.com/..." or null,
  website_url:       "https://..." or null,
  warnings:          []           ← populate with soft filter flags
}
```

If any field is unavailable after trying all fallbacks, set it to `null` and
it will render as `N/A` in the output card.

# Data Sources — Subnet Analyze

Primary and fallback data sources for each phase of the skill.
Always try sources in the order listed. Move to fallback only if the primary fails.

---

## Subnet Metadata (Phase 0 — UID Resolution)

### Primary
```
https://taostats.io/subnets/[UID]
```
Web-fetch this page. Contains: subnet name, description, owner hotkey, miners,
validators, emission, registration cost, launch block, links.

### Fallback A
```
https://x.taostats.io/subnet/[UID]
```
Alternative Taostats interface — often faster for structured data.

### Fallback B — Subnet list (for name → UID resolve)
```
https://taostats.io/subnets/
```
Contains the full list of registered subnets with names and UIDs.

### Fallback C — Web search
```
"bittensor subnet [UID]" OR "netuid [UID]" site:taostats.io
```
Or broader:
```
bittensor netuid [UID] subnet name validators miners
```

### Fallback D — bittensor.org
```
https://bittensor.org/
```
Official site — may have subnet registry or documentation links.

---

## Emission Data (Category 1 Scoring)

### Primary
```
https://taostats.io/subnets/[UID]
```
Emission panel: TAO/day, % of total, 30-day trend chart.

### Fallback
```
https://taostats.io/emissions/
```
Network-wide emission table — filter by UID to get the subnet's share.

Web search fallback:
```
taostats subnet [UID] emission TAO per day
```

---

## Network Health Data (Category 2 Scoring)

### Primary
```
https://taostats.io/subnets/[UID]
```
Network stats panel: active miners count, active validators count,
registration cost (TAO), registration cost chart.

### Fallback A — Neuron list
```
https://taostats.io/subnets/[UID]/neurons
```
Lists all registered neurons (miners + validators) with status.

### Fallback B — Web search
```
bittensor subnet [UID] miners validators count 2025
```

---

## GitHub / Dev Activity (Category 3 Scoring)

### Primary — GitHub API (via web search or web_fetch)
Once repo URL is known:
```
https://api.github.com/repos/[OWNER]/[REPO]/commits?since=[90_DAYS_AGO]&per_page=100
```
For contributor count:
```
https://api.github.com/repos/[OWNER]/[REPO]/contributors?per_page=30
```
For releases:
```
https://api.github.com/repos/[OWNER]/[REPO]/releases?per_page=5
```

### Fallback A — GitHub web page
```
https://github.com/[OWNER]/[REPO]
```
Web-fetch the repo page and extract commit activity, last commit date, star count.

### Fallback B — Web search for repo
```
bittensor subnet [UID] [NAME] github repository
```
Or:
```
site:github.com bittensor [SUBNET NAME]
```

---

## X / Community Mindshare (Category 4 Scoring)

### Primary — Official X account
Once X handle is known, web search:
```
[X HANDLE] site:x.com followers posts
```
Or web-fetch the X profile page for follower count and recent activity.

### Mentions search
```
bittensor "[SUBNET NAME]" site:x.com
```
```
"subnet [UID]" bittensor x.com 2025
```

### Community discussion
```
bittensor subnet [UID] discord telegram community
```
```
"[SUBNET NAME]" bittensor reddit OR discord
```

---

## Ecosystem Integration (Category 5 Scoring)

### OTF Grants
```
https://opentensor.ai/grants
```
Web-fetch or web search:
```
"[SUBNET NAME]" opentensor foundation grant
```

### dApps and integrations
```
"[SUBNET NAME]" bittensor integration dApp API built on
```
```
site:github.com bittensor "[SUBNET NAME]" integration
```

### Cross-chain bridges
```
"[SUBNET NAME]" bridge ethereum base solana TAO
```

### dTAO participation
```
bittensor dTAO subnet [UID] dynamic emission
```
Taostats dTAO dashboard if available.

---

## Error / Fallback Summary Table

| Failure scenario | Action |
|-----------------|--------|
| Taostats page 404 | Try x.taostats.io fallback, then web search |
| Taostats rate limited | Wait and retry once; then use web search |
| GitHub API rate limited | Fetch the GitHub web page directly instead |
| X profile blocked | Use web search `[HANDLE] x.com followers` for count estimate |
| OTF grants page down | Web search `opentensor foundation grants [SUBNET NAME]` |
| No website found | Mark ecosystem tag as `Unknown`; note in output card |
| All sources fail for a category | Mark category as N/A; apply rescaling formula from SCORING_RUBRIC.md |

---

## Notes on Data Freshness

- Emission data: always note the retrieval date in the output card
- Miner/validator counts: point-in-time snapshot (can fluctuate daily)
- GitHub: use only commits within the last 90 days — do not count older activity
- X mindshare: use only mentions/posts within the last 30 days
- Registration cost: record as current snapshot + 30-day trend direction

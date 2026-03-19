# 🔎 Subnet Analyze Skill

> An agent skill that researches any Bittensor subnet by UID or name and produces a structured, scored summary card — covering emissions, network health, dev activity, community mindshare, and ecosystem integration.

---

## 📖 What It Does

Give Agent a subnet UID, name, or Taostats URL and it returns a **scored summary card** with:

- 🏷️ Category tags (subnet type, consensus mechanism, ecosystem)
- ⚠️ Warnings (zero emissions, low miners, very new subnet, etc.)
- 📊 Key metrics — TAO/day, miner/validator counts, registration cost, launch date
- 🧮 Score out of 50 across 5 Bittensor-native categories
- 🔑 Key signals & risks with cited data
- 🔄 3–5 similar subnets in the same category

**Score thresholds:**

| Score | Label |
|-------|-------|
| 36–50 | ✅ PASSED |
| 25–35 | 👀 WATCHLIST |
| 0–24 | ❌ LOW SCORE |

---

## 🗂️ Repo Structure

```
subnet-analyze/
├── SKILL.md                          # Main skill entrypoint (Agent reads this first)
└── references/
    ├── UID_RESOLUTION.md             # How to resolve a UID or name to subnet metadata
    ├── CATEGORY_TAXONOMY.md          # Category tag detection logic
    ├── SCORING_RUBRIC.md             # Anchored scoring criteria (5 categories, 50 pts)
    ├── DATA_SOURCES.md               # API endpoints, fallbacks, query methods
    └── OUTPUT_TEMPLATE.md            # Exact output format
```

---

## 🚀 Installation — How to Add This Skill 

This skill uses the **Claude Skills system**. Skills are folders of markdown files that Agent reads before answering relevant queries.

### Step 1 — Download the skill files

Clone or download this repository:

```bash
git clone https://github.com/yellowagmi/subnet-analyze-skill
```

Or download the ZIP from the GitHub UI (Code → Download ZIP).

### Step 2 — Add Agent Skill

Choose the method that matches how you use the skill:

---

#### Option A — Claude.ai (Web / Mobile / Desktop)

1. Go to [claude.ai](https://claude.ai) and open **Settings**
2. Navigate to **Skills** (or your workspace's skill manager)
3. Create a new skill folder named `subnet-analyze`
4. Upload `SKILL.md` and the entire `references/` folder, preserving the directory structure

---

#### Option B — Claude Code (CLI)

Claude Code reads skills from a local `skills/` directory in your project. Point it at the cloned folder:

```bash
# Clone into your project's skills directory
mkdir -p ./skills
cp -r subnet-analyze ./skills/

# Or set CLAUDE_SKILLS_PATH to a global skills directory
export CLAUDE_SKILLS_PATH="$HOME/.claude/skills"
mkdir -p $CLAUDE_SKILLS_PATH
cp -r subnet-analyze $CLAUDE_SKILLS_PATH/
```

Then in any Claude Code session, the skill is auto-detected when you mention a Bittensor subnet.

---

#### Option C — OpenClaw

```bash
# From your workspace
mkdir -p skills
cd skills
git clone https://github.com/yellowagmi/subnet-analyze-skill
```

### Step 3 — Verify it's working

Start a new conversation and type:

```
Look up subnet 18
```

Agent should automatically trigger the skill and return a full scored card for the Apex subnet.

---

## 💬 How to Use It

Once installed, just mention a subnet naturally — Agent detects the intent automatically.

### Trigger phrases

| What you type | What happens |
|---|---|
| `Look up subnet 18` | Resolves UID 18, full scored card |
| `Check netuid 64` | Resolves UID 64 |
| `Scan SN3` | Resolves SN3 (Templar) |
| `What is the Apex subnet?` | Resolves by name |
| `Is subnet 27 worth watching?` | Full analysis + WATCHLIST/PASSED verdict |
| Paste a `taostats.io/subnets/X` URL | Extracts UID and runs analyze |

### Example output (abbreviated)

```
# 🔎 Subnet Analyze: Templar (UID: 3)
Analyze date: 2026-03-18 | Network: Bittensor Mainnet

🏷️ Subnet Type:  Distributed AI Pre-Training
⚙️  Consensus:    Yuma Standard + Custom Gauntlet
🔗 Ecosystem:    Covenant AI Stack · Enterprise Partner · dTAO Active

📊 Metrics
Emission: ~5.62% of total | Active Nodes: 70+ | Age: ~36mo

🧮 Score: 40/50 — ✅ PASSED
Emission: 9 | Network Health: 7 | GitHub: 9 | Community: 8 | Ecosystem: 7

🔑 Key Signals
🟢 Covenant-72B — largest decentralised LLM pre-training run in history (72B params)
🟢 Jack Clark (Anthropic co-founder) publicly acknowledged the achievement
📈 Token up 75% in 7 days post-announcement
⚠️ High hardware barrier: ≥ 8x B200 GPUs required for competitive mining
```

---

## 🧮 Scoring Categories

| # | Category | Max | What it measures |
|---|---|---|---|
| 1 | Emission & Network Demand | 10 | TAO/day share + 30d trend |
| 2 | Network Health | 10 | Miners, validators, reg cost stability |
| 3 | GitHub / Dev Activity | 10 | Commits, contributors, releases (90d window) |
| 4 | X / Community Mindshare | 10 | Followers, mentions, community engagement (30d) |
| 5 | Ecosystem Integration | 10 | OTF grants, dApps, bridges, enterprise partners |

**N/A handling:** If a data source is unavailable, that category is excluded and the score is rescaled to /50 automatically.

---

## 🔌 Data Sources Used

- **[Taostats](https://taostats.io/subnets/)** — primary source for emission, miners, validators, registration cost
- **GitHub** — dev activity (commits, PRs, releases over 90 days)
- **X / Twitter** — community mindshare, follower count, post frequency
- **Web search** — OTF grants, partnerships, ecosystem integrations, launch dates
- **Bittensor Explorer** — fallback for subnet metadata (`x.taostats.io`)

---

## ⚙️ Requirements

- Works out of the box with no API keys — Agents uses web search for all data sources including X/Twitter public pages

### Optional: Richer X/Twitter Data (Category 4 Scoring)

By default, Category 4 (X / Community Mindshare) is scored using web search to estimate follower counts, post frequency, and community mentions. This works but is shallow — if X data can't be confirmed, the category is marked **N/A** and the score is rescaled automatically.

For higher-confidence Category 4 scores, you can optionally wire in the **X API (pay-per-use, no subscription required)** 

| | Without X API | With X API |
|---|---|---|
| Follower count | Estimated | Exact, real-time |
| Post frequency | Approximate | Precise (last 30d) |
| Engagement metrics | N/A | Likes, replies, reposts |
| Category 4 confidence | Low–Medium | High |
| Cost | Free | ~cents per lookup |

> X API free tier does **not** support reading posts or profiles — you need at least the pay-per-use tier with credits loaded.

---

## 📄 License

MIT — free to use, modify, and redistribute. Attribution appreciated but not required.

---

## 🙏 Credits

Skill design and scoring rubric by YellowAgent. Bittensor network data sourced from Taostats, GitHub, and public web sources. This skill is not affiliated with the Opentensor Foundation or any Bittensor subnet team.

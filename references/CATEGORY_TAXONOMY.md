# Category Taxonomy — Subnet Analyze

This file defines the category tags used in the summary card and the detection
logic for assigning them. Tags are displayed at the top of every output card.

---

## Tag Groups

There are three tag groups. Assign one from each group (or "Unknown" if undetectable).

---

### Group 1: Subnet Type (Primary Category)

Assign ONE primary type. A secondary type is allowed if the project clearly spans two.

| Tag | Description | Detection Signals |
|-----|-------------|-------------------|
| `LLM Inference` | Subnet provides decentralised text generation or instruction-following via LLMs | Mentions "text generation", "language model", "chat completion", "prompting", "LLM"; validators run inference servers |
| `Image Generation` | Subnet produces images from prompts via diffusion or other models | Mentions "image generation", "text-to-image", "diffusion", "stable diffusion", "FLUX" |
| `Data & Scraping` | Subnet sources, validates, or distributes structured data | Mentions "data scraping", "web crawl", "dataset", "data validation", "oracle data", "structured output" |
| `AI Trading / Finance` | Subnet generates or evaluates trading signals, predictions, or financial models | Mentions "trading signals", "price prediction", "alpha", "financial model", "DeFi analytics" |
| `Compute / Infrastructure` | Subnet provides raw GPU compute, storage, or networking for AI workloads | Mentions "compute", "GPU", "decentralised cloud", "IPFS", "storage", "bandwidth" |
| `Code Generation` | Subnet generates or evaluates code | Mentions "code generation", "programming", "software synthesis", "coding assistant" |
| `Multimodal` | Subnet handles mixed input types (text + image, audio, video) | Mentions "multimodal", "audio", "speech", "video", "vision-language" |
| `Validator / Consensus Tool` | Subnet provides tooling for validators or improves consensus mechanisms | Mentions "validator tooling", "consensus improvement", "weight-setting", "metagraph" |
| `AI Agent` | Subnet runs or coordinates autonomous AI agents performing multi-step tasks | Mentions "agent", "autonomous", "task completion", "multi-step", "tool use" |
| `Other / Research` | Early-stage or experimental subnets not clearly fitting above | Use only as last resort |

**Detection method:**
1. Read the subnet description on Taostats
2. Read the project's X bio, pinned posts, and any linked website
3. Web search: `bittensor subnet [UID] [NAME] what does it do`
4. Check the GitHub README if available

---

### Group 2: Consensus Mechanism

Assign ONE. Determines how the subnet evaluates miner work.

| Tag | Meaning |
|-----|---------|
| `Yuma standard` | Uses Bittensor's standard Yuma consensus with validator-assigned weights |
| `Custom PoW` | Uses a custom proof-of-work scoring mechanism specific to the subnet's task |
| `Hybrid` | Combines Yuma with additional off-chain evaluation or custom scoring layers |
| `Unknown` | Mechanism not documented or determinable from available sources |

**Detection method:**
- Read subnet documentation / GitHub README for consensus description
- Web search: `bittensor subnet [UID] consensus mechanism validator`

---

### Group 3: Ecosystem Tags (1–3 max)

Pick the most relevant. These provide context about funding, integrations, and community.

| Tag | When to assign |
|-----|---------------|
| `OTF-funded` | Subnet has received an Opentensor Foundation grant or is officially supported |
| `Validator DAO` | Subnet has a formal or informal validator coordination structure |
| `Enterprise partner` | Subnet has a disclosed partnership with a non-crypto company or institution |
| `Cross-chain bridge` | Subnet output or tokens are bridged to another chain (Ethereum, Base, Solana, etc.) |
| `Community-launched` | No formal team or VC backing — grassroots / permissionless origin |
| `VC-backed` | Project has disclosed venture capital or institutional funding |
| `dTAO enabled` | Subnet participates in dynamic TAO (dTAO) emission allocation |
| `Testnet proven` | Subnet ran successfully on testnet before mainnet registration |
| `Academic origin` | Subnet emerged from academic research or is run by a university team |

**Detection method:**
- Web search `bittensor subnet [NAME] opentensor grant OR funding OR partnership`
- Check OTF blog / announcements for the subnet name
- Check subnet GitHub for ACKNOWLEDGEMENTS, FUNDING.md, or README mentions

---

## Output Format for Tags

Tags appear at the very top of the summary card, formatted as:

```
🏷️ Subnet Type:      LLM Inference  (secondary: AI Agent)
⚙️ Consensus:        Yuma standard
🔗 Ecosystem:        OTF-funded · dTAO enabled · Community-launched
```

If a tag cannot be determined, show `Unknown` rather than omitting the line.

---

## Using Tags for Similar Subnets Search

When building the Similar Subnets section (Phase 3), match on **Subnet Type**
(Group 1) only. Do not filter by Consensus Mechanism or Ecosystem tags — too narrow.

Mini-scan search query template:
```
bittensor [SUBNET TYPE] subnet taostats 2024 2025
```

Examples:
```
bittensor LLM inference subnet taostats
bittensor image generation subnet netuid
bittensor data scraping subnet bittensor.org
```

Score candidates using emission share as a quick proxy before full scoring.
Only surface subnets scoring ≥ 25 (WATCHLIST or above) in the similar section.

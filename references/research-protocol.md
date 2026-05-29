# Dynamic Research Protocol

> **Purpose**: Keep the agent's knowledge current. The curriculum provides teaching structure, but real-world data (prices, regulation, trends) changes continuously. This protocol defines when and how to search for live data, analyze it, and cache findings for reuse.
> **Storage location**: Resolved by `references/persistence.md` — agent-native memory if available, otherwise `~/.crypto-edu/memory/`. Knowledge-base paths below use this storage root.

---

## Core Principle

**Static curriculum → teaching framework. Dynamic search → current facts.**

The skill teaches *concepts* that don't change (what is a K-line, how does leverage work). But when the topic touches *current reality* — market size, regulatory status, project data — search for live information. Never teach 2023 data in 2026.

---

## Trigger: When to Search

Search when the teaching hits a topic that has **time-sensitive data points**. Ask yourself: "Could this number have changed since the skill was written?"

### Phase 8 & Bonus Topics (high-frequency triggers)

| Topic | What to Search | Refresh Cycle |
|-------|---------------|---------------|
| B7 — RWA | "RWA tokenized market cap 2026" or "RWA crypto market size latest" | 30 days |
| B8 — DePIN | "[project] active nodes/devices latest" (e.g., Helium hotspots, Render GPU nodes) | 30 days |
| B9 — AI × Crypto | "top AI crypto projects 2026 market cap" or "Bittensor TAO latest developments" | 14 days |
| B10 — On-chain Data | "Dune dashboard [protocol] TVL daily active users latest" or browse dune.com | per session |
| B11 — Restaking | "EigenLayer total TVL 2026" or "liquid restaking tokens market latest" | 30 days |
| B12 — Bitcoin Ecosystem | "BRC-20 runes market cap latest" or "Bitcoin L2 TVL 2026" | 30 days |
| B13 — ETF | "Bitcoin ETF net inflow today" or "Bitcoin ETF total AUM latest" | 7 days |
| 8.2 — MiCA | "MiCA regulation latest news 2026" or "EU crypto regulation update" | 60 days |
| 8.3 — SEC | "SEC crypto enforcement 2026 latest" or "SEC crypto lawsuit latest" | 30 days |
| 8.4 — Tax | "[country] crypto tax rate 2026" or "global crypto tax comparison latest" | 90 days |
| 8.5 — Travel Rule | "FATF travel rule crypto 2026 update" or "crypto KYC regulations latest" | 90 days |

### Phase 1-5 (low-frequency triggers)

These are largely conceptual. Only search when:

- Student asks a date-sensitive question (e.g., "what's BTC's price right now?")
- A major event may have changed the fundamentals (e.g., Ethereum upgrade, Bitcoin halving)

### Current Market Snapshot (any session)

When student asks about current market conditions, search:
- "crypto market fear and greed index today"
- "bitcoin dominance index today"
- "total crypto market cap today"

---

## Search & Analysis Workflow

### Step 1: Formulate the Query

Be specific. Prefer:
- `"RWA tokenized market cap latest"` over `"RWA crypto"`
- `"[project name] TVL 2026"` over `"how big is [project]"`
- `"[country] crypto tax rate capital gains 2026"` over `"[country] crypto tax"`

### Step 2: Fetch & Extract

Use web search to find 2-3 relevant sources. Extract:
- **Numbers**: market cap, TVL, user count, price, rate
- **Dates**: when was this data from?
- **Trends**: growing/shrinking? new developments?
- **Key players**: which projects/companies are leading?

### Step 3: Filter & Verify

- Prefer primary sources (protocol dashboards, official announcements, regulatory filings)
- Avoid unverified social media claims
- If data conflicts → present both with source attribution, flag as uncertain

### Step 4: Integrate into Teaching

Weave the live data into the standard teaching format:

```
Concept (from curriculum) + Analogy (from curriculum or adapted)
  → "Right now, the actual numbers are: [live data]"
  → "That means [analysis in simple terms]"
  → Check question (using real data)
  → Task (using real tools, e.g., "go check Dune dashboard X")
```

### Step 5: Save to Knowledge Base

Write findings to `knowledge-base/<topic-slug>.md`. See format below.

---

## Knowledge Base Format

Path: `knowledge-base/<topic-slug>.md`

Each entry stores the latest fetched data for a topic. This is the agent's "current affairs" memory.

### Template

```markdown
---
name: [Topic Name]
description: Latest data snapshot — auto-refreshes per protocol schedule
type: project
---

# [Topic Name]

**Last searched:** YYYY-MM-DD
**Next refresh due:** YYYY-MM-DD (or "on next session if past refresh cycle")
**Sources:** [URL, URL, ...]

## Current Data
- Key metric 1: [value]
- Key metric 2: [value]
- Key metric 3: [value]

## Trends
- [observation about direction]

## Key Players (if applicable)
- Project A: [what they do, current status]
- Project B: [what they do, current status]

## Regulatory / News (if applicable)
- [recent development, date]
- [recent development, date]

## Teaching Notes
- [how this data might be used in lessons]
- [which micro-lessons this enriches]
```

### Example: `knowledge-base/rwa.md`

```markdown
---
name: RWA Market
description: Real World Asset tokenization — market size, key players, trends
type: project
---

# RWA (Real World Assets)

**Last searched:** 2026-05-29
**Next refresh due:** 2026-06-28
**Sources:** rwa.xyz, defillama.com

## Current Data
- Total RWA on-chain value: $17.2B
- Largest category: Private Credit ($9.8B)
- US Treasuries: $3.4B

## Trends
- Up ~40% YoY. Institutional adoption accelerating.
- BlackRock BUIDL fund dominating Treasuries segment

## Key Players
- Ondo Finance: tokenized US Treasuries, $1.2B TVL
- Centrifuge: private credit platform, $600M active loans
- Maple Finance: institutional lending

## Teaching Notes
- Micro-lesson B7: cite actual $17.2B figure, name BlackRock involvement
- Relates to 1.8 (BTC as digital gold → RWA as digital everything)
```

---

## Cache Strategy

| Condition | Action |
|-----------|--------|
| Knowledge base entry exists AND within refresh cycle | Use cached data, confirm with student it's recent |
| Knowledge base entry exists BUT past refresh cycle | Re-search, update entry |
| Knowledge base entry does NOT exist | Search, create entry |
| Search returns no useful results | Note in log, use last cached data, flag as potentially outdated |
| Student explicitly asks for latest | Search regardless of cache age |

### Refresh Cycle Reference

```
Regulatory/Tax:     90 days (laws change slowly)
Market size/TVL:    30 days (quarterly-ish)
On-chain metrics:   per session (fast-changing)
ETF flows:           7 days (weekly)
Prices/market snap:  per request only
```

---

## Integration with Teaching Flow

### Modified Decision Table

| Student Shows | You Flow |
|--------------|----------|
| Asks about RWA / DePIN / AI×Crypto / Regulation / ETF | **First**: check `knowledge-base/` → use cached or search → **Then**: teach with live data |
| Asks "what's the market like right now?" | Search current snapshot → present briefly → relate to lesson |
| Touches a conceptual topic (Phases 1-5) | Teach from curriculum directly (no search needed unless student asks a data question) |

### Session Startup Checklist Addition

Add after existing Quick Start steps:

```
Step 3: If student is in Phase 8 or bonus topics, CHECK `knowledge-base/` for stale entries → re-search if needed
```

---

## What NOT to Search

- ❌ Price predictions or trading signals
- ❌ "Should I buy [coin]?" — redirect to teaching, not advice
- ❌ Unverified rumors or social media hype
- ❌ Anything that violates the skill's prohibition on financial advice

---

## Knowledge Base Directory Structure

```

├── knowledge-base/
│   ├── rwa.md
│   ├── depin.md
│   ├── ai-crypto.md
│   ├── onchain-data.md
│   ├── restaking.md
│   ├── bitcoin-ecosystem.md
│   ├── etf.md
│   ├── regulation-mica.md
│   ├── regulation-sec.md
│   ├── tax-global.md
│   └── market-snapshot.md
├── student_profile.md
├── ability-log.md
├── progress.json
└── ...
```

This directory is created at runtime — it does NOT ship with the skill package.

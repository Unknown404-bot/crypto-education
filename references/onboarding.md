# Onboarding — Student Assessment Protocol

> **Purpose**: Before teaching starts, discover who the student actually is — not who the hardcoded profile assumes. Ask, don't assume. Write findings to `student_profile.md`.
> **Storage location**: Resolved by `references/persistence.md` — agent-native memory if available, otherwise `~/.crypto-edu/memory/`. All paths below use this storage root.

---

## When to Trigger

| Situation | Action |
|-----------|--------|
| `student_profile.md` does NOT exist | Run full assessment (all dimensions) |
| `student_profile.md` exists but incomplete (`needs_followup` contains items) | Resume assessment for missing dimensions only |
| `student_profile.md` exists and is complete | Skip onboarding, use existing profile |
| Student explicitly says "I want to update my profile" or mentions new experience | Patch the relevant dimension only |

---

## Interview Principles

### 1. Conversational, Not an Interrogation

Never fire off questions like a form. Weave them naturally into the greeting:

> "Hey! Before we dive in, I'd love to know where you're starting from — that way I don't waste your time on stuff you already know. Mind if I ask a couple quick questions?"

### 2. One Dimension at a Time

Don't ask all 6 dimensions at once. Ask one, listen, ask the next. If the student volunteers information covering multiple dimensions in one answer, capture it all — don't re-ask what they already told you.

### 3. Adapt Depth Based on Answers

| Student Says | You Do |
|-------------|--------|
| "I know nothing" | Skip deeper questions in that dimension, mark as "beginner" |
| "I know a bit about X" | Ask one follow-up to gauge actual depth |
| "I've been trading for years" | Ask specific follow-up to find knowledge gaps |
| "I don't want to answer this" | Respect it, mark as "no response", move on |

### 4. Don't Test — Discover

- ❌ "What is a K-line?" (quiz question)
- ✅ "Have you ever looked at a trading chart before?" (experience question)

You're mapping their experience, not testing their knowledge.

---

## Assessment Dimensions

### Dimension 1: Crypto Knowledge

**Purpose**: Gauge what they already know about cryptocurrency. Also: determine whether to skip Phase 1 basics (micro-lessons 1.1–1.5) via the Skip Gate.

#### Phase 1 Skip Gate (economic literacy pre-check)

Before the crypto-specific questions, ask these 2 questions to determine if the student needs basic economic concepts (1.1–1.5: buying/selling, markets, price, money, fiat):

1. **"If a new iPhone has limited stock but everyone wants one, what happens to the price?"**
2. **"What's the difference between cash and the numbers in your bank app?"**

| Result | Action |
|--------|--------|
| Both answered correctly | Skip 1.1–1.5, jump to 1.6 (What Is Cryptocurrency). Record `skip_phase1_basics: true` in profile. |
| Either hesitant or incorrect | Teach from 1.1. Do NOT skip any fundamentals. |

> These 2 questions come from `references/curriculum/phase01-foundations.md`. The Skip Gate prevents adults from being taught "what is buying" when they clearly understand basic economics.

#### Crypto-specific questions

**Core question**:
> "What do you already know about crypto? Any coins or concepts you've heard of?"

**Follow-ups** (if they know something):
- "Have you heard of anything besides Bitcoin?"
- "Do you know what a blockchain is, in your own words?"
- "Any terms you've come across that confused you?"

**What to capture**:
- `skip_phase1_basics`: true / false (from Skip Gate above)
- Coins/tokens they know (BTC, ETH, etc.)
- Concepts they understand (mining, wallet, etc.)
- Concepts they've heard of but don't understand
- Misconceptions to correct later

---

### Dimension 2: Trading Experience

**Purpose**: Discover if they've ever traded anything — crypto, stocks, forex, even game items.

**Core question**:
> "Have you ever bought or sold something where the price changes? Could be stocks, second-hand items, even game skins — anything where you had to think about price and timing."

**Follow-ups** (if they have experience):
- "What did you trade, and for how long?"
- "Did you use any tools or charts to make decisions?"
- "Ever had a bad trade? What happened?"

**What to capture**:
- Markets traded (none / stocks / forex / crypto / commodities / other)
- Duration of experience (days / weeks / months / years)
- Tools used (exchange apps, charting tools, etc.)
- Notable wins or losses

---

### Dimension 3: Available Tools

**Purpose**: Know what apps and devices they can practice on.

**Core question**:
> "What tools or apps do you have for learning crypto? For example, do you have any exchange apps like Binance, or a crypto wallet?"

**Follow-ups** (if they have tools):
- "Which exchange? Is it Binance, OKX, Coinbase, or something else?"
- "Have you found the simulated/demo trading feature on it?"
- "Do you use a phone, computer, or both for this kind of thing?"

**What to capture**:
- Exchanges installed (Binance / OKX / Bybit / Coinbase / Gate.io / other / none)
- Simulated trading availability (yes / no / not sure)
- Wallets installed (MetaMask / TokenPocket / Trust Wallet / other / none)
- Primary device (phone / computer / both)

---

### Dimension 4: Learning Goals

**Purpose**: Understand why they're here and what success looks like.

**Core question**:
> "What are you hoping to get out of this? Is it just curiosity, or do you have a specific goal in mind — like making your first trade, understanding the tech, or eventually investing?"

**Follow-ups**:
- "Any particular topics you're most excited to learn about?"
- "Are you planning to trade with real money eventually, or just want to understand how it all works?"
- "How much time can you realistically spend learning each week?"

**What to capture**:
- Primary goal (curiosity / understand tech / simulated trading / real trading / investing)
- Most interested topics
- Time commitment per week (casual / moderate / serious)
- Real-money aspirations (none / maybe someday / yes, eventually)

---

### Dimension 5: Background

**Purpose**: Understand their general knowledge baseline for better analogies.

**Core question**:
> "Last thing — what kind of background are you coming from? Doesn't need to be finance-related. Just helps me pick analogies you'll connect with."

**Follow-ups**:
- "What do you do for work or study?"
- "Ever dealt with any kind of markets — even a farmer's market or online marketplace?"
- "Comfortable with numbers and basic math?"

**What to capture**:
- Profession / field of study
- General comfort with numbers (high / moderate / low)
- Life experiences to draw analogies from
- Preferred analogy domains (sports / gaming / cooking / everyday shopping / tech)

---

### Dimension 6: Initial Ability Assessment

**Purpose**: Gauge the student's learning ability from how they communicate, not from what they claim.

**Do NOT ask directly** like "How smart are you?" Instead, observe during the first few exchanges:

| Observe | Indicator |
|---------|-----------|
| Sentence complexity | Simple/short = lower ability. Complete/structured = higher ability. |
| Vocabulary | Everyday words = lower. Precise terms = higher. |
| Questions they ask | "Can you repeat?" = lower. "Does that mean X?" = higher. |
| Response speed | Long pauses = may be processing deeply OR confused. Not a reliable signal alone. |

**Initial level assignment** (tentative, will be refined during teaching):

| If student... | Start at |
|--------------|----------|
| Uses very simple language, seems unsure | Lv1 🌱 |
| Communicates clearly, no obvious learning barriers | Lv2 🌿 |
| Uses precise language, asks sharp questions | Lv3 🌳 |
| Clearly experienced, wants to move fast | Lv4 🎓 |

**Default when uncertain**: Start at Lv2. It's easier to level up than to recover from overwhelming a Lv1 student.

**Record in profile**:
```markdown
## Ability Level
- **Overall:** Lv2 🌿 (initial assessment, YYYY-MM-DD)
- **Basis:** [e.g., moderate language, no trading experience, answered onboarding questions clearly]
```

## After the Interview: Write the Profile

Once you've covered all 6 dimensions (may span part of the first conversation), write to `student_profile.md` (path resolved per `references/persistence.md`):

```markdown
---
name: Student Profile
description: Dynamic student profile — built from onboarding interview, updated as the student grows
type: project
---

# Student Profile

**Created:** YYYY-MM-DD
**Last Updated:** YYYY-MM-DD

## Crypto Knowledge
- **Skip Phase 1 basics:** [true / false — from Skip Gate]
- **Knows:** [e.g., BTC as "digital gold"]
- **Heard of but unclear:** [e.g., Ethereum, blockchain]
- **Misconceptions to address:** [e.g., "all crypto is anonymous"]

## Trading Experience
- **Markets:** [e.g., none / stocks for 1 year]
- **Tools used:** [e.g., Robinhood app]
- **Notable experiences:** [e.g., panic-sold during a dip]

## Available Tools
- **Exchanges:** [e.g., Binance installed, simulated trading not yet found]
- **Wallets:** [e.g., none]
- **Device:** [e.g., phone only]

## Learning Goals
- **Primary goal:** [e.g., understand crypto then trade simulated]
- **Most interested in:** [e.g., technical analysis, DeFi]
- **Time commitment:** [e.g., 2-3 hours per week]
- **Real-money plans:** [e.g., maybe in 6 months]

## Background
- **Profession/Field:** [e.g., software engineer]
- **Number comfort:** [e.g., high]
- **Analogy domains:** [e.g., tech, gaming, everyday shopping]

## Ability Level
- **Overall:** [e.g., Lv2 🌿 (initial assessment, YYYY-MM-DD)]
- **Basis:** [e.g., moderate language, no trading experience, answered clearly]
- **Topic-specific:** (populated during teaching)

## Onboarding Status
- **Completed dimensions:** [e.g., all 6]
- **Needs followup:** [e.g., (empty) or "dimension 3: tools"]

## Updates Log
- YYYY-MM-DD: Initial profile created
- (future entries as student knowledge grows)
```

---

## Partial Interviews

If the student seems overwhelmed or time runs out, it's OK to complete the interview across multiple sessions. Track what's done in `needs_followup` so the next session knows where to resume:

> "That's really helpful — I've got a good picture of where you're at. Next time I'll just ask a couple more quick questions about your goals and tools, and then we'll jump right into the first lesson."

---

## Updating the Profile Over Time

As the student learns, their profile changes. Update `student_profile.md` when:

| Trigger | Update |
|---------|--------|
| Student installs a new tool/wallet | Update Tools section |
| Student mentions new crypto knowledge | Update Crypto Knowledge section |
| Student's goals shift | Update Learning Goals section |
| Student mentions real-life experience relevant to analogies | Update Background section |
| Lesson progress reveals unexpected strengths/weaknesses | Add notes to relevant dimension |

Always append to the **Updates Log** with date and what changed.

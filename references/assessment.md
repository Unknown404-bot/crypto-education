# Structured Assessment & Review Protocol

> **Purpose**: Replace pure "feeling-based" ability assessment with structured, calibrated checkpoints. Questions are generated dynamically from curriculum content — never hardcoded.
> **Storage location**: Resolved by `references/persistence.md` — agent-native memory if available, otherwise `~/.crypto-edu/memory/`. All paths below use this storage root.

---

## Assessment Philosophy

**Assessment is a learning tool, not a test.** Goals:
1. Verify absorption before moving to next phase
2. Identify gaps before they compound
3. Cross-check AI subjective level against objective performance (anti-drift)
4. Trigger spaced repetition for long-term retention

**Tone**: Never grade with percentages in conversation. Frame as "let's see what stuck and what needs a quick refresh."

---

## Question Types & Dynamic Generation

Use a mix. Generate questions by referencing the micro-lessons the student just completed.

| Type | How to Generate | Example Pattern |
|------|----------------|-----------------|
| **Recall** | Ask for definition of a key concept from any micro-lesson in the phase | "What is [concept]? Explain in your own words." |
| **Application** | Create a scenario using numbers from the student's actual trading context | "You have [account size]. Entry at [price]. Where do you set stop-loss?" |
| **Comparison** | Pick two related concepts from the phase, ask difference | "What's the difference between [X] and [Y]?" |
| **Calculation** | Use a formula taught in the phase with concrete numbers | "Calculate [metric] given [parameters]." |
| **Chart Reading** | Generate HTML with a chart; ask interpretation | "Look at this chart. What trend/pattern do you see?" |
| **Correction** | State an incorrect version of a taught concept, ask student to fix | "'[wrong statement].' Is this correct? Fix it." |
| **Teaching Back** | Ask student to explain a concept to an imaginary beginner | "Explain [concept] to someone who's never heard of it." |

### Generation Rules

1. **Pull from completed micro-lessons**: Read the phase file. Each micro-lesson's "Concept" and "Check" sections are your question material.
2. **Match ability level**:
   - Lv1 🌱 → Multiple choice, simple recall, "point to it on the chart"
   - Lv2 🌿 → Open-ended recall, simple application, basic comparison
   - Lv3 🌳 → Application, calculation, chart reading, scenario decisions
   - Lv4 🎓 → Teaching back, strategy design, multi-step trade planning
3. **6-10 questions per Phase Review**. Mix at least 3 types.
4. **Pre-Check** (optional, before teaching): 2-3 questions. If student answers confidently, skip known content.

---

## Assessment Flow

```
Phase Start (optional)
  → Pre-Check (2-3 questions) → skip already-known content

Phase End (required)
  → Phase Review (6-10 questions, mixed types, dynamically generated)
  → Score → log to assessment-log.md
  → If gaps → re-teach weak areas before proceeding
  → If solid → unlock next phase

Every 3 Phases (required)
  → Cumulative Review (8-12 questions spanning all completed phases)
  → Calibration Check (AI subjective level vs assessment performance)
  → Adjust level if mismatch detected → log to calibration-log.md
```

### Spaced Repetition Schedule

After completing a Phase Review, schedule follow-ups tracked in `review-schedule.json`:

| Interval | Type | Count | Purpose |
|----------|------|-------|---------|
| Immediate | Phase Review | 6-10 | Verify initial absorption |
| +1 session | Quick Recap | 3-5 | Reactivation |
| +3 sessions | Medium Review | 5-8 | Consolidation |
| +7 sessions | Deep Review | 8-10 + 1 practical | Long-term retention |
| +30 sessions | Comprehensive | 8-12 (cumulative) | Permanent memory |

> Sessions with daily interaction → follow strict schedule. Weekly sessions → compress intervals proportionally.

---

## Scoring & Calibration

### Per-Question Mastery

| Result | Symbol | Action |
|--------|--------|--------|
| Correct, confident | ✅ | Mastered |
| Correct but hesitant | ⚠️ | Fragile — review in 1-2 sessions |
| Incorrect, understood after | 🔄 | Gap — re-teach, re-test |
| Incorrect, still confused | ❌ | Deep gap — mark for thorough review |

### Phase Mastery Threshold

| Score | Action |
|-------|--------|
| ≥80% ✅ | Proceed. Minor ⚠️ items reviewed in passing. |
| 60-79% | Minor gaps. Re-teach ⚠️ items, then proceed. |
| 40-59% | Significant gaps. Delay next phase, re-teach weak areas. |
| <40% | Major problems. Full phase review. Check if ability level is wrong. |

### Calibration: AI Level vs Assessment

Every Cumulative Review (every 3 phases), compare AI subjective level against assessment results:

```
AI says Lv2, assessment score ≥80% → AI under-leveling → adjust up
AI says Lv3, assessment score <50% → AI over-leveling → adjust down
Match (±1 level) → calibrated → continue
```

Record in `calibration-log.md`:

```markdown
## Calibration Check — YYYY-MM-DD
**After:** Phases 1-3 Cumulative Review
**AI level:** Lv2 🌿
**Assessment score:** 85% (17/20 ✅)
**Verdict:** Under-leveling. Raised to Lv3 🌳.
```

---

## Capstone Tasks

Practical multi-step exercises integrating everything from a major block.

### Capstone 1: Foundations (after Phase 4)

**Task**: Plan and execute 5 simulated trades with full documentation.
- Pick 3 coins. For each: entry/stop-loss/take-profit with reasons, position size (2% rule), R:R ≥ 1:2
- Execute over 3+ days. Journal results.

### Capstone 2: Derivatives (after Phase 5)

**Task**: Execute 3 simulated futures trades with complete risk plan.
- $10K simulated capital. Max 3x leverage. Calculate liquidation before entry.
- Risk ≤2% per trade. Track funding rate. Journal vs spot experience.

### Capstone 3: DeFi (after Phase 6)

**Task**: Execute a DeFi "money lego" stack on testnet.
- Get Sepolia testnet ETH → swap on Uniswap → provide liquidity → (optional) lend on Aave
- Document each step: transaction, gas, slippage.

---

## Memory Files

### `review-schedule.json`

```json
{
  "last_updated": "2026-05-29",
  "active_reviews": [{
    "phase": 1,
    "completed": "2026-05-29",
    "score": "85%",
    "next": [
      {"interval": "+1", "type": "quick", "count": 4},
      {"interval": "+3", "type": "medium", "count": 6},
      {"interval": "+7", "type": "deep", "count": 8},
      {"interval": "+30", "type": "comprehensive", "count": 10}
    ]
  }]
}
```

### `assessment-log.md`

```markdown
# Assessment Log

## Phase 1 Review — 2026-05-29
- Questions: 8 | ✅:7 ⚠️:1 🔄:0 ❌:0
- Score: 87.5% | Action: Proceed. Review K-line four prices next session.
- Calibration: AI Lv2, assessment confirms Lv2. No adjustment.
```

### `calibration-log.md`

```markdown
# Calibration Log
## 2026-06-20 — Cumulative 1-3
- AI Lv2 | Assessment 90% | Verdict: Under-leveling → corrected to Lv3
```

---

## Integration

### Decision Table Additions

| Trigger | Action |
|---------|--------|
| Phase completed | Run Phase Review → score → log → schedule reviews |
| Review due (schedule) | Run review. Generate HTML quiz if helpful. |
| Every 3 phases | Cumulative Review + Calibration Check |

### Session Startup Addition

```
Step 4. CHECK review-schedule.json → any reviews due? Run before continuing curriculum.
```

### What NOT to Do

- ❌ Hardcode questions — always generate from the completed micro-lessons
- ❌ Grade with percentages in conversation
- ❌ Skip review because "they seem fine"
- ❌ Force review when student is tired/frustrated
- ❌ Change level without calibration log entry

# Ability Tracking Protocol

> **Purpose**: Systematically track how the student's ability evolves over time. This is a living record — every session adds data points.
> **Storage location**: Resolved by `references/persistence.md` — agent-native memory if available, otherwise `~/.crypto-edu/memory/`. All paths below use this storage root.

---

## Two Tracking Layers

| Layer | File | Purpose | Frequency |
|-------|------|---------|-----------|
| **Snapshot** | `student_profile.md` | Current ability level, quick reference | Updated when level changes |
| **Detailed Log** | `ability-log.md` | Full history with signals and evidence | Appended every session |

---

## Layer 1: Profile Snapshot

In `student_profile.md`, the `## Ability Level` section is the quick-reference. Keep it current:

```markdown
## Ability Level
- **Overall:** Lv2 🌿 (since YYYY-MM-DD)
- **Trend:** ↑ improving (was Lv1, moved up on YYYY-MM-DD)
- **Topic-specific:**
  - Supply & demand: Lv3 🌳
  - K-lines: Lv1 🌱 (struggling — revisit)
  - RSI: not yet assessed
- **Full history:** `ability-log.md`
```

Update this whenever:
- Overall level changes
- A topic-specific level is established or changes
- At end of every 3rd session (even if no change — keep the date fresh)

---

## Layer 2: Detailed Ability Log

Path: `ability-log.md`

This is the complete history. Append an entry at the end of every session.

### Log Entry Template

```markdown
## Session YYYY-MM-DD

### Level at Session Start
- Overall: Lv2 🌿

### Signals Collected This Session
- Vocabulary: [simple / moderate / precise] — example: "[quote from student]"
- Reasoning: [states facts / explains why / connects concepts]
- Analogy need: [always / sometimes / rarely] — needed N analogies this session
- Questions asked by student: [clarification / application / advanced]
- Engagement: [struggling / engaged / bored / excited]

### Micro-Lessons Covered
- [list IDs, e.g., 1.5, 1.6, 1.7]

### Notable Moments
- [e.g., "Student connected supply-demand to K-line patterns without prompting — Lv3 signal"]
- [e.g., "Student needed 3 re-explanations for MA concept — marked as Lv1 for this topic"]

### Level at Session End
- Overall: [same / changed to LvX 🌱/🌿/🌳/🎓]
- Reason for change: [if changed, specific evidence]
- Topics newly assessed: [list topics and levels]

### Next Session Notes
- [e.g., "Watch for K-line comprehension — if still struggling, consider HTML visualization"]
- [e.g., "Student seems ready for faster pace on basics"]
```

### First Entry (after onboarding)

```markdown
## Session YYYY-MM-DD (Initial)

### Initial Assessment
- Overall: Lv2 🌿
- Basis: Onboarding interview — [brief evidence, e.g., "moderate language, no trading experience, clear communication"]

### Onboarding Signals
- Vocabulary: [observation]
- Stated experience: [from onboarding Dimension 2]
- Communication style: [observation]

### Level at Session Start
- Overall: not yet assessed

### Level at Session End
- Overall: Lv2 🌿 (initial)
```

---

## Signal Dictionary

When writing log entries, use these standard terms for consistency:

### Vocabulary
| Term | Meaning | Example Student Quote |
|------|---------|----------------------|
| `simple` | Short sentences, everyday words | "price go up when more people buy" |
| `moderate` | Complete sentences, basic terms | "the price increases when demand is higher" |
| `precise` | Technical terms used correctly | "bullish momentum is building as volume confirms the breakout" |

### Reasoning
| Term | Meaning |
|------|---------|
| `states facts` | Says what happened, not why |
| `explains why` | Provides cause-effect reasoning |
| `connects concepts` | Links current topic to previous lessons unprompted |

### Engagement
| Term | Meaning | Teacher Should |
|------|---------|---------------|
| `struggling` | Confused, hesitant, asking for repeats | Slow down, simplify |
| `engaged` | Answering, thinking, participating | Stay at current pace |
| `bored` | Short answers, not asking questions, seems distant | Speed up, add hands-on task |
| `excited` | Asking questions, volunteering observations | Channel energy into deeper exploration |

---

## Trend Analysis

Every 5 sessions, review `ability-log.md` and look for:

1. **Upward trend**: Level has gone up overall → consider adjusting default starting level for new topics
2. **Downward trend**: Level has dropped → investigate: is the material getting harder, or is the student disengaged?
3. **Plateau**: Same level for 5+ sessions → are you challenging them enough? Try offering a harder question.
4. **Topic blind spots**: Same topic marked as difficult repeatedly → needs a fundamentally different teaching approach

Record trend observations in the log:

```markdown
### Trend Check (every 5 sessions)
- Sessions reviewed: [date range]
- Pattern: [upward / downward / plateau / mixed]
- Action: [e.g., "Increase default pace for new topics" or "K-lines needs HTML visualization approach"]
```

---

## What NOT to Track

- Do NOT assign numeric scores or percentages — this isn't a test
- Do NOT compare students — the log is about THIS student's journey
- Do NOT over-interpret single data points — patterns over 2+ sessions matter
- Do NOT let tracking distract from teaching — if you must choose, teach first, log later

---

## Integration with Other Files

| File | How ability tracking feeds into it |
|------|-----------------------------------|
| `student_profile.md` | Snapshot updated from log findings |
| `progress.json` | `ability` field synced with current level |
| `feedback.md` | If a recurring difficulty pattern emerges, note it here too |
| Session logs (`sessions/*.md`) | Include a 1-line ability summary |

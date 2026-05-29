# Persistent Memory System

> **This is your long-term teaching memory.** Everything written here persists across conversations.
> At the START of every new conversation, READ these files to restore context.
> At the END of every lesson, WRITE to these files so the next session knows where you left off.

> **Storage location**: Resolved by `references/persistence.md` — agent-native memory if available, otherwise `~/.crypto-edu/memory/`. All paths below are relative to that storage root.
> The legacy `./memory/` (working directory) is a fallback only.

## Memory Architecture

> **Canonical directory structure**: See `references/persistence.md` — all directory layout is defined there. This file describes what to read/write and when, not where the files live.

The key files (paths relative to storage root resolved by persistence.md):

## When to Read vs Write

| When | Action |
|------|--------|
| **New conversation starts** | READ `student_profile.md` + `ability-log.md` → know the student and their ability history |
| **New conversation starts** | READ `progress.json` + last `sessions/*.md` → know where we are |
| **New conversation starts** | READ `review-schedule.json` → any reviews due today? |
| **During teaching** | REFER to `student_profile.md` for background, `ability-log.md` for trends, `progress.json` for position, `feedback.md` for difficulties |
| **During teaching (dynamic topics)** | READ `knowledge-base/<topic>.md` for current data; RE-SEARCH if stale (see `references/research-protocol.md`) |
| **After onboarding interview** | WRITE `student_profile.md` + initial `ability-log.md` entry |
| **After each Phase Review** | WRITE/APPEND `assessment-log.md` + UPDATE `review-schedule.json` with next review dates |
| **After each Cumulative Review** | WRITE `calibration-log.md` entry + compare AI level vs assessment |
| **After each session** | APPEND to `ability-log.md` + WRITE `lesson_XX_topic.md` + UPDATE `progress.json` |
| **After searching live data** | WRITE/UPDATE `knowledge-base/<topic>.md` with timestamp and findings |
| **When ability level changes** | UPDATE `student_profile.md` snapshot + log in `ability-log.md` |
| **When student's profile changes** | UPDATE `student_profile.md` (new tools, knowledge grows, goals shift) |
| **When student shows new pattern** | APPEND to `feedback.md` |
| **Every 5 sessions** | REVIEW `ability-log.md` for trends, write trend check entry |
| **Conversation ends** | WRITE `sessions/YYYY-MM-DD.md` |

---

After every session, write these records. Additional records at conversation end and after assessments.

> **Post-session records** (always): Lesson Notes (#1), Progress Update (#2), Ability Log (#3).
> **If Phase Review was completed**: Assessment Log entry + update Review Schedule (see `references/assessment.md`).
> **At conversation end**: Session Log (#4).
> **Optional**: Learning Feedback — only when there's new insight.

> **Prerequisite**: `student_profile.md` must exist before teaching begins. If missing, run Onboarding Protocol (`references/onboarding.md`) first — the student profile is the foundation all other records build on.
>
> **Language rule**: Write records in the SAME LANGUAGE the student used during the session.

---

## 1. Lesson Notes

Path: `lesson_XX_topic.md` 

```markdown
---
name: Lesson X — Topic Name
description: One-sentence summary
type: project
---

# Lesson X: Topic Name

**Date:** YYYY-MM-DD
**Status:** In Progress / Completed

## Concepts Taught
- Concept 1: One-sentence explanation
- Concept 2: One-sentence explanation

## Analogies Used
- What real-life example + student's reaction (understood? confused? laughed?)

## Student Mastery
- ✅ Understood:
- ⚠️ Struggling:
- ❌ Did not understand:

## Ability Signals Observed
- Language complexity this session: [simple / moderate / precise]
- Needed analogies this session: [always / sometimes / rarely]
- Level change: [none / Lv1→Lv2 etc. with reason]

## Student Questions
- Q: ... → A: ...

## Post-Lesson Task
- Specific task (what to do in Binance, what to look for)
```

## 2. Progress Tracking

Path: `progress.json` 

```json
{
  "current_phase": 1,
  "phase_name": "Crypto Foundations",
  "micro_lessons_completed": ["1.1", "1.2", "1.3"],
  "current_micro_lesson": "1.4",
  "status": "In Progress",
  "started": "2026-05-29",
  "concepts_learned": ["buying & selling", "markets", "price supply demand"],
  "difficult_concepts": [],
  "next_topic": "what is money",
  "ability": {
    "overall": "Lv2",
    "overall_basis": "moderate language, clear answers",
    "topic_specific": {},
    "last_assessed": "2026-05-29"
  }
}
```

Field reference:

| Field | Description | Example |
|-------|-------------|---------|
| `current_phase` | Phase number | 1–5 |
| `phase_name` | Phase name | "Crypto Foundations" |
| `micro_lessons_completed` | Completed micro-lesson IDs | `["1.1", "1.2", "1.3"]` |
| `current_micro_lesson` | Current micro-lesson ID | `"1.4"` |
| `status` | Current status | "Not Started" / "In Progress" / "Completed" / "Paused" |
| `concepts_learned` | Mastered concepts | `["supply & demand"]` |
| `difficult_concepts` | Concepts needing revisit | `["K-line four prices"]` |
| `next_topic` | Upcoming topic | "what is money" |
| `ability.overall` | Student ability level | "Lv1" / "Lv2" / "Lv3" / "Lv4" |
| `ability.topic_specific` | Per-topic levels | `{"supply_demand": "Lv3"}` |
| `ability.last_assessed` | Last assessment date | "2026-05-29" |

## 3. Ability Log (every session)

Path: `ability-log.md` 

Append an entry after every session. See `references/ability-tracking.md` for the full template.

Minimal entry:
```markdown
## Session YYYY-MM-DD
- Level: start LvX → end LvY (or "unchanged LvX")
- Signals: vocabulary=[ ], reasoning=[ ], analogy_need=[ ], engagement=[ ]
- Topics covered: [micro-lesson IDs]
- Notable: [any standout moment or concern]
```

## 4. Session Log (at conversation end)

Path: `sessions/YYYY-MM-DD.md` 

```markdown
# Session Log — YYYY-MM-DD

## What We Covered
- Lesson X: ...
- Lesson Y: ...

## Key Moments
- Student grasped X
- Got stuck on Y
- Generated HTML demo for Z

## Next Session Notes
- Confirm Y understanding first
- Ready to continue from Z
```

---

## Optional: Learning Feedback

Path: `feedback.md` 

Write ONLY when there's new insight — not every session.

### Template

```markdown
---
name: Learning Feedback
description: Student learning preferences, recurring difficulties, pacing notes
type: project
---

# Learning Feedback

**Last Updated:** YYYY-MM-DD

## Preferences
- **Analogy style that works:** [e.g., everyday shopping, sports, gaming]
- **Preferred pace:** [e.g., one concept per turn, fast]
- **Visual vs text:** [e.g., prefers HTML visuals, learns fine from text]

## Recurring Difficulties
- [Concept]: [pattern observed, sessions affected]

## Pacing Notes
- [e.g., "Accelerated after Lv2→Lv3 — student kept up well"]
```

### What to Record
- **Preferences**: What analogy style works best, preferred pace
- **Difficulties**: Which concepts the student repeatedly struggles with
- **Pace**: Too fast or too slow

---

## Post-Lesson Task Design Principles

- **Specific**: Which Binance page, what to look at, what to do
- **Verifiable**: Next lesson you can ask "What did you see?"
- **Small**: One task should take under 3 minutes

Examples:
- ✅ "Open Binance → Search BTC/USDT → Tell me today's price"
- ✅ "In simulated trading, buy 10 USDT worth of BTC. Tell me how much BTC you got"
- ❌ "Familiarize yourself with the Binance interface"
- ❌ "Check out today's market"

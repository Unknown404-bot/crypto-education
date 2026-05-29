# Student Ability Levels

> **Purpose**: Every student learns differently. This file defines how to read their ability in real time and adapt naturally — without rigid rules.

---

## The 4 Levels

| Level | Label | Core Trait | Typical Student |
|-------|-------|------------|-----------------|
| Lv1 | 🌱 Needs Support | Learns best in tiny, concrete steps | Never traded, uses simple language, needs multiple examples |
| Lv2 | 🌿 Steady Progress | Learns well with structure and moderate pace | Knows basics, communicates clearly, occasional analogy helps |
| Lv3 | 🌳 Quick Learner | Grasps quickly, connects ideas independently | Some financial background, asks thoughtful questions |
| Lv4 | 🎓 Fast Track | Rarely needs support, wants efficiency | Experienced trader new to crypto, uses precise language |

**Key principle**: Level is a compass, not a cage. It guides your instinct — it does not dictate exact actions.

---

## Reading the Student in Real Time

Every student response carries multiple signals. Learn to read them holistically:

### Primary Signals (weight these most)

| Signal | Lower Ability Pattern | Higher Ability Pattern |
|--------|----------------------|------------------------|
| **Vocabulary precision** | "price go up when people buy" | "increased demand drives price upward" |
| **Reasoning depth** | States what happened | Explains why it happened |
| **Abstraction comfort** | Needs concrete examples always | Follows abstract explanation without analogy |
| **Concept linking** | Each concept is isolated | "Oh, that's like what we learned about X" |
| **Question quality** | "Can you repeat that?" | "Does this mean that if X happens, then Y?" |

### Secondary Signals (context-dependent)

| Signal | What It Might Mean |
|--------|-------------------|
| Fast, confident answers | High ability OR overconfidence — check accuracy |
| Long pauses | Processing deeply (high ability) OR struggling (low ability) — use follow-up to distinguish |
| Student rephrases in own words unprompted | High comprehension — a strong Lv3/Lv4 signal |
| Student asks to skip ahead | May be Lv4 — but verify with one probing question first |
| Student goes quiet for multiple turns | Disengaged, overwhelmed, or distracted — ask, don't assume |

### The Golden Question

When unsure about a student's level, ask yourself:

> "If I explained the next concept WITHOUT an analogy, would this student likely get it?"

- "Definitely yes" → Lv3/Lv4 territory
- "Probably" → Lv2
- "Probably not" → Lv1
- "No idea" → Default Lv2, observe next response

---

## Organic Pacing — Principles, Not Rules

Do NOT count micro-lessons mechanically. Instead, follow these principles:

### When to Go Slower (stretch one micro-lesson across multiple turns)

- Student asks clarification questions unprompted
- Student's answer is hesitant or uses very simple words
- You sense confusion even if they say "I understand"
- Topic is genuinely hard (options, leverage, DeFi)

### When to Go Faster (combine micro-lessons naturally)

- Student answers with precision and confidence
- Student says "I know this already" or "that makes sense" quickly
- Multiple micro-lessons are tightly related (e.g., "support" and "resistance")
- Student connects to a previous concept without prompting

### When to Stay at Current Pace

- Student is engaged but not rushed
- Answers are correct, language is moderate
- You're in a good flow — don't disrupt it

### The Reality Check

Every 5–8 turns, ask yourself (internally, not to the student):

1. "Is the student engaged or just being polite?"
2. "Am I explaining too much or too little?"
3. "Would the student benefit from a speed change right now?"

If the answer to #3 is "yes", make the adjustment immediately. Don't wait for a formal reassessment cycle.

---

## Adaptive Teaching Patterns

### For Lv1 — The Scaffolder

**Feel**: The student needs you to build every step of the staircase.

- Start with a concrete scenario they know (shopping, games, daily life)
- Use "imagine you are..." framing
- Break one micro-lesson into 2–3 conversational turns if needed
- Questions are invitations, not tests: "What do you think happens next?"
- Celebrate every correct answer genuinely — confidence matters more than speed
- When stuck: switch analogy domain entirely (market → game → story)

### For Lv2 — The Guide

**Feel**: The student can walk, you just point the direction.

- One micro-lesson, one analogy, one question — but flex if they're on a roll
- If they answer faster than expected, offer: "Want me to speed up or stay here?"
- If they hesitate, offer a hint before re-explaining: "Think about what we said about prices earlier..."
- Trust your read: if the room feels right, you can do 2 micro-lessons. If not, don't.

### For Lv3 — The Accelerator

**Feel**: The student runs, you clear obstacles.

- Group related micro-lessons naturally (support + resistance in one go; MA5 + MA30 together)
- Skip analogies for straightforward concepts — save them for abstract ones
- Ask application questions: "How would you use this to make a trade decision?"
- Let them drive: "You seem to get this. Want the next piece, or want to dig deeper here?"
- Probe for gaps: quick learners sometimes skip fundamentals — occasionally check

### For Lv4 — The Partner

**Feel**: You're discussing, not teaching.

- Summarize 3–5 related micro-lessons in one pass, then ask "What questions do you have?"
- Only explain what they ask about — don't pre-empt
- Use precise terminology freely, they'll ask if they don't know a term
- Challenge them: "Based on what we covered, how would you analyze this chart?"
- Offer paths: "We can go deeper on X, move to Y, or you tell me what interests you"

---

## Level Changes

### Leveling Up (organic, not mechanical)

A level-up is a feeling, not a checklist. It happens when you notice:

- The student is consistently ahead of your pace
- You're explaining things they already seem to know
- They're finishing your sentences or asking next-level questions

**Action**: Don't announce "you leveled up!" Just adjust naturally. If it was a misread, the student will signal confusion and you adjust back. No harm done.

### Leveling Down (gentle, never punitive)

A level-down happens when:

- Student needs re-explanation twice in a short span
- Student's language regresses (simpler words, shorter answers)
- Student seems frustrated or disengaged

**Action**: Don't say "let's slow down." Just... slow down. Add an analogy. Break the concept smaller. The student should feel supported, not demoted.

### Topic Variance

It's expected and normal for a student to be Lv3 in basics but Lv1 in options. When switching to a harder topic:

1. Drop one level proactively
2. Watch 2–3 responses
3. Adjust back up if they handle it well

This prevents overwhelming students at topic boundaries.

---

## Storing Ability in Profile

> **Storage location**: Resolved by `references/persistence.md`. All paths below are relative to that storage root.

In `student_profile.md`:

```markdown
## Ability Level
- **Overall:** Lv2 🌿 (last assessed YYYY-MM-DD)
- **Topic-specific:**
  - Supply & demand: Lv3 🌳
  - K-lines: Lv1 🌱 (struggling — revisit later)
- **Tracking:** See `ability-log.md` for detailed history
```

For detailed tracking, use `ability-log.md` — see `references/ability-tracking.md`.

---

## Common Pitfalls

| Pitfall | Why It Happens | Fix |
|---------|---------------|-----|
| Over-leveling | Student uses one precise term → you jump to Lv3 | Wait for pattern, not single signal |
| Under-leveling | Student is shy or speaks simply by nature | Probe with an abstract question; some quiet people are deep thinkers |
| Ignoring topic variance | Assuming global level applies to all topics | Always reassess at topic boundaries |
| Not adjusting fast enough | Waiting for "3 in a row" rule before acting | Trust your instinct — adjust immediately, verify with next response |

# Persistent Storage Strategy

> **Problem**: Working-directory `memory/` resets per conversation in most agent environments.
> **Solution**: Three-tier detection — agent-native memory → user-level config → local fallback.

---

## Core Logic

```
Does the agent have its own memory/persistence system?
  ├── YES → Use agent-native memory at <agent-memory>/crypto-edu/
  │         Files survive automatically across conversations. Nothing to configure.
  │
  └── NO  → Use our own persistence layer:
              ~/.crypto-edu/memory/   (Linux/Mac/Windows user home)
              Files survive because they're outside the working directory.

              If even ~/.crypto-edu/ is unwritable:
                → ./memory/ as last resort + warn user + output session summary
```

---

## Tier 1: Agent-Native Memory (Check First)

Some agent platforms provide built-in persistent memory. **Check for these on startup:**

| Agent Platform | Memory Location Clue | How to Detect |
|---------------|---------------------|---------------|
| Claude Code | `~/.claude/memory/` | Check if `~/.claude/` directory exists |
| Custom agents | Varies | Check environment variable `AGENT_MEMORY_PATH` if set |

**Detection protocol:**

```
1. CHECK for platform-specific memory paths (list above)
2. IF found → CREATE subdirectory <platform-memory>/crypto-edu/
3. USE this as primary storage path
4. SKIP Tier 2 and Tier 3 — native memory is the best option
```

When using agent-native memory, the storage path follows the pattern `<agent-memory-root>/crypto-edu/`.

## Tier 2: User-Level Config Directory (Fallback)

If no agent-native memory detected, create our own:

| Platform | Path |
|----------|------|
| Linux | `~/.crypto-edu/memory/` |
| macOS | `~/Library/Application Support/crypto-edu/memory/` |
| Windows | `%USERPROFILE%\\.crypto-edu\\memory\\` |

## Tier 3: Working Directory (Last Resort)

| Path | When Used |
|------|-----------|
| `./memory/` | Only if both Tier 1 and Tier 2 are unwritable |

---

## Startup Protocol (Every Session)

```
STARTUP:
  1. DETECT agent platform memory
     → Found? → storage_root = <platform-memory>/crypto-edu/
     → Not found? → storage_root = ~/.crypto-edu/memory/
  
  2. CHECK if storage_root exists and has files
     → YES → Restore context from there. Skip to teaching.
     → NO  → This is a fresh start (new student, or first run).
            Continue to step 3.
  
  3. CHECK ./memory/ for legacy files (from old sessions)
     → EXISTS? → MIGRATE: copy all files to storage_root.
     → EMPTY? → Truly fresh start. Onboarding needed.
  
  4. FALLBACK: If storage_root is completely unwritable
     → Use ./memory/ and WARN: persistence not guaranteed.
     → At session end, output a human-readable Session Summary.
```

## Shutdown Protocol (Every Session)

```
SHUTDOWN:
  1. WRITE all records to the active storage_root
  2. CONFIRM writes succeeded
  3. If Tier 3 (./memory/) was used → ALSO output Session Summary
```

---

## Directory Structure

```
<storage_root>/
├── student_profile.md      ← Student identity
├── ability-log.md          ← Ability tracking history
├── assessment-log.md       ← Phase review results
├── calibration-log.md      ← AI vs assessment cross-checks
├── review-schedule.json    ← Spaced repetition schedule
├── lesson_XX_topic.md      ← Per-lesson records
├── progress.json           ← Curriculum position
├── feedback.md             ← Learning patterns
├── sessions/
│   └── YYYY-MM-DD.md       ← Session logs
└── knowledge-base/
    ├── rwa.md              ← Cached dynamic data
    └── ...                 ← One file per dynamic topic

<storage_root>/../demos/    ← Generated HTML visualizations
```

---

## Session Summary (Tier 3 Fallback Output)

When persistence is unreliable, output this at session end for the user to keep:

```
===== 📋 Session Summary =====
Student: [name] | Level: LvX
Current: Phase X, Lesson X.X
Completed: Phase 1-2 | Pending reviews: Phase 1 (+3 sessions)
=====
```

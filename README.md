# marksweep

**A garbage collector for your AI agent's memory.**

Your agent's memory only grows. Resident files bloat, stale rules pile up, chats and
workspace artifacts accumulate — until the agent starts contradicting itself, ignoring
its own rules, or loading so much context that the signal drowns.

**Mark & Sweep** applies the classic garbage-collection algorithm to that problem:

- **Mark** — measure and audit everything, and mark what is still *live*
- **Sweep** — collect only the unmarked — behind a **human approval gate**, and by
  *moving* detail to its canonical home, not deleting it

Japanese nickname: **家政婦** (the housekeeper).

## Why

Born from real audits in a production personal-agent setup:

- `MEMORY.md`: **22,796 → 7,119 bytes** after one audit-and-slim pass
- The slimming pattern that worked: long-term memory keeps only durable preferences,
  rules and pointers; detail lives in canonical project files; time-varying values
  (counts, schedules, status) are never stored as "current"

And one hard lesson, learned from someone else's accident: a careless summarisation
silently dropped **14 standing rules**. So marksweep treats *"did anything live get
collected by mistake?"* as a first-class check, not an afterthought.

## The flow

1. **Measure** — byte/line/item counts per file; find where the bloat actually is
2. **Backup** — full dated archive copy before anything is touched
3. **Present & approve** — the audit and the plan are shown first; nothing is
   removed without approval
4. **Sweep** — slim by moving detail to canonical files, leaving a one-line summary
   plus a pointer; chats are archived, not deleted
5. **Verify** — re-measure (before/after), and diff the rule inventory so no live
   rule was lost
6. **Report** — in numbers, not adjectives

## Vocabulary

| GC term | Here |
|---|---|
| Mark | the audit pass that identifies what is still live |
| Sweep | the approval-gated collection of the unmarked |
| Live set | what stays: durable rules, preferences, relationships, pointers |
| Garbage | stale, duplicated, or time-varying entries posing as current facts |
| Collector | the per-agent adapter (surface map) |

## Surfaces & adapters

The core flow is agent-agnostic. What differs per agent is only *where things live*,
captured in a surface map over five abstract surfaces:

| # | Surface | Muse (verified) | Claude Code | Codex | Gemini CLI |
|---|---|---|---|---|---|
| S1 | Resident instruction files | `MEMORY.md`, `USER.md`, `AGENTS.md`, `SOUL.md` | `CLAUDE.md` | `AGENTS.md` | `GEMINI.md` |
| S2 | Long-term memory store | `~/memory/` (people/groups/daily) | auto-memory `MEMORY.md` | `~/.codex/` | `~/.gemini/` |
| S3 | Chat / session history | side chats | session history | sessions | TBD |
| S4 | Workspace artifacts | `~/workspace/` | project folders | project folders | project folders |
| S5 | Attachments / cache | media library | `~/.claude/` bloat | TBD | TBD |

**Adapter policy** (borrowed from [bylines](https://github.com/kaamura-ai/bylines)):
an adapter is only called "supported" after a real cleanup run produced real numbers
on that agent. Everything else is marked **provisional**.

- ✅ **Muse** — reference implementation, verified in production use
- 🟡 Claude Code / Codex / Gemini CLI — surface maps drafted, not yet verified

## Safety

- Approval gate on every destructive step
- Backup before any change; reversible methods (archive/trash) by default
- Secrets are never copied into audit reports — presence only, never values

## Status

**v0.2 — checklists filled from real audits.** The flow, safety rules and the Muse
surface map are proven, and the per-surface checklists are now concrete: 32 items
with measured thresholds from three real audit runs (2026-12-03 / 12-07 / 12-08).
Two procedures remain honestly marked TODO in `SKILL.md` (group-index cleanup and
workspace folder-abandonment criteria) until a real run covers them. The skill text
is currently written in Japanese; the procedure itself is language-agnostic.

## License

MIT

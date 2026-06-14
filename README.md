# llm-reasoning-skills

A Claude Code skill that applies engineering discipline when working with AI in domains you don't understand.

Three reasoning patterns — paste one at session start, or install the skill and let it trigger automatically.

## Skills inside

- **Anti-Desperation** — sets ground rules that prevent the model from hallucinating when uncertain. Use at the start of any investigation in unfamiliar code.
- **Socratic Loop** — four questions (two before, two after each step) that prevent scope drift and catch unverified assumptions during implementation.
- **Grill Me / Tutor Mode** — interrogates your plan before you build, or interrogates *you* before the agent produces anything. Tutor mode refuses shortcuts until you demonstrate understanding.

## Install

```bash
# From your project root
mkdir -p .claude/skills/llm-reasoning-framework
curl -o .claude/skills/llm-reasoning-framework/SKILL.md \
  https://raw.githubusercontent.com/Pigius/llm-reasoning-skills/main/SKILL.md
```

## Use on demand

```
/llm-reasoning-framework anti-desperation
/llm-reasoning-framework socratic-loop
/llm-reasoning-framework grill-me
```

## Use the prompts directly

All three prompts are in `SKILL.md` under Part 1. Copy, paste, adapt — no install needed.

## Talk

These patterns were presented at **Claude Community Wrocław · June 15, 2026**  
Talk: *Trust But Verify — Engineering Discipline for AI in Domains You Don't Understand*

---

MIT License · Daniel Aniszkiewicz

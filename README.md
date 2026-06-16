# llm-reasoning-skills

Engineering discipline for working with AI in domains you don't understand.

Two frameworks, one repo. Built from real usage, Anthropic's emotion-concept research, and hard-won lessons from legacy codebase migrations.

---

## What's inside

### `SKILL.md` — Reasoning Framework (Claude Code skill)

A Claude Code skill with three reasoning patterns. Install once, trigger automatically, or paste the prompts manually.

- **Anti-Desperation** — ground rules that prevent hallucination. Paste at session start before any investigation in unfamiliar code.
- **Socratic Loop** — three checkpoints (before writing, after each step, when reviewing your own output) that prevent scope drift and catch unverified assumptions.
- **Grill Me / Tutor Mode** — two modes: the agent interrogates your plan, or interrogates you. Tutor mode refuses shortcuts until you can name the constraints yourself.

### `concept-discovery-framework.md` — Concept Discovery Framework

A standalone protocol for learning an unfamiliar domain without the LLM hallucinating it for you. Five phases from "I don't know what I don't know" to "I own this."

- Evidence hierarchy with source tags (`[CODE]`, `[HUMAN]`, `[INFERRED]`, `[UNKNOWN]`)
- Five discovery phases with copy-paste prompts
- Gap analysis phase (finds implementation blockers before you write code)
- Three playbooks for common situations: new service tier, relationship mapping, migration planning
- Retrospective template for framework improvement

Built on Anthropic's interpretability research on functional emotions and the desperate vector — the same research that explains why LLMs produce composed-looking output while cutting corners underneath.

---

## Install the skill

```bash
# From your project root
mkdir -p .claude/skills/llm-reasoning-framework
curl -o .claude/skills/llm-reasoning-framework/SKILL.md \
  https://raw.githubusercontent.com/Pigius/llm-reasoning-skills/main/SKILL.md
```

The skill description contains `proactively` — Claude Code will auto-delegate to a subagent when the context matches, without you having to ask.

## Use on demand

```
/llm-reasoning-framework anti-desperation
/llm-reasoning-framework socratic-loop
/llm-reasoning-framework grill-me
```

## Use the prompts directly

All prompts are in `SKILL.md` (Part 1) and `concept-discovery-framework.md` (Part 3). Copy, paste, adapt — no install needed.

---

## Talk

Both frameworks were presented at **Claude Community Wrocław · June 15, 2026**
Talk: *Trust But Verify — Engineering Discipline for AI in Domains You Don't Understand*

Slides: [`cc-daniel-15.06.2026.pdf`](cc-daniel-15.06.2026.pdf)

---

> **Disclaimer:** AI moves fast. This is a personal snapshot of what worked for me at a specific point in time — it's probably not fully accurate today, and some of it will age badly. Treat it as a starting point, not a reference.

MIT License · Daniel Aniszkiewicz

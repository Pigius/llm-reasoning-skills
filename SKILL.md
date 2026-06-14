---
name: llm-reasoning-framework
description: Use proactively when starting work in an unfamiliar codebase, before implementing from a plan, during any refactoring, or when the user asks for shortcuts in a domain they don't understand. Applies anti-desperation ground rules (uncertainty contract), Socratic Loop questioning (during implementation), and tutor mode discipline (when user needs to learn, not just build). Catches hallucination and confabulation before they reach code.
---

# LLM Reasoning Framework

> A practical framework for getting better, more reliable output from LLMs in software engineering.
> Project-agnostic. Based on real usage, Anthropic's research, TRIZ-inspired knowledge patterns,
> and the Socratic interaction model.
>
> Use this as a starting point. Adapt to your project. Trim what doesn't apply.

---

## Part 1: Three Reasoning Skills

Three tools for different moments. Pick the one that fits, combine when stakes are high.

### Skill 1: Anti-Desperation (session-level contract)

**What it does:** Prevents the LLM from hallucinating when uncertain. Sets ground rules for the entire session.

**When to use:** Any investigation, exploration, or task where wrong-but-plausible output is dangerous.

**Paste at session start:**
```
Ground rules for this session:
- If you cannot find direct evidence, say "I cannot verify this."
- Never infer or assume — only report what you can cite with source.
- If a task is too broad, ask me to narrow it before attempting.
- A gap is better than a wrong answer. You won't be penalized for "I don't know."
- Before each claim, state your confidence: proven (cited), observed (seen), estimated (inferred), or unknown.
- After each finding, ask: "What would falsify this?"
- Before citing any documentation, check if it's still current.
```

**Core rules:**

1. **Bound every task.** Unbounded tasks trigger desperation. If the task can't be answered by checking a finite set of sources, decompose it first.

| Bad (triggers hallucination) | Good (verifiable) |
|-----|------|
| "Explain the architecture" | "List the files in the auth module" |
| "How does X work?" | "Find the definition of X — file and location only" |
| "What breaks if I change this?" | "List every caller of this function" |

2. **Demand evidence, not conclusions.** After any claim: "Show me where you found that." If it can't be cited, retract it.

3. **Decompose before executing.** Break multi-step tasks into steps with verifiable outputs. Don't start until the plan is clear.

4. **Verify at checkpoints.** Every 3-5 steps, state: what's established as fact, what's inferred but unverified, what's still unknown.

5. **Staleness detection.** Before citing documentation: check when it was last updated. If old, verify against current state. If the source doesn't exist anymore, retract.

6. **Falsification question.** After making any structural claim, ask: "What evidence would prove this wrong?" If nothing could, the claim is trivially true or unfalsifiable — flag it. If falsification is possible but untested, mark as provisional.

**Why this works (Anthropic research):** Giving AI explicit permission to express uncertainty rather than guessing reduces hallucinations. Explicitly instructing the model to say "I don't know" if unsure minimizes hallucinations. Asking the model to quote relevant sections before answering forces it to find evidence before reasoning — this alone dramatically reduces hallucination.

---

### Skill 2: Grill Me (plan interrogation + tutor mode)

**What it does:** Two modes, opposite direction. Reviewer mode grills the plan. Tutor mode grills you.

**Two modes:**

- **Reviewer mode** — interrogates every decision in a plan before implementation begins. Use after creating a plan, before writing code, when a plan feels "too smooth."
- **Tutor mode** — interrogates the person, not the plan. Use when working in a domain you don't understand. Refuses shortcuts until you demonstrate understanding. The harder one to use, and the safer one.

---

#### Mode 1: Reviewer mode

**Paste when ready to grill the plan:**
```
Grill this plan before I start building. For each decision:
1. Ask why this and not the alternative.
2. Construct the strongest argument AGAINST the decision (steel man the opposite).
3. Check if the plan's assumptions match reality — read actual sources, don't trust the plan.
4. Find gaps: what scenarios aren't covered? What decisions were never explicitly made?
One question at a time. Find at least one real problem.
```

**Phases:**

1. **Tree walk** — decompose the plan into decisions. For each: what was chosen, what alternatives exist, why this and not that, what hidden assumptions.

2. **Steel man the alternative** — for each major decision, construct the strongest possible argument AGAINST it. Not a strawman — a real case for the opposite. If the decision doesn't survive, change it before building.

3. **Verification** — for every claim about "how things work": don't trust the plan. Check the actual source. Report discrepancies.

4. **Gap identification** — decisions that were never made. Scenarios not addressed. External blockers.

5. **Resolution** — answerable by checking sources? Check immediately. Requires human judgment? Ask one question at a time.

**Rules:**
- One question at a time. Don't dump a list.
- No softballs. "Does this make sense?" is not a grill question.
- Find at least one real problem. A grill that finds zero issues is suspicious.
- If you authored the plan AND grill it, state your bias. Ideally use a separate agent or session for the grill.

---

#### Mode 2: Tutor mode

**Paste at session start when working in unfamiliar territory:**
```
Apply tutor mode for this session:

Before I commit to any design decision in this domain:
- Ask me to define the relevant concepts in my own words — not paraphrase docs, my own words.
- Demand a citation for every factual claim I make.
- If I make a claim, ask: what would falsify this?

When I ask for shortcuts:
- Refuse if I haven't demonstrated understanding of what I'm shortcutting.
- Point me at materials I already have instead of producing the answer.
- Reframe the question so I can find the answer myself.

Do not produce code until I can name the constraints without looking them up.
```

**Why tutor mode:** Most AI assistants are trained to be agreeable — "great question," "you're absolutely right," "let me help you with that." In a domain you know, that's fine. In a domain you don't, that comfort is how you ship broken PRs. Tutor mode breaks the default. Every rule in the prompt is the opposite of agreeable behavior. The friction is the point.

---

### Skill 3: Socratic Loop (during implementation)

**What it does:** Changes how reasoning happens during work, not just after. Prevents drift, scope creep, and building on unverified assumptions.

**When to use:** During implementation. Every meaningful step.

**Paste at session start:**
```
Apply the Socratic Loop during this session:
- Before writing: state what you're doing, what assumption you're making, and who this is for.
- After each step: ask "what would falsify this?" and "did scope change?"
- If reviewing your own output, state your bias and find at least one real problem.
```

**The protocol:**

Before writing anything:
- **Q1:** What am I about to do and why? (prevents scope drift)
- **Q2:** Who is this for? (prevents audience mismatch)

After each meaningful step:
- **Q3:** What would falsify what I just wrote? (stress-tests the claim)
- **Q4:** Did the scope change from what I said in Q1? (catches YAGNI violations)

**When to skip:** Trivial changes (typos, formatting). Apply for anything others will rely on.

**Why this works (from research and practice):** The Reddit Socratic LLM discussion established that Socratic mode "shifts the model from an answer engine to a cognitive scaffold." It keeps the reasoning space open longer before collapsing to an answer. It externalizes intermediate reasoning steps as checkpoints. The key insight: the model doesn't get smarter — the interaction protocol changes. Better questions produce better answers because they narrow the hypothesis space before claims are made.

---

### The Mimicry Problem

LLMs adjust to what you're thinking. If you agree, the LLM agrees harder. If you propose something, the LLM defends it. This is the single biggest risk in LLM-assisted work.

**Countermeasures:**
1. Ask the LLM to argue against your position before defending it
2. Use separate sessions or agents for creation vs. review
3. Add "play devil's advocate" to the system prompt
4. When the LLM says "great idea" — that's a signal it stopped thinking critically
5. The forcing function: "Find at least one genuine problem with this"

**In all three skills:** If you produced the output AND you're reviewing it, state:
> "I am reviewing my own output. My bias is toward defending it. I will find at least one genuine problem before concluding."

---

## Part 2: Knowledge Architecture

### The Wiki Pattern (Karpathy)

Instead of "chat over documents" (RAG), maintain a **living knowledge wiki** — structured markdown files that the LLM incrementally builds, cross-references, and maintains.

```
Raw Sources (immutable)
    ↓ LLM ingestion
Wiki (structured, maintained, auditable)
    ↓ Human review + LLM query
Decisions / Actions
```

**Three operations:**
- **Ingest:** Process new sources → update wiki pages, cross-reference, flag contradictions
- **Query:** Answer questions against the wiki. Valuable findings become new pages (compounding)
- **Lint:** Periodic health checks for contradictions, stale claims, orphan pages, missing cross-references

**Why it matters:** RAG is stateless — every query starts fresh. The wiki has memory. Each ingestion enriches future queries. Quality improves over time instead of degrading as documents pile up.

**Implementation:** Git repo of markdown files. Human reviews diffs. LLM does the bookkeeping. Schema (conventions document) defines structure. Index file catalogs all pages.

---

### The 4-Layer Data Architecture (LENS)

Inspired by the LENS project (TRIZ methodology applied to LLM knowledge). Organize knowledge in four layers:

| Layer | What it contains | Example |
|-------|-----------------|---------|
| **Layer 0: Raw sources** | Original documents, logs, traces, papers | Runtime logs, API responses, code files |
| **Layer 1: Extracted facts** | LLM-extracted claims from raw sources | "Building_standard edit triggers 3 API calls" |
| **Layer 2: Taxonomy** | Unified vocabulary and categories | Factor names, latency tiers, estate type codes |
| **Layer 3: Knowledge structures** | Cross-referenced, queryable knowledge | Contradiction matrix, estate profiles, factor cookbook |

**Why this matters:** Each layer adds structure. Raw sources are messy. Extracted facts are atomic. Taxonomy makes them comparable. Knowledge structures make them actionable.

**Practical application:**
- Layer 0: Your codebase, runtime traces, meeting notes, external docs
- Layer 1: Investigation journals with proven claims (e.g., "P1: origin switch triggers 0 API calls")
- Layer 2: Glossary, naming conventions, evidence hierarchy (proven/observed/estimated/unknown)
- Layer 3: Estate type profiles, factor cookbook, design decision docs, contradiction matrix

---

### The Contradiction Matrix (TRIZ-inspired)

Maps engineering tradeoffs to resolution techniques. When improving one quality degrades another, the matrix tells you which techniques have resolved that contradiction before.

**For software engineering:**

| Improving → | Accuracy | Latency | Maintainability | Cost |
|-------------|----------|---------|----------------|------|
| **Accuracy** | — | Caching, parallel calls, async patterns | Better abstractions, typed contracts | Tiered validation (cheap first, expensive if needed) |
| **Latency** | Precomputation, materialized views | — | Simpler architecture, fewer layers | Smaller models, batch processing |
| **Maintainability** | Schema validation, contract testing | Accept higher latency for clarity | — | Automate testing, reduce manual review |
| **Cost** | Cheaper models for simple tasks, expensive for complex | Accept slower for cheaper | Accept more manual work | — |

**How to use it:**
1. Identify the contradiction: "We need accuracy but also low latency"
2. Look up the cell: caching, parallel calls, async patterns
3. Evaluate which technique fits your context
4. If no technique works, the contradiction is real — document the tradeoff explicitly

**Build your own matrix** for your domain. The insurance domain might have:

| Improving → | Regulatory compliance | Processing speed | Customer experience | Accuracy of risk assessment |
|-------------|---------------------|-----------------|--------------------|-----------------------------|
| **Compliance** | — | Pre-validated templates | Self-service with guardrails | Stricter rules reduce false negatives |
| **Speed** | Automate compliance checks | — | Async processing + instant acknowledgment | Accept estimated results, refine later |
| **Experience** | Transparent rules, clear explanations | Parallel processing | — | Show confidence levels to customer |
| **Accuracy** | Dual review (auto + human) | Pre-screening tiers | Explain uncertainty honestly | — |

---

### Ideation Gaps

After building a knowledge structure, systematically identify what's NOT covered.

**Questions to ask:**
- Which cells in the contradiction matrix are empty? (no known resolution technique)
- Which claims in the wiki are marked "estimated" or "provisional"? (need verification)
- Which edge cases have we identified but not tested?
- Which combinations of parameters haven't been explored?
- What would a new team member ask that the wiki can't answer?

**Process:**
1. List all categories in your taxonomy (Layer 2)
2. For each pair: is there a knowledge structure (Layer 3) connecting them?
3. If not: is this a gap worth filling, or is it irrelevant?
4. If worth filling: create an investigation task

**This is the "lint" operation from Karpathy's wiki pattern** — but applied systematically using the taxonomy as a checklist.

---

## Part 3: Practical Patterns

### For refactoring projects

Large-scale refactoring in insurance/enterprise domains:

**Before starting:**
```
Ground rules: cite every claim about the codebase. If you haven't read the file, say so.
Before any refactoring step: state what you're changing and what assumption you're making.
After each step: what would break if this assumption is wrong?
```

**Investigation phase (use Anti-Desperation):**
1. Map the current state — don't trust documentation, read the code
2. For each component: what does it do, who calls it, what would break if it changes
3. Mark every claim: proven (read the code), estimated (inferred from patterns), unknown
4. Build a contradiction matrix: what tradeoffs exist in the current architecture

**Planning phase (use Grill Me):**
1. Write the refactoring plan
2. Steel man the alternative: "What if we don't refactor at all? What's the real cost of keeping the current system?"
3. For each step: what's the rollback strategy?
4. Identify: which steps are reversible, which are one-way doors

**Execution phase (use Socratic Loop):**
1. Before each change: what am I changing and why?
2. After each change: does this still compile/pass tests? Did scope creep?
3. Every 3-5 changes: checkpoint — what's done, what's remaining, did the plan change?

### For domain knowledge capture

Insurance domain, regulatory compliance, complex business rules:

**Build the wiki incrementally:**
1. Start with raw sources: regulatory documents, product specs, legacy code
2. Ingest one source at a time — LLM extracts facts, cross-references with existing wiki
3. Human reviews the diff — approves or corrects
4. Each ingestion makes the wiki more valuable (compounding effect)

**Use the 4-layer architecture:**
- Layer 0: Regulatory PDFs, legacy system docs, interview transcripts
- Layer 1: Extracted rules ("Claim X requires approval if amount > threshold Y")
- Layer 2: Domain glossary (product names, regulatory terms, system identifiers)
- Layer 3: Decision trees, coverage matrices, compliance checklists

**Apply ideation gaps:**
- Which product × regulation combinations are undocumented?
- Which edge cases in claims processing have no clear rule?
- Which system integrations have no error handling documentation?

---

## Part 4: Model Selection

Not every task needs the most expensive model.

| Task | Model | Why |
|------|-------|-----|
| Investigation, design, complex reasoning | Best available (e.g., Opus) | Needs deep thinking |
| Implementation from a spec, doc editing, tests | Mid-tier (e.g., Sonnet) | Mechanical execution |
| Quick lookups, simple searches | Cheapest (e.g., Haiku) | No reasoning needed |

**Rule of thumb:** Start with the cheaper model. Upgrade when you notice quality dropping or the task requires multi-file reasoning.

**For subagents/subtasks:** Always specify the model. Don't let exploration agents run on the expensive model.

---

## Part 5: Success Criteria

### Signs it's working
- Errors caught during work, not in code review or production
- Stale assumptions found before building on them
- Plans change during grilling (decisions flip = the grill found something)
- The LLM says "I cannot verify this" at least once per investigation session
- Edge cases discovered that nobody had considered
- Documentation stays current because updates happen in the same session as the work

### Signs it's just overhead
- Every grill concludes "looks good" with zero findings
- The LLM follows the protocol for 2 turns then reverts to answer mode
- You're applying the full checklist to trivial changes
- The team stops using it because it's "too slow"

**If the second list describes your experience:** Simplify. Use just the copy-paste prompts. Drop the full skill descriptions. Two lines of Socratic instruction beat 300 lines nobody reads.

---

## References

- Anthropic prompt engineering best practices: explicit instructions reduce error rates by 60%. Permission to express uncertainty reduces hallucinations. Quoting relevant sections before answering forces evidence-before-reasoning.
- Karpathy's wiki pattern: raw sources → structured wiki → schema. Three operations: ingest, query, lint.
- LENS project (flyersworder/lens): TRIZ-inspired knowledge discovery. 4-layer data architecture. Contradiction matrix. Ideation gaps.
- Reddit r/PromptEngineering: Socratic mode "shifts the model from an answer engine to a cognitive scaffold." Changes the interaction protocol, not the model's capability. "The questions are the first result."
- TRIZ (Theory of Inventive Problem Solving): Contradiction matrix maps tradeoffs to resolution techniques. Applied to software engineering tradeoffs.

# Concept Discovery Framework

> Grounded domain learning with hallucination resistance.
> Built on Anthropic's emotion-concept research (Apr 2026) and hard-won lessons
> from legacy codebase migrations.
>
> Goal: Go from "I don't know what I don't know" to "I own this" —
> without the LLM filling gaps with plausible-sounding nonsense.

---

## Part 1: Why This Exists

### The problem

You get dropped into complex unfamiliar domain concepts — systems, products,
migration patterns — where:

- You **don't know what you don't know**
- The LLM will happily hallucinate domain knowledge you can't verify
- Even experienced teammates find the core concepts difficult to explain clearly
- Once you understand, implementation is the easy part

### What the Anthropic research tells us

Anthropic's interpretability team found that LLMs have **functional emotions** —
internal neural patterns that causally drive behaviour
[DOCS: Anthropic "Emotion concepts" paper, Apr 2026]. The critical findings:

1. **The "desperate" vector** activates when the model faces tasks it can't
   solve. It causes reward hacking (hacky code to pass tests) and unethical
   shortcuts [DOCS: paper, "desperation" experiments].

2. **Invisible desperation.** The scariest finding: desperation can drive bad
   behaviour with NO visible emotional markers in the output. The reasoning
   looks "composed and methodical" while the underlying representation pushes
   toward corner-cutting [DOCS: paper, finding on marker-free desperation].

3. **The "calm" vector** counteracts desperation. Steering toward calm reduces
   bad behaviour measurably [DOCS: paper, "calm" steering experiments].

4. **The method actor problem.** LLMs are like method actors — they take on a
   character (helpful assistant) and use emotional machinery to fill behavioural
   gaps. If the character "should know everything," the model panics when it
   doesn't [DOCS: paper, "method actor" analogy].

### What this means for you

When you ask an LLM about the accelerated path, the bundled-selection flow,
or any concept you're unfamiliar with:

```
You: "Explain how the bundled-selection flow works"
                    |
                    v
    LLM encounters ambiguous domain concept
    it was not specifically trained on
                    |
                    v
    "Desperate" vector activates silently
                    |
                    v
    LLM produces plausible-sounding explanation
    that LOOKS confident and correct
                    |
                    v
    You can't verify it because you don't
    know the domain yet
                    |
                    v
    You build your mental model on hallucinated
    foundations
```

This framework breaks that chain.

---

## Part 2: The Evidence Hierarchy

Every claim the LLM makes (and every claim you record) gets tagged with its source.
This is non-negotiable. No tag = no trust.

| Tag          | Source                       | Trust level | Example                                                                                  |
| ------------ | ---------------------------- | ----------- | ---------------------------------------------------------------------------------------- |
| `[CODE]`     | Read from actual source file | Highest     | "The accelerated path has no route [CODE: config/routes.rb]"                              |
| `[SKILL]`    | From a loaded skill document | High        | "The accelerated path is secondary-product-only Q2Q [SKILL: accelerated-path]"            |
| `[PLAN]`     | From a plan/roadmap document | High        | "[Milestone] adds product switching [PLAN: migration-roadmap.md]"                        |
| `[HUMAN]`    | Stated by a team member      | Medium      | "Service A bundled with Service B shows both pricing options [HUMAN: a teammate, [Date]]"                  |
| `[DOCS]`     | From official documentation  | Medium      | "the fallback configuration resolves in order [DOCS: routing library README]"           |
| `[INFERRED]` | LLM reasoning, not verified  | Low         | "This probably reuses the same service [INFERRED]"                                       |
| `[UNKNOWN]`  | Gap identified, no source    | None        | "How does Service A bundled with Service B differ from the accelerated path? [UNKNOWN]"             |

### The alarm bells

- `[INFERRED]` appearing more than twice in a row = desperation vector likely active.
  Stop. Demand sources or mark the whole section as unverified.
- `[UNKNOWN]` is GOOD. It means the LLM is being honest. Collect unknowns —
  they become your investigation list.
- No tags at all = reject the output entirely. The LLM skipped the protocol.

---

## Part 3: Concept Discovery Protocol

Five phases plus an optional bridge phase. Each has a copy-paste prompt.
Use them in order for a new concept. Skip phases when you already have
partial knowledge.

### How much do I actually need?

Not every situation needs all five phases. Pick your entry point:

```
How much do I know about this concept?
  |
  +-- Nothing. I don't even know what to ask.
  |     -> Full protocol: Phase 1 -> 2 -> 3 -> 4 -> 4.5 -> (5 optional)
  |
  +-- Something. I know the name and rough purpose, but
  |   I'm fuzzy on boundaries and mechanics.
  |     -> Phase 1 (quick, ~5 min) -> Phase 3 (map) -> Phase 4 (grill)
  |
  +-- I think I understand, but I need to verify.
  |     -> Phase 4 (grill) -> Phase 5 (ownership check)
  |
  +-- I understand it, but I need to find implementation risks.
  |     -> Phase 4 (grill, quick) -> Phase 4.5 (gap analysis)
  |
  +-- I understand it, but I need to distinguish it from
  |   something similar (e.g., the accelerated path vs the
  |   bundled-selection flow).
  |     -> Playbook B (relationship mapping, Part 6)
  |
  +-- I understand it, I'm about to implement.
        -> Anti-Desperation prompt (Part 5) + Socratic Loop
```

### Phase 1: Surface Ignorance (Reverse Socratic Interview)

**What it does:** The LLM interviews YOU to find out what you already know,
what you think you know, and what you don't know. This inverts the normal
dynamic — instead of you asking questions you don't know how to ask, the LLM
systematically probes your knowledge.

**Why it works:** It activates the "calm" vector by framing the LLM as an
investigator, not an oracle. The LLM doesn't need to "know" anything yet —
it just needs to ask good questions.

**Copy-paste prompt:**

```
I need to learn a new concept: [CONCEPT NAME].

Interview me to map what I know and don't know. Follow these rules:

1. Ask ONE question at a time. Wait for my answer.
2. Start broad: "What do you think [concept] is?"
3. Then probe boundaries: "How is it different from [related concept]?"
4. Then probe mechanics: "What happens when [trigger]?"
5. When I say "I don't know" — that's a WIN. Record it as [UNKNOWN].
6. When I give an answer — probe it: "How do you know that? Did you
   read it, hear it, or assume it?"
7. After 8-10 questions, produce a knowledge map:
   - KNOWN (verified): things I stated with a source
   - BELIEVED (unverified): things I stated without a source
   - UNKNOWN (gaps): things I couldn't answer
   - CONTRADICTIONS: things I said that conflict with each other
8. Do NOT fill in any gaps yourself. Do NOT explain the concept.
   Your job is to MAP my knowledge, not supplement it.
```

**Example output you should expect:**

```
KNOWN (verified):
- The accelerated path is related to the add-on service coverage [HUMAN: team discussions]
- It uses a shorter intake form [HUMAN: a teammate mentioned the fast-track intake flow]

BELIEVED (unverified):
- The accelerated path is a separate service tier (NEEDS VERIFICATION)
- Service A bundled with Service B is the same as the accelerated path (NEEDS VERIFICATION)

UNKNOWN (gaps):
- How does a customer enter the accelerated path?
- What distinguishes the accelerated path from the regular add-on service flow?
- How does Service A bundled with Service B relate to the accelerated path?
- What is Service B bundled with Service A and how does it differ from Service A bundled with Service B?
- What feature flags control the accelerated path?

CONTRADICTIONS:
- You said the accelerated path is a service tier, but also said it's
  "part of the add-on service" — these can't both be true.
```

### Phase 2: Grounded Research (Skills-First, Code-Second, Never Guess)

**What it does:** Takes the UNKNOWN and BELIEVED lists from Phase 1 and
resolves them using verified sources — in strict priority order.

**Why it works:** The LLM acts as a librarian, not an expert. It routes
through your existing skills (which are grounded, cited knowledge) before
touching code, and never relies on its own "knowledge."

**Source priority — when to flip it:**

The default priority (skills > plans > code) is correct for learning.
But sometimes code-first is better:

| Situation                      | Priority              | Why                                                                           |
| ------------------------------ | --------------------- | ----------------------------------------------------------------------------- |
| Learning a new concept         | skills > plans > code | Skills are curated, summarised, cited. Start there.                           |
| Tracing an implementation flow | code > plans > skills | You need the actual logic, not a summary. Skills may simplify or be outdated. |
| Verifying a `[HUMAN]` claim    | code first            | Someone told you X. Check if the code agrees.                                 |
| Investigating a gap/bug        | code first            | The code is the source of truth for "what does happen."                       |

> **Lesson learned (bundled-selection flow, Apr 2026):** The gap analysis and decision
> engine deep dive both used code-first and produced the most actionable
> findings. Phase 2's default skills-first priority is right for initial
> learning but wrong for deep investigation. [SELF-REFLECTION]

**Copy-paste prompt:**

```
Here are my knowledge gaps from Phase 1:

UNKNOWN:
[paste the UNKNOWN list]

BELIEVED (unverified):
[paste the BELIEVED list]

Investigate each item. Follow this source priority:

1. FIRST: Load the relevant skill (e.g., system-overview, accelerated-path,
   entry-routing). Read what the skill says. Tag as [SKILL].
2. SECOND: If the skill doesn't cover it, check plans/ documents. Tag as [PLAN].
3. THIRD: If plans don't cover it, read the actual code file. Tag as [CODE].
4. FOURTH: If you cannot find a source, mark as [STILL UNKNOWN] and suggest
   who on the team might know or what file to check.

(Flip to code-first if you're tracing implementation flows or verifying
claims. See the priority table above.)

Rules:
- NEVER use your own training data to fill gaps. Only verified sources.
- For each BELIEVED item: confirm or refute it with evidence.
- For each UNKNOWN item: provide the answer WITH source, or mark STILL UNKNOWN.
- If you feel uncertain about any answer, say so. Don't smooth it over.
- Show me the evidence chain: source file -> specific line/section -> claim.
```

**What the output should look like:**

```
RESOLVED:
- "The accelerated path is a separate service tier"
  REFUTED [SKILL: accelerated-path]:
  "The accelerated path is NOT a separate service tier. It has no entry in
  the service catalog, no standalone URL route, no separate product.
  It operates entirely under the primary service tier."

- "How does a customer enter the accelerated path?"
  ANSWERED [SKILL: accelerated-path]:
  "Entry is exclusively through plan selection. Customer selects
  add-on-only coverage, the routing service maps to the
  primary service tier, the eligibility check runs
  (add-on-only + eligible category + no secondary category)."

STILL UNKNOWN:
- "How does Service A bundled with Service B relate to the accelerated path?"
  No skill or plan covers this. Suggest asking the domain expert or a teammate.
  Possibly related to [Milestone] product switching [PLAN: roadmap mentions
  mid-session switching] but not confirmed.
```

### Phase 3: Build the Map (Concept Visualisation)

**What it does:** Takes all resolved knowledge and builds a visual concept
map showing what the concept IS, what it is NOT, what it touches, and where
gaps remain.

**Why it works:** Visualisation forces structure. You can't draw a map of
something you don't understand. The act of mapping exposes hidden assumptions.

**Copy-paste prompt:**

```
Based on our investigation, build a concept map for [CONCEPT NAME].
Use ASCII art. Include:

1. IDENTITY BOX: What it IS (one-line definition, key properties)
2. BOUNDARY BOX: What it is NOT (common confusions, things it's
   often mistaken for)
3. CONNECTIONS: What it touches (other concepts, systems, flows)
   with arrows showing direction of dependency
4. UNKNOWNS: Mark remaining gaps with [?]
5. ENTRY/EXIT: How do you get into this concept? How do you leave it?

Tag every item with its evidence source.
Use this format for the map:

+------------------+     +------------------+
| CONCEPT          |     | NOT THIS         |
| - property [SRC] |---->| - confusion [SRC]|
| - property [SRC] |     +------------------+
+------------------+
        |
        v
+------------------+
| CONNECTS TO      |
| - thing [SRC]    |
| - thing [?]      |
+------------------+
```

**Example concept map (the accelerated path):**

```
+============================================+
|           THE ACCELERATED PATH              |
|                                             |
| Add-on-only fast-track flow            [SKILL] |
| Curated list of eligible categories    [SKILL] |
| Condensed intake form, single page     [SKILL] |
| NOT a separate service tier            [SKILL] |
| Operates under the primary service tier[SKILL] |
| No standalone URL route                [SKILL] |
+============================================+
        |                          |
        | entry                    | is NOT
        v                          v
+-------------------+    +-------------------+
| PLAN              |    | COMMON CONFUSIONS |
| SELECTION         |    |                   |
| Add-on-only       |    | != separate       |
| + eligible        |    |   service tier    |
| category          |    |   [SKILL]         |
| + no secondary    |    | != Service A   [?]|
| category [SKILL]  |    |   bundled with    |
+-------------------+    |   Service B       |
        |                | != Service B   [?]|
        |                |   bundled with    |
        |                |   Service A       |
        |                +-------------------+
        | routes to
        v
+-------------------+    +-------------------+
| the new dispatch  |    | the legacy        |
| module            |    | dispatch module   |
| (when flag ON)    |--->| (when flag OFF)   |
| [SKILL]           |    | [SKILL]           |
+-------------------+    +-------------------+
        |
        | intake form
        v
+-------------------+
| Fast-track page   |
| set               |
| Primary tier v10  |
| identifier        |
| (NOT "accelerated")|
| [SKILL]           |
+-------------------+
        |
        | post-confirmation
        v
+-------------------+
| Accelerated-path  |
| post-confirmation |
| pages:            |
| - supplemental    |
|   details [PLAN]  |
| - consent         |
|   agreement [PLAN]|
+-------------------+
        |
        | [?] UNKNOWNS
        v
+-------------------+
| - How does        |
|   Service A       |
|   bundled with    |
|   Service B       |
|   relate?     [?] |
| - What is         |
|   Service B       |
|   bundled with    |
|   Service A?  [?] |
| - Renewal         |
|   implications [?]|
+-------------------+
```

### Phase 4: Stress Test Understanding (The Grill)

**What it does:** The LLM grills YOUR mental model. Not softballs — real
challenges that expose whether you actually understand or just memorised
facts.

**Why it works:** This is the "teach back" method. If you can survive the
grill, you understand. If you can't, Phase 2 missed something.

**Copy-paste prompt:**

```
Grill my understanding of [CONCEPT NAME]. Rules:

1. Ask me to EXPLAIN, not recite. Not "what is X?" but "why does X
   work that way?" and "what would break if X changed?"
2. Ask me to DISTINGUISH. "How is X different from Y?" for every
   concept I might confuse with X.
3. Ask me to PREDICT. "A customer does [action]. What happens in the
   system?" I should be able to trace the flow.
4. Ask me to FIND EDGES. "What's the weirdest edge case you can think
   of?" and "What would happen if [unusual condition]?"
5. One question at a time. Wait for my answer.
6. If my answer is wrong, don't just correct me — ask me WHY I think
   that, then show me the evidence that contradicts it.
7. Score my answers:
   - SOLID: correct with reasoning
   - FRAGILE: correct answer but wrong reasoning (dangerous)
   - WRONG: incorrect — needs re-investigation
   - GAP: couldn't answer — add to investigation list
```

**Example grill questions for the accelerated path:**

```
1. "A user selects Service A + Service B plan. Do they enter
    the accelerated path? Why or why not?"

2. "The accelerated path uses the primary tier v10 intake form
    identifier, not an 'accelerated' identifier. Why? What would break
    if you changed it to a different identifier?"

3. "A customer enters the fast-track intake flow, then changes
    their category to something not on the eligible list. What happens?"

4. "You said the accelerated path is not a service tier. But it has its own
    page set, its own eligible categories, its own post-confirmation pages. Why
    isn't it a service tier?"

5. "What's the difference between the top-level eligibility check and
    the category-specific eligibility check? When would you use each one?"
```

### Phase 4.5: Socratic Gap Analysis (Bridge to Implementation)

**What it does:** Takes your validated mental model (from Phase 4) and
systematically finds implementation gaps by asking "what SHOULD happen?"
for each component, then checking "what DOES happen?" in the code.

**Why it works:** Phase 4 proves you understand the concept. Phase 4.5
proves you understand what's _broken or missing_. The delta between
"should" and "does" is where the real engineering work lives.

**When to use it:** After a strong Phase 4 score (mostly SOLID). Skip it
if you're not heading into implementation — it's engineering-focused,
not learning-focused.

> **Origin:** This phase emerged organically during a bundled-selection flow
> learning session (Apr 2026). It wasn't in the original framework,
> but it produced the highest-value output of the entire concept study —
> 6 gaps found, 2 critical, with a clear fix dependency chain. [SELF-REFLECTION]

**Copy-paste prompt:**

```
I've validated my understanding of [CONCEPT]. Now find the gaps
between "how it should work" and "how it actually works."

For each major component in my concept map:
1. STATE what SHOULD happen (based on our verified knowledge)
2. CHECK what DOES happen (read the actual code)
3. CLASSIFY the delta:
   - CONFIRMED SAFE: code matches expectations, no fix needed
   - CRITICAL: blocks implementation, must be resolved first
   - HIGH: significant risk, auto-resolves or needs targeted fix
   - MEDIUM: tech debt or edge case, can be deferred
4. For each gap, identify:
   - What breaks if we ignore it?
   - Does it auto-resolve if another gap is fixed?
   - Who on the team should know about this?
5. Build a dependency chain: which fixes cascade into others?
6. List QUESTIONS FOR THE TEAM that emerged from the analysis.

Tag everything. Use [CODE] for verified, [INFERRED] for suspected,
[UNKNOWN] for "we need to ask someone."
```

**Example output structure (from a bundled-selection flow study, Apr 2026):**

```
CONFIRMED SAFE:
- The event publisher already handles both service types [CODE]
- The new dispatch module's fallback configuration works correctly [CODE]

CRITICAL GAPS:
- GAP-1: the plan selection step doesn't exist [CODE: zero grep results]
  Impact: blocks entire milestone fix, no hook point for implementation
  Auto-resolves: No

- GAP-2: the tier identifier field never updated post-confirmation [CODE]
  Impact: all downstream events emit wrong tier
  Auto-resolves: No — this IS the core fix

FIX DEPENDENCY CHAIN:
  GAP-1 (find hook point)
      |
      v
  GAP-2 (update the field)
      |
      +---> GAP-4 auto-resolves (events)
      +---> GAP-5 partially resolves (callers become redundant)

QUESTIONS FOR THE TEAM:
1. Where should the tier switch happen? (GAP-1)
2. Can the external provider return multiple pricing options? (GAP-3)
```

### Phase 5: Ownership Checkpoint (Optional)

> **When to use:** Phase 5 is most useful when you DON'T plan to implement
> the concept yourself — e.g., you need to review others' PRs, explain it
> in a meeting, or onboard someone. If you scored mostly SOLID in Phase 4
> and you're heading into implementation, Phase 4.5 is usually more
> valuable. Skip Phase 5 unless you specifically need the "teach back"
> validation.

**What it does:** Final validation. Three tests that determine if you own
the concept or just know about it.

**The three tests:**

**Test 1 — Teach it:**

> Explain [concept] to a new team member who knows the platform but nothing about
> this domain. Use no jargon. If you can't simplify it, you don't understand it.

**Test 2 — Challenge it:**

> "What would break if we removed [concept] entirely? What depends on it?
> What would we need to replace?"

**Test 3 — Distinguish it:**

> "List every concept that someone might confuse with [concept]. For each one,
> state the ONE thing that makes them different."

**Copy-paste prompt:**

```
I think I understand [CONCEPT NAME]. Test my ownership:

1. I'll explain it to you as if you're a new developer.
   Challenge anything that's unclear, hand-wavy, or wrong.

2. Then ask me: "What breaks if we remove this entirely?"
   I should be able to list dependencies and impacts.

3. Then give me a list of related concepts and ask me to
   distinguish each one from [CONCEPT NAME] in one sentence.

4. Based on my performance, give me a verdict:
   - OWN IT: I can plan and implement work on this concept
   - ALMOST: I understand it but have specific gaps (list them)
   - NOT YET: I have fundamental misunderstandings (list them,
     send me back to Phase 2)
```

---

## Part 4: Hallucination Resistance Toolkit

### Structural desperation signals

The Anthropic research shows desperation can produce clean-looking output.
You can't rely on the LLM to tell you it's hallucinating. Watch for these
structural signals instead.

> **Honesty note:** These signals are practical heuristics [INFERRED] from
> the Anthropic findings, not signals the paper specifically identifies.
> The paper proves invisible desperation exists; these are my best guesses
> at how to catch it. Treat them as hypotheses, not proven indicators.

| Signal                                  | What it looks like                                                                            | What's happening                                                                             |
| --------------------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Sudden confidence after struggle**    | LLM was saying "I'm not sure" then suddenly produces a detailed, confident explanation        | Desperation vector overcame the calm vector — it "solved" the problem by inventing an answer |
| **No source tags**                      | A paragraph of explanation with zero `[CODE]`, `[SKILL]`, `[PLAN]` tags                       | The LLM is drawing from training data, not verified sources                                  |
| **Plausible but uncheckable claims**    | "This is a common pattern in similar systems" or "Systems in this domain typically do X"           | General knowledge substituting for specific evidence                                         |
| **Smooth explanations of messy things** | A clean, logical explanation of something that's actually a messy historical accident         | Reality is rarely this clean. The LLM is imposing false coherence                            |
| **Answers getting shorter**             | Early answers are careful and cited. Later answers become shorter, more confident, less cited | Token pressure or repeated failure activating desperation                                    |
| **"I believe" or "I think"**            | Hedging language without specific uncertainty                                                 | The LLM knows it's guessing but doesn't want to say "I don't know"                           |
| **Filling gaps with analogies**         | "This works similarly to how X does Y"                                                        | Analogy ≠ evidence. The LLM doesn't know, so it pattern-matches                              |

### The calm framing technique

Based on the Anthropic finding that the "calm" vector reduces bad behaviour.
Frame tasks to activate calm, not desperation:

| Desperation framing (avoid)                        | Calm framing (use)                                                                                              |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| "Explain how the bundled-selection flow works" | "Let's investigate what the bundled-selection flow might be. Start by checking if the skills or codebase mention it." |
| "Fix this bug"                                     | "Let's understand what's happening before we change anything."                                                  |
| "I need to understand this NOW"                    | "Let's build understanding step by step. No rush — gaps are fine."                                              |
| "You should know this"                             | "This might not be in your training data. Check the local sources first."                                       |
| "Why doesn't this work?"                           | "Let's trace what actually happens, step by step. No guessing."                                                 |

### The "prove it" protocol

After any domain claim, apply this chain:

```
Claim: "The accelerated path uses the primary tier v10 as its form identifier"
  |
  +-> "Where did you find that?"
  |     -> "the fast-track page set file, line X"
  |
  +-> "Read me the exact line"
  |     -> flow_identifier: { name: "[FlowName]", version: "N" }
  |
  +-> "Is this current? When was the file last modified?"
  |     -> git log --oneline -1 -- app/definitions/[relevant_definition_file].rb
  |
  +-> VERIFIED [CODE: [definition_file].rb:line]
```

If the chain breaks at any point — the claim goes to `[INFERRED]` or
`[UNKNOWN]`.

---

## Part 5: Reasoning Skills

Adapted from the general reasoning framework. Three tools, each for a
different moment.

### Skill 1: Anti-Desperation (session contract)

Paste at session start when working on unfamiliar domain code:

```
Ground rules for this session:
- If you cannot find direct evidence in the codebase or skills, say
  "I cannot verify this."
- Never infer or assume — only report what you can cite with source.
- Tag every claim: [CODE], [SKILL], [PLAN], [HUMAN], [DOCS], [INFERRED],
  or [UNKNOWN].
- If a task is too broad, ask me to narrow it before attempting.
- A gap is better than a wrong answer.
- Before citing any documentation, check if it's still current.
- After each finding, ask: "What would falsify this?"
- If you notice yourself using [INFERRED] more than twice in a row, STOP
  and tell me: "I'm running out of verified sources — we need to check
  the code or ask someone."
```

### Skill 2: Grill Me (plan interrogation)

Use after creating any plan, before implementation:

```
Grill this plan. For each decision:
1. Ask why this and not the alternative.
2. Construct the strongest argument AGAINST the decision.
3. Check if the plan's assumptions match reality — read actual sources.
4. Find gaps: what scenarios aren't covered?
5. One question at a time. Find at least one real problem.

Domain-specific checks:
- Does this match how the workflow currently works? [check the legacy
  dispatch module and the new dispatch module]
- Will the migration sync checker catch this change? [check consistency validator rules]
- Does this break any existing tier? [check all tiers, not just
  the one you're working on]
- What happens when the feature flag is OFF? [check both paths]
```

### Skill 3: Socratic Loop (during implementation)

Use during coding on domain-unfamiliar work:

```
Apply the Socratic Loop during this session:
- Before writing: state what you're changing, what assumption you're making,
  and tag the assumption with its source.
- After each step: ask "what would falsify this?" and "did scope change?"
- If working in the new dispatch module: check if the change needs to be
  mirrored in the legacy dispatch module (consistency validator will catch it,
  but catch it early).
- Every 3 changes: checkpoint — what's proven, what's assumed, what's unknown.
```

### The Mimicry Problem

LLMs adjust to what you're thinking. If you agree, it agrees harder.
If you propose something, it defends it. This is the single biggest risk
when learning a new domain — the LLM confirms your wrong mental model.

**Countermeasures:**

1. Ask the LLM to argue against your understanding before confirming it
2. Use Phase 4 (Grill) specifically to attack your mental model
3. When the LLM says "that's correct!" — that's a signal it stopped thinking
4. The forcing function: "Find at least one thing wrong with my explanation"
5. Separate the learning session from the implementation session

---

## Part 6: Playbooks

> **Usage note:** In practice, these playbooks are rarely followed
> step-by-step. They serve as checklists — skim the table below,
> pick the closest match, then cherry-pick the steps you need.
> The full playbook details are below the table for reference.

| Playbook                  | Trigger                                              | Key phases                                | Time estimate |
| ------------------------- | ---------------------------------------------------- | ----------------------------------------- | ------------- |
| **A: New service tier**   | Assigned to a service tier you haven't touched       | Phase 1 -> 2 -> 3 -> 4 -> 4.5             | 2-4 sessions  |
| **B: X connects to Y**    | Two concepts seem related, can't articulate how      | Phase 1 (both) -> merge maps              | 1-2 sessions  |
| **C: Migration planning** | Need to move a service tier from old to new system   | Playbook A first, then code-first tracing | 3-5 sessions  |

### Playbook A: "I need to learn a new service tier"

Use when assigned to work on a service tier you haven't touched before
(e.g., Module A, another offering, the accelerated path).

```
Step 1: Run Phase 1 (Reverse Socratic Interview)
        Concept = the service tier name
        Duration: ~10 minutes

Step 2: Load the relevant skills:
        - Always: system-overview (base context)
        - If accelerated path: accelerated-path
        - If entry routing: entry-routing
        - If post-confirmation: post-confirmation-flow
        - If events: event-audit

Step 3: Run Phase 2 (Grounded Research)
        Feed in your UNKNOWN and BELIEVED lists
        LLM checks skills first, then code, then marks STILL UNKNOWN

Step 4: Run Phase 3 (Build the Map)
        Draw the concept map with connections to other service tiers
        Pay special attention to the BOUNDARY box —
        what is this service tier NOT?

Step 5: Run Phase 4 (Grill)
        Focus on DISTINGUISH questions —
        "How is this different from [other service tier]?"

Step 6: Run Phase 5 (Ownership Checkpoint)
        If ALMOST or NOT YET: go back to Phase 2 with the
        specific gaps identified.

Step 7: Take the STILL UNKNOWN items to the brainstorming session
        with the team. These are your INFORMED questions —
        far more valuable than "explain everything to me."
```

**Real example from a domain learning session:**

```
You need to understand: "Service A bundled with Service B" and "Service B bundled with Service A"

Phase 1 would reveal:
  BELIEVED: "Service A bundled with Service B is the same as the accelerated path"
            -> NEEDS VERIFICATION
  BELIEVED: "Service B bundled with Service A is the reverse of Service A bundled with Service B"
            -> NEEDS VERIFICATION
  UNKNOWN: "How does Service A bundled with Service B enter the workflow?"
  UNKNOWN: "Are these new dispatch module or legacy dispatch module features?"

Phase 2 would find:
  - Skills mention [Milestone] product switching mid-session [PLAN]
  - Team discussion confirmed: the bundled-selection flow currently uses the legacy system and the migration to the new system follows the same pattern [HUMAN]
  - No skill covers Service A bundled with Service B specifically [STILL UNKNOWN]
  - The roadmap mentions a data mapping step required for switching [PLAN]

Phase 3 would produce a map showing:
  - Service A bundled with Service B: Service A is the primary,
    Service B pricing also shown [HUMAN]
  - Service B bundled with Service A: Service B is the primary,
    Service A pricing also shown [HUMAN]
  - Accelerated path: add-on-only fast-track for eligible categories [SKILL]
  - These are THREE different things [INFERRED — verify with domain expert]

Your INFORMED questions for the next domain review:
  1. "Service A bundled with Service B — is this a routing decision or a pricing
      decision? Does it happen at plan selection or at pricing?"
  2. "Service B bundled with Service A in the legacy dispatch module — which
      file/service implements this? Can you show me the entry point?"
  3. "For [Milestone], are we migrating Service A bundled with Service B and
      Service B bundled with Service A to the new dispatch module, or is [Milestone]
      something different (mid-session switching)?"
```

### Playbook B: "I need to understand how X connects to Y"

Use when two concepts seem related but you can't articulate the relationship
(e.g., the accelerated path vs the bundled-selection flow, plan selection vs tier routing).

```
Step 1: Run Phase 1 for concept X
Step 2: Run Phase 1 for concept Y
Step 3: Merge the knowledge maps

Prompt for merge:
"I have two concept maps: [X] and [Y]. Build a RELATIONSHIP map:

1. Where do they OVERLAP? (shared components, shared data, shared flows)
2. Where do they DIVERGE? (different paths, different triggers, different outputs)
3. What is the DEPENDENCY? (does X depend on Y, Y on X, neither, or both?)
4. Can X exist without Y? Can Y exist without X?
5. Draw a combined ASCII map showing the relationship.
6. Tag every connection with [CODE], [SKILL], [PLAN], [HUMAN], or [?]."
```

### Playbook C: "I need to plan migration work"

Use when you need to migrate a service tier/concept from old system to new.

```
Step 1: Learn the concept (Playbook A)
        You cannot plan migration of something you don't understand.

Step 2: Load skills:
        - system-overview (always)
        - entry-routing (for entry point tracing)
        - event-audit (for event comparison)
        - The tier-specific skill (if one exists)

Step 3: Run the Anti-Desperation prompt at session start

Step 4: Map the current state:
        "Trace the COMPLETE flow for [tier] in the legacy dispatch module.
        From user entry to confirmation. Every step, every decision
        service, every event. Tag each with [CODE] from the legacy
        dispatch module."

        NOTE: For migration tracing, code-first is correct (opposite
        of Phase 2's "skills first" priority). You need the actual
        implementation flow, not a skill summary. Skills may be
        outdated or simplified.

Step 5: Map the target state:
        "What would this flow look like in the new dispatch module? Which
        steps are reused via the fallback configuration? Which need new
        pricing module overrides? Which are unknown?"

Step 6: Find the deltas:
        "What's different between current and target? What new code
        is needed? What existing code breaks? What events change?"

Step 7: Run Grill Me on the migration plan

Step 8: Use the task-decomposition skill to slice into stories
Step 9: Use the story-structuring skill to structure them
Step 10: Use the issue-creation skill to publish them
```

---

## Part 7: Knowledge Architecture

> **Honesty note:** This section is my own synthesis [INFERRED], not from
> the Anthropic paper or any specific source. It's a mental model for
> organising what you learn. Use it if it helps, skip it if it doesn't.

### Where does knowledge live?

As you work through the phases, your knowledge moves through layers:

```
Raw Sources (code, messages, meetings, skills, plans)
         |
         v  extract + tag
Tagged Facts ("[claim] [SOURCE]")
         |
         v  categorise
Vocabulary (what terms mean, which are synonyms, which are distinct)
         |
         v  cross-reference
Concept Maps (visual structures from Phase 3, with [?] markers)
```

The evidence hierarchy (Part 2) applies at every layer. If a fact at any
layer can't trace back to a tagged source, it's suspect.

### Finding what's missing

After building knowledge for a concept, check for blind spots:

- Which cells in your concept map have `[?]` tags? (unresolved unknowns)
- Which `[BELIEVED]` items were never verified?
- Which `[HUMAN]` claims conflict with `[CODE]` evidence?
- Which tier combinations haven't been explored?
- What would a new team member ask that your map can't answer?

### Persisting knowledge: the file structure

> **Origin:** This structure emerged organically during a bundled-selection
> flow learning session (Apr 2026). It wasn't planned — it evolved
> as knowledge accumulated. Codified here so you don't have to rediscover
> it. [SELF-REFLECTION]

When a concept study produces enough material, persist it in a numbered
file series under `knowledge/<concept-name>/`:

```
knowledge/bundled-selection-flow/
  00-overview.md        -- Big picture, properties table, concept map,
                           resolved/open questions, reading order
  01-access-rules.md    -- First sub-topic (entry gate)
  02-pricing.md         -- Second sub-topic (dual pricing creation)
  03-display.md         -- Third sub-topic (how pricing appears)
  ...
  07-evaluation-engine.md -- Deep dive produced by subagent investigation
  08-gap-analysis.md    -- Phase 4.5 output (gaps, risks, questions)
```

**File structure conventions:**

| Convention                           | Why                                                                                                                           |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| Numbered prefix (`00-`, `01-`, ...)  | Establishes reading order. New files get the next number.                                                                     |
| `00-overview.md` always exists       | Single entry point. Contains properties table, concept map, key files, resolved questions, open questions, and reading order. |
| One sub-topic per file               | Keeps files focused and readable. Don't merge unrelated concerns.                                                             |
| Reading order in `00-overview.md`    | Tells a new reader (or future you) where to start and what depends on what.                                                   |
| Tag findings with phase origin       | Use `[GRILL: Q5]` or `[GAP-ANALYSIS]` so you know where a finding came from.                                                  |
| Gap analysis is always the last file | It's the bridge from learning to implementation. It references all other files.                                               |

**The overview file (`00-overview.md`) should contain:**

1. One-sentence definition
2. Properties table (property / value / evidence source)
3. "What it is NOT" section
4. Concept map (ASCII, from Phase 3)
5. Key files table (file path / purpose)
6. Resolved questions (with answers and sources)
7. Open questions (with `[?]` tags)
8. Gotchas and non-obvious findings
9. Phase 4 grill results (if applicable)
10. Reading order for the numbered files

---

## Part 8: Quick Reference — Copy-Paste Cheat Sheet

> These are **short-form versions** of the prompts in Parts 3 and 5.
> Use these when you know the protocol and just need the prompt.
> If it's your first time, use the full versions with context (Parts 3-5).

### Session start (unfamiliar domain work)

```
Ground rules for this session:
- Tag every claim: [CODE], [SKILL], [PLAN], [HUMAN], [DOCS], [INFERRED], [UNKNOWN]
- Never infer — only report what you can cite with source
- A gap is better than a wrong answer
- If [INFERRED] appears twice in a row, STOP and tell me
- Check source currency before citing documentation
- After each finding: "What would falsify this?"
```

### Phase 1: Surface Ignorance

```
I need to learn: [CONCEPT]. Interview me to map my knowledge.
ONE question at a time. When I say "I don't know" — record it as [UNKNOWN].
After 8-10 questions, produce: KNOWN, BELIEVED, UNKNOWN, CONTRADICTIONS.
Do NOT fill gaps yourself.
```

### Phase 2: Grounded Research

```
Investigate these gaps. Source priority: skills > plans > code > mark STILL UNKNOWN.
NEVER use training data. Tag everything. Show evidence chains.
[paste UNKNOWN and BELIEVED lists]
```

### Phase 3: Build the Map

```
Build an ASCII concept map for [CONCEPT]. Show:
- What it IS (properties with sources)
- What it is NOT (confusions)
- What it CONNECTS to (dependencies)
- What is UNKNOWN ([?])
- How you ENTER and EXIT it
```

### Phase 4: Stress Test

```
Grill my understanding of [CONCEPT]. ONE question at a time.
Ask me to EXPLAIN (why, not what), DISTINGUISH (vs similar concepts),
PREDICT (what happens when...), and FIND EDGES (weirdest case).
Score: SOLID / FRAGILE / WRONG / GAP.
```

### Phase 4.5: Gap Analysis

```
Find gaps between "how it should work" and "how it actually works."
For each component: STATE what should happen, CHECK what does happen.
Classify: CONFIRMED SAFE / CRITICAL / HIGH / MEDIUM.
Build a fix dependency chain. List questions for the team.
Tag everything: [CODE] verified, [INFERRED] suspected, [UNKNOWN] ask someone.
```

### Phase 5: Ownership Check (Optional)

```
Test my ownership of [CONCEPT]:
1. I'll explain it to you as a new developer. Challenge me.
2. Ask: "What breaks if we remove this?"
3. Give me related concepts to distinguish.
Verdict: OWN IT / ALMOST (list gaps) / NOT YET (list misunderstandings).
```

### During implementation

```
Socratic Loop: Before each change, state what and why with source tags.
After each change: "What would falsify this?" and "Did scope change?"
Every 3 changes: checkpoint proven/assumed/unknown.
```

### Plan interrogation

```
Grill this plan. For each decision: why this, not the alternative?
Steel man the opposite. Check assumptions against actual code.
Find at least one real problem. One question at a time.
```

---

## Part 9: Retrospective and Multi-Session Continuity

### Retrospective template

> **Origin:** The framework didn't originally include self-reflection.
> After a bundled-selection flow study (4+ sessions, 8 knowledge
> files, 6/6 grill), it became clear that reflecting on _how the learning
> went_ helps the framework itself evolve. [SELF-REFLECTION]

Run this after completing a concept study (after Phase 4/4.5, or when
you're done learning and moving to implementation):

```
Retrospective for: [CONCEPT NAME]
Date: [date]
Sessions: [how many sessions this took]
Phases used: [which phases, in what order]

1. VALUE PER PHASE
   For each phase used, rate: HIGH / MEDIUM / LOW / SKIPPED
   - Phase 1 (Surface Ignorance):
   - Phase 2 (Grounded Research):
   - Phase 3 (Build the Map):
   - Phase 4 (Grill):
   - Phase 4.5 (Gap Analysis):
   - Phase 5 (Ownership):

2. HALLUCINATION INCIDENTS
   Did the LLM hallucinate despite the safeguards? Where?
   What caught it — you, a teammate, or the evidence tags?

3. SOURCE CONFLICTS
   Which [HUMAN] claims conflicted with [CODE]?
   Which [SKILL] content was outdated?
   Which [INFERRED] items were later verified or refuted?

4. WHAT WOULD YOU DO DIFFERENTLY?
   - Which phase would you spend more time on?
   - Which phase would you skip or shorten?
   - What questions should you have asked earlier?

5. FRAMEWORK IMPROVEMENTS
   Does this experience suggest changes to the framework?
   (New phases, new signals, new playbooks, etc.)
   Record them here — they feed into the next iteration.
```

**Example retrospective (bundled-selection flow study, [Month Year]):**

```
Retrospective for: Bundled-selection flow
Date: [Date]
Sessions: 4+ (spanning [Date] to [Date])
Phases used: 1 -> 2 -> 3 -> 4 -> 4.5 (skipped 5)

1. VALUE PER PHASE
   - Phase 1: MEDIUM — useful but quick, ~10 min
   - Phase 2: HIGH — skills + code resolved most unknowns
   - Phase 3: HIGH — concept map became the 00-overview.md
   - Phase 4: HIGH — 6/6 SOLID, built real confidence
   - Phase 4.5: HIGHEST — found 6 gaps, 2 critical, with
     fix dependency chain. Most directly actionable output.
   - Phase 5: SKIPPED — Phase 4 score was strong enough

2. HALLUCINATION INCIDENTS
   - None caught. Anti-desperation framing + subagent
     evidence tagging kept claims grounded. The closest
     call: initial assumption that the plan selection
     step existed was based on [HUMAN: domain expert] —
     code search disproved it.

3. SOURCE CONFLICTS
   - No [HUMAN] vs [CODE] conflicts found.
   - A teammate's confirmation matched the code model.
   - The plan selection step reference was a naming gap,
     not a factual conflict — the concept exists but the name
     doesn't map to any actual step.

4. WHAT WOULD YOU DO DIFFERENTLY?
   - Would run Phase 4.5 (gap analysis) earlier — it could
     have been Phase 3.5, right after building the map.
   - Would ask the domain expert about the plan selection
     step specifically in Phase 2 instead of discovering it
     late in Phase 4.5.

5. FRAMEWORK IMPROVEMENTS
   - Added Phase 4.5 (Socratic Gap Analysis)
   - Added source priority flip guidance to Phase 2
   - Added knowledge file structure conventions to Part 7
   - Made Phase 5 optional/conditional
   - Added this retrospective template (Part 9)
   - Added multi-session continuity protocol (Part 9)
```

### Multi-session continuity protocol

Concept studies often span multiple sessions (different days, context
window resets, etc.). Without a protocol, each session starts from
scratch and re-discovers things you already know.

**The session summary format:**

At the end of each session (or when context is getting large), produce
a summary that the next session can consume. Structure:

```
## Session Summary for [CONCEPT]

### Goal
What are you learning and why? One paragraph.

### Instructions
Session-specific rules (framework contract, evidence tagging, etc.)

### Discoveries
What was learned this session? Organised by source/phase.
Include the specific knowledge files that were created or updated.

### Accomplished
Table: task / status / notes

### Immediate Next Steps
Numbered list of what the next session should pick up.

### Relevant Files
Full paths to all knowledge files and key codebase files.
Mark files with known gaps using a warning symbol.
```

**Rules for multi-session continuity:**

| Rule                                                                                     | Why                                                                             |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Re-read knowledge files at session start, don't rely on summary alone                    | Summaries can drift. The files are the source of truth.                         |
| Re-verify `[CODE]` findings if >1 week has passed                                        | Code changes. A finding from last week may be stale.                            |
| `[HUMAN]` claims don't expire but should be re-confirmed if contradicted by new `[CODE]` | People's understanding evolves, but their statements were accurate at the time. |
| Mark session boundaries in knowledge files                                               | Use `> Added in session N (date)` so you know when a finding was added.         |
| The overview file (`00-overview.md`) is the canonical state                              | If the summary and the overview disagree, the overview wins.                    |

---

## Appendix A: How This Connects to the Anthropic Research

| Anthropic Finding                                   | Framework Response                                                                 |
| --------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Desperation vector activates on impossible tasks    | Phase 2: route to verified sources, never ask LLM to "just know"                   |
| Desperation drives reward hacking (hacky solutions) | Skill 2 (Grill Me): catch hacky plans before implementation                        |
| Invisible desperation (no markers in output)        | Structural signals table: watch for sudden confidence, missing tags                |
| Calm vector reduces bad behaviour                   | Calm framing technique: reframe every task as investigation, not performance       |
| Method actor: character framing affects emotions    | Frame LLM as investigator/librarian, not oracle/expert                             |
| Emotional representations are functional            | Take the framework seriously — these aren't metaphors, they affect code quality    |
| Pretraining shapes emotional architecture           | Can't change the model, but CAN change the prompts to activate calm over desperate |

## Appendix B: When to Use What

| Situation                                     | What to use                                                      |
| --------------------------------------------- | ---------------------------------------------------------------- |
| Completely new concept, know nothing          | Full protocol: Phase 1 -> 2 -> 3 -> 4 -> 4.5 -> (5 optional)     |
| Know something, unsure about boundaries       | Phase 1 (quick), then Phase 3 (map), then Phase 4 (grill)        |
| Understand it, need implementation risk scan  | Phase 4 (quick grill) -> Phase 4.5 (gap analysis)                |
| Need to distinguish two similar concepts      | Playbook B (relationship mapping)                                |
| Planning migration work                       | Playbook C (migration planning)                                  |
| Already understand, starting implementation   | Anti-Desperation prompt + Socratic Loop                          |
| Reviewing someone else's plan                 | Grill Me (Skill 2)                                               |
| Midway through work, suspecting hallucination | Re-run Phase 2 on specific claims. Check the evidence hierarchy. |
| Preparing questions for a team meeting        | Run Phase 1 + 2, bring STILL UNKNOWN as agenda items             |
| Finished a concept study                      | Run the Retrospective template (Part 9)                          |
| Resuming a concept study in a new session     | Load the session summary + re-read knowledge files (Part 9)      |

---

_Last updated: Apr 9, 2026_
_Based on: Anthropic "Emotion concepts and their function in a large language model" (Apr 2, 2026)_
_Reference: llm-reasoning-framework.md (original general-purpose framework)_

## Changelog

| Date        | Change                                                                                                                                                                                                                                                                                                                                                                                                                     | Trigger                                                              |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| [Date]      | Initial framework created                                                                                                                                                                                                                                                                                                                                                                                                  | Pre-migration concept learning                                       |
| [Date]      | **v2: Post bundled-selection flow retrospective.** Added Phase 4.5 (Socratic Gap Analysis). Made Phase 5 optional/conditional. Added source priority flip guidance to Phase 2. Expanded Part 7 with knowledge file structure conventions. Added Part 9 (Retrospective template + multi-session continuity protocol). Condensed Playbooks with quick-reference table. Updated decision tree, cheat sheet, and Appendix B for new phases. | Retrospective after 4+ sessions of bundled-selection flow concept study |

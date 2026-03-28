# AI Agent Patterns & Context Management (Real-World Mental Model)

---

# 🧠 Core Truth

> Agents do not actively reason over the entire codebase at once.  
> They operate on a **selected, evolving working set of context**.

This working set is built from:
- Retrieval (search, embeddings, grep)
- Tool usage (open file, run commands)
- Prior conversation turns
- Intermediate summaries
- Heuristics

Everything else in this document builds on this.

---

# Agent Types Overview

- **Single Agent** — one agent handles the task within a single reasoning loop
- **Sub-Agents** — orchestrated agents with narrower scope
- **"Multi-Agent" (often sub-agents in practice)** — parallel or iterative orchestration
- **Plan Mode** — propose execution before acting
- **Spec-Driven Workflow** — externalized planning (spec → plan → tasks)
- **Skills / Tools** — reusable capabilities and behaviors

---

# Single Agent

A single agent operates within one evolving reasoning loop and working context.

## How it actually works

The agent:
1. Searches the codebase
2. Opens relevant files
3. Builds a working set
4. Iterates:
   - read → think → act → verify

## Important clarification

> It does NOT load the full repo into context  
> It does NOT operate from a fixed small prompt

Instead:

> It builds a **dynamic working set over time**

---

## Why it works well

- Strong reasoning continuity
- Fewer information handoffs
- Better system-level coherence

---

## Where it struggles

- Large, complex systems
- Poor retrieval
- Context overload
- Weak decomposition

---

# Context Limits (Real Version)

Context issues are not just about token limits.

## What actually breaks

- Important details get buried
- Earlier facts get compressed
- Middle-of-context degradation
- Summaries lose edge cases
- Model optimizes for local correctness over global correctness

---

## Key insight

> Context problems are:
- attention problems
- retrieval problems
- summarization problems

—not just token limits

---

# Real Bottlenecks

Not just “context size.”

## The real constraint is:

- Retrieval quality
- Context selection
- Task decomposition
- Intermediate summaries
- Model reasoning ability

---

## Correct mental model

> Failure = weakest link among these, not just one factor

---

# Sub-Agents

Sub-agents introduce **task decomposition + partial isolation**

---

## How they work

1. Orchestrator splits the task
2. Each sub-agent:
   - Retrieves its own context
   - Solves a scoped subproblem
   - Produces a summarized result
3. Results are:
   - merged
   - reviewed
   - or iterated on

---

## Why they help

- Smaller context per agent
- Parallel execution
- Clearer scope boundaries

---

## The tradeoff

> Sub-agents trade:
**global understanding → local focus**

The parent agent must often:
- re-scan the system
- reconcile partial outputs
- rebuild missing context

---

## When they fail

- Cross-cutting logic
- Hidden dependencies
- Shared business rules
- Tight coupling across layers

---

## When they work

- Independent modules
- Well-defined interfaces
- Structured outputs
- Review-based workflows

---

# "Multi-Agent" Systems (Reality in Coding Tools)

Most modern coding tools do **not** use true multi-agent systems.

They use:

> **Sub-agent orchestration controlled by a single parent agent**

Two important patterns:

---

## 1. Parallel Sub-Agents (Often called "Parallel Multi-Agent")

- Parent agent spawns multiple sub-agents
- Sub-agents run independently
- Results combined later

### Pros
- Fast
- Scalable
- Reduces context pressure

### Cons
- No shared reasoning
- Weak coherence
- Integration complexity

---

## 2. Iterative Sub-Agent Loops (Critique Loops)

- Sub-agent A → generates
- Sub-agent B → critiques
- Sub-agent C → refines
- Parent may repeat the loop

---

## Why this matters

> Parallelization improves **throughput easily**  
> Iteration improves **quality (when structured correctly)**

---

## Important distinction

### True Multi-Agent (rare in coding tools)

- Independent agents
- Separate memory and context
- Persistent identities
- Message-based coordination
- Potentially distributed systems

### What tools actually do

- One orchestrator
- Short-lived sub-agents
- Scoped context per task
- Central aggregation

---

# Skills / Tools

## What they actually are

Skills can include:
- Prompt templates
- Tool definitions
- API integrations
- Scripts
- Workflow patterns

---

## Important clarification

> SKILL.md is not always fully injected into the prompt

Often:
- Registered with metadata
- Retrieved when relevant
- Expanded partially or dynamically

---

## What they do

- Reduce ambiguity
- Standardize behavior
- Improve consistency
- Reduce repeated prompting

---

## What they do NOT do

- Solve context limits
- Replace understanding
- Eliminate need for exploration

---

## Subtle but important truth

Skills reduce **execution complexity**, not **system complexity**

They help by:
- narrowing action choices
- packaging proven workflows
- avoiding re-derivation

---

# Spec-Driven Development

## Flow

1. Spec
2. Plan
3. Tasks
4. Implementation

---

## Why it works

- Externalizes reasoning
- Aligns expectations
- Creates structure

---

## Where it fails

- Spec ≠ system understanding
- Missing context → wrong implementation
- Drift between spec and reality

---

## Correct takeaway

> Specs improve consistency, not correctness

---

# Plan Mode

## How it works

1. Agent proposes plan
2. You review and correct
3. Execution follows

---

## Why it matters

Most failures happen before coding begins.

---

## Key insight

> Plan mode aligns intent early, but does not guarantee correctness

---

# 🔍 Exploration Phase (Critical)

## What it actually is

> Exploration = building a working model of the system

---

## What you're doing

- Identifying key files
- Mapping dependencies
- Finding boundaries
- Filtering irrelevant context
- Surfacing hidden assumptions

---

## Why it matters

> Agents usually fail due to:
**incorrect system understanding—not coding ability**

---

## If you skip it

- Prompt defines scope
- Agent executes correctly within that scope
- Missing context = missing behavior

Result:

> Correct code, wrong system

---

## Advanced insight

> Exploration is **strategic filtering**, not just discovery

---

# Retrieval & Tooling

## What agents rely on

- Search (grep, semantic)
- File reads
- Embeddings (sometimes)
- Prior steps
- Summaries
- Execution feedback

---

## Key reality

> The agent is only as good as what it retrieves

---

## Failure mode

Bad retrieval → wrong context → wrong output

---

## Correct insight

> Strong performance requires:
- decent retrieval
- strong reasoning

—not just one

---

# Recommended Workflow

1. **Explore first**
2. **Plan second**
3. **Implement in bounded chunks**
4. **Verify (tests, diffs, validation)**
5. **Re-explore if needed**

---

## Why this works

- Maintains context control
- Reduces surprises
- Improves system alignment

---

# Context Reality Check

Even with large context windows (200k–1M tokens):

- Attention is uneven
- Middle degrades
- Noise increases
- Summarization becomes lossy
- Models degrade before hitting max capacity

---

## Practical observation

Many models begin degrading around:

> ~50–65% effective usage of context window

---

## Thought Experiment

### Scenario A — Clean context (80K tokens)

- 300K model → excellent
- 1M model → excellent

👉 Same result

---

### Scenario B — Large system (250K tokens)

- 300K model → forced summarization → risk
- 1M model → retains context → better consistency

👉 1M wins

---

### Scenario C — Noisy context (500K mixed quality)

- 300K model → forced trimming → cleaner
- 1M model → retains noise → worse reasoning

👉 Smaller can win

---

## Key insight

> Larger context = more capacity  
> Not necessarily better clarity

---

# ⚠️ Over-Automation Risk

## Problem

Fully autonomous pipelines:

- Hide assumptions
- Lose context
- Produce plausible but incorrect systems

---

## Safe scenarios

- Independent tasks
- Low-risk code
- Strong test coverage

---

## Dangerous scenarios

- Cross-system logic
- Business rules
- Stateful systems
- Poorly understood codebases

---

# 🧠 Final Mental Model

- **Exploration** → builds system understanding
- **Retrieval/tools** → determine visibility
- **Context window** → limits active reasoning
- **Single agent** → best for coherence
- **Sub-agents** → best for decomposition
- **Iterative loops** → best for refinement
- **Skills/tools** → reduce execution variance
- **Plan mode** → aligns intent early
- **Verification** → ensures correctness

---

# 🧨 Blunt Summary

You do not need:
- more agents
- bigger pipelines
- more automation

You need:
- better exploration
- better retrieval
- better decomposition
- tighter control of context

That’s where the real gains are.

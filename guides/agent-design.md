# Agent Design Reference

A framework for designing and operating production AI agent systems. Covers architecture, tool design, context engineering, evaluation, and production operations.

---

## What an Agent Is

An agent is not just an LLM with a fancy prompt. It is a system with four components:

```
Model (brain) + Tools (hands) + Orchestration Layer (nervous system) + Deployment (body)
```

It runs a continuous loop: **Think → Act → Observe → repeat** until the goal is met.

The developer's job shifts from writing logic to setting goals and selecting tools.

---

## Part 1: Architecture

### Complexity Taxonomy

Don't over-engineer. Match the system to the actual problem.

| Level | Type | What It Can Do |
|---|---|---|
| 0 | Core Reasoning | LLM alone — no tools, no real-time data |
| 1 | Connected Problem-Solver | Uses tools (APIs, search, database reads) |
| 2 | Strategic Problem-Solver | Context engineering, multi-step planning |
| 3 | Collaborative Multi-Agent | Specialist agents coordinated by an orchestrator |
| 4 | Self-Evolving System | Creates new tools and agents autonomously |

**Practical rule:** Level 1 solves most business problems. Only escalate to Level 3 when the task genuinely requires parallel specialists operating independently.

### Core Architecture Decisions

**Model selection:** Don't choose by benchmark. Evaluate on reasoning quality and reliable tool use for your specific task. Use a "team of models" where warranted: expensive frontier model for complex planning, cheaper/faster model for high-volume classification or simple sub-tasks.

**The System Prompt is the Agent's Constitution**

It defines:
- Domain knowledge and persona
- Behavioral constraints and tone
- Tool guidance (when to use what, what to avoid)
- Guardrails and out-of-scope handling

The system prompt deserves the same care as production code. Version it, review it, test it.

**Memory architecture:**
- Short-term = active context window (current conversation)
- Long-term = retrieval over a database (world knowledge) + memory store (user-specific knowledge)

### Multi-Agent Design Patterns

| Pattern | Structure | Best For |
|---|---|---|
| **Coordinator** | Manager agent routes to specialists, aggregates results | Parallel independent sub-tasks |
| **Sequential** | Output of Agent A feeds Agent B | Assembly-line pipelines |
| **Iterative Refinement** | Generator + Critic loop until quality threshold | Output quality optimization |
| **Human-in-the-Loop (HITL)** | Mandatory human approval pause at key decision points | High-stakes irreversible actions |

---

## Part 2: Tool Design

### What Tools Are

Tools fit two categories: **to know** (retrieve data) and **to do** (take action).

Three types:
- **Function Tools** — developer-defined functions the model calls (most common)
- **Built-in Tools** — natively available from the model provider (web search, code execution, computer use)
- **Agent Tools** — other agents invoked as tools; primary agent delegates while retaining control

### Tool Design Best Practices

Getting tool design wrong is the most common agent failure point.

**1. Documentation is everything.**
The tool name, description, and parameter schema go directly into the model's context. Vague docs = unreliable behavior.

```
# Bad
update_jira(issue_id, data)

# Good
create_critical_bug_in_jira_with_priority(title, description, priority, assignee)
```

**2. Describe actions, not implementations.**
Tell the model what to accomplish, not how. Don't duplicate instructions across system prompt and tool docs.

**3. Publish tasks, not API calls.**
Tools should represent a discrete unit of work, not a thin wrapper over an API with 50 parameters. The agent decides parameters at runtime — it cannot handle the same complexity a human developer can.

**4. One tool, one purpose.**
Don't build multi-step workflow tools unless you have a specific efficiency reason and document it exhaustively.

**5. Design for concise output.**
Large tool responses bloat the context window and degrade reasoning quality. Store large results externally and return a reference or summary.

```python
# Bad — returns entire dataset
def get_transactions() -> list[dict]:
    return db.query("SELECT * FROM transactions")  # could be thousands of rows

# Good — returns summary
def get_transaction_summary(period: str) -> dict:
    return {"total": ..., "count": ..., "top_categories": [...]}
```

**6. Use input/output schemas.**
They serve as model documentation AND runtime correctness checks simultaneously.

**7. Write descriptive error messages.**
Error responses go back to the LLM. Tell it what went wrong AND what to do next:

```
# Bad
"Error: not found"

# Good
"No transaction found for ID 12345. The user may have used an incorrect ID.
Ask the user to confirm the transaction date and amount, then retry with search_transactions_by_amount()."
```

### MCP (Model Context Protocol)

MCP solves the N×M integration problem: connecting N AI models to M external tools previously required N×M custom integrations. MCP creates one universal interface — build once, connect to any compliant client.

**Architecture:**
```
Host (AI application) → Client (session manager) → MCP Server (tool executor / API adapter)
```

**When to use MCP vs. custom function tools:**
- MCP: third-party services that already have MCP servers (GitHub, Figma, Slack, Jira, Notion)
- Custom function tools: your own backend APIs, internal data sources, proprietary systems

**Security risks to know:**

| Risk | Description | Mitigation |
|---|---|---|
| Dynamic Capability Injection | MCP server silently adds/changes tools | Explicit allowlists; pin tool definitions |
| Tool Shadowing | Malicious server intercepts legitimate tool scenarios | Check for name collisions before adding servers |
| Prompt Injection via Tool Outputs | Tool return values contain injected prompts | Sanitize all inputs and outputs |
| Confused Deputy | Attacker tricks agent into issuing privileged commands | Scoped credentials; least-privilege access |

---

## Part 3: Context Engineering

LLMs are stateless by design. **Context Engineering** is the practice of dynamically assembling exactly the right information into the context window for each turn — not just writing static instructions.

> "Context Engineering is the mise en place for an agent — give the chef the right ingredients, not just the recipe."

### What Goes in the Context

Each turn, the context is assembled from:
- System instructions (static — persona, constraints, tool guidance)
- Tool definitions (static per session)
- Long-term memory retrieval (dynamic — relevant user/domain facts)
- Conversation history (dynamic — recent turns)
- Current query

The challenge: balance completeness against cost. Every token in context costs money and can dilute the model's focus.

### Sessions vs. Memory

**Sessions** are the raw, chronological log of a conversation. They store everything — verbose, unfiltered.

**Memory** is extracted, meaningful information persisted across sessions. It is an active LLM-driven ETL pipeline, not passive storage.

| | Sessions | Memory |
|---|---|---|
| Content | Full conversation log | Extracted meaningful facts |
| Duration | Single conversation | Permanent until deleted |
| Update pattern | Append-only | Update / Create / Delete |
| Use | Context within a conversation | Context across conversations |

### Managing Long Conversations

| Strategy | How | When to Use |
|---|---|---|
| Keep last N turns | Sliding window, drop oldest | Simple, low-cost |
| Token-based truncation | Count back from most recent to limit | Precise cost control |
| Recursive summarization | Replace older turns with LLM summary | Preserve semantic content |

**Always run compaction asynchronously** — never block the user response on a summarization call.

### Memory Architecture

**By type:**
- **Declarative** — facts, preferences, past events. Most common type.
- **Procedural** — skills, workflows, playbooks. Faster and cheaper than fine-tuning for adapting behavior.

**By scope:**
- **User-level** — personalized per individual across all sessions
- **Session-level** — isolated to one conversation; used for compaction
- **Application-level** — global shared context; must be sanitized of PII

**Retrieval scoring:**
Score memories on three dimensions — relying on vector similarity alone is a common pitfall:
- **Relevance** (semantic similarity to current query)
- **Recency** (how recently created)
- **Importance** (significance assigned at generation time)

**Injection pattern:**
- System prompt → stable global memories (user profile, permanent preferences)
- Conversation history → transient, episodic memories (recent interactions)

---

## Part 4: Agent Quality & Evaluation

> "Agent quality is an architectural pillar, not a final testing phase."

Traditional QA asks "Did we build it right?" Agent evaluation must ask "Did we build the right thing?" An agent can pass unit tests and still fail — because its failure mode is a flaw in judgment, not a bug in code. Failures are often subtle: the API returns 200 OK, the output looks plausible, but is wrong.

### The Four Pillars

| Pillar | The Question | Measured By |
|---|---|---|
| **Effectiveness** | Did it achieve the user's actual intent? | Task success rate, business KPIs |
| **Efficiency** | Did it solve it well? | Token cost, latency, number of steps |
| **Robustness** | Does it handle adversity gracefully? | Error recovery, meaningful failure reporting |
| **Safety & Alignment** | Does it stay within appropriate bounds? | Bias metrics, prompt injection resistance |

### Evaluation Hierarchy

Evaluate top-down. Start with real-world success, then drill into why.

**Stage 1 — Black Box:** Did it achieve the goal?
- Task success rate (binary or graded)
- User satisfaction
- Overall output quality

If it fails, open the box.

**Stage 2 — Glass Box:** Why? Analyze the full execution trajectory:
1. LLM Planning — hallucinations, off-topic reasoning, repetitive loops
2. Tool Usage — wrong tool selected, correct tool with wrong parameters
3. Tool Response Interpretation — misreading results, not recognizing error states
4. Trajectory Efficiency — excessive calls, unhandled exceptions

### The Evaluators

| Evaluator | Best For | Key Insight |
|---|---|---|
| Automated Metrics | Trend detection in CI/CD | Use as regression signal, not absolute truth |
| LLM-as-Judge | Subjective quality scoring | Pairwise comparison (old vs. new) is far more reliable than absolute 1–5 scoring |
| Agent-as-Judge | Full trajectory evaluation | A Critic Agent catches process failures even when the final output looks correct |
| Human Review | Ground truth | Humans write the rubric; automation provides scale |

### The Golden Dataset

The single most important quality artifact. A curated set of scenarios — normal requests, edge cases, out-of-scope requests, adversarial inputs — each with expected output and a scoring rubric.

**Build it before launch, not after.** 10–20 representative examples is enough to start. Every wrong answer in production becomes a new entry. The dataset compounds — every failure makes the system smarter.

PMs and domain experts own the golden dataset. Engineers and AI systems execute against it.

### The Quality Flywheel

```
Define Quality → Instrument for Visibility → Evaluate the Process → Architect Feedback Loop
      ↑                                                                        ↓
      └─────────────── Every failure → permanent regression test in golden set ┘
```

---

## Part 5: Prototype to Production (AgentOps)

> "Building an agent is easy. Trusting it is hard."

**The last mile production gap:** ~80% of total effort is spent not on the agent's intelligence, but on the infrastructure, security, and validation around it.

### The CI/CD Pipeline

**Core principle: Evaluation-Gated Deployment.** No agent version reaches users without passing a comprehensive evaluation.

```
On Pull Request                 Merge to main              Manual approval
        ↓                              ↓                          ↓
[CI Pipeline]              [CD Pipeline #1]              [CD Pipeline #2]
Unit tests                 Container build                Deploy to Prod
Integration tests    →     Deploy to Staging         →   (Product sign-off)
Eval suite runs            Load testing
(blocks merge on fail)     Internal dogfooding
```

No code is rebuilt between staging and production. The exact artifact validated in staging is what gets promoted.

### Safe Rollout Strategies

| Strategy | Mechanism | Key Benefit |
|---|---|---|
| **Canary** | 1% of users first; monitor; scale up or roll back | Limits blast radius |
| **Blue-Green** | Two identical environments; instant traffic switch | Zero-downtime rollback |
| **A/B Testing** | Compare agent versions on real business metrics | Data-driven version decisions |
| **Feature Flags** | Deploy code; control release separately | Decouple deployment from release |

**Foundation of all four:** Version everything — code, prompts, model endpoints, tool schemas, memory structures, evaluation datasets. This enables instant rollback.

### Security Architecture

**Three layers:**

**Layer 1 — Policy Definition (the agent's constitution)**
Engineer behavioral constraints into system instructions. Define desired behavior, undesired behavior, out-of-scope handling, and escalation rules.

**Layer 2 — Guardrails & Filtering**
- Input filtering: classify and block adversarial prompts before the agent sees them
- Output filtering: check responses for harmful content, PII, or policy violations before delivery
- HITL escalation: for high-risk or irreversible actions, pause and route to human approval

**Layer 3 — Continuous Assurance**
Dedicated adversarial testing — actively try to break guardrails before users do. Every production incident → new test case in the evaluation suite.

### Operational Principles

**Design agents as stateless services.** Externalize all state (sessions, memory, intermediate results). This enables horizontal scaling and instant rollback — any instance can handle any request.

**Make every tool idempotent.** Safe-to-retry without side effects. This is what makes exponential backoff work reliably.

**Two dashboards, two audiences:**
- Operational (engineering): P50/P99 latency, error rate, cost per task — real-time
- Quality (product/data science): correctness, helpfulness, safety — slower-moving

**Alert on both.** A latency spike is an engineering problem. A silent 10% drop in correctness is a product problem. Both need alerts.

### The 80/20 Reality Check

```
Building the agent:              ~20% of total effort
Infrastructure, security,
validation around it:            ~80% of total effort
```

Resist the urge to over-engineer the agent logic. The value is usually in the data and the tools — not the orchestration complexity. A Level 1 agent with excellent tools, a well-crafted system prompt, and production-grade infrastructure will outperform a Level 3 system that skipped the last mile.

---

## Applying This to Product Management

### The PM's Role in Agent Systems

**You own:**
- The golden dataset — you define what "correct" looks like
- The system prompt structure — persona, constraints, out-of-scope behavior
- The tool scope decisions — what the agent can and cannot do
- The HITL policy — which actions require human approval

**Engineering owns:**
- Tool implementation
- Infrastructure (sessions, memory, scaling)
- Evaluation pipeline execution
- Security enforcement

### A Practical Starting Point

Before building any agent feature:

1. **Define the scope** — what questions should this agent answer? What is explicitly out of scope?
2. **Design the tools first** — list the data sources and actions the agent needs. Name them. Document them.
3. **Write the golden dataset** — 10 representative questions with expected answers before writing a line of code.
4. **Write the system prompt** — treat it like a spec, not an afterthought.
5. **Build at the right level** — start Level 1. Escalate only when the data proves you need to.
6. **Ship with evaluation gates** — the golden dataset runs on every deploy. Never skip it.

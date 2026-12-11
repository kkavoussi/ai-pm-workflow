# Staged Rollout Guide

Don't implement everything at once. The right amount of infrastructure is the minimum needed for your current stage. Each stage below describes what to add, why it pays off at that stage, and what to defer.

---

## Stage 1: Solo, Early Project (Week 1–4)

You're exploring, the scope isn't fully defined yet, and you need Claude to be useful immediately without overhead.

### Must have

**Global `~/.claude/CLAUDE.md`**
Your identity, your role, your commit convention, any universal env notes (Python interpreter path, etc.). Even two paragraphs is better than nothing — it sets the context Claude operates in for every session.

**Project `CLAUDE.md`**
Start minimal: product overview, stack, one or two deployment URLs, and local dev commands. Add a rule every time Claude makes a mistake. After a few sessions you'll have something genuinely valuable.

**`/start-session` command**
Even a basic version — point it at whatever notes you have and have it summarize before asking what you're working on. The cold-start problem is real and this solves it immediately.

**Secure API key storage**
`~/.api_keys` with `chmod 600` from day one. Never put keys in shell config or commit them.

### Skip for now
- `/end-of-session` command (do it manually until you know what you need)
- Formal document structure (Tech Spec, Tracker, Reboot Context)
- Plugins and hooks
- ADRs
- MCP servers beyond basic GitHub

### What matters most at this stage
Your project `CLAUDE.md`. Every mistake Claude makes due to missing context → add a rule. After five sessions you'll have something that meaningfully reduces rework.

---

## Stage 2: Active Development (Month 1–3)

You're building steadily, the architecture is taking shape, and the cost of lost context between sessions is rising.

### Add

**`/end-of-session` command**
Automate the documentation. The three-document system (Reboot Context, Project Tracker, Tech Spec) becomes worth the setup once you're running multiple sessions per week.

**Three session memory documents**
- **Reboot Context** — the cold-start document. Dense, complete, written so Claude can restore full context from a single read.
- **Project Tracker** — session log. What was done, what commits were made, what's open.
- **Tech Spec** — the authoritative architecture document. Every endpoint, every table, every integration.

These are written and updated automatically by `/end-of-session`. Once set up, they write themselves.

**Tuned `settings.local.json`**
Build this up by approving commands as Claude asks. After a month of active development you'll have a comprehensive allow list that lets Claude operate autonomously on routine work.

**`security-guidance` hook** (optional but zero overhead)
Hooks into every file write/edit and reminds Claude to check for common security issues. Add it once, forget about it.

### CLAUDE.md should now have
- All API endpoints documented
- All database tables
- Architecture rules you've discovered through building (sign conventions, coupling constraints, non-obvious dependencies)
- SDK version pins for any library where version matters
- Known issues and technical debt
- Local dev commands with exact absolute paths

### From the ecosystem worth adding at this stage

**`retrieval-first` rule in CLAUDE.md**
Add a line instructing Claude to always re-read the Tech Spec before modifying any module it documents, rather than relying on what it remembers from earlier in the session. This prevents Claude from making changes based on stale context in long sessions.

**Checkpoint/resume pattern** (if you use `/clear`)
If you hit context limits mid-session and clear the conversation, add `/checkpoint` (save state before clearing) and `/resume` (restore after). These operate at the conversation level — complementary to, not a replacement for, the session-level start/end system.

---

## Stage 3: Pre-Revenue / First External Users (Month 3–6)

You're shipping to real users. The cost of a bad deploy is no longer just your own time.

### Add

**Staging environment**
Before external users touch your app, you need a staging Supabase project, Railway staging service (or equivalent), and Vercel preview deployments. Local dev writing to production DB is acceptable for solo early work; it's not acceptable once someone else's data is in that DB.

**ADRs (Architecture Decision Records)**
Document why you made major structural decisions. Format: context → decision → rationale → alternatives considered → consequences. Future you and future Claude need this. Use a simple numbered file naming convention: `ADR-001-auth-strategy.md`.

**GitHub MCP**
Lets Claude create issues, open PRs, and interact with GitHub Actions directly. At this stage Claude can close the loop from "here's the bug" to "here's the issue in GitHub" without you switching context.

**Review hook**
Before merging non-trivial changes, have a check pass. Even a simple type-check (`pyright`, `tsc --noEmit`) run as a pre-push hook catches a class of errors before they deploy.

### Upgrade checklist
- If using Vercel Hobby tier: upgrade to Pro before charging users (Hobby prohibits commercial use)
- Add GitHub Actions for linting and type checking — even two checks is better than none

### From the ecosystem worth adding at this stage

**Dotfiles repo pattern**
Consider moving your `~/.claude/` configuration into a private git repo. Benefits: version history on your Claude config, easy to restore on a new machine, shareable with a future collaborator without manual file copying.

```bash
# The pattern
git init ~/dotfiles
cp -r ~/.claude ~/dotfiles/claude
# Then symlink back
ln -sf ~/dotfiles/claude ~/.claude
```

**`verify-before-dismiss` rule**
Instructs Claude to run a web search before dismissing a finding or accepting a factual claim from an external source. Models have training cutoffs; Claude should verify before treating its knowledge as current.

### CLAUDE.md should now have
- Data safety rules (what Claude should never delete, never overwrite automatically)
- Auth and security patterns (where validation is centralized, what endpoints are public and why)
- Full deployment pipeline documented
- Any external compliance constraints (API provider terms, data handling rules)

---

## Stage 4: Team / Multi-Developer (Month 6+)

You have collaborators — human or AI — and need consistent rules across all of them.

### Add

**Shared project CLAUDE.md in the repository**
Move `CLAUDE.md` out of your local notes and into the project repo. Every developer and every AI instance working on the project gets the same rules. The file becomes the team's architecture contract.

**GitHub Actions CI**
At minimum: linting and type checking on every pull request. This catches breaking changes before they merge to main. Add test coverage once you have tests worth running.

**Branch strategy**
Feature branches + pull requests before merging to main. At solo scale, shipping directly to main is fine. At team scale, it's a coordination problem.

**Environment separation**
Staging Supabase project, Railway staging service, Vercel preview deployments — all pointing at each other, never at production data.

**Database migration process**
Numbered migration files, version-controlled, applied via a controlled script. Schema changes should never be run ad-hoc through a dashboard without a corresponding migration file.

### From the ecosystem worth adding at this stage

**Multi-AI code review**
Run code review across Claude + at least one other model simultaneously. Each model has different blind spots; the intersection of their findings is more reliable than any single reviewer. Requires API keys for each additional model (Google AI, OpenAI).

**Plan-driven development workflow**
Formalize the planning step before implementation: write a plan, review it (with multi-AI review if set up), then implement against it. Valuable when multiple people need to approve a direction before execution begins.

**Shared cross-agent config**
If your team uses multiple AI tools (Claude Code, Copilot, Cursor), generate configuration files for each from a single source. Consistent rules across all AI tools prevents one tool from violating conventions the others enforce.

**Skill evaluation configs**
Once your session commands and automation become load-bearing (blocking deploys, used by multiple team members), measure whether they're working correctly. Structured eval configs that check skill output accuracy give you a regression test for your AI workflow.

---

## Stage 5: AI Agent Layer

You're building AI features into the product itself — a chat interface, an autonomous workflow, a background agent.

### The complexity taxonomy

Match ambition to the right level. Most problems can be solved at Level 1.

| Level | Type | What it can do |
|---|---|---|
| 0 | Core Reasoning | LLM alone — no tools, no real-time data |
| 1 | Connected Problem-Solver | Uses tools (APIs, search, database reads) |
| 2 | Strategic Problem-Solver | Context engineering, multi-step planning |
| 3 | Collaborative Multi-Agent | Specialist agents coordinated by an orchestrator |
| 4 | Self-Evolving System | Creates new tools and agents autonomously |

**Start at Level 1.** A Level 1 agent with well-designed tools and a good system prompt will outperform a Level 3 system with generic data.

### What to add at this stage

**Tool design discipline**
See [agent-design.md](agent-design.md) for the full framework. The critical rules: one tool, one purpose; design for concise output; write error messages that tell Claude what to do next, not just what failed; document the tool exhaustively — the description goes directly into Claude's context.

**A golden dataset before launch**
10–20 representative questions with expected answers. Every wrong answer in production gets added to the golden dataset. This is the foundation of agent quality and the feedback loop that makes the system smarter over time.

**Evaluation-gated deployment**
No agent version reaches users without passing the golden dataset evaluation. Build this into CI before you have users, so it's already there when it matters.

**System prompt as architecture**
The agent's system prompt is its constitution: domain knowledge, behavioral constraints, tool guidance, out-of-scope handling, and guardrails. It deserves the same care as your production code — versioned, reviewed, and tested.

See [agent-design.md](agent-design.md) for the full framework covering context engineering, session and memory management, evaluation patterns, and AgentOps.

---

## The Principle Across All Stages

> The right amount of infrastructure is the minimum needed to unblock the next stage.

A solo developer in week two doesn't need multi-AI code review. A team shipping to paying users doesn't need a self-evolving agent system. Each item in this guide exists because it solves a real problem at scale — not before that scale exists.

The staged approach also means the system compounds: each stage's additions make the next stage easier to build on. By the time you need CI, you already have a documented architecture. By the time you need multi-developer workflows, the CLAUDE.md is already the team's shared reference.

# AI PM Workflow

A complete harness for product managers running software projects with AI as the engineering co-pilot.

Claude Code gives you a capable AI partner in your terminal. This repo gives you the structure that makes it effective and reliable: a layered context architecture, session management commands, permission controls, MCP integrations with the tools your team already uses, and a staged framework that scales from first session to production-grade agent systems.

**What this enables:**

- Engineering sessions where Claude holds full project context, follows documented architecture rules, and delivers working code — without re-explaining the project every time
- Automated session documentation — Claude writes the Tech Spec, session log, and next-session brief at the end of every session
- Direct tool integrations via MCP — GitHub, Jira, Confluence, Figma, Slack — Claude can create issues, update tickets, comment on PRs, and reference design specs without leaving the terminal
- A clear path from solo PM running a project to a team-scale development workflow
- A framework for designing and operating AI agent features in the product itself

---

## The Core Mental Model

Think of Claude as a contractor who shows up fresh every morning with no memory of yesterday. Your job is to leave them good notes.

The better your notes, the less time you spend re-explaining, and the more time Claude spends building.

This repo is the notes system.

---

## The Problem Without This System

- Every session starts with 5–10 minutes of re-explaining the project
- Claude makes architecture mistakes because critical rules aren't documented where it can read them
- Documentation falls behind because updating it manually is friction
- The more complex the project gets, the more context overhead you carry personally

**With the system in this repo:**

- `/start-session` → Claude reads three living documents and opens with full project context in under a minute
- Claude operates against documented architecture rules, not guesswork
- `/end-of-session` → Claude writes the docs — Tech Spec, session log, cold-start document — automatically at the end of every session
- Every mistake Claude makes due to missing context → becomes a rule in `CLAUDE.md` → never happens again

---

## The Context Architecture

Five layers, from most general to most specific. Each layer inherits down.

```
~/.claude/CLAUDE.md                            who you are, how you work (every project)
~/.claude/settings.local.json                 what Claude is allowed to do (permissions)
[project]/.claude/commands/start-session.md   how to begin a session
[project]/.claude/commands/end-of-session.md  how to end a session
[project]/CLAUDE.md                           architecture rules + critical facts
[project]/docs/                               living session memory (Tech Spec, Tracker, Reboot Context)
```

| Layer | File | Purpose |
|---|---|---|
| Global identity | `~/.claude/CLAUDE.md` | Your role, your projects, your commit convention, universal rules. Applies to every project. |
| Permissions | `~/.claude/settings.local.json` | Every shell command and web domain Claude is allowed to use. Built up incrementally as Claude asks. |
| Session commands | `.claude/commands/*.md` | Slash commands that automate session start and end. The cold-start problem, solved. |
| Project rules | `CLAUDE.md` | Architecture decisions, coupling constraints, version pins, known bugs. Grows with the project. |
| Session memory | `docs/` | Three living documents Claude reads at session start and rewrites at session end. |

---

## What's in This Repo

```
templates/
  global-CLAUDE.md        Starting point for ~/.claude/CLAUDE.md
  project-CLAUDE.md       Starting point for [project]/CLAUDE.md
  start-session.md        /start-session slash command
  end-of-session.md       /end-of-session slash command

guides/
  installation.md         Installing Claude Code and setting up MCP servers
  staged-rollout.md       Five-stage guide from solo build to production agent system
  agent-design.md         Framework for designing production AI agent systems
  ai-feature-design.md    Design principles for LLM-integrated features — call design, RAG architecture, decision checklist

examples/
  sample-CLAUDE.md        What a mature project CLAUDE.md looks like after real development
  sample-reboot-context.md  What the cold-start document looks like
  sample-tech-spec.md     What the architecture snapshot document looks like
```

---

## Quick Start

**1. Install Claude Code**

```bash
npm install -g @anthropic-ai/claude-code
```

See [guides/installation.md](guides/installation.md) for the full setup including API keys and MCP servers.

**2. Set up your global identity**

```bash
mkdir -p ~/.claude
cp templates/global-CLAUDE.md ~/.claude/CLAUDE.md
# Edit it — fill in your name, your projects, your rules
```

**3. Set up your first project**

```bash
# In your project root
cp templates/project-CLAUDE.md ./CLAUDE.md
mkdir -p .claude/commands
cp templates/start-session.md .claude/commands/start-session.md
cp templates/end-of-session.md .claude/commands/end-of-session.md
# Edit CLAUDE.md — fill in your project's stack, architecture rules, and dev commands
```

**4. Run your first session**

```bash
cd your-project
claude
> /start-session
```

Claude will tell you what it read and ask what you're working on.

**5. End your first session**

```bash
> /end-of-session
```

Claude will write the Tech Spec, Project Tracker, and Reboot Context. The next session's cold-start document is ready.

---

## Staged Rollout

Don't implement everything at once. The methodology scales with your project. The right amount of infrastructure is the minimum needed for your current stage.

| Stage | Context | What to add |
|---|---|---|
| 1 | Solo, early stage | Global CLAUDE.md + project CLAUDE.md + start-session + end-of-session commands |
| 2 | Active development | Three session documents + permissions tuning + MCP servers |
| 3 | Pre-revenue / first users | Staging environment + ADRs + GitHub MCP + review hooks |
| 4 | Team / multi-developer | Shared project CLAUDE.md + CI pipeline + branch strategy |
| 5 | AI agent layer | Production agent design — tools, context engineering, evaluation, AgentOps |

See [guides/staged-rollout.md](guides/staged-rollout.md) for the full breakdown of what to add at each stage and why. See [guides/ai-feature-design.md](guides/ai-feature-design.md) for the design principles that apply when building LLM-integrated features at any stage.

---

## The Session Loop

Once the system is in place, a working session looks like this:

```
1. Open terminal, navigate to project
2. Run: claude
3. Type: /start-session
4. Claude reads the docs, says "I'm up to speed — what are we working on?"
5. Tell Claude what to build
6. Review diffs, test, approve commits
7. Type: /end-of-session
8. Claude writes all docs. Everything is ready for next time.
```

A product manager can run a production software project on that loop.

---

## Real-World Application

This workflow was developed and battle-tested while building a production personal finance application — a full-stack FastAPI + Next.js + Supabase system with Plaid and SnapTrade integrations, deployed on Railway and Vercel.

The backend for that project is public: [wealth-tracker-backend-example](https://github.com/kkavoussi/wealth-tracker-backend-example)

The project CLAUDE.md for that application grew to 49+ documented sections over six months of active development — covering architecture rules, sign conventions for financial data, SDK version pins, auth flow constraints, and production bug history with root causes. That's what a mature version of the template in this repo looks like in practice.

---

## Adapting for Your Tools

The session commands and CLAUDE.md templates reference specific tools (Railway, Vercel, Supabase) because they were written for a real project. When adapting for a new project or a new company:

- Replace deployment tools in `end-of-session.md` with whatever you use (AWS, GCP, Heroku, etc.)
- Replace project management references with Jira, Linear, Notion, or whatever the team uses
- Add MCP servers for the tools your company has licensed — Confluence, Jira, Slack, Figma, GitHub all have MCP integrations
- The CLAUDE.md architecture rules section is entirely project-specific — start with the template structure and populate it as you build

**Ticket and backlog management:** If your team uses Jira or Linear, the Atlassian and Linear MCP servers let Claude create and prioritize tickets directly from your sessions. Claude can draft detailed issues from conversational notes, triage a backlog against project priorities, link commits to issues, and update ticket status as work progresses — all without leaving the terminal. See [guides/installation.md](guides/installation.md) for MCP server setup.

The methodology transfers. The specific tool names don't.

---

## A Note on the CLAUDE.md Growth Pattern

The project CLAUDE.md starts small. It grows every time:

- Claude makes a mistake due to missing context → you add a rule
- You make an architecture decision → you document it
- A production bug reveals an implicit assumption → you make it explicit

As the project progresses, it becomes the most accurate architecture document you have — because it's written to prevent real mistakes, not to satisfy a documentation checklist. The `/end-of-session` command includes a step to check whether anything from the current session should be codified as a new rule.

---

## Related Resources

- [Claude Code documentation](https://docs.anthropic.com/claude-code)
- [Model Context Protocol](https://github.com/modelcontextprotocol)
- [Anthropic API Console](https://console.anthropic.com)

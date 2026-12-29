# [Project Name] — Project Context

> This file lives at the project root and is read by Claude every session.
> Start minimal. Add a rule every time Claude makes a mistake due to missing context.
> After a few months of real development, this becomes your most accurate architecture document.

**Product:** [One sentence: what it does and who it's for]
**Phase:** [e.g., v1.2 — active development, pre-revenue]
**Company:** [Your company]

---

## Repositories

| Repo | Deploys To | Auto-Deploy Trigger |
|---|---|---|
| `[backend-repo-name]` | [e.g., Railway] | `git push origin main` |
| `[frontend-repo-name]` | [e.g., Vercel] | `git push origin main` |

**Backend URL:** `https://[your-backend-url]`
**Frontend URL:** `https://[your-frontend-url]`
**Database:** [e.g., Supabase, PlanetScale, RDS]

---

## Stack

- **Backend:** [e.g., FastAPI (Python 3.13), deployed on Railway]
- **Frontend:** [e.g., Next.js (App Router, TypeScript, Tailwind), deployed on Vercel]
- **Database:** [e.g., Supabase (PostgreSQL)]
- **Auth:** [e.g., Supabase Auth (SSR + JWT)]
- **[Integration]:** [e.g., Stripe — payments]
- **[Integration]:** [e.g., SendGrid — transactional email]

---

## Critical Architecture Rules

> This section is the most important part of this file.
> Each rule should include: what the rule is, which files it affects, and why it exists (ideally with the bug that taught you the lesson).
> Rules with no "why" tend to get ignored.

### 1. [Rule Name]
**Files:** `path/to/file.py` ↔ `path/to/other/file.py`

[Describe the rule and the constraint it enforces.]

> Bug history: [What went wrong before this rule existed, if applicable.]

### 2. [Rule Name]
**File:** `path/to/file.py`

[Describe the rule.]

> Add rules here as you discover them. A rule added after a real bug is worth ten rules written speculatively.

---

## Domain Service Facts

> Optional section. Use for any service that has non-obvious behavior worth documenting.
> Examples: a third-party API with unexpected pagination, a data model with a tricky constraint, a caching layer with side effects.

**[Service Name]** (`path/to/service/file.py`):
- [Key fact about how this service works]
- [Key fact about what it doesn't do / common misconceptions]

---

## Authentication & API Security

- [Describe your auth pattern — e.g., JWT Bearer token on all endpoints]
- [Note any public endpoints that intentionally have no auth and why]
- [Note where auth validation is centralized]

---

## Database Schema Rules

- [Describe your migration strategy — e.g., numbered SQL files, Alembic, Prisma]
- [Note any columns with non-obvious constraints]
- [Note soft-delete patterns if applicable]
- [Note any UNIQUE constraints that are load-bearing for idempotency]

---

## SDK & Dependency Pins

> Version pins belong here when upgrading would require non-trivial testing or is known to break things.

| Package | Pinned Version | Reason |
|---|---|---|
| `[package-name]` | `[version]` | [Why this version — what breaks in newer versions] |

---

## AI Feature Design Rules

> Include this section if the project has LLM-integrated features.
> These rules are applied by Claude Code when building AI features.
> See guides/ai-feature-design.md for the full framework and reasoning behind each rule.

### LLM Call Design
- One call, one job. Never combine two cognitively distinct tasks (extract and generate, classify and summarize) in a single prompt.
- Include an explicit no-fabrication constraint in any prompt whose output will be shown to users as fact.
- Set `max_tokens` deliberately — input and output share the context window. Size it based on expected output length, not arbitrarily.
- Treat prompts as production code. Version-control them. Test changes with multiple samples before deploying — single-run comparisons are noise.
- Specify the exact JSON schema in the prompt for structured outputs. Strip markdown code fences before parsing.

### Data & Retrieval Architecture
- Separate the indexing phase (building and storing the corpus) from the retrieval phase (using it). Different cadences, different triggers.
- Structure corpus content with attribution before it reaches the model. Flat text blobs cause content bleed across sources.
- Enrich queries with pre-extracted structured signals before the retrieval step — not just raw user input.
- Use LLM-as-retriever when relevance requires contextual judgment that vector similarity alone cannot provide.
- Design generation outputs to include attribution: what content was used and why. Store it alongside the rendered output.

---

## UI & Frontend Rules

- [Note any browser/bundler quirks, e.g., mixing operators that your bundler rejects]
- [Note TypeScript strictness settings]
- [Note any display name resolution patterns]

---

## Deployment & Environments

### Current State
- [Describe your environment setup — e.g., single production environment, local dev connects to production DB]
- [Note any known risks or gaps — e.g., no staging environment]

### Known Gap
> [If you have no staging environment, flag it here. Local writes to production DB is a risk worth documenting.]

---

## Local Dev Commands

```bash
# Terminal 1 — Backend
cd "/path/to/backend"
[command to start backend, e.g., venv/bin/python3 -m uvicorn app.main:app --reload]

# Terminal 2 — Frontend
cd "/path/to/frontend"
[command to start frontend, e.g., npm run dev]
```

> Note any environment-specific gotchas here (e.g., which Python interpreter to use, which .env file to source).

---

## Documentation

All project docs live at: `/path/to/docs/`

| Document | Purpose |
|---|---|
| `Tech Specs/[ProjectName]_Tech_Spec_[DATE]_EOD.md` | Latest technical specification |
| `Project Tracker/PROJECT_TRACKER_[DATE]_EOD.md` | Latest session log |
| `Project Tracker/REBOOT_CONTEXT_[DATE].md` | Latest reboot context (cold-start document) |

> These three documents are written and maintained automatically by `/end-of-session`.

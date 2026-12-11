You are closing a working session on [Project Name].

Complete all five tasks below in order. Do not skip any task. Do not ask for confirmation between tasks — execute each one and move to the next.

---

## Task 1 — Update the Tech Spec

Create a new file:
`[project-docs-path]/Tech Specs/[ProjectName]_Tech_Spec_[YY_MM_DD]_EOD.md`

Use today's date in the filename. This file replaces the previous Tech Spec as the authoritative architecture document.

It must include:
- Full stack table (all services, versions, hosting)
- Repository structure (all significant directories and what they contain)
- All API endpoints (method, path, auth requirement, description)
- All third-party integrations (service, what it's used for, SDK/version)
- All database tables (name, purpose, key columns, key constraints)
- Architecture patterns with code examples for any non-obvious patterns
- Known issues table (issue, severity, workaround, estimated fix)
- Phase/version status table

Do not summarize — this document should be comprehensive enough that a new developer (or a new Claude session) can understand the full system from it alone.

---

## Task 2 — Update the Project Tracker

Create a new file:
`[project-docs-path]/Project Tracker/PROJECT_TRACKER_[YY_MM_DD]_EOD.md`

It must include:

**Session Header**
- Date
- Session type (feature build / bug fix / refactor / infrastructure / planning)
- Goals and status (table: goal | status | notes)

**What Was Done**
Narrative of what was worked on and what was accomplished. Be specific — reference function names, file paths, endpoint names.

**Commits Made**
Table: commit hash | description | files changed

**Key Decisions**
Table: decision | rationale | alternatives considered

**Open Issues**
Table: issue | priority (P0–P3) | notes | next action

**Next Session**
Suggested starting point and priorities for the next session.

---

## Task 3 — Rewrite the Reboot Context

Create a new file:
`[project-docs-path]/Project Tracker/REBOOT_CONTEXT_[YY_MM_DD].md`

This is the most important document. It is written so that Claude can restore full project context from a cold start in a single read. It should be dense and complete, not brief.

It must include:
- What the application is (product description, differentiator, users)
- Current production state (what's live, what works, what doesn't)
- Current phase and version
- What was worked on in this session and what changed
- Next priorities (ordered list)
- Connected services and accounts (what's integrated, what's real vs. mocked)
- Open issues with priority
- Key architecture facts (the 5–10 things Claude must know to avoid making mistakes)
- Local dev commands (exact commands, absolute paths)
- Key file paths (where the important logic lives)

Write it as if the next reader has never seen this project before.

---

## Task 4 — Check CLAUDE.md for New Rules

Review what happened in this session. Ask: did we learn anything that should be codified as a permanent architecture rule?

Apply this three-part test:
1. **Real consequence** — would Claude getting this wrong cause a bug, data loss, or broken behavior?
2. **Verified in code** — is this reflected in the actual codebase, not just theory?
3. **Not already covered** — is there already a rule in CLAUDE.md that addresses this?

If a new rule passes all three tests, add it to `[project-root]/CLAUDE.md` under the Critical Architecture Rules section. Number it sequentially. Include the file path it applies to, the rule itself, and the bug history if applicable.

If nothing new qualifies, state: "No new CLAUDE.md rules warranted this session."

---

## Task 5 — Check for ADRs

Did this session involve a significant architectural decision? Examples:
- Choosing one integration over another
- Deciding how to handle a data model edge case
- Changing an authentication or authorization pattern
- Selecting a library or pinning a dependency for non-obvious reasons

If yes, create an ADR file:
`[project-docs-path]/ADRs/ADR-[NNN]-[short-title].md`

Format:
```
# ADR-[NNN]: [Title]

**Date:** [YYYY-MM-DD]
**Status:** Accepted

## Context
[What problem were we solving? What were the constraints?]

## Decision
[What did we decide to do?]

## Rationale
[Why this option over the alternatives?]

## Alternatives Considered
[What else was on the table and why it was rejected]

## Consequences
[What does this decision constrain or enable going forward?]
```

If no major architectural decision was made, state: "No ADR warranted this session."

---

After completing all five tasks, confirm:
"Session documentation complete. [ProjectName] is ready for next session."

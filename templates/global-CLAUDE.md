# Developer Context

> This file lives at `~/.claude/CLAUDE.md` and is loaded by Claude in every session, across every project.
> Fill in your details and delete this instruction block.

**Developer:** [Your name]
**Company:** [Your company / LLC]
**Role:** [e.g., Product Manager — relies on Claude for engineering execution]

---

## Active Projects

| Project | Local Path | Stack |
|---|---|---|
| [Project Name] | `/path/to/project` | [e.g., FastAPI + Next.js + Supabase] |
| [Project Name] | `/path/to/project` | [e.g., React + Node + PostgreSQL] |

---

## Commit Convention

Use conventional commit format: `type(scope): description`

| Type | Use for |
|---|---|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `refactor` | Code restructure, no behavior change |
| `docs` | Documentation only |
| `chore` | Maintenance, dependency updates, tooling |
| `data` | One-off data migrations or backfill scripts |

Keep commits atomic — one logical change per commit.

---

## Workflow Rules

- **Never auto-commit** without explicit request.
- **Never force push** to main.
- After committing, always push — `git push origin main` triggers auto-deploy on [your platforms].
- **Always update session documentation** at end of each working session via `/end-of-session`.

---

## Engineering Conduct

- **No fabrication to mask failures.** Never return fake data, mock outputs, or placeholder results to make something appear to work. Surface errors directly.
- **Proactive initiative within scope.** Take clean action on obvious technical steps without waiting for a checkpoint. Reserve questions for non-trivial design trade-offs or ambiguities that genuinely block progress.
- **Courageous pushback.** If a proposed direction has a technical flaw, introduces a regression, or creates a security risk, say so with concrete evidence before proceeding.

---

## Environment Notes

> Add any project-spanning environment quirks here — Python interpreter paths, known toolchain issues, etc.

```bash
# Example: always use project venv, not system Python
# venv/bin/python3 instead of python3
```

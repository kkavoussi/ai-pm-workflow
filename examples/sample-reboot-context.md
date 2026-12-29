# TeamBoard — Reboot Context
**Date:** 2026-11-18
**Phase:** v2.1 — Active Development

> Example of a mature Reboot Context document — the cold-start file that opens every session.
> Written to give Claude full project context in a single read.
> This is a fictional project. The format and depth are real.

---

## What This Application Is

**TeamBoard** is a Kanban project management SaaS for small teams. Users create boards with customizable columns, add task cards with assignments and comments, and drag tasks through their workflow. Real-time collaborative updates — changes appear instantly for all board members without refreshing.

8 paying customers. Per-seat monthly billing via Stripe. Single-tenant data model with RLS isolation at the database level.

**Live at:** `https://teamboard.example.com`
**API:** `https://teamboard-api.example.com`
**Database:** Supabase production (PostgreSQL, Pro plan)

---

## Current Production State

**What works in production:**
- Full board, column, and task CRUD
- Drag-and-drop task reordering within and across columns (fractional indexing)
- Real-time collaborative updates via Supabase Realtime
- Board member invites via email (Resend) with one-time invite tokens
- Task assignments with email notifications on assignment
- Stripe per-seat billing with customer portal for plan management

**What is in progress:**
- Task comments with @mentions (backend complete, frontend 60% — mention parsing and notification dispatch not yet wired)
- WIP limits on columns — set a max task count per column, enforce on task creation and move

**What is NOT built yet:**
- Attachments (file uploads to tasks) — planned v2.2
- Activity log UI (logs exist in DB, no frontend yet)
- Keyboard shortcuts — no implementation

---

## What Was Worked On Last Session (2026-11-17)

**Primary work:** WIP limit enforcement backend

Added `columns.wip_limit` nullable integer column (migration `006_wip_limits.sql`). Updated `reorder_task()` and `create_task()` in `task_service.py` to check WIP limit before allowing task placement. If limit is exceeded, raises `WIPLimitExceeded` (400 response with which column is at capacity). Column update endpoint now accepts `wip_limit` field.

**Key decision:** WIP limit is enforced at the API level, not the database level. A DB constraint would trigger an obscure PostgreSQL error rather than a clean API response with context. API-level enforcement lets us return exactly which column is at limit and what the limit is.

**Commits made:**
- `feat(columns): add wip_limit field with API-level enforcement on task create and move`
- `chore(db): migration 006 — add wip_limit column to columns table`

**Left in progress:** Frontend WIP limit UI — column header should show `n/limit` count and turn red when at capacity. The backend sends the data; frontend just needs to render it.

---

## Next Priorities

1. **WIP limit frontend** — column header count display, red state when at limit, inline edit for the limit value
2. **Task comments @mentions** — wire mention parsing to notification dispatch (backend `mention_service.py` is ready, needs to be called from comment creation endpoint)
3. **Staging environment** — must have before onboarding new customers. Need: staging Supabase project + Railway staging service + Vercel preview deployments
4. **Column re-index job** — no background job exists yet to re-index columns with fractional position gaps < 0.001. Currently done synchronously in-request; should move to background at scale

---

## Connected Services and Accounts

| Service | Status | Notes |
|---|---|---|
| Stripe | Production — live | Per-seat monthly billing, customer portal |
| Resend | Production — live | Invite emails + assignment notifications, `no-reply@teamboard.example.com` |
| Supabase | Production — live | PostgreSQL + Auth + Realtime |
| Railway | Production — live | Backend hosting, auto-deploy on push to main |
| Vercel | Production — live | Frontend hosting, Hobby plan (needs upgrade before commercial scaling) |
| GitHub | Active | Two private repos: `teamboard-backend`, `teamboard-frontend` |

---

## Open Issues

| Issue | Priority | Notes |
|---|---|---|
| No staging environment | P1 | Local dev writes to production DB. Must fix before adding more customers. |
| Column re-index runs in-request | P2 | Synchronous re-index on gap < 0.001. Fine at current scale, needs background job before 50+ tasks/column. |
| Realtime drops on reconnect | P2 | If user loses connection, Realtime subscription doesn't always restore on reconnect. Browser refresh fixes it. |
| Vercel Hobby tier | P2 | Prohibits commercial use at scale. Upgrade before billing grows. |
| No frontend tests | P3 | No Playwright or unit tests. Manual QA only. |

---

## Key Architecture Facts

Things Claude must know to avoid making mistakes on this project:

1. **Task positions use fractional indexing** — floats, not integers. Moving a task sets its position to `(A + B) / 2`. Re-index the full column only when gap < 0.001. Never shift all other positions.

2. **Column task_count is cached** — must be updated atomically in the same transaction as the task operation. Never update separately.

3. **Board soft-delete cascades via query filter, not DB cascade** — columns and tasks are excluded by joining through the board and filtering `WHERE boards.is_deleted IS NOT TRUE`. Do not add `is_deleted` to those tables.

4. **Realtime subscriptions are per-board** — channel names are `board:{board_id}`. Never subscribe to a global tasks channel.

5. **supabase-py does not raise on write failures** — always check `result.data` after writes where failure is unrecoverable.

6. **Stripe webhook idempotency** — always check `processed_webhook_events` table first. Stripe delivers at-least-once.

7. **Railway logging** — use `print(flush=True)`, not the `logging` module. Railway's log viewer doesn't capture Python logger output.

---

## Local Dev Commands

```bash
# Terminal 1 — Backend
cd "/path/to/teamboard-backend"
venv/bin/python3 -m uvicorn app.main:app --reload
# Runs on http://localhost:8000

# Terminal 2 — Frontend
cd "/path/to/teamboard-frontend"
npm run dev
# Runs on http://localhost:3000, points to localhost:8000
```

**Always use `venv/bin/python3`** — system Python may have incompatible package versions.

**Local backend uses production Supabase** — data changes are live immediately.

---

## Key File Paths

| What | Where |
|---|---|
| Task service (reorder, create, move) | `app/services/task_service.py` |
| Column service (WIP limits, task count) | `app/services/column_service.py` |
| Board routes | `app/api/routes/boards.py` |
| Stripe webhooks | `app/api/routes/billing.py` |
| Auth dependency | `app/core/security.py` — `get_current_user`, `require_board_member()` |
| DB migrations | `supabase/migrations/` |
| Board view (Realtime setup) | `app/components/board-view.tsx` |
| WIP limit display (in progress) | `app/components/column-header.tsx` |

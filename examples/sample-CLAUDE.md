# TeamBoard — Project Context

> Example of a mature project CLAUDE.md after several months of real development.
> This is a fictional project. The structure, rule format, and depth are real and drawn from production experience.
> Rules accumulate over time — this is not what a CLAUDE.md looks like on day one.

**Product:** Kanban project management SaaS for small teams. Boards, columns, and task cards with assignments, comments, and attachments. Core differentiator: real-time collaborative updates without page refreshes.
**Phase:** v2.1 — active development, 8 paying customers
**Company:** Harbor Digital LLC

---

## Repositories

| Repo | Deploys To | Auto-Deploy Trigger |
|---|---|---|
| `teamboard-backend` | Railway | `git push origin main` |
| `teamboard-frontend` | Vercel | `git push origin main` |

**Backend URL:** `https://teamboard-api.example.com`
**Frontend URL:** `https://teamboard.example.com`
**Database:** Supabase production — Pro plan

---

## Stack

- **Backend:** FastAPI (Python 3.13), deployed on Railway
- **Frontend:** Next.js 15 (App Router, TypeScript, Tailwind v4), deployed on Vercel
- **Database:** Supabase (PostgreSQL)
- **Auth:** Supabase Auth (SSR + JWT)
- **Payments:** Stripe (per-seat subscription billing)
- **Real-time:** Supabase Realtime (PostgreSQL changes → browser)
- **Email:** Resend (task assignment notifications, invites)

---

## Critical Architecture Rules

These rules exist because violating them has caused real bugs. Read before touching the affected files.

### 1. Task Position Uses Fractional Indexing — Never Integer Reorder
**File:** `app/services/task_service.py` — `reorder_task()`

Task positions within a column are stored as floats using fractional indexing. When a task moves between position A and position B, its new position is `(A + B) / 2`. This avoids updating every other task's position on every drag.

**When the gap gets too small** (position difference < 0.001), the column must be re-indexed: assign integer positions 1, 2, 3... to all tasks in order. This is the only time you update multiple task positions at once.

Do not use sequential integers for position. Moving one task would require updating every task below it.

> Bug history: Initial implementation used integer positions 1, 2, 3... Moving a task from position 10 to position 1 updated 9 rows in the database and triggered 9 Realtime broadcasts, causing visible lag for other users.

### 2. Column Task Count Is Cached — Keep It Synchronized
**File:** `app/services/column_service.py`, `app/services/task_service.py`

`columns.task_count` is a cached integer maintained alongside task creation, deletion, and cross-column moves. It is used for display and for column WIP limits (work-in-progress caps).

Every task operation that changes column membership must update `task_count` atomically in the same database transaction:
- Task created → `task_count += 1` on target column
- Task deleted → `task_count -= 1` on source column
- Task moved between columns → `task_count -= 1` on source, `+= 1` on target

**Never** update `task_count` separately after the task operation — if the task write succeeds and the count write fails, the count is permanently wrong.

> Bug history: The initial move-task implementation updated task column_id first, then updated counts in a second query. A network error between the two left counts off by one for the duration of the session.

### 3. Board Deletion Is Soft-Delete with Cascade Filter — Not DB Cascade
**File:** `app/api/routes/boards.py`, all queries involving boards, columns, tasks

When a board is deleted, `boards.is_deleted = TRUE` is set. Columns and tasks are NOT soft-deleted individually — they are excluded from all queries by joining through the board and filtering `WHERE boards.is_deleted IS NOT TRUE`.

Do not add `is_deleted` to `columns` or `tasks`. All queries for tasks and columns already join through the board; filtering at the board level is sufficient and simpler.

Soft-delete was chosen over hard-delete because boards and their task history are referenced by activity logs and cannot be cascade-deleted without destroying audit history.

### 4. Realtime Subscriptions Are Per-Board — Never Global
**File:** `app/components/board-view.tsx` — Supabase Realtime setup

Each user subscribes to a Realtime channel scoped to their current board: `board:{board_id}`. They do NOT subscribe to a global tasks channel.

A global subscription would deliver all task changes from all boards to every connected user, regardless of which board they have open. At scale this is both a performance problem and a data exposure risk (users seeing task content from boards they're not members of before RLS filtering).

Always scope channel names to the specific board ID.

### 5. supabase-py Silent Failure on Writes
**Files:** Any file using `supabase.table(...).insert()` / `.update()` / `.upsert()`

`supabase-py` does not raise on PostgREST write failures. A failed INSERT returns empty `result.data` instead of raising an exception. For writes where failure is unrecoverable (storing a Stripe customer ID, writing a board invite token), always check explicitly:

```python
result = supabase.table("boards").insert(board_data).execute()
if not result.data:
    raise RuntimeError(f"Failed to create board for workspace {workspace_id}")
```

> Bug history: Board creation succeeded in the API response but the INSERT silently failed. The user saw the board in the UI (optimistic update) but it didn't exist in the database. On refresh, it was gone with no error shown.

### 6. Stripe Webhook Idempotency — Check Event ID Before Processing
**File:** `app/api/routes/billing.py` — webhook handler

Stripe delivers webhooks at-least-once. Always check whether the event has already been processed before taking action:

```python
existing = supabase.table("processed_webhook_events")\
    .select("stripe_event_id")\
    .eq("stripe_event_id", event.id)\
    .execute()
if existing.data:
    return {"status": "already_processed"}
```

Record the event ID after successful processing, not before — if processing fails, it should be retried.

---

## Domain Service Facts

**File:** `app/services/task_service.py`

- `reorder_task()` takes `task_id`, `target_column_id`, `position_before` (nullable), `position_after` (nullable)
- If both `position_before` and `position_after` are null, the task goes to the top of the column (position = 1.0)
- If only `position_before` is provided, the task goes to the bottom (position = `position_before + 1.0`)
- Re-indexing threshold: gap < 0.001 triggers full column re-index

**File:** `app/services/workspace_service.py`

- Each workspace has one owner and N members
- Billing is per-seat across the workspace, not per-board
- Workspace deletion is blocked if the Stripe subscription is active — must cancel subscription first

---

## Authentication & API Security

- Bearer token required on all endpoints except `GET /health`
- JWT validation centralized in `get_current_user` dependency in `app/core/security.py`
- Board membership enforced via `board_members` table — users can only read/write boards where they have a membership row
- Do not add ad-hoc membership checks inside route functions — use the `require_board_member()` dependency

---

## Database Schema Rules

- Migrations: numbered SQL files in `supabase/migrations/` — applied via `scripts/apply_migrations.py`
- Never run DDL through the Supabase dashboard without a migration file
- `board_members` has UNIQUE `(board_id, user_id)` — the upsert-on-invite pattern relies on this
- `activity_logs` is append-only — never update or delete rows

---

## SDK & Dependency Pins

| Package | Pinned Version | Reason |
|---|---|---|
| `supabase` | `==2.15.0` | v2.16 changed Realtime channel API — requires client-side migration |
| `stripe` | `==11.4.0` | v12 changes webhook signature verification interface |

---

## Deployment & Environments

### Current State
- Backend: Railway (auto-deploy on push to main)
- Frontend: Vercel (auto-deploy on push to main)
- Database: Supabase production — local dev connects to production
- **Known gap:** No staging environment. Local dev writes to production DB immediately.

### Local Dev Commands

```bash
# Terminal 1 — Backend
cd "/path/to/teamboard-backend"
venv/bin/python3 -m uvicorn app.main:app --reload

# Terminal 2 — Frontend
cd "/path/to/teamboard-frontend"
npm run dev
```

> Local frontend runs on `http://localhost:3000` and points to `http://localhost:8000`.
> Local backend uses production Supabase — data changes are live immediately.

---

## Documentation

All project docs live at: `/path/to/teamboard/docs/`

| Document | Purpose |
|---|---|
| `Tech Specs/TeamBoard_Tech_Spec_[DATE]_EOD.md` | Latest technical specification |
| `Project Tracker/PROJECT_TRACKER_[DATE]_EOD.md` | Latest session log |
| `Project Tracker/REBOOT_CONTEXT_[DATE].md` | Latest reboot context (cold-start document) |

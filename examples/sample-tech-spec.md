# TeamBoard — Technical Specification
**Version:** v2.1
**Date:** 2026-11-18
**Status:** Current

> Example of a mature Tech Spec document — the authoritative architecture snapshot written by /end-of-session.
> This is a fictional project. The format, depth, and style are real.

---

## Stack

| Layer | Technology | Version | Hosting |
|---|---|---|---|
| Backend framework | FastAPI | Python 3.13 | Railway |
| Frontend | Next.js (App Router) | 15.x, TypeScript, Tailwind v4 | Vercel |
| Database | PostgreSQL via Supabase | — | Supabase Pro |
| Auth | Supabase Auth | SSR + JWT | Supabase |
| Real-time | Supabase Realtime | — | Supabase |
| Payments | Stripe | SDK 11.4.0 | — |
| Email | Resend | — | — |

---

## Repository Structure

### Backend (`teamboard-backend`)

```
app/
  api/
    routes/
      boards.py           Board CRUD, member management
      columns.py          Column CRUD, WIP limit management
      tasks.py            Task CRUD, reorder, assignment
      comments.py         Task comments, @mention parsing
      billing.py          Stripe webhook handler, subscription management
      invites.py          Board invite creation and redemption
  core/
    security.py           get_current_user, require_board_member() dependencies
    config.py             Pydantic settings — all env vars loaded here
    database.py           Supabase client initialization
  services/
    task_service.py       Fractional indexing, reorder logic, WIP limit checks
    column_service.py     task_count cache management
    mention_service.py    @mention parsing and notification dispatch
    email_service.py      Resend integration
  main.py                 FastAPI app initialization, router registration
supabase/
  migrations/             Numbered SQL migration files (001_ through 006_)
scripts/
  apply_migrations.py     Connects via psycopg2, applies pending migrations
```

### Frontend (`teamboard-frontend`)

```
app/
  (auth)/                 Login, signup, password reset pages
  dashboard/              Workspace home, board list
  board/[id]/             Board view with Realtime subscription
  settings/               Workspace settings, member management, billing
  api/                    Next.js API routes (thin proxies to backend)
components/
  board-view.tsx          Board layout, Realtime subscription setup
  column.tsx              Column with task list, WIP limit display
  column-header.tsx       Column name, task count, WIP limit indicator (in progress)
  task-card.tsx           Draggable task card with assignee avatar
  task-detail.tsx         Task modal — description, comments, assignments
  comment-list.tsx        Comment thread with @mention rendering
lib/
  api.ts                  Typed fetch wrapper for backend calls
  supabase.ts             Supabase client (SSR-safe)
  dnd.ts                  Drag-and-drop helpers (wraps dnd-kit)
```

---

## API Endpoints

### Boards

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/boards` | Bearer | List boards for current user (via board_members) |
| `POST` | `/boards` | Bearer | Create board (creator becomes owner) |
| `GET` | `/boards/{id}` | Bearer (member) | Get board with columns and tasks |
| `PATCH` | `/boards/{id}` | Bearer (admin) | Update board name, description |
| `DELETE` | `/boards/{id}` | Bearer (owner) | Soft delete board |
| `GET` | `/boards/{id}/members` | Bearer (member) | List board members |
| `DELETE` | `/boards/{id}/members/{user_id}` | Bearer (admin) | Remove member |

### Columns

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/boards/{id}/columns` | Bearer (member) | Create column |
| `PATCH` | `/columns/{id}` | Bearer (member) | Update name, position, wip_limit |
| `DELETE` | `/columns/{id}` | Bearer (admin) | Delete column (only if no tasks) |

### Tasks

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/columns/{id}/tasks` | Bearer (member) | Create task (checks WIP limit) |
| `GET` | `/tasks/{id}` | Bearer (member) | Get task with comments |
| `PATCH` | `/tasks/{id}` | Bearer (member) | Update title, description, assignee |
| `POST` | `/tasks/{id}/reorder` | Bearer (member) | Move task within or between columns |
| `DELETE` | `/tasks/{id}` | Bearer (member) | Soft delete task |

### Comments

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/tasks/{id}/comments` | Bearer (member) | List comments |
| `POST` | `/tasks/{id}/comments` | Bearer (member) | Create comment (triggers @mention notifications) |
| `DELETE` | `/comments/{id}` | Bearer (author) | Delete own comment |

### Invites

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/boards/{id}/invites` | Bearer (admin) | Create invite token + send email |
| `POST` | `/invites/{token}/accept` | Bearer | Accept invite, add user to board |

### Billing

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/billing/subscription` | Bearer (owner) | Current subscription status |
| `POST` | `/billing/portal` | Bearer (owner) | Create Stripe customer portal session |
| `POST` | `/billing/webhook` | Stripe signature | Stripe event handler |

### System

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | None | Health check |

---

## Database Schema

### `workspaces`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `name` | TEXT | NOT NULL | |
| `owner_id` | UUID | NOT NULL FK → auth.users | |
| `stripe_customer_id` | TEXT | UNIQUE | |
| `stripe_subscription_id` | TEXT | | |
| `subscription_status` | TEXT | | active / trialing / past_due / canceled |
| `seat_count` | INTEGER | NOT NULL DEFAULT 1 | |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

### `boards`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `workspace_id` | UUID | NOT NULL FK → workspaces | |
| `name` | TEXT | NOT NULL | |
| `description` | TEXT | | |
| `is_deleted` | BOOLEAN | NOT NULL DEFAULT FALSE | Soft delete |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

### `board_members`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `board_id` | UUID | PK component, FK → boards | |
| `user_id` | UUID | PK component, FK → auth.users | |
| `role` | TEXT | NOT NULL | member / admin / owner |
| `joined_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

### `columns`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `board_id` | UUID | NOT NULL FK → boards | |
| `name` | TEXT | NOT NULL | |
| `position` | FLOAT | NOT NULL | Integer position among columns |
| `task_count` | INTEGER | NOT NULL DEFAULT 0 | Cached — must stay in sync |
| `wip_limit` | INTEGER | | NULL = no limit |

### `tasks`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `column_id` | UUID | NOT NULL FK → columns | |
| `board_id` | UUID | NOT NULL FK → boards | Denormalized for query performance |
| `title` | TEXT | NOT NULL | |
| `description` | TEXT | | |
| `assignee_id` | UUID | FK → auth.users | |
| `position` | FLOAT | NOT NULL | Fractional indexing — see architecture rules |
| `is_deleted` | BOOLEAN | NOT NULL DEFAULT FALSE | Soft delete |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

### `comments`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `task_id` | UUID | NOT NULL FK → tasks | |
| `author_id` | UUID | NOT NULL FK → auth.users | |
| `body` | TEXT | NOT NULL | |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

### `activity_logs`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `board_id` | UUID | NOT NULL FK → boards | |
| `actor_id` | UUID | NOT NULL FK → auth.users | |
| `action` | TEXT | NOT NULL | e.g., `task.created`, `task.moved`, `member.invited` |
| `payload` | JSONB | | Action-specific metadata |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | Append-only — never update or delete |

### `board_invites`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `token` | TEXT | PK | Random 32-char hex token |
| `board_id` | UUID | NOT NULL FK → boards | |
| `invited_by` | UUID | NOT NULL FK → auth.users | |
| `email` | TEXT | NOT NULL | |
| `role` | TEXT | NOT NULL DEFAULT 'member' | |
| `accepted_at` | TIMESTAMPTZ | | NULL until accepted |
| `expires_at` | TIMESTAMPTZ | NOT NULL | 7 days from creation |

### `processed_webhook_events`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `stripe_event_id` | TEXT | PK | Idempotency key |
| `processed_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

---

## Key Architecture Patterns

### Fractional Indexing for Task Position

```python
def calculate_new_position(position_before: float | None, position_after: float | None) -> float:
    if position_before is None and position_after is None:
        return 1.0  # top of empty column
    if position_before is None:
        return position_after / 2  # above first task
    if position_after is None:
        return position_before + 1.0  # below last task
    return (position_before + position_after) / 2  # between two tasks

def needs_reindex(position_before: float, position_after: float) -> bool:
    return (position_after - position_before) < 0.001
```

### Column task_count Synchronization

All task operations that change column membership run in a single Supabase transaction:

```python
async def move_task(task_id: str, target_column_id: str, new_position: float):
    with supabase_transaction() as txn:
        task = txn.table("tasks").select("column_id").eq("id", task_id).execute().data[0]
        source_column_id = task["column_id"]

        txn.table("tasks").update({
            "column_id": target_column_id,
            "position": new_position
        }).eq("id", task_id).execute()

        if source_column_id != target_column_id:
            txn.table("columns").update({"task_count": "task_count - 1"}).eq("id", source_column_id).execute()
            txn.table("columns").update({"task_count": "task_count + 1"}).eq("id", target_column_id).execute()
```

### WIP Limit Enforcement

```python
def check_wip_limit(column_id: str, exclude_task_id: str | None = None):
    column = get_column(column_id)
    if column.wip_limit is None:
        return  # no limit set
    if column.task_count >= column.wip_limit:
        raise WIPLimitExceeded(
            f"Column '{column.name}' is at capacity ({column.wip_limit} tasks). "
            f"Complete or move a task before adding another."
        )
```

### Realtime Subscription Pattern (Frontend)

```typescript
// In board-view.tsx — scoped to current board only
useEffect(() => {
  const channel = supabase
    .channel(`board:${boardId}`)
    .on('postgres_changes', {
      event: '*',
      schema: 'public',
      table: 'tasks',
      filter: `board_id=eq.${boardId}`
    }, handleTaskChange)
    .on('postgres_changes', {
      event: 'UPDATE',
      schema: 'public',
      table: 'columns',
      filter: `board_id=eq.${boardId}`
    }, handleColumnChange)
    .subscribe()

  return () => { supabase.removeChannel(channel) }
}, [boardId])
```

---

## Known Issues

| Issue | Severity | Workaround | Status |
|---|---|---|---|
| Column re-index runs synchronously in-request | P2 | Fine at current task counts | Background job planned for v2.2 |
| Realtime drops on reconnect | P2 | Browser refresh restores subscription | Root cause under investigation |
| No staging environment | P1 | Local dev writes to production | Planned next sprint |
| Vercel Hobby tier | P2 | None | Upgrade before scaling |
| No frontend tests | P3 | Manual QA | Planned for Q1 2027 |

---

## Phase Status

| Phase | Status |
|---|---|
| v1.0 — Core boards, columns, tasks | Complete |
| v1.1 — Board member invites | Complete |
| v2.0 — Stripe per-seat billing | Complete |
| v2.1 — WIP limits, task comments | In Progress |
| v2.2 — File attachments, background jobs | Planned |
| v3.0 — Staging environment, CI pipeline | Planned |

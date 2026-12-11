# ExpenseFlow — Technical Specification
**Version:** v2.3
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
| Payments | Stripe | SDK 11.4.0 | — |
| Receipt AI | Anthropic Claude API | claude-sonnet-4-6 | — |
| Email | Resend | — | — |
| File storage | Supabase Storage | — | Supabase |

---

## Repository Structure

### Backend (`expenseflow-backend`)

```
app/
  api/
    routes/
      expenses.py         Expense CRUD, submission, bulk approval
      receipts.py         Receipt upload, AI parse endpoint
      approvals.py        Manager approval workflow
      billing.py          Stripe webhook handler, subscription management
      export.py           CSV export for accounting
      auth.py             Auth helpers (not JWT validation — that's in core/)
  core/
    security.py           get_current_user, require_role() dependencies
    config.py             Pydantic settings — all env vars loaded here
    database.py           Supabase client initialization
  services/
    expense_service.py    State machine, business logic
    receipt_service.py    AI parsing pipeline, cache check
    email_service.py      Resend integration
  main.py                 FastAPI app initialization, router registration
supabase/
  migrations/             Numbered SQL migration files (001_, 002_, ...)
scripts/
  apply_migrations.py     Connects via psycopg2, applies pending migrations
```

### Frontend (`expenseflow-frontend`)

```
app/
  (auth)/                 Login, signup, password reset pages
  dashboard/              Employee expense list, submission flow
  manager/                Manager approval queue, team overview
  finance/                Finance export, company-wide reports
  settings/               Company settings, user management
  api/                    Next.js API routes (thin proxies to backend)
components/
  expense-table.tsx       Reusable expense list with sorting and filters
  receipt-uploader.tsx    Drag-and-drop receipt upload with preview
  approval-modal.tsx      Single approval modal
  bulk-approval-modal.tsx Bulk approval UI (in progress)
  amount-display.tsx      Formats integer cents as currency string
lib/
  api.ts                  Typed fetch wrapper for backend calls
  supabase.ts             Supabase client (SSR-safe)
```

---

## API Endpoints

### Expenses

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/expenses` | Bearer | List expenses for current user (employees: own only; managers: team) |
| `POST` | `/expenses` | Bearer | Create draft expense |
| `GET` | `/expenses/{id}` | Bearer | Get single expense (RLS enforced) |
| `PATCH` | `/expenses/{id}` | Bearer | Update draft expense fields |
| `POST` | `/expenses/{id}/submit` | Bearer | Submit expense for approval |
| `POST` | `/expenses/bulk-approve` | Bearer (manager) | Approve multiple expenses in one transaction |
| `DELETE` | `/expenses/{id}` | Bearer | Soft delete (sets is_deleted = TRUE) |

### Receipts

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/receipts/upload` | Bearer | Upload receipt image to Supabase Storage |
| `POST` | `/receipts/{id}/parse` | Bearer | Trigger AI parsing; returns cached result if available |

### Approvals

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/approvals/pending` | Bearer (manager) | List expenses pending approval for this manager |
| `POST` | `/approvals/{expense_id}/approve` | Bearer (manager) | Approve single expense |
| `POST` | `/approvals/{expense_id}/reject` | Bearer (manager) | Reject with required note |

### Billing

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/billing/subscription` | Bearer (admin) | Current subscription status |
| `POST` | `/billing/portal` | Bearer (admin) | Create Stripe customer portal session |
| `POST` | `/billing/webhook` | Stripe signature | Stripe event handler (no Bearer — validated by signature) |

### Export

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/export/csv` | Bearer (finance) | Download expense CSV for date range |

### System

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | None | Health check |

---

## Database Schema

### `companies`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `name` | TEXT | NOT NULL | |
| `stripe_customer_id` | TEXT | UNIQUE | Set on first Stripe interaction |
| `stripe_subscription_id` | TEXT | | |
| `subscription_status` | TEXT | | active / trialing / past_due / canceled |
| `seat_count` | INTEGER | NOT NULL DEFAULT 1 | Billed per seat |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

### `users`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK, FK → auth.users | Supabase Auth UID |
| `company_id` | UUID | NOT NULL FK → companies | |
| `role` | TEXT | NOT NULL | employee / manager / finance / admin |
| `manager_id` | UUID | FK → users | NULL for top-level |
| `display_name` | TEXT | NOT NULL | |
| `email` | TEXT | NOT NULL | |

### `expenses`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `company_id` | UUID | NOT NULL FK | RLS enforced |
| `submitter_id` | UUID | NOT NULL FK → users | |
| `status` | TEXT | NOT NULL | draft / submitted / approved / rejected / paid |
| `amount_cents` | INTEGER | NOT NULL | Total in cents — sum of line items |
| `merchant_name` | TEXT | | May be null if parsing ambiguous |
| `merchant_name_ambiguous` | BOOLEAN | NOT NULL DEFAULT FALSE | |
| `expense_date` | DATE | NOT NULL | |
| `category` | TEXT | | meals / travel / software / equipment / other |
| `notes` | TEXT | | |
| `submitted_at` | TIMESTAMPTZ | | Set once on submission, never updated |
| `is_deleted` | BOOLEAN | NOT NULL DEFAULT FALSE | Soft delete |

### `expense_line_items`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `expense_id` | UUID | NOT NULL FK → expenses | |
| `description` | TEXT | NOT NULL | |
| `amount_cents` | INTEGER | NOT NULL | |
| `is_tax` | BOOLEAN | NOT NULL DEFAULT FALSE | |
| `is_tip` | BOOLEAN | NOT NULL DEFAULT FALSE | |

### `receipts`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `expense_id` | UUID | NOT NULL FK → expenses | |
| `storage_path` | TEXT | NOT NULL | Supabase Storage path |
| `parsed_at` | TIMESTAMPTZ | | NULL if not yet parsed |
| `parse_result` | JSONB | | Cached AI output |
| `merchant_name_ambiguous` | BOOLEAN | NOT NULL DEFAULT FALSE | |

### `approvals`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK | |
| `expense_id` | UUID | NOT NULL FK → expenses | |
| `approver_id` | UUID | NOT NULL FK → users | |
| `action` | TEXT | NOT NULL | approved / rejected |
| `note` | TEXT | | Required on rejection |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

### `processed_webhook_events`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `stripe_event_id` | TEXT | PK | Idempotency key |
| `processed_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

---

## Key Architecture Patterns

### Amount Handling (Integer Cents)

All monetary values are stored and transmitted as integer cents. Never floats. Display formatting happens at render time only.

```python
# Service layer — always cents
def create_expense(amount_dollars: float) -> Expense:
    amount_cents = round(amount_dollars * 100)  # convert once at intake boundary
    ...

# Display — cents to string, in component only
def format_amount(amount_cents: int) -> str:
    return f"${amount_cents / 100:.2f}"
```

### Expense State Machine

```python
VALID_TRANSITIONS = {
    "draft": ["submitted"],
    "submitted": ["approved", "rejected"],
    "approved": ["paid"],
    "rejected": [],
    "paid": [],
}

def update_expense_status(expense_id: str, new_status: str, actor_id: str):
    expense = get_expense(expense_id)
    if new_status not in VALID_TRANSITIONS[expense.status]:
        raise ValueError(f"Invalid transition: {expense.status} → {new_status}")
    # proceed with update
```

### Stripe Webhook Idempotency

```python
@router.post("/billing/webhook")
async def stripe_webhook(request: Request):
    event = stripe.Webhook.construct_event(...)

    # Idempotency check — always first
    existing = supabase.table("processed_webhook_events")\
        .select("stripe_event_id")\
        .eq("stripe_event_id", event.id)\
        .execute()
    if existing.data:
        return {"status": "already_processed"}

    # Process event
    handle_event(event)

    # Record as processed — after successful handling
    supabase.table("processed_webhook_events")\
        .insert({"stripe_event_id": event.id})\
        .execute()
```

### Receipt Parsing Pipeline

```
1. User uploads receipt image → stored in Supabase Storage
2. POST /receipts/{id}/parse called
3. Check parsed_receipts cache — if hit, return cached result
4. If miss: generate signed URL (1-hour expiry) for the stored image
5. Call Claude API with image URL + system prompt
6. Parse structured JSON response
7. Store result in parsed_receipts cache
8. Return parsed line items to frontend
```

---

## Known Issues

| Issue | Severity | Workaround | Status |
|---|---|---|---|
| Merchant name ambiguous on logo-only receipts | P2 | Manual override available | No fix scheduled |
| QuickBooks export column ordering for custom setups | P2 | Customer re-orders manually | Blocked on customer template |
| No staging environment | P1 | Local dev writes to production | Planned next sprint |
| Vercel Hobby tier | P2 | None | Upgrade before scaling |
| No frontend automated tests | P3 | Manual QA | Planned for Q1 2027 |

---

## Phase Status

| Phase | Status |
|---|---|
| v1.0 — Core expense submission and approval | Complete |
| v2.0 — Stripe billing, multi-company | Complete |
| v2.1 — AI receipt parsing | Complete |
| v2.2 — Finance export (CSV) | Complete |
| v2.3 — Bulk approval, expense policy engine | In Progress |
| v3.0 — Staging environment, CI pipeline | Planned |

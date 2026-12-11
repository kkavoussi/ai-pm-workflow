# ExpenseFlow — Project Context

> Example of a mature project CLAUDE.md after several months of real development.
> This is a fictional project. The structure, rule format, and depth are real and drawn from production experience.
> Rules accumulate over time — this is not what a CLAUDE.md looks like on day one.

**Product:** Team expense management SaaS — employees submit expenses, managers approve, finance exports to accounting. Core differentiator: receipt parsing via AI so employees never type line items manually.
**Phase:** v2.3 — active development, 12 paying customers
**Company:** Kairos Digital LLC

---

## Repositories

| Repo | Deploys To | Auto-Deploy Trigger |
|---|---|---|
| `expenseflow-backend` | Railway | `git push origin main` |
| `expenseflow-frontend` | Vercel | `git push origin main` |

**Backend URL:** `https://expenseflow-api.up.railway.app`
**Frontend URL:** `https://expenseflow.vercel.app`
**Database:** Supabase production — Pro plan

---

## Stack

- **Backend:** FastAPI (Python 3.13), deployed on Railway
- **Frontend:** Next.js 15 (App Router, TypeScript, Tailwind v4), deployed on Vercel
- **Database:** Supabase (PostgreSQL)
- **Auth:** Supabase Auth (SSR + JWT)
- **Payments:** Stripe (subscriptions + metered billing)
- **Receipt parsing:** Anthropic Claude API (claude-sonnet-4-6)
- **Email:** Resend (transactional)
- **File storage:** Supabase Storage (receipt images)

---

## Critical Architecture Rules

These rules exist because violating them has caused real bugs. Read before touching the affected files.

### 1. Stripe Webhook Idempotency — Always Check Event ID First
**File:** `app/api/routes/billing.py` — webhook handler

Every Stripe webhook handler must check whether the event ID has already been processed before taking any action. Stripe delivers webhooks at-least-once, not exactly-once.

```python
# Always do this first
existing = supabase.table("processed_webhook_events").select("id").eq("stripe_event_id", event.id).execute()
if existing.data:
    return {"status": "already_processed"}
# Then process, then record the event ID
```

> Bug history: `invoice.payment_succeeded` fired twice on a network retry. User was credited twice — required manual correction and a customer support call.

### 2. Amount Storage — Always Integer Cents, Never Float Dollars
**Files:** `app/services/expense_service.py`, `app/api/routes/expenses.py`, any DB migration

All monetary amounts are stored as integer cents in the database. Never store floats. Never store dollar amounts.

- `$12.50` → stored as `1250`
- `display_amount = amount_cents / 100` for display only — computed at render time, never stored
- Stripe uses the same convention — `amount` in Stripe API calls is already cents

> Bug history: Stored `12.5` as a float. PostgreSQL NUMERIC columns accepted it, but downstream export to QuickBooks expected integers and silently truncated to `12`.

### 3. Expense Status State Machine — Only Forward Transitions Are Valid
**File:** `app/services/expense_service.py` — `update_expense_status()`

Valid transitions:
```
draft → submitted → approved → paid
draft → submitted → rejected
approved → paid (only by Finance role)
```

**Never allow backward transitions** (e.g., `approved → submitted`, `paid → approved`). The status field is an audit trail — going backward corrupts the approval history.

The `update_expense_status()` function validates the transition before writing. Do not bypass it with a direct DB update.

> Bug history: A manager's "undo approval" UI button called a direct PATCH to the expense row. It set status back to `submitted` on a row that had already been exported to accounting.

### 4. RLS Policies Are the Security Layer — Never Bypass Them
**Files:** `supabase/migrations/*.sql`, any file using `supabase.table(...)`

All data access goes through the Supabase client with the user's JWT. Row-Level Security policies enforce:
- Employees see only their own expenses
- Managers see expenses for their direct reports only
- Finance sees all expenses for their company
- No cross-company data leakage

**Never use the service role key for user-facing reads.** The service role bypasses RLS. It is only for admin operations (webhooks, background jobs) where the user JWT is not available.

Using service role for a user-facing query returns all rows from all companies with no filtering.

### 5. Receipt Parsing — Extract Line Items, Not Totals
**File:** `app/api/routes/receipts.py` — `parse-receipt` endpoint (Claude API)

The AI parser extracts individual line items from receipts. Three rules for the system prompt / parsing logic:

1. **Line items only** — never use the printed total as a shortcut. The total may include items we need to split across expense categories.
2. **Tax and tip separate** — extract as separate fields (`tax_amount_cents`, `tip_amount_cents`), not merged into line item amounts.
3. **Ambiguous merchant names** — if the merchant name is ambiguous (e.g., "AMZN" could be Amazon.com or Amazon Fresh), include the raw name and flag `merchant_name_ambiguous: true`. Do not guess.

### 6. Soft Delete via `is_deleted` — Never Hard Delete
**Files:** Any route that deletes expenses, reports, or approvals

All deletions are soft — set `is_deleted = TRUE`, never `DELETE FROM`. All queries filter `WHERE is_deleted IS NOT TRUE`. Hard deletion would break:
- Audit trails for compliance
- Accounting export history
- Manager approval records referenced by other tables

### 7. supabase-py Silent Failure on Writes
**Files:** Any file using `supabase.table(...).insert()` / `.update()` / `.upsert()`

`supabase-py` does not raise on PostgREST write failures. A failed INSERT returns empty `result.data` instead of an exception. For writes where data loss is unrecoverable (e.g., storing a Stripe customer ID that can only be fetched once), always check `result.data` and raise explicitly:

```python
result = supabase.table("companies").update({"stripe_customer_id": customer_id}).eq("id", company_id).execute()
if not result.data:
    raise RuntimeError(f"Failed to store Stripe customer ID for company {company_id}")
```

> Bug history: Stripe customer creation succeeded but the INSERT into `companies` failed silently. On retry, Stripe returned "customer already exists" with a different ID. Company ended up with two Stripe customer records.

---

## Receipt Parsing Service Facts

**File:** `app/services/receipt_service.py`

- Claude API call uses `claude-sonnet-4-6` with structured output (JSON mode)
- Receipts are stored in Supabase Storage at `receipts/{company_id}/{expense_id}/{filename}`
- The public URL is signed with a 1-hour expiry before being passed to the Claude API
- Parsing results are cached in `parsed_receipts` table — if a receipt has already been parsed, return the cached result instead of re-calling Claude

---

## Authentication & API Security

- Bearer token required on all endpoints except `GET /health` and `POST /auth/webhook` (Supabase Auth webhook)
- JWT validation centralized in `get_current_user` dependency in `app/core/security.py`
- Role enforcement (`employee`, `manager`, `finance`, `admin`) is checked per-endpoint via `require_role()` dependency
- Do not add ad-hoc role checks inside route functions — use the dependency

---

## Database Schema Rules

- Migrations: numbered SQL files in `supabase/migrations/` — applied via `scripts/apply_migrations.py`
- Never run DDL through the Supabase dashboard without a corresponding migration file
- `companies.stripe_customer_id` is UNIQUE — only one Stripe customer per company
- `expenses.submitted_at` is set once on first submission and never updated — it is the audit timestamp
- `approvals` table: each row is an approval event (approved or rejected), not a current state. Current state is derived from `expenses.status`

---

## SDK & Dependency Pins

| Package | Pinned Version | Reason |
|---|---|---|
| `stripe` | `==11.4.0` | v12 changes webhook signature verification interface — requires migration |
| `anthropic` | `==0.49.0` | Pinned after structured output format stabilized |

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
cd "/path/to/expenseflow-backend"
venv/bin/python3 -m uvicorn app.main:app --reload

# Terminal 2 — Frontend
cd "/path/to/expenseflow-frontend"
npm run dev
```

> Always use `venv/bin/python3` — system Python may have incompatible package versions.
> Local frontend points to `http://localhost:8000`. Local backend uses production Supabase — data changes are live immediately.

---

## Documentation

All project docs live at: `/path/to/expenseflow/docs/`

| Document | Purpose |
|---|---|
| `Tech Specs/ExpenseFlow_Tech_Spec_[DATE]_EOD.md` | Latest technical specification |
| `Project Tracker/PROJECT_TRACKER_[DATE]_EOD.md` | Latest session log |
| `Project Tracker/REBOOT_CONTEXT_[DATE].md` | Latest reboot context (cold-start document) |

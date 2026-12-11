# ExpenseFlow — Reboot Context
**Date:** 2026-11-18
**Phase:** v2.3 — Active Development

> Example of a mature Reboot Context document — the cold-start file that opens every session.
> Written to give Claude full project context in a single read.
> This is a fictional project. The format and depth are real.

---

## What This Application Is

**ExpenseFlow** is a team expense management SaaS. Employees photograph receipts, the AI extracts line items automatically, managers approve, and finance exports to accounting. The core differentiator is AI-powered receipt parsing — employees never type line items manually.

12 paying customers. Monthly billing via Stripe. Single-tenant data model with RLS isolation at the database level.

**Live at:** `https://expenseflow.vercel.app`
**API:** `https://expenseflow-api.up.railway.app`
**Database:** Supabase production (PostgreSQL, Pro plan)

---

## Current Production State

**What works in production:**
- Full expense submission flow (create → attach receipt → AI parse → submit)
- Manager approval workflow with email notifications via Resend
- Finance export to CSV (QuickBooks-compatible format)
- Stripe subscription billing (monthly, per-seat pricing)
- Supabase Auth (email/password + Google OAuth)

**What is in progress:**
- Bulk approval UI for managers (backend done, frontend 70% complete)
- Expense policy engine — rules that auto-flag expenses over threshold or in blocked categories (design phase)

**Known production issues:**
- Receipt parsing occasionally misidentifies merchant name when receipt logo is printed-only and no text is present. Flagged with `merchant_name_ambiguous: true`. Users can override manually. P2.
- CSV export column ordering doesn't match the QuickBooks import template for one customer's custom QuickBooks setup. Workaround: they re-order columns manually. P2 — awaiting their QuickBooks template file.

---

## What Was Worked On Last Session (2026-11-17)

**Primary work:** Bulk approval backend

Implemented `POST /expenses/bulk-approve` endpoint. Takes an array of expense IDs and an approver note. Validates that all expenses belong to the requesting manager's direct reports. Runs state machine transition validation for each expense. Uses a database transaction so the entire batch succeeds or fails together.

**Key architectural decision made:** Bulk approval runs in a single DB transaction, not sequentially. If any expense fails validation (wrong status, wrong manager), the whole batch rolls back with an error listing which expense IDs failed and why. This was chosen over partial success to prevent split states that are hard to reason about in the audit trail.

**Commits made:**
- `feat(expenses): add bulk-approve endpoint with transaction-scoped state machine validation`
- `test(expenses): add integration tests for bulk-approve — success, partial failure, unauthorized`

**Left in progress:** Frontend bulk approval UI — checkbox selection on the manager approval table, confirmation modal, error display for partial failures.

---

## Next Priorities

1. **Complete bulk approval frontend** — checkbox UX, confirmation modal, error state display for rejected items in the batch
2. **Expense policy engine design** — write the data model and rule evaluation spec before any implementation
3. **Staging environment** — this is the most important infrastructure gap. 12 customers mean local dev writing to production is a real risk. Need: staging Supabase project + Railway staging service + Vercel preview URLs.
4. **QuickBooks export fix** — blocked on receiving the customer's template file
5. **P2 bugs** — after staging is set up, address the merchant name issue properly with a test environment

---

## Connected Services and Accounts

| Service | Status | Notes |
|---|---|---|
| Stripe | Production — live | Monthly subscriptions, per-seat billing |
| Anthropic API | Production — live | Receipt parsing, `claude-sonnet-4-6` |
| Resend | Production — live | Approval notification emails, `no-reply@expenseflow.app` |
| Supabase | Production — live | PostgreSQL + Auth + Storage |
| Railway | Production — live | Backend hosting, auto-deploy on push |
| Vercel | Production — live | Frontend hosting, Hobby plan (needs upgrade before commercial scaling) |
| GitHub | Active | Two private repos: `expenseflow-backend`, `expenseflow-frontend` |

---

## Open Issues

| Issue | Priority | Notes |
|---|---|---|
| No staging environment | P1 | Local dev writes to production DB. Must fix before adding more customers. |
| Merchant name ambiguity in parsing | P2 | Occurs on logo-only receipts. Manual override works. |
| QuickBooks export column order | P2 | Customer-specific. Blocked on their template. |
| Vercel Hobby tier | P2 | Prohibits commercial use. Upgrade before billing crosses $X threshold. |
| No automated tests on frontend | P3 | No Playwright or unit tests. Manual QA only. |

---

## Key Architecture Facts

Things Claude must know to avoid making mistakes on this project:

1. **All amounts are stored as integer cents** — `$12.50` = `1250` in the DB. Display only divides by 100. Never store floats.

2. **Stripe webhooks require idempotency check** — always check `processed_webhook_events` table before processing. Stripe delivers at-least-once.

3. **Expense status is a state machine** — only forward transitions are valid. Use `update_expense_status()` — never direct DB updates to the status field.

4. **supabase-py does not raise on write failures** — always check `result.data` after inserts and updates where data loss is unrecoverable.

5. **Service role key bypasses RLS** — only use it for webhooks and background jobs. User-facing reads always use the user JWT.

6. **Soft delete only** — `is_deleted = TRUE`, never `DELETE FROM`. All queries filter `WHERE is_deleted IS NOT TRUE`.

7. **Receipt parsing uses Claude API** — structured output (JSON mode), results cached in `parsed_receipts` table. Check cache before calling API.

8. **Railway logging** — use `print(flush=True)`, not the `logging` module. Railway's log viewer doesn't capture Python logger output.

---

## Local Dev Commands

```bash
# Terminal 1 — Backend
cd "/path/to/expenseflow-backend"
venv/bin/python3 -m uvicorn app.main:app --reload
# Runs on http://localhost:8000

# Terminal 2 — Frontend
cd "/path/to/expenseflow-frontend"
npm run dev
# Runs on http://localhost:3000, points to localhost:8000
```

**Always use `venv/bin/python3`** — system Python may have incompatible package versions.

**Local backend uses production Supabase** — data changes made locally are live immediately. Be careful with any write operations.

---

## Key File Paths

| What | Where |
|---|---|
| Expense routes | `app/api/routes/expenses.py` |
| Receipt parsing | `app/api/routes/receipts.py`, `app/services/receipt_service.py` |
| State machine | `app/services/expense_service.py` — `update_expense_status()` |
| Stripe webhooks | `app/api/routes/billing.py` |
| Auth dependency | `app/core/security.py` — `get_current_user`, `require_role()` |
| DB migrations | `supabase/migrations/` |
| Frontend expense table | `app/components/expense-table.tsx` |
| Frontend approval UI (in progress) | `app/components/bulk-approval-modal.tsx` |

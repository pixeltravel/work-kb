---
tags: [central-pay, scs-2365, investigation]
ticket: SCS-2365
repos: [myportals, hm-portal]
status: awaiting-product-clarification
created: 2026-09-04
---

# SCS-2365 — Central Pay Transaction Crosswalk: Product clarification questions

Investigation notes before making any code changes. No code changes made yet — waiting on Product to confirm intended outcome (especially A1–A3) before producing a file-by-file implementation plan with validation steps for approval.

## Code touchpoints

- `myportals/DB/StoredProcs/` — `audit_central_pay_plans.sql`, `update_central_pay_transactions.sql`, `get_central_pay_transactions.sql`, `add_central_pay_plans.sql`, `get_central_pay_transaction_detail.sql`
- `myportals/Web/.../financial-performance/central-pay/` — `transactions.tsx`, `transactions-new.tsx`, `transactions-legacy.tsx`
- `hm-portal/web/.../program-admin/central-pay/` — Admin Portal v2 UI: `page.tsx`, `[planId]/page.tsx`, `useCentralPayApi.ts`, `api.ts`, `types.ts`
- Key objects referenced: `RemittanceStatementMapper.TryRoute/Route`, `dbo.TransactionCrosswalk` (statement routing, no `is_active` column), `dbo.central_pay_transaction_crosswalk` (admin table — decoupled from statement routing)

## A. Core premise / which system to change

1. The missing transactions appear on the Remit Statement "Account Adjustments" tab, which is built from `dbo.TransactionCrosswalk` and routed only by `TransactionName` (`RemittanceStatementMapper.TryRoute/Route`). This table has no `is_active` column. Is the actual root cause a missing/blank `TransactionName` row in `dbo.TransactionCrosswalk` for that PlanID — rather than the `is_active` flag in the admin table?
2. Reactivating a PlanID in the admin `central_pay_transaction_crosswalk` will not change the Remit Statement (the two tables are decoupled). Is the desired outcome (a) the admin checkbox works, (b) the transaction shows on the statement, or (c) both?
3. Should `is_active` become a real gate on the Remit Statement/report (i.e., inactive plans are actually excluded and reactivation makes them reappear)? Today `is_active` filters nothing anywhere — it's display-only plus the batch audit email.

## B. Current-state assumptions in the ticket

4. The ticket Background says the Active checkbox "remains available … to update." In code the `#PlanStatus` checkbox is `disabled` and save sends only `TransactionName`. Confirm this is net-new editable behavior, not a regression to restore?
5. Deactivation today happens only via the ADF batch job (`audit_central_pay_plans`), not a UI action. Should UI-driven Active→Inactive also be supported, or is reactivation (Inactive→Active) the only new UI capability?
6. If a PlanID is reactivated in the UI but the next ADF batch run finds it absent from the source feed, the batch will set it back to Inactive. Is that re-deactivation acceptable, or must manual reactivation override the batch?

## C. Authorization / security

7. The update endpoint currently enforces no write-role check (only session + API key); the UI allows read-only corp admins (`IsCorpAdminRo`) to load the page. Which exact role/permission is the "Central Pay Transaction Crosswalk maintenance permission" that should gate a status change server-side?
8. Should read-only corp admins be blocked from changing status (and from the existing transaction-name save) at the API level?

## D. Auditability

9. The ticket lists audit fields "(existing behavior)," but there is no previous-status/new-status history — only `updated_on` / `updated_by` on the row. Is a new audit/history record (PlanID, old status, new status, actor, timestamp) required, and where should it live?

## E. Scope / data

10. The example (NCPDP 5129994, HMA Membership Fee & Common Ownership Collection, 7/24/2026) — should this be validated against real data in a specific environment to confirm which table/row is actually missing before building anything?
11. "COMMON01 already exists with Common Ownership Collection mapping" — should this be confirmed in `dbo.TransactionCrosswalk` (statement routing) specifically, since that's what drives the Account Adjustments tab?
12. Business decision noted in the ticket: do historical transactions need reprocessing/backfill after a fix, or is it forward-only?

## F. Delivery details (once scope is set)

13. Which release version folder under `DB/Scripts/<version>/` should schema/proc changes target?
14. Adding `IsActive` to the `CentralPayTransaction` request model + `update_central_pay_transactions` proc is additive/backward-compatible — is a coordinated Web/WebApi/DB deploy acceptable, or must each layer ship independently?

## Status

Not started. No code changes made. Waiting on Product to confirm intended outcome, especially A1–A3, before producing a file-by-file plan with validation steps for approval.

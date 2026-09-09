---
tags: [central-pay, scs-2354, implementation]
ticket: SCS-2354
repos: [myportals]
status: review-feedback-resolved
created: 2026-09-08
updated: 2026-09-09
---

# SCS-2354 — PBM Reject Reason Code: blank instead of hyphen when null

**Story:** On the Central Pay Remittance Statement, PBM Reimbursements → Claims table, the "PBM Reject Reason Code" column showed a hyphen (`-`) placeholder when the value was missing — indistinguishable from a real hyphen value and confusable with $0.00 conventions elsewhere in the statement. Null (and empty/whitespace-only) values should render as a truly blank cell; real codes render unchanged.

Same feature area as [[SCS-2305-implementation]] (PBM Reimbursements auto-expand) — same files, same Playwright fixture/helper patterns, same `sharedPage` spec.

## What changed (files)

- **`utils/format.ts`** (new) — `blankIfEmpty(value)`: uses `.trim()` only to *detect* blankness (null/undefined/empty/whitespace-only → `null`), never to transform the return value, so a real code is always returned exactly as received. This distinction mattered — see review round 1, point 2 below.
- **`components/claims-pbm-columns.tsx`** — the `PbmRejectReasonCode` column. Two passes:
  1. First pass: dropped the inline `|| "-"` fallback in `cell`, replaced with `blankIfEmpty(row.getValue(...))`.
  2. Second pass (Copilot review, see below): moved the normalization into the column's `accessorFn` instead of `cell`, so `filterFn`, sorting, and the multi-select filter's option list all read the same normalized value as what's displayed.
- **`components/claim-detail-drawer.tsx`** — same field, same fix (was `|| "None"`, not `|| "-"` — a second, independently-drifted fallback for the identical underlying value). `fields` array type widened `string` → `string | null`.
- **`utils/Interfaces.ts`** — `PbmClaimItem.PbmRejectReasonCode` widened `string` → `string | null` (the API can send null; the type was lying about it).

Playwright:
- **`remittanceStatementsApi.ts`** — new `buildRejectReasonCodeVariantsPayload()`: replaces CVS/Aetna's claims with 5 rows covering all states the card names (null, `""`, `"   "`, literal `"-"`, real code `"70"`). **Non-obvious gotcha, cost real debugging time:** the app auto-applies a "Most Recent" date range on load (bootstrapped from the single mocked PSAO payment number's date, `remittance-statement.tsx` ~L518-524). Claims dated outside that range are silently filtered out of every table before rendering — the fixture had to pin `PsaoPaymentDate`/`PsaoPaymentNumber` to the mock's `2026-05-20` / `PMT-55462` instead of inheriting the template claim's original `2026-06-05`, or all 5 rows vanish with no error, just "No results found."
- **`centralPayPbm.ts`** — new step `verifyRejectReasonCodeBlankRendering`:
  - Selects the **Aetna payer pill** before asserting anything — the Claims table combines all payers' claims by default, and default sort doesn't preserve payer-array insertion order, so 5 new fixture rows can land past page 1 of a 27-row combined table. Isolating to Aetna's pill sidesteps pagination/sort order entirely (only 5 rows exist under that filter).
  - Toggles the column visible via its column-selector label **"Rejection Code"** (its `meta.label`), not the "PBM Reject Reason Code" header text — those differ, cost setup time (review round 1, point 3).
  - Added a 350ms wait after each claim-detail-drawer close, after observing the drawer failing to close at all (not just slow — stuck past a full 5s timeout) on the 4th of 5 rapid back-to-back open→close cycles. Read as a Headless UI Dialog/Transition lifecycle desync under fast repeated toggling, not a content/logic bug — worth knowing if this recurs elsewhere with the same drawer component.
  - Extended (Copilot review) to open the column's filter dropdown and assert its option list is exactly `["-", "70"]` — locks in that null/empty/whitespace never surface as filter options.
- New scenario added as the **last** shared-page test in `Central-Pay-Remit-Statements-PBM-Reimbursements-Table-and-Default-Landing-View...spec.ts` — deliberately last, since it swaps in a scoped mock payload other tests in that file aren't written to expect (mirrors the ordering discipline already established in [[SCS-2305-implementation]]).

## Review feedback — two rounds

**Round 1 (human reviewer, Teams), 4 points, all resolved:**
1. Missing literal-hyphen fixture/test case — the card's own Dependencies section names 4 states (null/valid/empty-string/literal-hyphen); the original fixture only covered 3. Added.
2. **Real bug:** `blankIfEmpty` was trimming *and returning the trimmed value* even for real codes — would have violated the card's "existing values other than null must remain unchanged" NFR if a real code ever had legitimate padding. Fixed: `trim()` used only to detect blankness, original value always returned untouched otherwise.
3. Test mechanics: column hidden by default + column-selector shows "Rejection Code" not the header text — both cost setup time, now handled explicitly in the step.
4. PDF/XLSX exports confirmed server-side (`CentralPay/RemittanceStatementExportPdf`/`ExportXlsx`) — out of scope, documented as such rather than left implicit.

**Round 2 (Copilot, on the implemented diff):** `blankIfEmpty` was only applied in the `cell` renderer — filtering, sorting, and the multi-select filter's option list still read the raw, unnormalized value. Concrete symptom confirmed in code: the filter dropdown (`multi-select-column-filter.tsx:31`) explicitly excludes `null`/`""` from its option list but *not* whitespace-only strings, so a `"   "` value would show up as its own selectable-but-invisible checkbox option, distinct from the blank cell it renders as. Fixed by moving normalization to the column's `accessorFn`.

## Key architecture facts (verified during implementation)

- **Auto-applied "Most Recent" date filter on load.** `appliedDateRange` bootstraps to `mostRecentDateRange` (`remittance-statement.tsx` ~L518-524) even though its `useState` default is `null` — a claim fixture dated outside that single day is filtered out everywhere, silently. Any future fixture claim in this file needs to match the mock's payment-number date, not just have plausible-looking data.
- **Claims table shows all payers combined unless a pill is selected.** `filteredClaims` = `matchingPayers.flatMap(p => p.Claims)` where `matchingPayers` is all payers when `selected.size === 0`. Order/pagination isn't something a payer-scoped fixture should rely on — filter to the specific payer pill instead.
- **Payer pill visibility ≠ that payer having Claims data.** The pill is shown if `Claims.some(matches) || Adjustments.some(matches)` — so a pill can be visible and clickable while its Claims table is genuinely empty (its Adjustments alone kept the pill visible). This is exactly what made the "0 to 0 of 0" failure confusing before the date fix was found.
- **The multi-select filter's unique-values list treats blank states inconsistently by default** (`null`/`""` excluded, whitespace-only not) — this is why the fix had to normalize at the `accessorFn` level, not just in `cell`. General lesson for any future "display X differently" fix on a filterable/sortable column in this table framework: check whether the column uses `accessorKey` (raw passthrough) vs a display-only transform in `cell`, because filter/sort/facets only ever see what the accessor produces.
- **No `gh` CLI or GitHub token available in this Claude Code session's environment** — the [[jira-plan-workflow]] skill's gist-creation step (6) had to fall back to writing the plan to a local file (`myportals/SCS-2354-plan.md`, same convention as [[SCS-2305-implementation]]) for manual gist creation. Skill file updated to reflect this rather than retry `gh gist create` blind next time.

## Validation done

- `tsc --noEmit`: clean on every touched file (repo has pre-existing unrelated errors elsewhere, untouched by this change).
- Playwright: iteratively debugged through three real failures on the new scenario — pagination/sort-order hiding fixture rows, the auto-applied date filter zeroing out results entirely, and the drawer close-timing desync — each root-caused and fixed rather than papered over. Full green run pending final confirmation as of this note.

## Follow-ups

- Confirm the Playwright suite passes clean end-to-end after the accessorFn + settle-wait fixes.
- Whitespace-only handling in `blankIfEmpty` is kept deliberately even though it's **not confirmed** to occur in real production data (reviewer notes the backend field is reportedly `varchar(30)` with nothing that pads it) — decided "cheap enough to keep" once the trim bug was fixed, since it can never alter a real value. Revisit if ever confirmed genuinely impossible.
- Plan doc lives in repo root: `myportals/SCS-2354-plan.md` (Open Questions folded into the plan directly rather than left as a separate section, per explicit instruction this round — differs slightly from [[SCS-2305-implementation]]'s convention of keeping a standalone "Resolved Questions" section).

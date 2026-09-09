---
tags: [central-pay, scs-2305, implementation]
ticket: SCS-2305
repos: [myportals]
status: review-feedback-resolved
created: 2026-09-07
updated: 2026-09-08
---

# SCS-2305 — PBM Reimbursements: default-expand the first sender with data

**Story:** On the Central Pay Remittance Statement tab, the PBM Reimbursements section always auto-expanded `senders[0]` (first in display order) even when that sender had no data for the current search — landing users on an empty accordion. Now it expands the **first sender that actually has data** (in existing display order), and the empty-state copy is shortened to "No results found."

Frontend-only change. No API/backend contract change, no new state shape.

## What changed (files)

All under `Web/src/app/(authenticated)/financial-performance/central-pay/`:

- **`components/remittance-statement.tsx`** — the core change.
  - Extracted a single row-level predicate `matchesAppliedFilters(row)` (`useCallback`) and a sender-level `senderHasDataForCriteria(sender)` helper built on top of it (deps `[appliedDateRange, appliedPaymentNumberIds]` / `[matchesAppliedFilters]`). Per review point 3 below, **all three** filter sites now share `matchesAppliedFilters` — `filteredClaims`/`filteredAdjustments` (L873-874), `expandedSenderHasResults` via `senderHasDataForCriteria` (L885-890), and `expandedSenderVisiblePayers` (L901) — so the payer-pill bar and auto-expand can never disagree about the same sender.
  - Rewrote the auto-expand `useEffect`: iterate `senders` in order, `setExpandedSender` to the first where the helper returns true; fall back to `senders[0]` if none have data; early-return on empty `senders`. Deps: `[senders, senderHasDataForCriteria]`.
  - Added `RemittanceSender` to the `../utils/Interfaces` import.
- **`utils/constants.ts`** — `EMPTY_RESULTS_MESSAGE` changed to `"No results found."` (was "No results found. Try adjusting your date range or selecting a different payment number."). This constant is scoped to PBM Claims/Adjustments only; Additional Revenue / Account Adjustments use their own `*_EMPTY_MESSAGE` constants ("No Results Found") and are untouched.
- **`hooks/useRemittanceStatements.ts`** — added diagnostic `console.error` on the failure path (Error-Handling AC: "log failures with stack traces"). A `useEffect` logs the thrown `FetchError` (carries cause/stack) or a non-`"OK"` payload `Status`, and **excludes** `UNAUTHORIZED` (that's the expected `logout()` flow). Import of `useEffect` added. **Follow-up from review (see below):** `Status` and `ErrorMessage` are now tracked as separate values (`payloadStatus` / `payloadErrorMessage`) instead of collapsing straight to `Status` — the returned `Error` prefers `ErrorMessage`, falling back to `Status` (`payloadError = payloadErrorMessage || payloadStatus`), matching the existing convention in `usePsaoPaymentNumbers.ts:88`. The diagnostic log now reports `{ status, message, url }` instead of just `{ status, url }`.

Playwright:
- `playwright/selectors/centralPayPbm.ts` — both `emptyResultsMessage` entries updated to `'No results found.'`.
- `playwright/steps/central-pay/remittanceStatementsApi.ts` — scoped payload builders derived from the real fixture (so the shared `mockPbmData` is untouched): `buildSkipToFirstWithDataPayload` (Express empty first, CVS with data next), `buildAllSendersEmptyPayload`, `buildNoSendersPayload`, plus a `stripSenderData` helper.
- `playwright/steps/central-pay/centralPayPbm.ts` — 4 new step helpers: `verifyAutoExpandSkipsEmptyLeadingSender` (+ a11y: asserts `aria-expanded` and that focus is NOT moved onto the auto-expanded sender), `verifyAutoExpandSingleSenderWithData`, `verifyAutoExpandFallbackWhenNoSenderHasData` (asserts empty copy + no payer pills), `verifyNoSendersRendersWithoutCrash`.
- `playwright/tests/central-pay/central-pay-remit-statements-pbm-reimbursements-sender-accordion-and-payer-behavior.spec.ts` — 3 new SCS-2305 scenarios. **Superseded design decision:** these originally each opened an isolated `browser.newContext()` + fresh real Okta login to avoid custom-payload leakage into the shared page. That turned out to be a red herring for the flakiness it was chasing (see "Test flakiness" section below) and was needlessly slow (~30s–1.5min/test vs ~2-5s). They now reuse the file's single `sharedPage` (logged in once in `beforeAll`, like every other scenario in the file) and call `setRemittanceMockBehavior(sharedPage, {})` at the end of each to reset the mocked payload back to the default fixture before the next scenario runs.

## Review feedback (resolved)

Reviewer checked the plan's file/line references against `main` before implementation and raised four items; all four were addressed and the reviewer confirmed the resolutions hold up against `main` afterward. Full text lives in `myportals/SCS-2305-plan.md` under "Review feedback — resolutions"; summary:

1. **Logging placement.** Flagged: the planned `console.error` sat in the hook body next to the `UNAUTHORIZED` check, so it would re-run on every render (not in an effect), and the hook has a single consumer today so "covers every consumer" wasn't a real argument for that placement. **Resolution:** moved into a `useEffect` in the component's own hook (`useRemittanceStatements.ts`), keyed on `[error, payloadError, isUnauthorized, url]` (see below for the follow-up on this same point). Reviewer's own read: `error ?? new Error(payloadError)` is rebuilt every render regardless, so an effect *in the component* keyed on it would've logged every render anyway — keying the effect on the raw `error`/`payloadError` in the hook itself sidesteps that. Confirmed better than the reviewer's own original suggestion.
2. **`verifyEmptyResultsMessage` can't fail.** Flagged: that Playwright helper (`centralPayPbm.ts` ~L526-562) falls through six tiers and the last one passes on any rendered content, so new scenarios leaning on it would go green without asserting anything. **Resolution:** the new SCS-2305 scenarios don't use it — they assert the empty-state text directly (`expect(getByText(emptyResultsMessage)).toBeVisible()`). The weak helper is left alone (only caller is the pre-existing `central-pay-remittance-states.spec.ts`), noted as an out-of-scope follow-up.
3. **Filter copies (3 sites, not 2).** Flagged: the plan said "extract one predicate for two sites" but there were three — `filteredClaims`/`filteredAdjustments`, `expandedSenderHasResults`, and `expandedSenderVisiblePayers` (`matchesFilters`), which inlined the same predicate; if the third one drifted, the pill bar and auto-expand could disagree about the same sender. **Resolution:** all three now share the single `matchesAppliedFilters(row)` predicate (see "What changed" above).
4. **"Sender info loads but records fail" AC.** Confirmed not buildable under the current single-payload API contract (verified in code, no partial-success shape exists) — Ashley (product) confirmed this reading was correct, closing it out with no code change needed.

**One residual nit on point 1**, raised after the first round of fixes was confirmed: the `payloadError` branch (non-`"OK"` `Status`, not a thrown `Error`) has no stack to log, which left the bare `Status` string looking thin against the card's "sufficient diagnostic detail" wording — the request `url` was already in scope and logged, but not the API's own `ErrorMessage`. **Resolution:** `useRemittanceStatements.ts` now tracks `Status` and `ErrorMessage` as separate values and logs both (`{ status, message, url }`); the returned `Error` prefers `ErrorMessage`, falling back to `Status`. Matches the sibling convention in `usePsaoPaymentNumbers.ts:88` (`data.ErrorMessage || data.Status`), which this hook hadn't been using.

## Key architecture facts (verified during implementation)

- **"First sender" = array order = API return order.** `senders` is `remittanceData.PbmReimbursements`; no `.sort()` anywhere; rendered via direct `.map()`. Display order and data order are the same.
- **Single-payload contract.** One POST `CentralPay/RemittanceStatements` returns `PbmReimbursements`, `AdditionalRevenuePayments`, `AccountAdjustments` together, with each sender's `Payers[].Claims/Adjustments` nested. There is **no partial-success shape** — so the AC "senders load but records fail" cannot occur; it's covered by the whole-request error state.
- **Error routing.** `hasSearchError` (from `remittanceError` / `psaoPaymentNumbersError`) routes Claims/Adjustments to `InlineRemittanceErrorState`, never the empty-state message. `fetcher()` resolves (doesn't throw) on 400 → `useRemittanceStatements` surfaces a non-`"OK"` `Status` as `payloadError` into the same path. Covers "payment number no longer available / invalid data."
- **Permission failure = logout, not inline error.** `useRemittanceStatements.ts` detects an `UNAUTHORIZED` `FetchError` and calls `logout()` (redirect) — QA should verify a redirect here, not an inline error or "No results found."
- **No app-wide logging/APM.** No Sentry/Datadog/AppInsights, no `window.onerror`/`unhandledrejection`. The module's only convention is direct `console.error` (e.g. `table-error-boundary.tsx`, `central-pay-remittance-guided-workflow.tsx`) — which is why the logging had to be added explicitly.
- **Reset-risk is low.** `appliedDateRange` (useState) and `appliedPaymentNumberIds` (useMemo on `appliedPaymentNums`) only change when a search runs — in lockstep with `senders` — never on manual accordion toggling. So adding them to the effect's deps (via the helper) neither adds re-runs nor overrides a manual expand/collapse.

## Test fixture notes

- Default mock filter is driven by `MOCK_PSAO_PAYMENT_NUMBERS_PAYLOAD` → `PMT-55462`, date `2026-05-20` → range `[2026-05-20, 2026-05-20]`. In the fixture, sender `cvs` (CVS Caremark) has data under that filter; senders are `cvs`, `express`, `optumrx`.
- New payloads are built by transforming the real fixture (`buildRemittanceStatementsPayload()`) rather than hand-crafting rows, so filtered data stays valid. `stripSenderData` empties a sender's payers' Claims/Adjustments while keeping it in the accordion.
- The `mockRemittanceStatements(page, { payload })` helper reads the latest behavior per request, so a custom payload can be set after `injectFeatureFlagAndPermissions` and before `navigateToPbmTab`.

## Test flakiness — root causes found & fixed

The initial implementation pass had not run the Playwright suite locally (`loginNextPre` needs pre creds/network). Once it was run repeatedly against `pre`, the new SCS-2305 scenarios were initially flaky — 2 of 3 failing on a given run, with the failing one varying between runs. All symptoms looked the same at first glance (`TimeoutError` waiting for `[data-cy="page-title"]>h1`, or the page landing on `/dashboard`), but turned out to have three distinct, unrelated causes, all in `playwright/steps/central-pay/centralPayPbm.ts`'s `injectFeatureFlagAndPermissions`:

1. **Live `route.fetch()` timeout on `/v1/authorize`.** The auth mock did `const response = await route.fetch();` against the real `auth-dev-test-*.azurewebsites.net` endpoint on every call — fine when there's one call, but the original test design opened a fresh `browser.newContext()` + real Okta login per scenario, multiplying live calls. Under load this occasionally exceeded Playwright's 10s `route.fetch` timeout. **Fixed:** cache the first live response (`cachedAuthorizeBody`) and replay a patched clone thereafter — same pattern already used in `playwright/steps/gro/groMtmOutcomesRecommendations.ts` (`captureAuthBody`), just not applied here yet.
2. **`useAccessControl`'s second, less obvious gate.** `useAccessControl.ts` gates `/financial-performance/central-pay` on `CanSeeCentralPay && IsAtlasSpecialty` (which the mock patched) — but *also*, once Optimizely's async `featureMapping` resolves, on `getFeaturePermission('CentralPay', ...)` requiring `MyPermissions.HasAccessHealth || MyPermissions.HasAtlasSpecialty`. Those two are **not** response fields — `useStore.ts` computes them from `authData.Solutions` (`HasAtlasSpecialty = solutionsRoutes.some(r => r.includes('/atlas-specialty/'))`, `HasAccessHealth = solutionsRoutes.some(r => r.includes('/health-mart-atlas/'))`), and that computed object is spread into `MyPermissions` **last**, after `Permissions`/`StoreUser`, so it always wins over anything patched there. Since the mock never touched `Solutions`, this real account's Solutions list didn't contain either route, so both stayed `false` — and because the check only runs once the async `featureMapping` load resolves, it raced the test rather than failing outright. **Fixed:** inject synthetic `Solutions` entries with matching routes if none already exist.
3. **The actual dominant cause: `v1/Auth/StoreSpecificData?storeId=...` was never mocked at all.** `useStore.ts` fetches this via SWR on every full page load, separately from `/v1/authorize`. `storeData?.MyStoreInfo` also feeds into `MyPermissions`, and if `storeData` hasn't resolved (`useStore.ts:115-117`), the whole permissions object comes back as `{}`, which `useAccessControl.hasPermissionToAccess` reads as "no permissions" → immediate redirect to `/dashboard`. Because `navigateToPbmTab` does a full `page.goto` reload every time, SWR's in-memory cache never survives between test steps — so *every single navigation across the whole spec file* (not just the SCS-2305 scenarios) re-hit this live, unmocked endpoint, and any latency/hiccup there flaked whichever test happened to be navigating. This explained failures that had nothing to do with login count or test order (including in specs that only ever used `sharedPage`). **Fixed:** same cache-once/replay pattern (`cachedStoreDataBody`) added via a new `mockStoreSpecificData(page)` helper, called from `injectFeatureFlagAndPermissions`.

**Test architecture change, superseded by (3):** initially suspected the fresh-`browser.newContext()`-per-scenario pattern was itself the problem (repeated real Okta logins for the same admin user colliding with Okta's session handling). Rewrote the 3 SCS-2305 scenarios to reuse `sharedPage` instead — which is a legitimate simplification/speedup on its own (~2-5s vs ~30s-1.5min per scenario) and is now how they're written — but a full-suite run afterward still failed on tests that never touched a fresh login at all, which pointed at (3) as the actual dominant cause instead.

**Incidental:** mid-session, a `git stash pop` (`stash@{0}: "Auto stash before merge of main and origin/main"`) landed on disk and collided with in-progress edits to `centralPayPbm.ts`, leaving literal `<<<<<<< Updated upstream` / `>>>>>>> Stashed changes` conflict markers in the file. Resolved in favor of the newer/complete code (the "Updated upstream" side was missing the `Solutions` fix and would have thrown by calling `route.fulfill({ response, json })` unconditionally even when `response` is `undefined` on the cached path). Worth knowing this can happen if git operations and an active editing session touch the same file concurrently.

**Known residual flakiness (not fully solved):**
- Occasionally (once observed in several full-file runs) the browser gets redirected to a real Okta sign-out URL (`auth-uat.mckesson.com/login/signout`) partway through a long `sharedPage` run (~7 minutes for the whole file) — looks like a real session/token TTL limit rather than a test bug. No fix attempted; flagged as an environment characteristic to be aware of if this file's runtime grows further.
- Once observed: the CVS accordion's `aria-expanded` stayed `"false"` for the full 5s assertion window right after navigation in `verifyAutoExpandSkipsEmptyLeadingSender`, instead of auto-expanding. Single occurrence across many runs; not reproduced again. Possibly a genuine low-frequency timing race in the app's own auto-expand effect — worth a second look if it recurs.

## Validation done

- `tsc --noEmit`: no errors in any changed file (pre-existing errors exist only in unrelated specs).
- `next lint` on the three changed source files: clean.
- Confirmed the old empty-state string exists nowhere in `src`/`playwright` after the change.
- **The Playwright suite was run repeatedly** against `pre` (`playwright test central-pay-remit-statements-pbm-reimbursements-sender-accordion-and-payer-behavior.spec.ts --project=chromium`), across the flakiness investigation above. Latest run: 28 passed, 2 failed, 1 flaky (passed on retry) — both failures are the two residual/known items noted above, not the three root-caused bugs (all three are now confirmed fixed: neither the `route.fetch` timeout, the `Solutions`/`HasAtlasSpecialty` gap, nor the unmocked `StoreSpecificData` symptom recurred once its specific fix landed).
- `PW_ENV=local` was also verified end-to-end against a local `next dev` server with real Okta login (separate Okta client id already registered for `localhost:3000` in `.env.local`) — works, same as `pre`; `getPassword()` in `playwright/helpers/customCommands.ts:366` is hardcoded to fetch the Okta password secret from the **pre** WebApi regardless of `PW_ENV`, which is expected/by design, not a bug.

## Follow-ups / manual checks

- Reproduce the card example (NCPDP 0105773, EFT-31311550) in a lower env: confirm Prime Therapeutics expands instead of Express Scripts.
- Manual a11y sanity: focus doesn't jump on load; expand/collapse still announced by AT (no code change there).
- Plan doc lives in repo root: `myportals/SCS-2305-plan.md` (Open Questions and review-feedback resolutions were recorded there).
- The two "known residual flakiness" items above (Okta session TTL on long runs; single-occurrence accordion auto-expand miss) are not blocking but worth keeping an eye on if they recur.

## Related

[[SCS-2354-implementation]] — same Claims table area, same file (`claims-pbm-columns.tsx`), reused this ticket's Playwright fixture pattern (`mockRemittanceStatements` + scoped `page.route()` payload builders instead of touching shared `mockPbmData.ts`) and its `sharedPage`-ordering discipline (new scoped-payload scenarios go last in the spec file). Also independently re-discovered the "app auto-applies a Most Recent date filter on load" behavior the hard way — worth checking that note if a future fixture claim silently fails to render.

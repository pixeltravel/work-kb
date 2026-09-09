---
tags: [skills, process, central-pay]
type: skill-draft
status: validated
created: 2026-09-04
updated: 2026-09-07
---

# Skill (draft): Jira card → investigate → implementation plan → gist → Teams review

Built with Claude on 2026-09-04, revised same day after testing against SCS-2365. Working draft — not yet finalized/saved as an actual Claude skill.

## Purpose
Turn an assigned Jira card into a plan that reflects what the code *actually does*, not just what the card claims — then get it in front of the team in a consistent, reviewable format before writing any code.

## Steps
1. Read the full Jira card before doing anything: description, acceptance criteria, linked tickets, existing comments. (Intended source: Atlassian MCP — not connected yet in testing, so card text was pasted manually.)
2. Assess — restate the ask in plain language, identify what code/components it likely touches, and list anything genuinely unclear.
3. **Investigate the actual codebase.** Check the card's stated assumptions and background claims against real code, schema, and config in the relevant repos. Note explicitly anywhere reality differs from what the card says.
4. **Branch on what investigation finds:**
   - If there are blocking unknowns — things only Product/business can answer — stop here. Write up the investigation as a numbered list of clarification questions (touchpoints found + open questions), share it with the team, and wait for answers before drafting a full implementation plan. (Real example: [[SCS-2365-questions]].)
   - If the investigation resolved the open questions (or there weren't any blocking ones), continue to drafting the plan.
5. Draft the implementation plan using the fixed format below, grounded in what investigation actually found — not the card's stated assumptions where those turned out to be wrong.
6. Create a GitHub gist (work account) containing the plan.
7. Post the gist link in Teams with a short intro line.
8. Wait for comments/reactions before writing code — don't start implementing on the plan alone.
9. When feedback comes in, fold it into the plan and add a short "Revised after feedback" note rather than silently rewriting it.
10. Implement the code per the (possibly revised) plan.

Note: waiting time for feedback (step 8) is deliberately left unscoped — varies too much to standardize.

## Format (the gist, once past investigation)
- Title + link back to the Jira card
- **Problem** — one or two lines, what's being asked
- **Approach** — the plan in plain language
- **Steps** — numbered, concrete
- **Files/Areas Touched** — real ones, found during investigation
- **Open Questions** — anything not 100% clear
- **Risks** — anything that could break or needs a second opinion

## Format (investigation/questions doc, when Product input is needed first)
- Code touchpoints found (files, tables, key objects)
- Lettered/numbered sections of questions, grouped by theme (e.g. core premise, current-state assumptions, authorization, auditability, scope/data, delivery details)
- Status line: not started / awaiting clarification / ready to plan

## Rules
- Never take the card's background/assumptions at face value — verify against actual code before planning
- Never skip straight to code before a plan (or questions) has been posted and had a chance for feedback
- Open questions get listed explicitly, never silently assumed away
- Documents stay scannable — short lines, no walls of text
- Revisions are logged, not invisible edits

## Test run — SCS-2365
- Card: https://mckesson.atlassian.net/browse/SCS-2365
- First pass (before this revision): drafted a plan working only from the card text, no repo access. Result was plausible but thinner than reality — the card's own "Background" claim (checkbox "remains available… to update") turned out to be inaccurate. The checkbox is actually disabled in code, and the admin table (`central_pay_transaction_crosswalk`) is decoupled from the table that actually drives the Remit Statement (`dbo.TransactionCrosswalk`). None of that was visible from the card text alone.
- This led directly to adding the investigation step (step 3–4 above), which matches what [[SCS-2365-questions]] already shows as the real process: investigate, surface discrepancies, list clarification questions, wait on Product before writing a real plan.

## Open items before this gets saved as a real skill
1. Test the *revised* version (with the investigation branch) on a fresh card, to confirm the format above actually matches what gets produced.
2. Confirm Atlassian MCP as the card-reading step once it's connected, instead of manual paste.
3. Feedback wait-time still intentionally unscoped.

## Test run — SCS-2305
- Card: PBM Reimbursements auto-expand fix (Central Pay Remit Statement).
- Ran end-to-end in Claude Code CLI with Atlassian MCP connected: investigation surfaced real architecture facts not in the card (array order = API order, single-payload contract with no partial-success shape, permission failure = logout not inline error, no app-wide logging/APM convention). Open Questions were captured and resolved within the plan doc itself before implementation — no blocking unknowns required escalating to a separate Product-questions doc this time, so the branch in step 4 correctly stayed on the "continue to plan" path.
- Gist + Teams post both happened as normal (confirmed). Implementation record: [[SCS-2305-implementation]].
- Result: skill held up as written. No structural changes needed.

## Decision (2026-09-07)
Considered adding a formal "post-implementation summary" step (files changed, verified architecture facts, validation run, follow-ups) after seeing SCS-2305-implementation.md get produced organically. Decided to keep this skill scoped to planning only — implementation write-ups stay outside its scope.

## Test run — SCS-2354
- Card: PBM Reject Reason Code blank-on-null fix (same feature area as SCS-2305 — PBM Reimbursements Claims table).
- Ran end-to-end via the saved Claude Code skill (`/jira-plan-workflow SCS-2354`), Atlassian MCP connected. Investigation was clean — no blocking unknowns, went straight to a plan (step 4's "continue" branch).
- Went through **two** feedback rounds before implementation was done, not one: a human reviewer round in Teams (4 points, one of which was a real bug in the drafted plan's own proposed helper — a trim implementation that would have mutated real values), then a **second** round from Copilot reviewing the *implemented diff* (a filter/sort/display consistency gap the plan and human review both missed). Worth noting: this skill's format doesn't explicitly account for a code-review round happening *after* implementation, on top of the pre-implementation plan-review round it's built around — both happened here and both got folded in with "Revised after feedback" notes, but the skill's steps (8-9) only describe the pre-implementation review loop.
- **Environment gap found:** step 6 ("Create a GitHub gist") assumes `gh` CLI is available — it wasn't in this session (not installed, no token). Fell back to writing the plan to a local file for the user to gist manually. The actual `.claude/skills/jira-plan-workflow/SKILL.md` was updated in-session to document this fallback so it isn't rediscovered blind next time.
- Implementation record: [[SCS-2354-implementation]].

## Status: ready to use for next card
Both real tests (SCS-2365, SCS-2305) confirm the shape of this skill. SCS-2354 confirms the plan-review loop works but surfaces two gaps worth folding in eventually: (1) no `gh` CLI fallback documented, now fixed at the tool level; (2) no explicit step for a *post-implementation* code-review round (distinct from the pre-implementation plan-review round) even though one showed up here via Copilot. Not blocking use on the next card, but worth revisiting the skill's written steps if a third case confirms this is the norm rather than one-off.


# BluBranch pre-launch tester-agent simulation — weekly findings

**For:** Dayne + Balint · **Sim window:** Dec 7 – Dec 11, 2026 (3 monitor runs: Mon/Wed/Fri) · **Compiled:** 2026-12-13
**Coverage:** 3 of 3 scheduled monitor runs, all present on `sim-logs` with no recovery needed (2026-12-07, 2026-12-09, 2026-12-11). Previous one-pager: `docs/SIM-FINDINGS-2026-12-06.md` (Nov 30 – Dec 4 window).

---

## 1. Top findings this week, ranked by severity

### 🔴 Launch-blocker
1. **Marketplace loop still never closes — Twilio/apply gate blocks every apply.** Reconfirmed Wed: all three workers (Ray/electrician, Tommy/plumber, Nina/HVAC) hit the identical `403 ProfileIncomplete` (`missing:[phone,photo]`, "Crews hire faces, not blank circles"). Zero applications completed in this sim's history. Unchanged. (Methodology note, not a product bug: a bodyless `POST /jobs/:id/apply` 400s instead of 403ing — the readiness gate only runs after body validation. Always send `{}` at minimum.)

### 🟠 Should-fix
2. **`GOOGLE_MAPS_API_KEY` missing — sharpest data point yet, pinpointed exactly when it fires.** Wed's deliberate test caught one fresh job's full lifecycle: `draft` → `lat:null,lng:null` → Stripe-paid/published → same job, seconds later, `lat/lng` = the stale Chicago fallback. **The geocode attempt fires at publish time, not creation** — this explains both failure modes seen in prior weeks side by side on the same account. Still the single highest-leverage fix; now much faster to verify once the key is set.
3. **Legacy cold-vouch confirm-route gap — now 5 weeks straight with no fix.** The pre-fix Deb→Vic vouch (`d5552897…`) remains live, `confirmed`, and public in Vic's `stats.vouches`/trade-card, reconfirmed Mon and again Fri. No connection re-check has been added to `PUT /vouches/:id/confirm`.
4. **`/network/suggestions` junk filter — unchanged, 7+ consecutive weeks.** Mon: 68% (13/19). Fri: 65% (13/20). Identical offending roster every time (`Bob The builder`, `Cmp Probe`, `Verify Owner`, `Probe Test`, etc.). Root cause (the `.invalid`-email check missing realistic QA fixtures) remains unfixed.
5. **Public profile `slug`/Trade Card share — still dead, now confirmed on a 3rd distinct account (Nina).** `slug:null` on Nina (Mon), reconfirmed on Ray and Vic (Fri). Three separate accounts, zero exceptions — rules out "account-specific."
6. **Coauthor-invite notifications suppressed by `notifyMentions` — 7th consecutive weekly confirmation, strongest evidence yet.** Mon: pulled Tommy's full `/notifications?limit=20` in the same minute Ray's crew-post invite fired — the invite row is **absent entirely**, not just uncounted.
7. **`planLabel` branding gap — confirmed narrow a 3rd time, now across all 3 employer accounts.** `/payments/subscription` correctly shows `planLabel` ("Blu", "Blu Max"), but `GET /users/me/jobs` / `GET /jobs/:id` still show only the bare slug (`pro`, `unlimited`, `basic`) with `planLabel:null` — reconfirmed on Deb (Mon + Wed) and, for the first time, directly on Vic (Wed).
8. **Read-receipt timing — reconfirmed on a 5th and 6th distinct pairing.** A plain `GET` on a conversation never clears unread count or sets `readAt`; only the explicit `PUT .../read` does. Same server-side contract every time since Nov 13 (Ray→Nina Mon, Nina→Deb Fri).

### 🟢 Polish
9. **Job-detail `viewCount` lags `/stats.totalViews` by exactly one request — 2nd clean deliberate repro (Wed).** A 3-checkpoint test shows the count embedded in a detail response never reflects that request's own increment, only catches up on the next fetch. Cosmetic.
10. **"Today's Headline" sponsored-labeling gap — inconclusive this week.** Wed's pull returned genuine Construction Dive editorial content, not a `/spons/` link — doesn't fix or disprove last week's finding, just didn't reproduce. Needs a day it serves sponsored content again.
11. **NEW (minor): employer-to-employer connection-request card shows four blank fields.** Fri's Deb→Vic connection flow showed Vic's pending-request card for Deb with `headline:null, city:null, state:null, trade:null` — expected, since employers have no `workerProfile`, but this UI path has only ever been exercised on worker targets before. Needs a product decision on what to show instead (company name? plan badge?).

### ✅ Standing-fixed, not re-tested
- **Malformed job id (`GET /jobs/<garbage>`) → raw Prisma 500.** Already recommended for closing last week (3/3 clean `400`s); not re-touched this week per that recommendation.

---

## 2. Regression scorecard vs. the 2026-12-06 findings-doc watchlist

| # | Issue | This week's verdict |
|---|-------|----------------------|
| 1 | Marketplace loop never closes (Twilio gate) | **STILL-BROKEN, unchanged** — reconfirmed Wed, all three workers. |
| 2 | Legacy cold-vouch confirm-route gap | **STILL-BROKEN, unaddressed** — reconfirmed Mon and Fri, same vouch id, live and public, 5 weeks straight. |
| 3 | `/network/suggestions` QA/duplicate junk | **STILL-BROKEN, unchanged** — 68% Mon, 65% Fri, identical roster. |
| 4 | `GOOGLE_MAPS_API_KEY` missing | **STILL-BROKEN, sharpest evidence yet** — Wed's test pinpointed the fallback as firing at publish time, not creation. |
| 5 | Public profile `slug`/Trade Card share dead | **STILL-BROKEN, reconfirmed on a 3rd account** (Nina, Mon) plus Ray/Vic again (Fri). |
| 6 | Malformed job id → raw Prisma 500 | **STANDING FIXED** — not re-tested this week, per last week's close-out recommendation. |
| 7 | Notification lifecycle (badge) drift | **STILL CLOSED** — clean GET+PUT read-all round trip, all six accounts, all three runs. |
| 8 | Read-receipt timing (GET doesn't mark read) | **STILL-BROKEN, reconfirmed** — 5th pairing (Ray→Nina, Mon), 6th pairing (Nina→Deb, Fri). |
| 9 | Cold-vouch creation gate (no connection required) | **FIXED, further reconfirmed** — Fri's Hank→Vic attempt is the 7th distinct pairing shape, first employer-vs-employer stranger test, clean `403 NotConnected`. |
| 10 | Coauthor-invite suppressed by `notifyMentions` | **STILL-BROKEN, 7th consecutive week, strongest evidence yet** — Mon's same-minute full-list pull shows the row entirely absent. |
| 11 | `planLabel` returns internal slug on job-listing surfaces | **STILL PARTIALLY FIXED, confirmed narrow a 3rd time** — now reconfirmed on all 3 employer accounts (Hank previously, Deb twice this week, Vic for the first time). |
| 12 | "Today's Headline" unlabeled sponsored content | **INCONCLUSIVE this week** — Wed's pull was genuine editorial, didn't reproduce either way. |
| 13 | Job-detail `viewCount` lags `/stats` by one request | **STILL-BROKEN, reconfirmed** — 2nd clean 3-checkpoint repro (Wed). |
| 14 | Employer subscription health (Deb/Blu, Vic/Blu Max, Dec-16 boundary) | **HOLDING CLEAN** — both `active`, `currentPeriodEnd: 2026-12-16`, all three runs this week. Now 2 days out — **the real renewal test lands on next Wednesday's run.** |
| 15 | "Fully-meshed connection graph" (claimed in the Dec 7 log itself) | **NEW-THIS-WEEK claim, then CONTRADICTED, then RESOLVED** — Mon's log claimed the graph was fully meshed (no strangers left); Wed's live by-name check contradicted that (Hank↔Vic, Deb↔Vic both unconnected, same as Dec 4); Fri resolved it for good — Deb↔Vic was closed via a real connection→accept→vouch→DM flow, Hank↔Vic deliberately left open as the standing break-in test pair. |
| 16 | `isFeatured` sort order, duplicate `profile_nudge`, idempotency keys, notification-settings strict-mode stripping, job seed/title hygiene, sim-logs/main drift check | **NOT-RE-TESTED** this week — stale carryover, 2+ weeks untouched. |
| 17 | Zero job postings for plumber trade | **CLOSED, holding** — Wed reconfirmed `total:2`, no re-seed needed, 4+ weeks stable. |

**Tally:** 1 FIXED/reconfirmed (cold-vouch creation gate, new pairing shape), 1 STANDING-FIXED not re-tested (malformed job id), 1 STILL-CLOSED (notification badge lifecycle), 1 CLOSED-holding (plumber postings), 1 HOLDING-CLEAN (employer subscriptions — boundary test is THIS Wednesday), 6 STILL-BROKEN-unchanged-or-sharpened (Google Maps key, legacy-vouch confirm gap, `/network/suggestions` junk, Trade Card/slug, coauthor-invite suppression, read-receipt timing), 1 STILL PARTIALLY FIXED (`planLabel`, now confirmed on all 3 employers), 1 INCONCLUSIVE (sponsored headline), 1 structural item resolved after a false-positive mid-week (connection graph), 1 NEW minor polish item (blank employer-to-employer connection card), 1 NOT-RE-TESTED bucket of 6 stale items.

---

## 3. What worked well this week

- **Payments remains the most reliable surface in the app** — Wed's fresh Basic ($19) Stripe flow, driven fully headlessly through the real publishable-key client-side confirm, went through with zero friction and a clean audit trail (`stripePaymentId` persisted, `draft`→`open`).
- **Both employer subscriptions continue holding clean** with correct `planLabel` branding on the subscription-status endpoint, now at the doorstep of the real Dec-16 renewal test.
- **The crew-post mechanic (create → invite → accept → render everywhere) remains rock solid**, and Toolbox Talk continues to read like a real trade foreman, not boilerplate.
- **The cold-vouch creation gate held on its hardest pairing shape yet** — Friday's employer-vs-employer stranger test (Hank→Vic) was clean, bringing the gate's track record to 7 distinct pairing shapes with zero exceptions.
- **A brand-new pair's full social loop (connection request → accept → vouch → DM) ran end to end with zero friction** (Deb↔Vic, Friday) — every notification fired correctly on both sides at each step.
- **The team self-caught and corrected its own mid-week structural error** — Monday's "fully-meshed graph" claim was checked by name on Wednesday, found wrong, and resolved properly on Friday, rather than being left to quietly mislead future runs.

---

## 4. Experience contrasts

- **Worker vs. employer:** unchanged — severed by the Twilio apply-gate, the sim's sole launch-blocker. Employers get a fully working toolset (clean Stripe flows, stable dashboards, correct `planLabel` on their subscription screen); workers browse, bookmark, and get blocked at apply every time, with zero completed applications in the sim's entire history.
- **In-network (w1/w2/w3) vs. out-of-network:** the "no strangers left" scare from last week's log turned out to be a stale/unverified claim, not a real regression — exactly **one** genuine stranger pair remains by design (Hank↔Vic), deliberately preserved for future break-in tests. The cold-vouch *creation* gate now holds across 7 distinct pairing shapes in every direction tried, including employer-vs-employer. The *confirm*-path gap (legacy vouches) remains open and unaddressed for a 5th straight week.
- **Basic vs. Blu vs. Blu Max — did renewal work:** Basic's one-time flow stayed clean, with Wednesday's test capturing the full pre-payment `null`-geocode → paid → fallback-point lifecycle for the first time. Both subscriptions (Deb/Blu, Vic/Blu Max) held `active` with `currentPeriodEnd: 2026-12-16` across all three runs this week. **The actual renewal has still not happened** — Dec 16 is this coming Wednesday, the very next scheduled monitor run. That run should do a dedicated renewal-boundary check; this is the nearest real unanswered test on the board.

---

## 5. Recommended pre-launch punch list, ordered

1. **Move Twilio to paid** — still the one standing launch-blocker; nothing closes the marketplace loop until this ships.
2. **Set `GOOGLE_MAPS_API_KEY` on the staging Railway service** — now pinpointed to fire exactly at job-publish time, which makes verifying the fix fast; backfill/re-geocode existing affected jobs too.
3. **Add a connection re-check to `PUT /vouches/:id/confirm`** — 5 weeks unaddressed, confirmed live and public on Vic's profile twice this week.
4. **Fix `/network/suggestions`'s junk filter for real** — 7+ straight weeks at ~65–68% junk; root cause already pinned in code.
5. **Fix the Trade Card/profile-slug share bug** — now confirmed dead on 3 separate accounts (Ray, Nina, Vic), 7+ weeks stale.
6. **Split the coauthor-invite notification off the shared `notifyMentions` toggle** — 7 consecutive weekly confirmations, latest showing the invite absent from the notification list within the same minute it should have fired.
7. **Resolve the read-receipt disagreement for real** — now reconfirmed on a 6th distinct pairing with identical results; either confirm this is an intentional client-side contract or add a server-side fallback.
8. **Finish the `planLabel` branding sweep** — now confirmed narrow on all 3 employer accounts' job-listing surfaces, not just the subscription-status endpoint.
9. **Dec 16 (this coming Wednesday) is the real subscription-renewal-boundary test** — make sure that run does a dedicated check right at/after the boundary for both Deb's and Vic's subscriptions; this is the nearest-term real unanswered test on the board.
10. **Decide what an employer-to-employer connection-request card should show** — currently renders four blank worker-profile fields (headline/city/state/trade); minor but will look broken to the first two employers who connect with each other.
11. **Low-priority cleanup:** confirm the malformed-job-id fix stays closed (standing, no re-test needed); job-detail `viewCount` off-by-one vs. `/stats` (cosmetic, has a clean repro); re-check "Today's Headline" sponsored-content labeling on a day it actually serves a `/spons/` link (this week's check was inconclusive).
12. **Re-verify stale carryover items not touched in 2+ weeks:** `isFeatured` full sort-order behavior, duplicate `profile_nudge` notifications, idempotency keys on `POST /jobs`/`POST /messages`, `PUT /settings/notifications` strict-mode stripping, job seed/title hygiene, and the sim-logs/main commit-drift methodology check.
13. **Formalize "keep Hank↔Vic unconnected" as a standing test note** — now that the stranger-pool confusion cost a wasted mid-week contradiction, write it down rather than relying on each run's author to notice and preserve it.

*Next run (Monday, content day): retest the coauthor-invite/`notifyMentions` suppression with a fresh crew-post invite (2+ weeks since the last full-list check); keep Hank↔Vic unconnected; Wednesday's run should lead with the Dec-16 subscription-renewal check before anything else.*

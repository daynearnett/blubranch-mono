# BluBranch pre-launch tester-agent simulation — weekly findings

**For:** Dayne + Balint · **Sim window:** Nov 23–27, 2026 (3 monitor runs: Mon/Wed/Fri) · **Compiled:** 2026-11-29
**Coverage:** 3 of 3 scheduled monitor runs, all present on `sim-logs` with no recovery needed (2026-11-23, 2026-11-25, 2026-11-27). Previous one-pager: `docs/SIM-FINDINGS-2026-11-22.md` (Nov 16–20 window).

---

## 1. Top findings this week, ranked by severity

### 🔴 Launch-blocker
1. **Marketplace loop still never closes — Twilio/apply gate blocks every apply.** All three workers hit the same `403 ProfileIncomplete` (`missing:[phone,photo]`, "Crews hire faces, not blank circles") on every apply attempt, all three days. Zero applications have ever completed in this sim's history. Unchanged.

### 🟠 Should-fix
2. **NEW: the Nov-8 cold-vouch fix only gates vouch *creation* — a legacy pre-fix pending vouch between genuine strangers can still be *confirmed* today into a permanent, public credibility claim.** Fri: chasing an unexpected `409 Conflict` on a fresh Tommy→Vic cold-vouch flip-test turned up a pending vouch dated Oct 30 (7 days before the fix shipped). Checking further, Vic also had a pending vouch from Deb dated Nov 6 — the original fixture that discovered the launch-blocker, two days before the fix. Confirmed Deb & Vic are **still genuinely unconnected today**, then called `PUT /vouches/:id/confirm` anyway as Vic → clean `200`, and the vouch now renders live on Vic's public profile crediting "Deb Castillo," despite zero connection history ever. Root cause: the confirm route only checks `voucheeId === me` and `status === 'pending'` — it never re-verifies the connection invariant the create route now enforces. Confirmed scope is narrow (no *new* rows like this can be created; today's fresh cold-vouch attempt still cleanly 403'd) but it's a real logic gap, not just stale test data. **Recommend:** delete/decline the two affected rows (`d5552897…` confirmed, `d4417abf…` pending) and add a connection re-check to the confirm route.
3. **`GOOGLE_MAPS_API_KEY` still missing — now confirmed by direct record inspection, not just inferred.** Wed: pulled a "Columbus, OH" job's raw `lat`/`lng` off `/saved-jobs` and it is literally the hardcoded Chicago fallback point (41.8848/-87.6190, matching `CHICAGO_FALLBACK` + `devOffset()` in `geocode.ts`). Cross-confirmed: real-Columbus-coordinate radius search misses both live Columbus plumber jobs at 50mi, finds one at 500mi/`distanceMiles:275.3` — almost exactly the real Chicago→Columbus distance. Still the single highest-leverage open fix (the PostGIS/Haversine math itself was already proven correct two weeks ago). **New sub-finding:** some older saved jobs have `lat:null, lng:null` entirely — not even the fallback point — a second, smaller bug underneath the main gap.
4. **`/network/suggestions` junk filter — unchanged at 65% across all three days.** Same offending roster every time (`"Bob The builder "` trailing-space dup, `Cmp Probe`, `Verify Owner`, etc.). Root cause remains pinned in code: `email.endsWith('.invalid')` doesn't match the realistic-looking QA fixture emails.
5. **Public profile `slug`/Trade Card share — still dead, reconfirmed all three days.** `slug: null` on every check. Blocks the entire public Trade Card feature for any worker without one. (Minor standing note: the same endpoint 200s meaninglessly — null/empty payload — for employer accounts instead of a clear not-applicable response.)
6. **Coauthor-invite notifications suppressed by the shared `notifyMentions` pref — 5th consecutive weekly confirmation, now with live before/after numbers.** Mon: Tommy's real standing pref is `notifyMentions:false`; his unread-count was 3 before and 3 after Ray's crew-post coauthor invite landed (confirmed to genuinely exist via `viewerCoauthorStatus:"pending"`). No in-app row, no push, nothing. Unaddressed.
7. **Read-receipt timing — reconfirmed exactly unchanged, now on a 3rd distinct pairing.** Fri, fresh Nina→Hank DM: `GET /conversations/:id/messages` leaves `unreadCount` flat; only the explicit `PUT .../read` clears it. Same API contract as every check since Nov 13; the "sim methodology gap" explanation remains unsupported by the raw contract.
8. **NEW, minor: job-detail `viewCount` runs one request behind the `/stats` event-table total it's supposed to agree with.** Wed: Tommy (non-owner) viewed e2's featured job twice; his own `viewCount` reads (0, then 1) consistently lagged e2's `/stats.totalViews` (1, then 2) by exactly one. Cosmetic — nobody's blocked — but an employer glancing at the dashboard funnel chart vs. the job-detail "N views" badge would see two disagreeing numbers.

### ⚪ Not bugs — clarifications / downgrades this week
- **Toolbox Talk streak resets to 0 for everyone every Monday — expected, not a bug.** `computeStreak` correctly treats the >1-day Sat→Mon gap as broken under the sim's Mon/Wed/Fri cadence. Flagged only as a product note: a 3x/week-realistic real user will structurally never see a long streak.
- **"Heavy Equipment Operator" 51-day zero-view listing — downgraded from open watchlist item to sim-coverage artifact.** No sim persona's trade would ever naturally search for it; Headline evidence this week shows the view pipeline genuinely fires for trades the sim does search. Recommend dropping unless a real user report surfaces it.

---

## 2. Regression scorecard vs. the 2026-11-22 findings-doc watchlist

| # | Issue | This week's verdict |
|---|-------|----------------------|
| 1 | Cold vouch allowed (no connection required) — *creation* | **FIXED, further reconfirmed** — Fri's fresh worker→employer stranger pair (Tommy→Vic) still cleanly `403 NotConnected`, a 5th distinct pairing shape. **But see new finding #2 above** — a related gap was found in the *confirm* path, which this item's fix does not cover. |
| 2 | Marketplace loop never closes (Twilio gate) | **STILL-BROKEN, unchanged** — confirmed all three days, identical gate and copy. |
| 3 | `/network/suggestions` QA/duplicate junk | **STILL-BROKEN, unchanged** — 65% (13/20) all three days, identical offending names. |
| 4 | Crew Post `viewerCoauthorStatus` missing from `/feed` | **FIXED, reconfirmed** — fresh same-session fixture Monday (Ray→Tommy crew post), pending→accepted, correct on both `/posts/:id` and `/feed`. |
| 5 | Public profile `slug`/Trade Card share dead | **STILL-BROKEN, unchanged** — `slug:null` confirmed all three days. |
| 6 | Default `/jobs` feed location-blind (missing Google Maps key) | **STILL-BROKEN, now confirmed by direct record inspection** (Wed) — a live job's raw lat/lng literally IS the Chicago fallback point, plus a new sub-finding (some jobs have no geo point at all). |
| 7 | Malformed job id → raw Prisma 500 | **NOT-RE-TESTED** this week. |
| 8 | Notification lifecycle drift | **STILL CLOSED** — Fri's full 6-account round trip held at `0` (with a transparently-logged local scripting hiccup on the "before" capture — the server-side calls were unaffected). No reopening needed. |
| 9 | Read-receipt timing (GET doesn't mark read) | **STILL-BROKEN, reconfirmed** — fresh Nina→Hank pairing Friday, identical contract. |
| 10 | Stale vouch-confirmation backlog / no decline path | **NOT-RE-TESTED** for the original decline-path fix this week — but see new finding #2: a *different*, more serious gap in the same area (confirm-time connection re-check) was found and is now the tracked item. |
| 11 | `isFeatured` silent no-op | **NOT-RE-TESTED** (full sort-order behavior) this week; incidentally confirmed the flag still persists on a live listing (Wed). |
| 12 | Duplicate real-named accounts in search | **STILL-BROKEN** — same issue as #3, tracked together. |
| 13 | Duplicate `profile_nudge` notifications | **NOT-RE-TESTED** this week. |
| 14 | `pay_highest` featured-tiebreak visibility | **NOT-RE-TESTED** this week (resolved as not-a-bug last week; not reopened). |
| 15 | `pay-insights` trade-slug param no-op | **NOT-RE-TESTED** in that exact form; general pay-insights behavior (3 trades, correct `n` + statistical floor) worked cleanly Wed. |
| 16 | No idempotency key on `POST /jobs`/`POST /messages` | **NOT-RE-TESTED** this week. |
| 17 | `plan` returns internal slug not branded name | **NOT-RE-TESTED** this week. |
| 18 | `PUT /settings/notifications` silently strips unknown keys | **NOT-RE-TESTED** this week. |
| 19 | Inconsistent id-field naming across routes | **FIXED, reconfirmed (incidental)** — `GET /jobs?state=OH` still a clean `400 ValidationError` (Fri, hit by accident while job-searching). |
| 20 | Job trade/title mismatch (seed data) | **NOT-RE-TESTED** this week. |
| 21 | Zero job postings for plumber trade | **CLOSED, holding** — Wed reconfirmed 2 live, searchable Columbus plumber jobs, no re-seed needed, 14+ days stable. |
| 22 | Stale persona-briefing / `sim-logs` lagging `main` (methodology) | **RESOLVED, holding** — all three runs fetched fresh from `origin/main`; commit `979dcf0` unchanged for a 4th straight run (no drift to report, but also no new deploys to pick up). |
| NEW (11-22) | Coauthor-invite suppressed by `notifyMentions` | **STILL-BROKEN, reconfirmed with live numbers** (Mon, 5th consecutive week) — `NOT-RE-TESTED` Wed/Fri, not due yet. |
| NEW (11-22) | Employer subscription same-day double-lapse (Nov 16) | **HOLDING CLEAN** — both `active`, `currentPeriodEnd: 2026-12-16` all three days; 23 days into the recovered period as of Fri, 19 days out from the real test (Dec-16 boundary). |
| NEW (11-22) | Cold-DM non-gate (not a bug) | Not retouched this week; stands as documented. |
| NEW THIS WEEK | Legacy pre-fix cold vouches confirmable past the Nov-8 gate | **NEW-THIS-WEEK, 🟠 should-fix** — see top finding #2. |
| NEW THIS WEEK | Worker↔employer cold-vouch break-in pairing shape | **NEW-THIS-WEEK, gate holds** — first worker→employer direction tried, clean `403`. |
| NEW THIS WEEK | Job-detail `viewCount` lags `/stats` by one request | **NEW-THIS-WEEK, minor** — see top finding #8. |
| NEW THIS WEEK | Toolbox Talk streak resets to 0 under Mon/Wed/Fri cadence | **NEW-THIS-WEEK, not a bug** — product note only. |
| NEW THIS WEEK / downgraded | "Heavy Equipment Operator" zero-view listing | **DOWNGRADED, closeable** — sim-coverage artifact, not a product bug; recommend dropping from watchlist. |

**Tally:** 3 FIXED/holding-closed (crew-post `/feed` field, id-field strict validation, plumber-posting durability), 2 STILL-CLOSED/resolved (notification lifecycle, sim-logs/main drift), 1 HOLDING-CLEAN (employer subscriptions), 5 STILL-BROKEN-unchanged (Twilio gate, `/network/suggestions` junk, Trade Card/slug, Google Maps key, read-receipt timing), 1 STILL-BROKEN-reconfirmed-with-numbers (coauthor-invite suppression), 2 NEW-THIS-WEEK findings (legacy-vouch confirm gap — should-fix; viewCount lag — minor), 1 NEW-THIS-WEEK clarification (Toolbox streak), 1 downgraded-to-closeable (Heavy Equipment Operator), 8 NOT-RE-TESTED (malformed-id 500, decline-path original form, isFeatured sort order, duplicate `profile_nudge`, `pay_highest` tiebreak, pay-insights trade-slug param, idempotency keys, `plan` branded label, notification-settings strict mode, job seed hygiene — several bundled, none overdue by more than 1-2 weeks).

---

## 3. What worked well

- **The cold-vouch *creation* gate keeps holding on every new pairing shape thrown at it**, now including worker→employer (Tommy→Vic) — 5 distinct shapes, all clean `403`s on genuine strangers.
- **The sim's own methodology caught a real bug this week**: instead of treating an unexpected `409 Conflict` as "duplicate, move on," reading the `vouch-context` payload traced it to a genuine pre-fix data/logic gap in the confirm route.
- **Payments stayed the most reliable surface in the app**: a fresh Basic ($19) one-time Stripe flow went through with zero friction (Wed), and both subscriptions are now 23 days into their post-recovery period with no new lapse, closing in on the real Dec-16 test.
- **Pay-insights' statistical floor correctly distinguishes sample sizes in the same session** — real numbers for electrician (`n:12`) and HVAC (`n:5`), correctly suppressed for plumber (`n:2, insufficient:true`).
- **Read-receipt timing and the profile-view throttle both behaved exactly as designed on brand-new pairings** (Nina→Hank, Ray→Deb) — consistent, predictable product behavior regardless of which accounts are involved.
- **The missing-Google-Maps-key finding is now airtight**: moved from inferred (radius-search miss) to directly observed (the literal fallback coordinates on a live record) — about as concrete as it gets short of fixing it.
- **Plain connection request→accept remains frictionless** on new worker↔employer pairs (2 more formed cleanly this week).

---

## 4. Experience contrasts

- **Worker vs. employer:** unchanged — severed by the Twilio apply-gate, the sim's sole launch-blocker. Employers get a fully working toolset (clean Stripe flows, job stats, dashboards); workers browse, bookmark, and get blocked at apply every time.
- **In-network vs. out-of-network:** the *creation*-side cold-vouch gate is now proven across 5 pairing shapes. The newly-found wrinkle: for a small number of pre-fix legacy rows, the *confirm* side has no such protection — so a stranger pair can still end up with a permanent public vouch if a pending row predates the fix. Cold DMs remain intentionally un-gated (rate-limited only), a documented, deliberate contrast.
- **Basic vs. Blu vs. Blu Max — did renewal work:** Basic's one-time Stripe flow stayed clean (verified again Wed). Both subscriptions held clean all three days with no new lapse since the Nov-16 recovery — 23 days in, 19 days out from the Dec-16 renewal boundary that remains the real, still-unanswered test.

---

## 5. Recommended pre-launch punch list, ordered

1. **Move Twilio to paid** — still the one standing launch-blocker; nothing closes the marketplace loop until this ships.
2. **Set `GOOGLE_MAPS_API_KEY` on the staging Railway service** — now proven by direct record inspection, still the single highest-leverage fix available (the math it unlocks is already correct). Also backfill/re-geocode the jobs found with `null` lat/lng.
3. **Add a connection re-check to `PUT /vouches/:id/confirm`** (defense-in-depth, matching the create-route gate) and clean up the two affected legacy rows (`d5552897…` confirmed Deb→Vic, `d4417abf…` pending Tommy→Vic).
4. **Fix `/network/suggestions`'s junk filter for real** — 4 straight weeks at 60-65% junk; root cause pinned (`@*.invalid` check doesn't match realistic QA fixture emails).
5. **Fix the Trade Card/profile-slug share bug** — confirmed dead on all three runs this week, 5+ weeks stale now.
6. **Split or redesign the coauthor-invite notification gate** off the shared `notifyMentions` toggle — now 5 consecutive weekly confirmations, the latest with hard before/after numbers.
7. **Resolve the read-receipt disagreement for real** — re-tested with hard numbers on a 3rd distinct pairing with the same result; either confirm the mobile client's mark-read call is relied on as intentional, or add a server-side fallback.
8. **Keep the Dec-16 subscription-renewal boundary on the calendar** — the real test of the Nov-16 double-lapse fix is still 19 days out as of this writing; flag it for a dedicated check that week.
9. **Low-priority cleanup:** job-detail `viewCount` off-by-one vs. `/stats` (cosmetic); Trade Card's meaningless-but-valid 200 for employer accounts (minor UX polish); drop "Heavy Equipment Operator" from the active watchlist.
10. **Re-verify stale carryover items not touched in 2+ weeks:** malformed-job-id 500, `isFeatured` full sort-order behavior, duplicate `profile_nudge`, idempotency keys on `POST /jobs`/`POST /messages`, `plan` branded label, `PUT /settings/notifications` strict mode, job seed/title hygiene.

*Next run: continue the Google Maps key / `/network/suggestions` / Trade Card watchlist items on their own themed days, re-test coauthor-invite suppression and job-detail viewCount on their next due dates, and start counting down to the Dec-16 subscription-renewal boundary.*

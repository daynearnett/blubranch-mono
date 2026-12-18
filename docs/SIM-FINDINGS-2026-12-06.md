# BluBranch pre-launch tester-agent simulation — weekly findings

**For:** Dayne + Balint · **Sim window:** Nov 30 – Dec 4, 2026 (3 monitor runs: Mon/Wed/Fri) · **Compiled:** 2026-12-06
**Coverage:** 3 of 3 scheduled monitor runs, all present on `sim-logs` with no recovery needed (2026-11-30, 2026-12-02, 2026-12-04). Previous one-pager: `docs/SIM-FINDINGS-2026-11-29.md` (Nov 23–27 window).

---

## 1. Top findings this week, ranked by severity

### 🔴 Launch-blocker
1. **Marketplace loop still never closes — Twilio/apply gate blocks every apply.** All three workers hit the identical `403 ProfileIncomplete` (`missing:[phone,photo]`, "Crews hire faces, not blank circles") on every apply attempt, all three days. Zero applications have ever completed in this sim's history. Unchanged.

### 🟠 Should-fix
2. **Legacy cold-vouch confirm-route gap — still unaddressed, now reconfirmed 3 of 3 days.** The confirmed Deb→Vic vouch (`d5552897…`) remains live and public on Vic's trade-card, crediting a connection that never existed. No connection re-check has been added to `PUT /vouches/:id/confirm`. One week old, no fix shipped.
3. **`GOOGLE_MAPS_API_KEY` missing — reconfirmed Wed with a sharper data point.** A job Hank created *fresh that day*, with a full Columbus street address on input, came back `lat:null, lng:null` immediately — not even the Chicago-fallback point. Both known failure modes (stale fallback point on older jobs, null point on new ones) are now visible side by side, on jobs created months apart. Still the single highest-leverage open fix.
4. **`/network/suggestions` junk filter — unchanged at 65% (13/20), now 6+ consecutive weeks.** Identical offending roster every single check (`"Bob The builder "` dup, `Cmp Probe`, `Verify Owner`, etc.). Root cause (the `.invalid` email check missing realistic-looking QA fixtures) remains unfixed.
5. **Public profile `slug`/Trade Card share — still dead, now confirmed on two separate accounts (Ray and Vic), not just one.** `slug: null` every time. Rules out "account-specific" as an excuse.
6. **Coauthor-invite notifications suppressed by the shared `notifyMentions` pref — 6th consecutive weekly confirmation, strongest evidence yet.** Monday: went beyond the flat unread-counter check and pulled Tommy's full `/notifications` list — the coauthor-invite row is **absent entirely**, not just uncounted. Unaddressed.
7. **Read-receipt timing — reconfirmed on a 4th distinct pairing (Hank→Tommy DM, Friday).** A plain `GET` on the conversation never clears unread count; only the explicit `PUT .../read` does. Same server-side contract every time since Nov 13.
8. **`planLabel` branding fix confirmed narrow.** The `planLabel` field spotted last week on `GET /payments/subscription` does **not** appear on `GET /jobs/:id` or `GET /users/me/jobs` — job-listing surfaces (including an employer's own dashboard) still show only the bare internal slug (`pro`, `unlimited`, `basic`). Watchlist item #17 is only partially closed.

### 🟢 Polish
9. **NEW: "Today's Headline" served all three employers a sponsored/advertorial link with no "Sponsored" label**, sourced from Construction Dive's `/spons/` path rather than editorial. Not a crash, just a content-trust gap — a worker skimming the card has no way to tell it's a vendor placement.
10. **Job-detail `viewCount` lags `/stats.totalViews` by exactly one request — now has the cleanest reproduction yet** (Wed: a deliberate 5-view, 3-checkpoint test, exact 1-unit lag every time). Cosmetic; nobody's blocked.

### ✅ Recommend closing
- **Malformed job id (`GET /jobs/<garbage>`) → raw Prisma 500 — 3rd consecutive clean `400` in a row** (accidental Nov 27, deliberate Dec 2, deliberate Dec 4). **Recommend moving this from "likely fixed" to fully FIXED.**

---

## 2. Regression scorecard vs. the 2026-11-29 findings-doc watchlist

| # | Issue | This week's verdict |
|---|-------|----------------------|
| 1 | Cold vouch allowed (no connection required) — *creation* | **FIXED, further reconfirmed** — Friday's Hank→Tommy attempt (6th distinct pairing shape, first employer-initiates-on-worker direction) still cleanly `403 NotConnected`. |
| 2 | Marketplace loop never closes (Twilio gate) | **STILL-BROKEN, unchanged** — confirmed all three days, identical gate and copy. |
| 3 | `/network/suggestions` QA/duplicate junk | **STILL-BROKEN, unchanged** — 65% (13/20) every check this week. |
| 4 | Crew Post `viewerCoauthorStatus` missing from `/feed` | **FIXED, holding** — Monday's fresh Ray→Tommy crew post rendered correctly on both `/posts/:id` and `/feed`. |
| 5 | Public profile `slug`/Trade Card share dead | **STILL-BROKEN, reconfirmed on 2 accounts** (Ray + Vic, Friday) — `slug:null` both. |
| 6 | Default `/jobs` feed location-blind (missing Google Maps key) | **STILL-BROKEN, reconfirmed with a new data point** (Wed) — a brand-new job landed `null/null` immediately on creation. |
| 7 | Malformed job id → raw Prisma 500 | **RECOMMEND CLOSING AS FIXED** — 3rd consecutive clean `400` (Dec 2, Dec 4), no 500 in three tries. |
| 8 | Notification lifecycle drift | **STILL CLOSED** — full 6-account GET+PUT read-all round trip clean all three days. |
| 9 | Read-receipt timing (GET doesn't mark read) | **STILL-BROKEN, reconfirmed** — 4th distinct pairing (Friday), identical contract. |
| 10 | Stale vouch-confirmation backlog / no decline path | Superseded — tracked as the confirm-route connection-check gap (item below). |
| 11 | `isFeatured` silent no-op | **NOT-RE-TESTED** this week. |
| 12 | Duplicate real-named accounts in search | **STILL-BROKEN** — tracked with #3. |
| 13 | Duplicate `profile_nudge` notifications | **NOT-RE-TESTED** this week. |
| 14 | `pay_highest` featured-tiebreak visibility | Resolved as not-a-bug previously; not reopened. |
| 15 | `pay-insights` trade-slug param no-op | **NOT-RE-TESTED** in that exact form; general pay-insights floor behavior reconfirmed clean Wed (`n:14`/`n:5`/`n:2,insufficient`). |
| 16 | No idempotency key on `POST /jobs`/`POST /messages` | **NOT-RE-TESTED** this week. |
| 17 | `plan` returns internal slug not branded name | **PARTIALLY FIXED, scope confirmed narrow** — `planLabel` present on `/payments/subscription` only; job-detail and employer job-dashboard still show the bare slug. See top finding #8. |
| 18 | `PUT /settings/notifications` silently strips unknown keys | **NOT-RE-TESTED** this week. |
| 19 | Inconsistent id-field naming across routes | **FIXED, holding** — not re-hit this week, no regression reported. |
| 20 | Job trade/title mismatch (seed data) | **NOT-RE-TESTED** this week. |
| 21 | Zero job postings for plumber trade | **CLOSED, holding** — Wed reconfirmed 2 live Columbus plumber listings, no re-seed needed, 2+ weeks stable. |
| 22 | Stale persona-briefing / `sim-logs` lagging `main` (methodology) | **NOT-RE-TESTED** this week — no commit-hash drift check logged in any of the three runs. |
| Coauthor-invite suppressed by `notifyMentions` | **STILL-BROKEN, 6th consecutive week, strongest evidence yet** — Monday's full `/notifications` list pull shows the invite absent entirely. |
| Employer subscription same-day double-lapse (Nov 16) | **HOLDING CLEAN** — both `active`, `currentPeriodEnd: 2026-12-16`, now 12 days out from the real boundary test as of Friday. |
| Cold-DM non-gate (not a bug) | Not retouched this week; stands as documented. |
| Legacy pre-fix cold vouches confirmable past the Nov-8 gate (confirm-route gap) | **STILL-BROKEN, unaddressed, reconfirmed all 3 days** — no fix shipped in a week. |
| Worker↔employer cold-vouch break-in pairing shape | **NEW-THIS-WEEK pairing, gate holds** — Friday's Hank→Tommy (employer→worker) is the 6th distinct shape tried; clean `403` every time regardless of role direction. |
| Job-detail `viewCount` lags `/stats` by one request | **STILL-BROKEN, now with the cleanest reproduction yet** — Wed's 3-checkpoint deliberate test shows an exact, consistent 1-unit lag. |
| Toolbox Talk streak resets to 0 under Mon/Wed/Fri cadence | Not a bug — reconfirmed Monday as expected product behavior. |
| "Heavy Equipment Operator" zero-view listing | Dropped from watchlist per last week's recommendation; not touched. |
| NEW THIS WEEK | "Today's Headline" surfaces unlabeled sponsored/advertorial content | **NEW FINDING, polish** — see top finding #9. |

**Tally:** 1 recommend-closing-as-FIXED (malformed job id), 3 FIXED/holding (cold-vouch creation gate, crew-post `/feed` field, id-field naming), 1 CLOSED-holding (plumber postings), 1 STILL-CLOSED (notification lifecycle), 1 HOLDING-CLEAN (employer subscriptions), 8 STILL-BROKEN-unchanged-or-strengthened (Twilio gate, `/network/suggestions` junk, Trade Card/slug, Google Maps key, read-receipt timing, coauthor-invite suppression, legacy-vouch confirm gap, viewCount lag), 1 PARTIALLY-FIXED (`planLabel` branding, scope narrowed), 1 NEW finding (sponsored-content headline), 1 new-pairing-shape-confirms-gate-holds, 7 NOT-RE-TESTED (isFeatured sort order, duplicate `profile_nudge`, pay-insights trade-slug param, idempotency keys, notification-settings strict mode, job seed/title hygiene, sim-logs/main drift check).

---

## 3. What worked well this week

- **The crew-post mechanic (create → pending invite → accept → render everywhere) is rock solid** — every step behaved exactly as designed on both the single-post read and the feed (Monday).
- **The full social loop — connection request → accept → DM — worked with zero friction on a brand-new pairing**, correct notifications firing on both sides at each step (Friday).
- **Vouches between a fresh, genuinely-connected pair went end to end cleanly** — claim, pending-list surfacing with pre-filled context, confirm, and both notification types (Friday).
- **The cold-vouch *creation* gate held on its 6th distinct pairing shape**, for the first time with an employer initiating on a stranger worker — the gate doesn't care about role or direction.
- **Payments remains the most reliable surface in the app** — a fresh Basic ($19) one-time Stripe flow went through with zero friction end-to-end (Wednesday), and both employer subscriptions continue holding clean, now 12 days out from the Dec-16 renewal-boundary test.
- **Two long-standing "informal evidence only" items got deliberate, rigorous re-tests this week and came out the other side with much stronger data**: the `viewCount`/`totalViews` lag is now a clean, fully reproducible 1-unit offset at every checkpoint, and the malformed-job-id check is 3/3 clean `400`s — strong enough to recommend closing outright.
- **Toolbox Talk's copy continues to read like a real trade foreman**, not boilerplate trivia.

---

## 4. Experience contrasts

- **Worker vs. employer:** unchanged — severed by the Twilio apply-gate, the sim's sole launch-blocker. Employers get a fully working toolset (clean Stripe flows, job stats, dashboards, now a branded plan label on their subscription screen); workers browse, bookmark, and get blocked at apply every time, with zero completed applications in the sim's entire history.
- **In-network (w1/w2) vs. out-of-network (w3's hub position, and this week's fresh strangers):** the cold-vouch *creation* gate now holds across 6 distinct pairing shapes in both directions (worker→employer and, new this week, employer→worker). The *confirm*-path gap found last week remains open and unaddressed — a pre-fix legacy pending vouch between genuine strangers can still render as a live, public credibility claim. Fresh connected pairs (Nina→Hank vouch, Hank→Tommy connection+DM) continue to work with zero friction end to end.
- **Basic vs. Blu vs. Blu Max — did renewal work:** Basic's one-time Stripe flow stayed clean (reconfirmed Wednesday, zero friction). Both subscriptions (Deb/Blu, Vic/Blu Max) held `active` with `currentPeriodEnd: 2026-12-16` across all three runs, now 12 days out from that boundary. **The actual renewal has not happened yet** — this remains the real, still-unanswered test, and it's close enough now to warrant a dedicated check on or shortly after Dec 16.

---

## 5. Recommended pre-launch punch list, ordered

1. **Move Twilio to paid** — still the one standing launch-blocker; nothing closes the marketplace loop until this ships.
2. **Set `GOOGLE_MAPS_API_KEY` on the staging Railway service** — now reconfirmed with a sharper data point (fresh jobs land `null/null`, not even the fallback); backfill/re-geocode existing affected jobs too.
3. **Add a connection re-check to `PUT /vouches/:id/confirm`** — one week old, unaddressed, confirmed live and public on Vic's profile all three runs this week.
4. **Fix `/network/suggestions`'s junk filter for real** — now 6+ straight weeks at ~65% junk; root cause already pinned in code.
5. **Fix the Trade Card/profile-slug share bug** — confirmed dead on two separate accounts this week, 6+ weeks stale.
6. **Split or redesign the coauthor-invite notification gate off the shared `notifyMentions` toggle** — 6 consecutive weekly confirmations, the latest showing the invite is entirely absent from the notification list, not just uncounted.
7. **Resolve the read-receipt disagreement for real** — reconfirmed on a 4th distinct pairing with identical results; either confirm this is an intentional client-side contract or add a server-side fallback.
8. **Finish the `planLabel` branding sweep** — currently only on the subscription-status endpoint; job detail and the employer's own job-dashboard list still show the raw internal slug.
9. **Mark the calendar for Dec 16** — the real test of the Nov-16 double-lapse fix (subscription renewal) lands in ~10 days from this report; flag for a dedicated check that week.
10. **Low-priority cleanup:** close out the malformed-job-id item as FIXED (3/3 clean); label or filter sponsored/advertorial content on the "Today's Headline" card; job-detail `viewCount` off-by-one vs. `/stats` (cosmetic, now has a clean repro if anyone wants to fix it).
11. **Re-verify stale carryover items not touched in 2+ weeks:** `isFeatured` full sort-order behavior, duplicate `profile_nudge` notifications, idempotency keys on `POST /jobs`/`POST /messages`, `PUT /settings/notifications` strict-mode stripping, job seed/title hygiene, and the sim-logs/main commit-drift methodology check (not logged at all this week — worth confirming it's still being done).

*Next run: continue the Google Maps key / `/network/suggestions` / Trade Card watchlist items on their themed days, close out the malformed-job-id item, and start the Dec-16 subscription-renewal countdown in earnest — it's now the nearest-term real test on the board.*

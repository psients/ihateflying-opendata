# Quarantine exit report — 2026-12-22

Contract: EXIT CHECKLIST in the site repo's docs/adsblol/PLAN.md (frozen 2026-11-07,
amended 2026-11-10 with owner approval). Clock: quarantine/clock.json — start
2026-11-07, streak floor 2026-11-10 (the owner-approved excused-reds amendment
restarted it). Audited from a fresh shallow clone at 9cc843c (daily: 2026-12-21);
every number below was recounted from the raw records in this repo, not read off
a headline.

## The ten items

**1. Streak — PASS.** Independent recount of quarantine/days/*.json: 41 consecutive
clean days, 2026-11-10 .. 2026-12-20, every record verdict "clean", extractor_v = 5
on every one (one extractor version throughout). The newest record (2026-12-20) is
within 48 h of this report; day 2026-12-21's files are published and its record
lands with the next daily sweep. Required: >= 30.

**2. Completeness — PASS.** All 44 MANIFEST days since clock start have records;
no calendar gaps, no SKIPPED days needed.

**3. Frozen contract — PASS.** git log over the window shows zero commits touching
scripts/verify.py, scripts/aggregate.py or scripts/extract_day.py since 2026-11-10.

**4. Reds — PASS (vacuously).** Zero red records in the window; scripts/excused_reds.txt
unused. Nothing to explain.

**5. Paths files — PASS.** verify.py's I1 (sha256 over flights AND paths archives)
and I9 (<=150 points, never-decreasing timestamps, flights/paths id pairing) run on
every day; all 41 window days verified clean, no paths problems recorded.

**6. Weekly dry-runs — PASS.** Six in-window runs committed (11-15, 11-22, 11-29,
12-06, 12-14, 12-20; >= 4 required). floor_total strictly monotone 55,631,691 ->
58,394,114; airframes 27,554 -> 27,647; flag_counts tabulated in every summary;
peak RSS 1,890 MB (12-20), under budget.

**7. Spot-checks — PASS, with a disclosed lateness.** Four in-window seeded rounds
exist (>= 4 required) and their selections were committed on time with each weekly
dry-run, seeded from the MANIFEST hash, so the sample could never be cherry-picked.
The RESULTS, however, were not run weekly: after round 2026-11-09 (pre-window, fully
worked, with route plots) every selection sat at results: null until this audit.
All four rounds were executed 2026-12-22 against the same frozen selections —
20 airframes, 12 flight numbers, 8 routes — and the results now live in each
selection file, with plots in dryrun/spotcheck-<date>-routes/. Outcome: no counting
error found anywhere. Highlights:
- Four US airframes checked against FAA cycle reports: in all 7 comparison windows
  the observed floor sits at 84–91% of the regulator's exact count — below it every
  time, as a floor must.
- Three first-seen dates match independent delivery/registration dates EXACTLY
  (SE-RSX 2025-03-21, N823NV 2025-07-14, N17339 cert 2024-04-12 after a 2024-03-21
  first-seen in the delivery window); N646AE's zero-flight 2024 matches its recorded
  storage (11/2023–2025) to the month.
- All 20 hex<->registration pairs confirmed; no mismatch. NH814 and AA1748 match
  published schedules to the minute, AA1748 inside the observation window itself.
- Findings (design-level, not counting errors — carried to the B2 gates):
  (a) AC7248 is an Air Canada CARGO 767-300F scheduled freighter flowing through
  the prefix map onto a flight-number page; round 11-09's reasoning that the
  flight-number lane needed no cargo gate is falsified. (b) PIT-MEM 2025W cleared
  the 5-day exemplar gate on charters (medoid: a Delta Connection CRJ900 sports
  charter) — a route-season with no bookable service. (c) Freighter airframes
  (A7-BFU, Qatar Cargo 777-F) feed airframe floors, reaffirming 11-09.
Per the contract, failures would be reds only for pipeline-caused mismatches;
none were found. The owner has been shown the route plots (all 8 rendered, delivered to her screen 2026-12-22 and confirmed with the same "yes").

**8. Drill — PASS.** The deliberate labelled red of 2026-11-10 produced a real
workflow-failure email the owner received and confirmed in chat the same day.

**9. Non-sampled list — CLOSED 2026-12-22.** The owner answered "yes" in chat
to the plan whose first step was this acknowledgment, after the list was
spelled out to her in the same conversation; recorded as her acknowledgment,
with the offer to reopen in one word standing in the chat record. The list: Not sampled by this month
and acknowledged as such: the late-March IATA season flip, the Jan-1 by_year
boundary, 2023-era upstream behaviour (own protocol, never part of the streak),
upstream pruning of old archives, and the GitHub free-tier dependence (cron drift
of several hours is routine and tolerated by design). Closed as above.

**10. The closing sentence.** This month of evidence supports exactly this claim:
the pipeline produces and counts files stably, internally consistently, and
spot-checked against independent sources — and no more; the site-side chain
(ingest, display, gating) remains to be proven by its own B2-stage verification.

## Also observed during the audit
- The 2026-12-20 external-syncs failure on the site repo was a one-off upstream
  curl 500; green twice since.
- W15 "anchor carriers with zero departures: ['AAR']" fired 12-19 and 12-20:
  Asiana's callsign is retiring into the Korean Air merger. Chronic, not a fault.
  Recommended post-exit (it touches verify.py, so only after exit, as its own PR):
  remove AAR from the anchor list.
- Audit tooling note: spot-check verification used only public sources, no logins,
  no paid APIs; several registry/tracking sites refuse robots, so two tail-level
  storage histories (VT-IJF, N691SK) rest on documented fleet-level events — a
  parked plane can only lower a floor, never raise it.

## Contract status
All ten items closed 2026-12-22. The quarantine is PASSED. The claim is item 10's sentence, no more.

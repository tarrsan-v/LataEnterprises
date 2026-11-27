# Lata Enterprises — Load Test Report

**Site tested:** https://gleeful-speculoos-94864e.netlify.app
**Tool:** k6 v0.57.0
**Date:** 27 November 2026
**Test machine:** this assistant's VM (shared 1.5 CPU, 6 GB RAM) — a single
small machine driving all the traffic. Read the verdict with that in mind.

## Vercel status — read first

These measurements were made against the **same files deployed on Netlify**.
There is **no Vercel deployment yet**, so no Vercel load test was run and
none of the numbers below are Vercel measurements. A Vercel load test can
only run after the site is deployed to Vercel (even a preview deployment on
the `*.vercel.app` link is enough). When that exists, run the same
progressive test (50 → 100 → 250 → 500) against the preview link, keep it
bounded (the whole test below used ~446 MB), and check Vercel's usage
dashboard before and after. Vercel's fair-use rules allow testing your own
deployment; do not run open-ended stress tests against Vercel's
infrastructure. Do not claim 500-user performance on Vercel until that
test is actually run.

## Method

Each virtual user (VU) loads the homepage HTML (`/`, 67 KB) and the hero
poster image (`/assets/poster-hero.webp`, 65 KB), then waits 1 s — a
realistic think time between page views. Four separate runs, one per level,
each 40 s (10 s ramp-up, 20 s hold, 10 s ramp-down). A fifth run tested
video loading: 50 VUs each downloading the hero video
(`/assets/video-temple-1.mp4`, 806 KB) once, 30 s total.

Total data transferred by all five runs: ~446 MB — well inside Netlify's
free Starter allowance of 100 GB/month. No 429 (rate-limit) responses were
seen at any level, and the test was stopped well short of anything that
could trouble Netlify's infrastructure.

## Results

| Concurrent users | Requests | Failed | Checks passed | Avg | Median | p90 | p95 | Max |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 50 | 1,068 | 0.000% | 1,068 / 1,068 | 0.97 s | 0.99 s | 1.21 s | 1.27 s | 1.63 s |
| 100 | 1,162 | 0.000% | 1,162 / 1,162 | 2.16 s | 2.39 s | 2.73 s | 2.93 s | 3.39 s |
| 250 | 1,094 | 0.000% | 1,094 / 1,094 | 6.55 s | 6.59 s | 8.36 s | 8.92 s | 13.65 s |
| 500 | 1,040 | 0.000% | 1,040 / 1,040 | 11.66 s | 12.14 s | 14.28 s | 15.05 s | 28.91 s |
| Video, 50 users | 190 | 0.000% | 190 / 190 | 5.80 s | 6.38 s | 10.10 s | 10.51 s | 12.77 s |

Zero 404s, zero 500s, zero timeouts and zero failed requests at every level.
Every request returned HTTP 200.

## Verdict — read this carefully

**Availability at 500 concurrent users: PASS.** The site stayed up and
answered every request at all four levels. Netlify's CDN did not fail,
rate-limit or drop a single request.

**Fast responses at 500 concurrent users: NOT DEMONSTRATED.** Response times
rose steeply with concurrency (p95 1.27 s → 15.05 s). The evidence points to
this test machine, not Netlify, as the bottleneck:

- The data rate from this VM capped at ~1.7 MB/s in the main runs and
  ~4.2 MB/s in the video run — a small shared VM's network ceiling.
- Request time was dominated by *receiving* the bytes (download), not by
  waiting for the server: at 50 users, ~609 ms of the ~967 ms average was
  receiving, ~358 ms waiting.
- The total request count stayed flat (~1,040–1,162) at every level even
  though concurrency rose 10× — because each iteration simply took longer
  on this machine, not because the server queued or rejected anything.
- A static site on Netlify's CDN is built for far more than 500 concurrent
  visitors; a 12× slowdown on a static 67 KB page is not a CDN behaviour.

So do **not** read the 15 s p95 at 500 users as "the site is slow for 500
people". It is what one small test machine measured while saturating its own
network. A true capacity number needs a distributed load generator (several
machines in different regions, or a cloud load-testing service). What this
test does prove is that the site does not break, error or go down at 500
simultaneous visitors.

## What was NOT tested

- **Vercel — NOT TESTED.** No Vercel deployment exists yet. All numbers
  above are Netlify measurements of the same files. A Vercel load test
  must be run after the first Vercel deployment.
- Vercel plan limits (bandwidth cap, request cap) — the plan was not
  verified from the account; see `HOSTING-PLAN-REPORT.md` for the
  published limits.
- Real browsers (JavaScript execution, rendering, video playback under
  load) — k6 requests the files; it does not run the page.
- Geographic spread — all traffic came from one machine in one region.
- Sustained load — each level held for 20 s only; a longer soak test was
  not run.

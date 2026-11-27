# Lata Enterprises — Performance Report (Vercel build)

**Date:** 27 November 2026
**Site:** the same files as the protected Netlify build, re-packaged for
Vercel. Vercel serves static files from its global Edge Network (CDN).
**Timing note:** the live timings below were measured against the identical
build on Netlify (gleeful-speculoos-94864e.netlify.app) from this
assistant's VM. No Vercel deployment exists yet, so no Vercel timings have
been measured — Vercel's CDN is comparable for a static site, but the
numbers below are Netlify measurements, not Vercel measurements.

## Page weight (actual, measured from the files)

| Asset group | Size | Notes |
|---|---|---|
| `index.html` | 66 KB | Single page, all sections |
| Images (WebP, what the page loads) | 1.41 MB | 17 WebP files; original JPG/PNG files (2.0 MB) are kept in the ZIP as fallback but are not loaded by the page |
| Videos (MP4) | 2.07 MB | 3 videos, re-encoded, video-only (no audio track) |
| **Full page if everything loads** | **~3.55 MB** | Only reached when a visitor scrolls through every section |
| JavaScript | ~116 KB | GSAP 3.12.5 (72 KB) + ScrollTrigger (43 KB) from cdnjs, now with SRI |
| Fonts | external | Cormorant Garamond + Jost from Google Fonts |

What a visitor actually downloads on first view is far less than 3.55 MB:
only the hero video preloads; the Temple and Craftsmanship videos load when
scrolled into view and pause off-screen; below-fold images are lazy-loaded.
A typical first view (HTML + hero poster + hero video + logo + fonts) is
roughly **1.0 MB**.

## Live-site timing (Netlify, same files — for reference)

| Check | Result |
|---|---|
| First cold hit (CDN miss) | 200 in 1.68 s (TTFB 1.48 s) |
| Warm hits (3 runs) | 200, TTFB 1.37 s / 1.18 s / 0.86 s, total 1.66 s / 1.57 s / 1.14 s |
| All assets spot-checked | 200 (logo, founder WebP, Saree Bag WebP, hero video) |

TTFB around 1 s from this VM is the network path to the CDN edge, not the
server: the HTML is 67 KB and the CDN serves it from the edge. A visitor on
a fast connection near an edge node will see a lower number. Vercel's Edge
Network behaves the same way for a static site.

## Optimisations in place (kept)

- **Vercel global CDN delivery:** automatic for every deployment — static
  files are served from edge nodes near each visitor. No configuration
  needed.
- **Static asset caching:** `vercel.json` sets `/assets/*` to
  `public, max-age=86400, must-revalidate` (1-day browser cache). HTML is
  always fresh (Vercel default). Filenames are not content-hashed, so a
  longer cache would risk stale images after an update.
- **Image optimisation:** photos converted to WebP (page loads WebP;
  JPG/PNG originals kept as fallback). No `next/image` or Vercel Image
  Optimization is used — there is no framework, and the images are already
  pre-optimised, so no image-transformation quota is consumed.
- **Video optimisation:** 3 videos re-encoded to 2.07 MB total, video-only,
  with posters. Only the hero video preloads.
- **Lazy loading:** below-fold images use `loading="lazy"` and
  `decoding="async"`; below-fold videos load on scroll (IntersectionObserver)
  and pause off-screen.
- **Responsive images:** catalogue and collection images use WebP at
  display size; the hero media is 9:16 and shows the complete frame on
  mobile and laptop (no cropping).
- **Code splitting / reduced JS:** the page's own script is one small inline
  block (~10.6 KB). The only libraries are GSAP + ScrollTrigger from the
  cdnjs CDN. There is no framework bundle, no build output, no hydration.
- **Optimised fonts:** Google Fonts (Cormorant Garamond + Jost) with
  `display=swap` so text renders while fonts load.
- **Efficient rendering / fewer requests:** a single HTML file means one
  document request; a full visit makes roughly 10–20 requests total
  (HTML, ~8–10 images, 1–3 videos, 2 scripts, 2 font stylesheets).

## Not done (recommendations, not changes)

- **Self-host the fonts.** Google Fonts is an extra third-party dependency
  and an extra DNS + TLS round trip. Self-hosting Cormorant Garamond + Jost
  would remove it, but it is a bigger change and was not requested; the CSP
  already allows only the two Google Fonts hosts.
- **Content-hashed filenames** would allow year-long asset caching. Not
  done — it would require renaming every asset reference in the page.
- **Lighthouse score — NOT TESTED.** No headless browser is available here,
  so no Lighthouse / Core Web Vitals numbers are claimed. Run Lighthouse on
  the deployed `*.vercel.app` link after the first deploy.

## Load-test summary

Full results in `LOAD-TEST-REPORT.md` (measured on Netlify, same files):
0 failed requests at 50, 100, 250 and 500 concurrent users and in the
50-user video test — the site stayed up at every level. Response times rose
with concurrency (p95 1.27 s at 50 → 15.05 s at 500), and the bottleneck
is this test machine's own network, not the host: the data rate from this
VM capped at ~1.7–4.2 MB/s while the host returned every request with a
200. A Vercel load test can only run after a Vercel deployment exists.

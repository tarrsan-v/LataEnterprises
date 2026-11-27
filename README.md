# Lata Enterprises — Website (Vercel-ready)

Premium single-page website for Lata Enterprises, Erode, Tamil Nadu.
Fancy bags, jute bags, customised bags and return-gift bags — since 1998.
Live domain (once connected): https://www.thelata.com

This package is the same website as the protected Netlify build, re-packaged
for Vercel. **Nothing in the design, content, images, videos or functionality
changed.** The only differences are the hosting config files: Vercel uses
`vercel.json`; the Netlify `_headers` and `_redirects` files are not used by
Vercel and are not in this package.

## What is in this package

- `index.html` — the complete website (one self-contained page; all sections:
  Home, Collections, Catalogue, Gifting Services incl. Fabrics, Temple,
  Craftsmanship, Materials, Why Choose, About, Founder, Group, Contact,
  Footer).
- `assets/` — all images (WebP, with the original JPG/PNG files kept alongside)
  and the three product videos (compressed, web-optimised MP4).
- `vercel.json` — Vercel configuration: security headers (HSTS, CSP,
  nosniff, frame deny, Referrer/Permissions policies), asset caching, and
  the single-page fallback rewrite.
- `.env.example` — no environment variables are required; see the file.
- `README.md` — this file.
- `GODADDY-DNS-GUIDE.md` — exact DNS records for www.thelata.com.
- `HOSTING-PLAN-REPORT.md` — Vercel Hobby vs Pro, limits, and the
  commercial-use question (read this before deploying).
- `SECURITY-AUDIT-REPORT.md` — the full security audit for this build.
- `PERFORMANCE-REPORT.md` — page weight, caching, and what is optimised.
- `BANDWIDTH-ESTIMATE.md` — monthly bandwidth for 1,000 / 10,000 / 50,000
  visits and the 500-visitor load-test estimate.
- `LOAD-TEST-REPORT.md` — load-test measurements (run against the same
  files on Netlify; a Vercel test needs a deployment first — see the file).

## Architecture (what this site is)

- **Pure static HTML/CSS/JS.** One `index.html`, one inline `<script>`,
  local images and videos, two CDN libraries (GSAP 3.12.5 + ScrollTrigger)
  and Google Fonts.
- **No framework.** Not React, not Vite, not Next.js. No `package.json`,
  no build step, no server, no database, no API routes, no serverless
  functions, no cookies, no forms.
- **Build command: none. Output directory: none (the project root).**
  Framework preset in Vercel: **Other**.
- **No environment variables are needed.** There is nothing secret to
  configure — no API keys, no database passwords, no tokens.

## Deploy on Vercel (step by step)

Vercel has no ZIP upload. Deploy through GitHub:

1. **Put this folder in GitHub.** The clean way is GitHub Desktop (the
   browser upload flattens folders and has broken this project twice):
   - In GitHub Desktop: File → Clone Repository → clone
     `prajeshkanth01-0206/lata-enterprises-website`.
   - Delete everything inside the cloned folder, copy the contents of
     THIS package into it (so `index.html` and `vercel.json` sit at the
     top level, with `assets/` beside them).
   - Commit and push to `main`.
2. **Import in Vercel.** vercel.com → Add New → Project → Import the
   `lata-enterprises-website` repository. Team: EinsTechgen (existing).
   - Framework Preset: **Other**
   - Build Command: leave empty
   - Output Directory: leave empty
   - Install Command: leave empty
   - Root Directory: `./`
   - Environment Variables: none
3. Click **Deploy**. Vercel gives you a `*.vercel.app` link. Check the
   site on that link first — do not connect the domain yet.
4. **Check the preview deployment** (see "After deploying" below).
5. **Only then, with your approval**, connect the domain — see
   `GODADDY-DNS-GUIDE.md`. Do not change GoDaddy DNS before this point.

If you already have a Vercel project for this site (`lata-enterprises-website`
or `lata-enterprises-website-cife`), import the repo into that project
instead of creating a third one — or delete the duplicate first.

## After deploying — check these on the live link

1. Open the site and confirm the Fabrics section, photos and videos load.
2. Check the response headers (browser DevTools → Network → index.html):
   you should see `Content-Security-Policy`, `X-Frame-Options: DENY`,
   `X-Content-Type-Options: nosniff` and `Strict-Transport-Security`.
   Vercel also forces HTTPS automatically.
3. Open a made-up path such as `/no-such-page` — it should show the
   homepage (SPA fallback). Open `/assets/no-such-file.jpg` — it should
   still be a real 404.
4. Tap one Call Now button and one email button on a real phone to confirm
   the dialler and mail app open.
5. Open the mobile menu on a real phone (the menu button could not be
   tested from here).

## Contact actions on the page

- Every Call button and phone number: `tel:+919894488870`
- Every email button: `mailto:thelataerode@gmail.com`
- Instagram: https://www.instagram.com/the_lata_erode/
- Facebook: https://www.facebook.com/share/1Fd47KAmmG/

## If you ever edit the inline script

The CSP allows the page's inline `<script>` by its exact SHA-256 hash.
If you edit that script, recompute the hash and update `vercel.json`:

```
python3 -c "import hashlib,base64,re; b=re.findall(rb'<script>(.*?)</script>', open('index.html','rb').read(), re.S)[0]; print(base64.b64encode(hashlib.sha256(b).digest()).decode())"
```

Then replace the `sha256-…` value in the `script-src` part of
`vercel.json`. If you skip this, the script will stop running.

## What this package does NOT do

- It does not connect the domain or publish anything to www.thelata.com.
  The domain still points at the GoDaddy parked page until DNS is changed
  from GoDaddy (see `GODADDY-DNS-GUIDE.md`).
- It does not add a backend, a form handler, analytics or any paid service.
- It does not upgrade your Vercel plan. Read `HOSTING-PLAN-REPORT.md`
  before choosing Hobby or Pro.

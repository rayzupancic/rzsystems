# rzsystems.com

One-page static site for RZSystems — cybersecurity consulting for construction companies. Plain HTML/CSS, no build step.

## Files

- `public/index.html` — the entire site (CSS embedded, logo inlined in the header)
- `public/favicon.svg` — hex RZ mark, used as the favicon
- `public/logo.svg` — full logo for light backgrounds (print, invoices, proposals)
- `public/logo-dark.svg` — full logo for dark backgrounds
- `wrangler.jsonc` — Cloudflare Workers config; serves `public/` as static assets

## Deploy (Cloudflare Workers + GitHub)

The Cloudflare Worker `rzsystems` is connected to github.com/rayzupancic/rzsystems. Every push to `main` redeploys automatically.

- Build command: blank. Deploy command: `npx wrangler deploy`.
- Custom domains `rzsystems.com` and `www.rzsystems.com` are attached in the Worker's Settings → Domains & Routes.

## Things to update before launch

- Contact email is currently `ray@rzsystems.com` (in the Contact section) — change if you use a different address.
- About section mentions your construction-industry IT background in general terms — add specifics (years, certifications, service area) as you see fit.
- No analytics included; Cloudflare Web Analytics is a one-snippet add if you want it.

# rzsystems.com

One-page static site for RZSystems — Systems & Security Consulting for construction companies. Plain HTML/CSS, no build step.

## Files

- `index.html` — the entire site (CSS embedded, logo inlined in the header)
- `favicon.svg` — hex RZ mark, used as the favicon
- `logo.svg` — full logo for light backgrounds (print, invoices, proposals)
- `logo-dark.svg` — full logo for dark backgrounds

## Deploy (Cloudflare Pages + GitHub)

1. `git init && git add . && git commit -m "Initial site"` and push to a GitHub repo.
2. In Cloudflare: Workers & Pages → Create → Pages → Connect to Git → pick the repo.
3. Build settings: framework preset **None**, build command blank, output directory `/`.
4. Add the custom domain `rzsystems.com` under the project's Custom Domains tab (DNS is automatic if the domain is on Cloudflare).

## Things to update before launch

- Contact email is currently `ray@rzsystems.com` (in the Contact section) — change if you use a different address.
- About section mentions your construction-industry IT background in general terms — add specifics (years, certifications, service area) as you see fit.
- No analytics included; Cloudflare Web Analytics is a one-snippet add if you want it.

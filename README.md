# RTSphere Platform — Case Study

A single-page case study on **RTSphere**, a live e-commerce and QR-based anti-counterfeit
verification platform I designed and built end-to-end as a freelance full-stack developer.

**🔗 Live case study:** _add your deployed link here_
**🔗 Live product:** [rtsphere.com](https://rtsphere.com)

![RTSphere case study preview](screenshots/home.jpg)

## What this is

A plain HTML/CSS page — no build step, no framework — written to walk through:

- the business problem RTSphere solves (counterfeit lubricants in the Bangladeshi market)
- the two systems I built (a Next.js storefront + a Django/React verification & admin platform)
- six real engineering problems I hit during the build, and how I solved each one — a Vercel
  response-size incident caught before it shipped, a cryptographic uniqueness guarantee, a
  flaky CI pipeline traced to a network-dependent build step, a structured-data bug search
  engines were silently misreading, a session-expiry bug, and a millimetre-precision print spec
- real screenshots pulled from the live site, and real numbers (test counts, token entropy,
  print tolerances) — nothing on the page is invented

## Why it's a separate repo

This is a portfolio artifact, not the product itself. RTSphere's actual source lives in its own
(private client) repositories; this repo exists only to host and version the case study I wrote
about building it.

## Running it locally

No dependencies, no build step — it's one HTML file.

```bash
git clone https://github.com/<your-username>/rts-showcase.git
cd rts-showcase
open index.html          # macOS
# or: python3 -m http.server 8000, then visit http://localhost:8000
```

## Deploying it

**GitHub Pages** (recommended — free, and lives right next to this README):

1. Push this repo to GitHub.
2. Repo **Settings → Pages → Source**: select the `main` branch, root folder.
3. GitHub gives you a URL like `https://<your-username>.github.io/rts-showcase/` — add it to
   the top of this README and to your resume/LinkedIn.

Any static host works just as well (Netlify, Vercel, Cloudflare Pages) — there's nothing
framework-specific here, it's one `index.html` plus a `screenshots/` folder.

## Structure

```
rts-showcase/
├── index.html          # the whole page — markup, styles, and content
├── screenshots/         # real screenshots from the live site, used in the page
└── README.md
```

## Author

**Moniruzzaman Shawon** — Full-Stack Software Engineer
[m.zaman.djp@gmail.com](mailto:m.zaman.djp@gmail.com) ·
[LinkedIn](https://linkedin.com/in/moniruzzaman-shawon-898bba418) ·
[GitHub](https://github.com/moniruzzamanshawon17)
# rtsphere-showcase

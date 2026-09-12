# Handoff: Impact Ave Marketing Website

## Overview
A one-page marketing site for Impact Ave (web/software development studio). Sections: nav, hero, services ("What We Do"), process, why-us, portfolio, contact, footer.

## About this file
`index.html` is a **self-contained, production-ready static file** — not a reference to rebuild. It bundles all HTML/CSS/JS/fonts/images inline, so it works by simply uploading it and serving it; no build step, framework, or server required. Open it directly in a browser to confirm it looks right before deploying.

The only non-static piece is the contact form at the bottom: right now submitting it just shows a "Thanks!" message in the browser — it does **not** send an email or hit any backend. See "Contact form" below to make it functional.

## How to launch it with your domain (GitHub + Vercel)

1. **Create a GitHub repo** (via Claude Code or the GitHub website), e.g. `impact-ave-website`.
2. Put `index.html` at the repo root (rename is optional, `index.html` is expected by static hosts).
3. Push it:
   ```
   git init
   git add index.html
   git commit -m "Initial site"
   git branch -M main
   git remote add origin <your-repo-url>
   git push -u origin main
   ```
4. **Import the repo in Vercel** (vercel.com → Add New Project → import from GitHub). No framework preset needed — pick "Other" or leave auto-detect; a bare `index.html` deploys as a static site with zero config.
5. Vercel gives you a `*.vercel.app` URL immediately. Confirm the site works there first.
6. **Connect your domain**: in the Vercel project → Settings → Domains → add your domain (e.g. `impactave.io`). Vercel will show you either:
   - an **A record** to point your domain's root to, or
   - a **CNAME** to point a subdomain (like `www`) to `cname.vercel-dns.com`.
   Add that record in your domain registrar's DNS settings (GoDaddy, Namecheap, Google Domains, etc.). DNS changes can take a few minutes to a few hours to propagate.
7. Once DNS verifies (Vercel shows a green check), your domain serves the site over HTTPS automatically.

Ask Claude Code to walk through any of these steps live in your terminal if you want a hand.

## Contact form
The form has no backend yet. Easiest options, roughly in order of effort:
- **Formspree / Getform / Basin** — add their endpoint as the form's `action` and set `method="POST"`; no backend code needed.
- **Vercel Serverless Function** — add an `/api/contact.ts` route that emails you (e.g. via Resend or SendGrid) and point the form's fetch call at it.
- Update `admin@impactave.io` in the file if that inbox changes.

## Design tokens
- Background: `#ffffff`; section tint / card fill: `#f4f5f6`
- Accent (brand blue, from the logo): `#2f5fef`, with a full 100–900 tint/shade ramp defined at the top of the file
- Secondary accent (sage, used sparingly): inherited from the Organic design system
- Text: `#201e1d`
- Headings: **Fredoka** (500/600/700); body: **Figtree**
- Radius: pill buttons (`999px`), cards `28px` (`--radius-lg`)

## Assets
- Logo files are inlined from the uploaded Impact Ave logo set (icon + wordmark lockup, chip recolored to white).
- Portfolio mockups (giv dashboard, Aurelia watch-review site, kids app on iPad/phone) are illustrative placeholders built for this prototype — swap in real project screenshots when available.

## Source
The editable source (before bundling) is `Impact Ave Website.dc.html` in the design project, plus `_ds/` (design system), `image-slot.js`, and `assets/` — reference those only if you want to keep iterating on the design in this tool. For shipping, `index.html` in this folder is the complete, current artifact.

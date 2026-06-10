# Weisbaum & Co — Landing Page

A single-page site for Kyle Weisbaum / Weisbaum & Co (AI Consulting & Automation).
Static HTML + CSS, no build step.

## Files
- `index.html` — the entire site (HTML + CSS, self-contained)
- `assets/headshot.jpg` — hero photo (optimized, web-ready)
- `netlify.toml` — Netlify config (caching + security headers)

## Deploy to Netlify

### Option A — Drag & drop (fastest, ~60 seconds)
1. Go to https://app.netlify.com/drop
2. Drag this whole `weisbaumco` folder onto the page.
3. Done — you get a live URL instantly (e.g. `random-name.netlify.app`).
4. (Optional) In **Site settings → Change site name** to make it cleaner.

### Option B — Netlify CLI
```bash
npm install -g netlify-cli
cd weisbaumco
netlify deploy --prod
```

### Option C — Custom domain (weisbaum.co)
After deploying: **Site settings → Domain management → Add custom domain** →
enter `weisbaum.co`, then follow Netlify's DNS instructions (point your
domain's nameservers to Netlify, or add the A/CNAME records they give you).
HTTPS is automatic.

## Swapping the hero photo
Replace `assets/headshot.jpg` with any image of the same name. The other two
headshots (smiling / arms-crossed alternate) are in the folder as the original
high-res files if you'd rather feature one of those.

## Editing content
Everything is in `index.html`. Text is plain — search for the section you want
(services, about, contact) and edit in place.

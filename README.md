# Plateau 360 × Stars Spirit Studio — Website

Homepage + design system for Plateau 360, a premium production studio
platform (music, film, photography, live production) built around the
Stars Spirit Studio infrastructure in Paris.

This is a **plain React + Vite single-page app** — no proprietary
hosting, no vendor lock-in, no backend required to run it. You own the
full source code and can deploy it anywhere that serves static files
(Cloudflare Pages, Netlify, Vercel, S3, your own server, etc.).

**Current scope:** this repo contains the homepage and the reusable
design system (typography, colors, buttons, cards, forms, modal,
toast notifications, loading/error states) that the rest of the site
will be built on. Booking flow, payments, client account, admin
dashboard and the additional SEO pages are future phases — see
"Roadmap" below.

---

## 1. Project structure

```
plateau360-website/
├── .env.example          # Environment variable template (nothing required yet — see below)
├── .gitignore
├── .nvmrc                 # Node version pin (20)
├── index.html             # Vite entry HTML — SEO meta tags, fonts, JSON-LD placeholder
├── package.json
├── vite.config.js
├── README.md               # This file
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   └── images/
│       └── README.md      # What real photography/video to add, and where
└── src/
    ├── main.jsx            # React entry point (mounts <App /> into #root)
    └── App.jsx              # Homepage + full design system (single component file)
```

## 2. Dependencies

Runtime:
- `react` ^18.3.1
- `react-dom` ^18.3.1
- `lucide-react` 0.383.0 — icon set used throughout the UI

Build tooling:
- `vite` ^5.4.8
- `@vitejs/plugin-react` ^4.3.1

No CSS framework is required — the design system is written in plain
CSS (CSS custom properties + component classes), injected once from
`src/App.jsx`. No Tailwind, no CSS-in-JS library, no external UI kit.

## 3. Environment variables

**None are required to build or run the current homepage.** There is
no backend call, no payment integration and no analytics wired in
yet. `.env.example` documents the variables that upcoming phases
(contact form backend, Stripe, analytics) will need — copy it to
`.env` only once you actually implement those pieces.

## 4. Running locally

Requirements: Node.js 18+ (Node 20 recommended — see `.nvmrc`) and npm.

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server (hot reload)
npm run dev
# → open http://localhost:5173

# 3. Build a production bundle
npm run build
# → output goes to /dist

# 4. Preview the production build locally
npm run preview
```

## 5. Deploying with GitHub + Cloudflare Pages

### Step A — Push this project to GitHub

```bash
cd plateau360-website
git init
git add .
git commit -m "Initial commit: Plateau 360 homepage + design system"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

### Step B — Connect the repo to Cloudflare Pages

1. Go to the Cloudflare dashboard → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**.
2. Select the GitHub repository you just pushed.
3. Configure the build settings:
   | Setting | Value |
   |---|---|
   | Framework preset | Vite |
   | Build command | `npm run build` |
   | Build output directory | `dist` |
   | Root directory | `/` (leave default unless you nest the project) |
   | Node version | `20` (matches `.nvmrc` — set as env var `NODE_VERSION=20` if Cloudflare doesn't auto-detect it) |
4. Add any environment variables from `.env` under **Settings → Environment variables** if/when you introduce them (none needed today).
5. Click **Save and Deploy**. Cloudflare will install dependencies, run the build, and deploy `dist/` automatically.
6. Every future push to `main` (or your chosen branch) redeploys automatically. Pull requests get their own preview URL.

### Step C — Custom domain

In the Pages project → **Custom domains** → add your domain (e.g.
`plateau360.com`) and follow Cloudflare's DNS instructions. Once
attached, update:
- `index.html` → `canonical`, `og:url`, `og:image`, and the JSON-LD `url`/`image` fields
- `public/robots.txt` → the `Sitemap:` line

No `wrangler.toml` is required for this dashboard-based Git
integration; it's only needed if you later prefer deploying via the
Wrangler CLI instead.

## 6. What's a placeholder vs. what's real

Per the project's "never invent information" rule, anything not yet
provided is marked explicitly in the UI and in code, for example:

- `[ADDRESS TO BE CONFIRMED]`, `[PHONE NUMBER TO BE ADDED]`, `[EMAIL TO BE ADDED]`
- `[STUDIO FOOTAGE TO BE ADDED]`, `[PROJECT TO BE ADDED]`, `[CLIENT TESTIMONIAL TO BE ADDED]`
- The `LocalBusiness` JSON-LD block in `index.html`

Search the codebase for `TO BE` / `TO CONFIRM` / `PLACEHOLDER` to find
every spot that needs real content before launch. **Do not deploy the
JSON-LD structured data block with placeholder values still in it** —
either fill it in or remove it, since invalid structured data can hurt
SEO rather than help it.

No real photography, video, or logo files are included — see
`public/images/README.md` for exactly what to add and at what sizes.

## 7. Design system reference

All reusable primitives live at the top of `src/App.jsx`:

| Component | Purpose |
|---|---|
| `Button` | primary / outline / ghost variants, loading state |
| `Input`, `Select`, `Textarea` | form fields with label + error state |
| `Badge` | small status/category tag |
| `Frame` | signature copper "viewfinder corner" wrapper used on cards/hero |
| `Modal` | accessible dialog (Escape to close, backdrop click to close) |
| `ToastProvider` / `useToast()` | success/error notifications |
| `Skeleton` | loading placeholder |
| `ErrorState` | inline error + retry pattern |

Design tokens (colors, radius, max width) are defined once in the
`TOKENS` object near the top of `src/App.jsx` and exposed as CSS
custom properties on `.p360-root`, so the whole visual identity can be
retuned from one place.

## 8. Roadmap (not in this repo yet)

- Real booking flow: space → date → duration → equipment → payment
- Stripe integration (server-side; a public key only in the frontend)
- Client account (auth, booking history, invoices)
- Admin dashboard / CRM
- Additional SEO landing pages (`/studio-paris`, `/location-studio-paris`, etc.)
- Multilingual (FR/EN) routing
- Blog / Journal content backend

---

## Files to upload to GitHub

Every file below is required — this is the complete project:

```
.env.example
.gitignore
.nvmrc
index.html
package.json
vite.config.js
README.md
public/favicon.svg
public/robots.txt
public/images/README.md
src/main.jsx
src/App.jsx
```

`node_modules/` and `dist/` are intentionally excluded (via
`.gitignore`) — they're generated by `npm install` / `npm run build`
and should never be committed.

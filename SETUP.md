# Bubble App — Setup & Handoff Guide

This document lets you reproduce the **SEATAC Airport embed portal** (`bubble-app`)
from scratch on another machine / account (e.g. a personal Claude **Max** plan) and
continue exactly where the work left off.

- **Repo:** https://github.com/fishtankau/bubble-app
- **Live site (GitHub Pages):** https://fishtankau.github.io/bubble-app/
- **What it is:** a white-label, **fully static** (no backend) React + Vite portal
  that lands on a branded login and then embeds Omni Analytics dashboards.

> Replace `fishtankau` with your own GitHub username and swap the demo Omni
> credentials for your own wherever they appear below.

---

## 1. Prerequisites

| Need | Why | Notes |
|------|-----|-------|
| **Node.js 18+** | build/run Vite | `node -v` |
| **Git** | version control + Pages deploy | |
| **A GitHub account** | host the repo + GitHub Pages | Pages on a **public** repo is free |
| **A GitHub Personal Access Token** | push from CLI | Classic token with **`repo`** scope (also covers Pages), *or* a fine-grained token with Contents + Pages read/write |
| **An Omni instance** (trial is fine) | the data being embedded | you need an **API key** and an **embed secret** |
| **Claude Code (Max plan)** | to keep iterating | open the cloned folder as the working dir |
| Vercel account | *optional* | only if you want the schedule button (or other server calls) to actually work — see §8 |

---

## 2. Get the code

```bash
git clone https://github.com/fishtankau/bubble-app.git
cd bubble-app
npm install
npm run dev            # http://localhost:5173/bubble-app/
```

The app lands on the SEATAC login; sign in with **any** username/password (the
login is a demo gate, not real auth) to reach the dashboard.

---

## 3. Project structure

```
bubble-app/
  index.html                       # title + root div
  vite.config.js                   # base: '/bubble-app/'  (must match repo name)
  package.json                     # react, react-dom, react-router-dom, lucide-react
  public/
    favicon.png
    .nojekyll                      # tells GitHub Pages not to run Jekyll
  src/
    main.jsx                       # imports ./utils/apiShim BEFORE rendering
    App.jsx                        # HashRouter, single route '/' -> Output
    index.css
    context/BrandContext.jsx       # ← ALL brand + Omni config lives here (SEATAC default)
    pages/Output.jsx               # Login -> Dashboard
    components/
      Login.jsx                    # branded username/password gate
      Dashboard.jsx                # top nav + tab switcher
      Sidebar.jsx
      CarrierFeedbackModal.jsx     # opens on omni-message click events (Flights)
      ScheduleDeliveryModal.jsx    # schedule + format options (UI-only on static)
      tabs/{Overview,AIChat,Search,Flights,Hub}.jsx
    utils/
      omniEmbed.js                 # client-side HMAC signing of embed URLs
      apiShim.js                   # intercepts window.fetch for /api/* calls
      distinctValues.js            # pre-baked Flights filter values (420 airports / 33 carriers)
      colors.js, userAttributes.js
  api/
    omni-create-schedule.js        # REFERENCE ONLY — does not run on GitHub Pages
```

---

## 4. Configuration — point it at YOUR Omni

**Credentials:** copy `.env.example` to `.env` (git-ignored) and fill in your Omni API key and
embed secret. They are read at build time and are never committed.

Everything else brand/Omni-specific is the `defaultBrand` object in
**`src/context/BrandContext.jsx`**. Replace these fields with your own:

| Field | What it is | Current (demo) |
|-------|-----------|----------------|
| `name`, `primaryColor`, `secondaryColor`, `logoUrl` | branding | SEATAC AIRPORT / green / Port of Seattle logo |
| `omniApiKey` | Omni REST API key (`omni_osk_…`) — set via `VITE_OMNI_API_KEY` in `.env` | *(not committed)* |
| `embedSecret` | Omni **embed secret** (used to sign embed URLs) — set via `VITE_OMNI_EMBED_SECRET` in `.env` | *(not committed)* |
| `embedVanityDomain` | your Omni host, e.g. `trial.omniapp.co` | `trial.omniapp.co` |
| `embedDashboardPath` | default dashboard contentPath | `/dashboards/a73297b4` |
| `embedThemeId` | Omni custom theme id | demo theme |
| `allConnections` / `aiConnectionId` | connection(s) for AI Chat | demo connection |
| `embedEntityKey`, `embedEntityFolderRole`, `embedHubGroups` | Hub (APPLICATION mode) | `portseattle` / MANAGER |

The **Flights** tab is hard-wired to a specific demo dashboard. To repoint it, edit
the constants at the top of `src/components/tabs/Flights.jsx`:

```js
const DASHBOARD_PATH = '/dashboards/645cf6e2'
const MODEL_ID       = '5662aa63-3e2e-4ec5-b678-5cc274e45980'
const TOPIC          = 'demo__airline_delay_cause'
```

If you change the model/topic, re-bake the filter values in
`src/utils/distinctValues.js` (or the Airport/Carrier dropdowns will be stale).

> ⚠️ **Security:** the keys are kept out of the repo, but because this is static hosting they
> are still compiled **into the public bundle** of the deployed site. That is only acceptable with **throwaway
> trial/demo credentials**. Never put production secrets here — host on Vercel (§8)
> and keep them server-side instead.

---

## 5. How it works (architecture)

Static hosting has no server, so the pieces that normally run server-side were moved
into the browser:

1. **Embed SSO signing — `src/utils/omniEmbed.js`.**
   Omni embed URLs are signed with **HMAC-SHA256 → base64url** using the Web Crypto
   API. Verified byte-for-byte against Omni's own `generate-url` API. The login URL is
   `https://<org>.embed-omniapp.co/embed/login` where `<org>` is the first label of
   `embedVanityDomain` (`trial.omniapp.co` → `trial.embed-omniapp.co`). The signed blob
   is `loginUrl\ncontentPath\nexternalId\nname\nnonce` + optional params (alphabetical,
   raw JSON values), newline-delimited.

2. **`/api/*` shim — `src/utils/apiShim.js`** (imported first in `main.jsx`).
   Patches `window.fetch` to fulfil two calls in-browser:
   - `/api/omni-embed-url` → signs locally via `omniEmbed.js`.
   - `/api/omni-query-distinct` → returns the pre-baked values in `distinctValues.js`.
   Everything else passes through.

3. **Routing — `App.jsx`.** Uses **`HashRouter`** + `base: '/bubble-app/'` so deep
   links and refresh work on GitHub Pages without server rewrites.

4. **Logos** load from direct URLs (no image proxy).

See `README.md` for the embedding-security explanation (HMAC signature vs `externalId`
identity, access filters / `group_level_id` for RBAC, two-step SSO, etc.).

---

## 6. Create the GitHub repo (first time only)

```bash
# with a token in $TOKEN (classic, repo scope)
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/user/repos \
  -d '{"name":"bubble-app","private":false}'
```

Or just click **New repository → bubble-app (Public)** in the GitHub UI.

---

## 7. Deploy to GitHub Pages

The site is served from a **`gh-pages`** branch that holds the built `dist/`.
`main` holds the source.

```bash
# 1) push source to main
git push https://x-access-token:$TOKEN@github.com/<you>/bubble-app.git main:main

# 2) build and publish the built site to gh-pages
npm run build
cd dist
touch .nojekyll
git init -q && git checkout -q -b gh-pages
git add -A && git commit -q -m "Deploy"
git push -q --force https://x-access-token:$TOKEN@github.com/<you>/bubble-app.git gh-pages:gh-pages
cd .. && rm -rf dist/.git
```

Then enable Pages once (UI: **Settings → Pages → Source: Deploy from a branch →
`gh-pages` / `/ (root)`**), or via API:

```bash
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/<you>/bubble-app/pages \
  -d '{"source":{"branch":"gh-pages","path":"/"}}'
```

First build takes ~1–2 min. Verify:

```bash
curl -s https://<you>.github.io/bubble-app/ | grep -o '/bubble-app/assets/index-[^"]*\.js'
```

> **Tip:** you can automate this with a GitHub Actions "Deploy static content to
> Pages" workflow instead of the manual `gh-pages` push — either works.

---

## 8. (Optional) Make server-side calls actually work → host on Vercel

Static GitHub Pages **cannot** run the code in `api/` (e.g.
`api/omni-create-schedule.js`), and Omni's REST API is **CORS-blocked** from the
browser. To make the **Schedule delivery** button (or any Omni REST call) real:

1. Deploy `bubble-app` to **Vercel** (`npx vercel deploy --prod`). Vercel runs the
   `api/*` files as serverless functions automatically.
2. Move the Omni key/secret to **Vercel environment variables** (out of the bundle).
3. In `ScheduleDeliveryModal.jsx`, replace the simulated submit with a real
   `POST /api/omni-create-schedule` (same origin → no CORS). The payload it already
   builds matches what `api/omni-create-schedule.js` expects.

The URL would then be a `*.vercel.app` address instead of `github.io`.

---

## 9. Known gotchas

- **Pushing needs a valid token.** If `git push` fails with "Invalid username or
  token", your PAT is missing/expired — generate a new one (classic, `repo` scope).
  Don't embed tokens in the remote URL permanently; pass them inline per push.
- **GitHub Pages free tier requires a public repo.** The bundle is therefore public
  (hence demo-only creds).
- **CORS:** the browser can't call Omni's `/api/v1/*` directly — only the embed
  *login* URL (which is why signing is done locally and distinct values are baked).
- **Base path:** if you rename the repo, update `base` in `vite.config.js` to match,
  or assets 404.
- **Schedule button is UI-only** on the static build (simulated success). It becomes
  real only on a host with functions (§8).

---

## 10. Where I left off — current state & next steps

### ✅ Done
- Standalone SEATAC portal: branded **login → dashboard** (Overview, AI Chat, Search,
  Flights, Hub). No config/welcome pages.
- **Client-side embed signing** working and verified in production (embeds render).
- **Carrier feedback modal** on the Flights tab, triggered by Omni `omni-message`
  click events from inside the dashboard iframe.
- **Schedule delivery** button above the Airport filter (schedule + format options,
  no filter UI) — **UI-only** on static hosting.
- `api/omni-create-schedule.js` included as a **reference** for the real call.
- `README.md` rewritten as an embed explainer (flow, security/RBAC, case studies).
- Live at https://fishtankau.github.io/bubble-app/ (source on `main`, build on `gh-pages`).

### 🔜 Candidate next steps
1. **Make Schedule real** — host on Vercel and wire the modal to
   `/api/omni-create-schedule` (§8).
2. **Carrier feedback trigger (Omni side)** — `<omni-message>` fires from a Markdown
   *visualization*, not a plain table cell. To fire from the carrier *column*, set the
   column's **Display → as link → URL type: Embed event**, event name `carrier-feedback`.
   The portal already listens for it.
3. **Rotate / replace creds** — swap the demo Omni key + secret for your own
   (§4), and if you keep it public, treat them as disposable.
4. **Re-brand** — change `defaultBrand` in `BrandContext.jsx` to a different company.

### How to continue on your Max plan
```bash
git clone https://github.com/<you>/bubble-app.git
cd bubble-app && npm install && npm run dev
# then open this folder in Claude Code and point it at this SETUP.md + README.md
```
Tell Claude Code: *"Continue the bubble-app project — read SETUP.md §10 for state and
next steps."*

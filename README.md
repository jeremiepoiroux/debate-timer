# Debate Timer

Track speaking time per participant in live discussions. Manage multiple sessions, review past results. No dependencies, no build step, no server — one HTML file.

## Features

- **Session management** — create, **Save**, reopen and delete named sessions from a home screen of cards (same pattern as Slide Timer); starting a session also saves it
- **Speaking time tracker** — tap a participant card to start/stop tracking their speaking time
- **Balance warnings** — visual indicators when a speaker has talked too much (⬆ A lot) or too little (⬇ Little) relative to the group average
- **Max speaking time** — optional per-session cap; shows a red ⏱ Max badge when a speaker exceeds it
- **Moderator role** — mark any participant as moderator (excluded from balance warnings)
- **Segments** — build the session as an ordered sequence of named segments, each with its own countdown. The total duration is the sum of the segments and the session starts directly in segment 1. Segments can be added, removed and reordered (▲▼), and each is either a talk segment (speaker tracking) or a ☕ break (tracking paused, speakers greyed out). Without segments the session is a single timed discussion
- **Teleprompter** — write structured notes in Markdown (`## Section title` + bullets); navigate section by section
- **Pause & resume** — step back to setup without losing accumulated times
- **Results** — per-speaker time breakdown with percentage bars, saved to local storage
- **Offline-ready PWA** — installs on Android and iPhone, works without internet after first load
- **Wake Lock** — screen stays on during a session (Chrome / Android)

## Teleprompter note format

```markdown
## Introduction
- Participant introductions
- Context and objectives

## Main discussion
- Opening question: …
- Follow-up angles

## Wrap-up
- Key takeaways
- Next steps
```

Each section becomes a slide in the teleprompter. Navigate with ← Prev / Next →.

## Deployment

### Option 1 — Open locally (zero setup)

Download `index.html` and open it in any browser. No server, no install. Data is saved in the browser's local storage.

### Option 2 — GitHub Pages (recommended)

1. Fork this repository
2. Go to **Settings → Pages**
3. Set source to **Deploy from a branch**, select `main`, folder `/` (root)
4. Save — your app is live at `https://your-username.github.io/debate-timer/`

HTTPS is provided automatically, which is required for the PWA and offline support.

### Option 3 — Any static host

Upload `index.html`, `manifest.json`, `sw.js`, and `icon.svg` to any host that serves static files over HTTPS (Netlify, Vercel, Cloudflare Pages, etc.).

## Install as a PWA

### Android (Chrome)

1. Open the app URL in Chrome
2. Tap **⋮ → Add to Home screen**
3. The app installs and runs fullscreen

### iPhone (Safari)

1. Open the app URL in Safari
2. Tap the **Share** button → **Add to Home Screen**

## Data & privacy

All data stays on your device — nothing is sent to any server. Sessions are stored in the browser's `localStorage` under the key `debate-timer-v1`.

## License

MIT

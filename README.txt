DESK SNAPSHOT PWA — DEPLOY IN ~10 MINUTES
==========================================

WHAT THIS IS
One web app, two layers:
  LIVE layer    = TradingView charts + tape. Streams whenever the page is open
                  in a real browser (FX near-real-time; futures/indices
                  typically 10-15 min delayed on TradingView's free tier).
  SNAPSHOT layer = the analyst rows (CPI, Fed odds, PSX breadth, rates curve,
                  desk commentary). These are frozen at 02-03 Jul 2026 and do
                  NOT self-update. To refresh: ask Claude to "refresh the
                  board" and replace index.html with the new version.

DEPLOY (GitHub Pages, free)
1. Create a GitHub account if needed -> New repository -> name it e.g.
   "desk-snapshot" -> Public -> Create.
2. Upload ALL 5 files from this zip to the repo root:
   index.html, manifest.json, sw.js, icon-192.png, icon-512.png
3. Repo Settings -> Pages -> Source: "Deploy from a branch" -> Branch: main,
   folder: / (root) -> Save.
4. Wait ~1 minute. Your app is at:
   https://<your-username>.github.io/desk-snapshot/

INSTALL ON YOUR DEVICES
iPhone / iPad : open the URL in Safari -> Share button -> Add to Home Screen.
                Opens full-screen like a native app.
MacBook       : Safari -> File -> Add to Dock. (Or Chrome -> install icon.)
Windows       : Edge or Chrome -> install icon in the address bar.

NOTES
- HTTPS is required for install; GitHub Pages provides it automatically.
- Opening index.html directly from disk (file://) works for viewing, but
  the install prompt and service worker need the hosted HTTPS version.
- The service worker caches only the app shell, never market data. If you
  open the app offline you get the snapshot layer with an OFFLINE pill --
  it will never show you a stale chart pretending to be live.
- Privacy note: the page loads TradingView's embed, so TradingView sees the
  page views. Nothing else is sent anywhere; there is no backend.

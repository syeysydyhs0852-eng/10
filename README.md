# ZOLLY Movies — public website and installable PWA

## Run the website
Requires Node.js 20+. Run `PORT=8785 node server.js` (PowerShell: `$env:PORT=8785; node server.js`) and open `http://localhost:8785`.

## Run the shared development API
In another terminal, run `node api-server.js`. It listens on `http://localhost:8787`.

The Ads Manager, Admin and Upload projects use Fetch API to communicate with the shared API. Configure `js/config.js` in each project if the API origin changes.

## PWA
This is the only project with a PWA manifest, service worker and app icons. Installability depends on browser support and requirements. Use HTTPS in production; localhost is suitable for development. On iPhone Safari, use Share → Add to Home Screen.

## Important
This is a local development foundation, not a deployed streaming platform. Real licensed media, production authentication, resumable uploads, transcoding, CDN, payment processing, email delivery and hardened security must be configured before launch. `.env` contains placeholders only.

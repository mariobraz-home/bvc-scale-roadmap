# BVC Scale Roadmap

Quarterly objectives, monthly key results, skill usage and a copyable CRO brief.

## Deploy on Vercel

Use the repository root with the Other framework preset. No custom build step or third-party dependencies are required. The Node.js handler in `api/dashboard.js` serves the embedded dashboard and verifies signed session cookies. `vercel.json` routes requests to this handler.

Supply `DASH_ACCESS` as a server-side environment variable in each environment that should serve the app. Its value is a JSON array of two strings, the shared password followed by an independent random signing key. Generate the key with `openssl rand -hex 32`. Keep both values outside Git. Rotate the key to invalidate existing eight-hour sessions.

## Data

Changes live in browser storage on the dashboard origin. The repository contains the default roadmap. Use Snapshot to export a copy with local changes. Exported HTML opens without the server password. Keep those files private.

# Creekside Syndicate Deployment Notes

This site is a Node web app with file-backed data storage. It should be deployed as a server app, not as a static website.

## Recommended Launch Path

Use a host that supports:

- A Node.js web service
- Environment variables
- Persistent disk or volume storage
- Custom domains with HTTPS

Render, Railway, and Fly.io are all reasonable options. Render is the simplest point-and-click path for this project.

## Required Production Settings

Set these environment variables on the host:

```text
NODE_ENV=production
HOUSE_KEY=<strong private house passcode>
DATA_DIR=<persistent disk mount path>
```

The app uses `DATA_DIR` to store `scores.json` outside the deploy bundle. If the file does not exist yet, the app seeds it from the bundled local data on first boot.

## Build And Start Commands

```text
Build command: npm install
Start command: npm start
```

The host should provide the `PORT` environment variable automatically. Locally the app falls back to port `4173`.

## Data Warning

Do not deploy this as static hosting. Login, House controls, accounts, rankings, scorecards, and the ledger all require `server.js`.

Keep the repository private because `data/scores.json` contains live account records and password hashes.

## Render Example

For Render, create a Web Service from the private repo, then add a persistent disk and set:

```text
DATA_DIR=/opt/render/project/src/storage
```

Attach the disk at:

```text
/opt/render/project/src/storage
```

Then add a custom domain in the Render dashboard and follow the DNS instructions Render provides.

## Pre-Launch Checklist

- Set a strong `HOUSE_KEY`; do not use the local fallback.
- Confirm admin and commissioner logins work.
- Confirm a normal player can only see their own family page.
- Confirm House can view every family and player ledger.
- Confirm account adjustments, multi-select adjustments, and undo work.
- Confirm the persistent disk contains `scores.json` after the first deploy.
- Connect the custom domain and verify HTTPS.

# Mohil Verma — Portfolio (Railway deploy)

A zero-dependency static site (Node serves `index.html`). Ready to deploy to Railway.

## Files
- `index.html` — the portfolio page
- `server.js` — tiny Node static server (binds to Railway's `$PORT`)
- `package.json` — `npm start` runs the server; Node auto-detected by Railway

## Deploy into project `ac8991cd-4671-4381-8aab-95dc5be64a67` (CLI)

```bash
npm i -g @railway/cli          # install Railway CLI
railway login                  # opens your browser to authenticate
cd portfolio-site              # this folder
railway link ac8991cd-4671-4381-8aab-95dc5be64a67   # link to your project
railway up                     # build + deploy
```

Then in the Railway dashboard: open the service → **Settings → Networking → Generate Domain**.
That generated URL is your public portfolio link.

## Alternative: GitHub route
1. Push this folder to a GitHub repo.
2. In your Railway project: **New → Deploy from GitHub repo** → pick the repo.
3. Generate a domain as above.

## Test locally
```bash
cd portfolio-site
PORT=4599 node server.js
# open http://localhost:4599
```

## Note
Railway is a paid container host (free trial credit, then ~$5/mo). For a static page,
Netlify Drop, Vercel, GitHub Pages, or tiiny.host are free alternatives — just drag in `index.html`.

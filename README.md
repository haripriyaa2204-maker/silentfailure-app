# SilentFailure
One Node server serves the website and the API. No packages to install. Needs Node 22.13+.

## Run locally
Copy .env.example to .env, edit it, then: `node --env-file=.env server.js` and open http://localhost:3000

## Deploy on Render (Web Service)
Push these files to a private GitHub repo. New > Web Service. Build command: `npm install`. Start command: `npm start`.
Environment: ADMIN_EMAIL, ADMIN_PASSWORD, GEMINI_API_KEY, NODE_ENV=production, NODE_VERSION=22.
To keep data across restarts, add a persistent disk mounted at /var/data and set DB_PATH=/var/data/data.db.
Set SEED_DEMO=true only if you want sample records.

## Import format
{"orders":[{"id","customer","amount","status"}],"payments":[{"id","order_id","amount","status":"success|pending"}],"deliveries":[{"id","order_id","status":"delivered|..."}]}

## Current limits
One administrator. Sessions reset on restart. Recovery actions are approved and logged here; the fix itself is made in your source system.

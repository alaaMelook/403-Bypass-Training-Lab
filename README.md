# 403 Bypass Training Lab — Cloudflare Workers

A disposable teaching target for a controlled classroom demonstration. It intentionally contains a header-based access-control flaw: it trusts `X-Original-URL` and `X-Rewrite-URL`.

## Deploy for free on Cloudflare Workers

Cloudflare Workers has a Free plan. This project uses Python Workers + Flask's WSGI bridge.

### 1. Requirements
- A Cloudflare account on the Workers Free plan.
- On your computer: Python 3.12+, `uv`, and Node.js/npm.

Install `uv` if needed:
```bash
pip install uv
```

### 2. Extract and open the project folder
```bash
cd 403-bypass-cloudflare
```

### 3. Authenticate with Cloudflare
```bash
uv run pywrangler login
```
If this subcommand is not available in your installed version, run:
```bash
npx wrangler login
```

### 4. Deploy
```bash
uv run pywrangler deploy
```
Follow the browser authorization prompt. Cloudflare will print the public `workers.dev` URL.

### 5. Test the lab
Replace `YOUR-WORKER.workers.dev` with the URL printed after deployment:
```bash
curl -i https://YOUR-WORKER.workers.dev/
curl -i https://YOUR-WORKER.workers.dev/admin
curl -i -H 'X-Original-URL: /admin' https://YOUR-WORKER.workers.dev/admin
curl -i -H 'X-Rewrite-URL: /admin' https://YOUR-WORKER.workers.dev/admin
```

Expected teaching behavior:
- `/admin` without override header: `403`
- `/admin` with `X-Original-URL: /admin`: `200` and the demo Admin page
- `/admin` with `X-Rewrite-URL: /admin`: `200` and the demo Admin page

Then run your 4-ZERO-3 script only against this lab URL:
```bash
bash 403-bypass.sh -u "https://YOUR-WORKER.workers.dev/admin" --exploit
```

## Notes
- The lab is intentionally vulnerable and contains only a harmless demo flag.
- The Cloudflare edge/runtime may normalize or reject some unusual URL payloads. The guaranteed learning target is the header-trust flaw above; do not assume every 4-ZERO-3 module will succeed.
- Do not add real accounts, credentials, private data, or connect this lab to other systems.
- Share the URL only with your class and delete the Worker after the session.

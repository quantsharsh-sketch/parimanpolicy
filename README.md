# POPMS — Flask + Postgres backend

Your original single-page app used IndexedDB (browser-only storage). This
adds a real Flask backend + Postgres so data is shared across devices, and
keeps your existing UI/JS almost untouched (only the storage layer + login
were swapped to hit a REST API instead of IndexedDB).

## Files
- `app.py` — Flask app, generic CRUD API for every store (`users`,
  `categories`, `policies`, `archives`, `acceptances`, `docViews`,
  `videoViews`, `settings`, `monthlyCerts`), plus `/api/login`,
  `/api/logout`, `/api/backup`, `/api/restore`.
- `templates/index.html` — your original file, with the IndexedDB layer
  replaced by `fetch()` calls (`dbGetAll`, `dbGet`, `dbAdd`, `dbPut`,
  `dbDel`, `dbClear` now call the API instead of IndexedDB).
- `requirements.txt`, `Procfile`, `render.yaml`.

## Deploy on Render

**Option A — Blueprint (recommended, one click):**
1. Push this folder to a GitHub repo.
2. Render dashboard → New → Blueprint → pick the repo. `render.yaml`
   provisions a free Postgres DB and the web service together, and wires
   `DATABASE_URL` automatically.

**Option B — Manual:**
1. Render → New → PostgreSQL → create a free DB, copy the "Internal
   Database URL".
2. Render → New → Web Service → connect the repo.
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --timeout 120`
   - Env vars: `DATABASE_URL` = the internal DB URL, `SECRET_KEY` = any
     random string.
3. Deploy.

On first boot the app auto-creates tables and seeds the default admin
(`admin` / `admin123`) and the 10 default categories — same as the
original app's `bootstrapDB()`.

## Loading your real data (POPMS-backup-2026-07-01.json)

Once deployed, log in as admin → Settings → Restore Backup → upload your
`POPMS-backup-2026-07-01.json`. This calls the same restore flow your app
already had, just now writing to Postgres instead of IndexedDB. Verified
locally: all 6 policies (with PDFs) and 10 categories restore correctly.

## What changed vs. the original file
- IndexedDB → REST API (`/api/...`) backed by Postgres.
- Login no longer ships every user's password to the browser to check
  client-side — it now posts credentials to `/api/login`, which checks
  them server-side and returns just the matched user.
- Everything else — dashboards, modals, reports, PDF/video viewers,
  backup/restore UI, monthly compliance — is unchanged.

## Local testing
```
pip install -r requirements.txt
python3 app.py
# open http://127.0.0.1:5000
```
Uses SQLite locally (`instance/popms.db`) unless `DATABASE_URL` is set.

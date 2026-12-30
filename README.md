# PaperVault Test App

Simple single-page frontend for testing the PaperVault India backend API.
No build step — plain HTML/CSS/JS in `index.html`.

## Run

Backend first (from `../papervault-india`):

```bash
.venv/bin/python -m uvicorn app.main:app --port 8000
```

Then this app (any static server works):

```bash
cd papervault-test-app
python3 -m http.server 8091
# open http://127.0.0.1:8091
```

Port **8091** (not 8080) — 8080 is commonly taken by llama.cpp server.

The API base URL is hardcoded at the top of the script in `index.html`
(`http://127.0.0.1:8000`). The backend allows CORS from
`localhost:8091` / `127.0.0.1:8091` (plus 8080/3000/5173 dev ports).

## What it exercises

- `GET /api/search` — query box + board/class/year/document-type filters, pagination
- `POST`-equivalent fresh search — ↻ Fresh button (`force_refresh=true`)
- `GET /api/papers/{id}` — Details button (modal with metadata + extracted text)
- `GET /api/health` + `GET /api/sources/status` — status panel (updates after each search)
- Document links open the real official PDF/ZIP on the board's site

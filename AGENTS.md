# AGENTS.md

## Cursor Cloud specific instructions

This is a single-service Python **Streamlit** app (Family Budget Tracker) backed by a local **SQLite** file (`budget_tracker.db`, created automatically on first run). There is no separate backend/frontend split and no external services.

### Running the app (dev)
Dependencies are installed with `pip3 install --user`, so the `streamlit` console script lives in `~/.local/bin` which is not on `PATH`. Run via the module form instead:

```
python3 -m streamlit run app.py --server.port=8501 --server.address=0.0.0.0 --server.headless=true
```

The app serves on port `8501`. Health check: `curl http://localhost:8501/_stcore/health` (returns `ok`).

### Notes / gotchas
- Streamlit auto-reloads on source file changes; no restart needed for code edits.
- The `.streamlit/config.toml` sets `enableCORS=false`; with XSRF protection enabled, Streamlit overrides CORS back to `true` and prints a harmless warning at startup — this is expected.
- `requirements.txt` is unpinned (`>=`); the app currently runs fine on the latest `streamlit`/`pandas`/`plotly`/`pdfplumber`.
- There are no automated tests or linters configured in this repo. "Lint/build" verification is a syntax/import check: `python3 -m py_compile *.py`.
- SQLite uses WAL mode; `*.db` files are gitignored and recreated automatically — do not commit them.

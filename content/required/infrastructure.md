+++
title = "Infrastructure"
category = "Engineering"
weight = 9
+++

## The frontend built. Flask stopped at line 25.

During our October integration, Vite could bundle my React frontend, but I still couldn’t load rooms from Flask. I wanted to know how far a request could get before changing my proxy settings. I used Codex to run a Python import check separately from the browser and to [document the result for Mitch Paiva](../../evidence/index.html#frontend-integration-md-248dc74-l5-13).

**Reproduction on `248dc74`** · From `backend/src/` with the project’s Python environment active

```sh
python -B -c "import app"
```

```text
ModuleNotFoundError: No module named 'db'
```

The import failed at [`backend/src/app.py`, line 25](../../evidence/index.html#startup-before). Flask would have been constructed at line 27. That order ruled out the browser, the Vite proxy and the room query as causes of this particular failure. The `-B` flag just prevents Python from writing bytecode caches.

## One file move broke two paths

Moving `app.py` into `backend/src/` put it one directory deeper. The old code walked up once, landed in `backend/` and treated that as the project root. I flagged two independent problems in the handoff.

| What Python had to find | Why the path mattered |
| --- | --- |
| The query module | `from db import queries` no longer matched `db/src/queries.py`. Python needed the directory containing the module on its import search path. |
| The database file | [The query helper](../../evidence/index.html#startup-sqlite) opened `room-reserve.db` by relative name. Even with a valid import, starting in the wrong directory could silently open a different SQLite file. |

[Mitch’s fix, `ecf6d84`, lines 9–23](../../evidence/index.html#backend-src-app-py-ecf6d84-l9-23) · Selected statements

```python
SRC_DIR = os.path.dirname(os.path.abspath(__file__))
REPO_ROOT = os.path.dirname(os.path.dirname(SRC_DIR))
DB_SRC = os.path.join(REPO_ROOT, "db", "src")
sys.path.insert(0, DB_SRC)
os.chdir(REPO_ROOT)
import queries as data
```

For this portfolio, Codex [replayed both commits](../../evidence/files/integration-replay.txt) in separate temporary directories. The old version failed on import. The repaired version resolved the query module, [initialized its own SQLite database](../../evidence/index.html#startup-init) and answered two requests through Flask’s test client. `GET /api/buildings` returned five buildings and `GET /api/buildings/NHSSC/rooms` returned 27 rooms, both with HTTP 200. Those results describe the October build. The [later project](../../evidence/index.html#readme-md-de3e60b-l14-20) uses MySQL.

## What my build checks tell me

For development I use [Vite on port 5173](../../evidence/index.html#frontend-vite-config-js-de3e60b-l4-13). It forwards `/api` to Flask on port 5000 by default, so the React client can use relative URLs. I can change the target with `ROOMRESERVE_API_URL` without editing each request.

Mitch’s [GitHub Actions workflow](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l18-43) installs locked dependencies, runs the Node tests and invokes `npm run build`. Vite writes the static bundle to [`dist/`](../../evidence/index.html#frontend-readme-md-248dc74-l22-29). A production host still has to route `/api` to Flask. My release check would request a known room through the public app address, verify that I received JSON with the expected ID and then find that same room in the browser. That final check would catch a host returning the HTML homepage with a misleading 200 status.

## Project evidence

- [Original diagnosis and handoff](../../evidence/index.html#frontend-integration-md-248dc74-l5-13) · [before](../../evidence/index.html#startup-before) · [after](../../evidence/index.html#backend-src-app-py-ecf6d84-l9-23)
- [Isolated replay script](../../evidence/files/integration-replay.py.txt) · [probe output](../../evidence/files/integration-replay.txt)
- [Frontend package scripts](../../evidence/index.html#frontend-package-json-de3e60b-l6-11) · [PR #23 browser checks against Flask](../../evidence/index.html#pr-23) · [team roles and AI assistance](../../evidence/index.html#readme-md-de3e60b-l161-179)

# NetHack-console

The **website / live-play console / rollout viewer** for the NetHack RL
environment. This repo is a pure **leaf**: it imports the engine (the
`nethack_core` package, published from
[`NetHack-engine`](https://github.com/liujonathan24/NetHack-engine)) and it
**reads** the NDJSON trace files that the Hub environment writes. Nothing in the
engine or the Hub imports this repo back.

It was extracted from
[`liujonathan24/NetHackHarness`](https://github.com/liujonathan24/NetHackHarness)
(`origin/main`). See `console_notes.md` for the exact extraction provenance,
layout decisions, and what could and could not be validated.

## What's in here

| Path | What it is |
|---|---|
| `tools/play_server.py` | Flask live-play console (multi-page browser app: `/map`, `/obs`, `/traces`). |
| `tools/webconsole/` | Jinja templates + static CSS/JS for the Flask console. |
| `tools/rollout_view/` | In-browser rollout viewer: run browser, stats dashboard, live server, HTML renderers, demo trace generators. |
| `tools/replay_viewer.html` | Standalone HTML replay viewer. |
| `tools/eval_dashboard.html` | Standalone HTML eval dashboard. |
| `tools/render_rollout_video.py` | Renders GIF/MP4 videos from trace files (viewer-side). |
| `deploy/wasm-web/` | Self-contained WebAssembly browser port of the console (runs client-side, no server). |
| `.github/workflows/deploy-wasm-pages.yml` | Publishes `deploy/wasm-web/` to GitHub Pages. |
| `videos/` | Demo GIFs shown by the console / site. |
| `Dockerfile.console`, `.dockerignore` | Container build for the Flask console (builds the engine from source — see notes). |

## Dependency on the engine

The console imports the engine via the `nethack_core` package, declared as an
**external** dependency in `pyproject.toml`:

```toml
nethack-core @ git+https://github.com/liujonathan24/NetHack-engine.git
```

Import statements stay as `import nethack_core...` / `from nethack_core import ...`.
The engine's public API is the `nethack_core` package root; the trace format is
versioned in the engine at `nethack_core/trace_schema.py`.

> Some live-stepping features in `tools/rollout_view/` (`demo.py`,
> `gen_web_play.py`, `live_server.py`) additionally import the Hub packages
> `nethack_interface` and `nethack_harness`. Those are not declared here — see
> `console_notes.md` ("ambiguous — flag for review").

## Running

### Flask live-play console

Needs the engine built locally (a Linux/GNU toolchain builds
`libnethack.so`). With the engine available on `PYTHONPATH`:

```bash
python tools/play_server.py            # serves on 0.0.0.0:8080
# open http://127.0.0.1:8080  (--host / --port to change)
```

On macOS the engine does not build natively; use the container instead:

```bash
docker build -f Dockerfile.console -t nethack-console .
docker run --rm -it -p 8080:8080 nethack-console   # open http://localhost:8080
```

Pages: `/map` (live play + difficulty/generation knobs, snapshot Undo /
Checkpoint), `/obs` (build an observation in any encoding), `/traces` (scrub a
recorded rollout turn by turn).

### Rollout viewer

```bash
python -m tools.rollout_view.live_server \
  --runs-root <path-to-recorded-rollouts> --port 8765
```

Also serves `/browse` (click-through of the runs folder) and
`/dashboard?path=<rel>` (stats dashboard). The dashboard is also a CLI:
`python -m tools.rollout_view.dashboard …`.

### WASM browser port

`deploy/wasm-web/` is a static, client-side WebAssembly build — open
`index.html` (or serve the folder). It is published to GitHub Pages by the
workflow on pushes touching `deploy/wasm-web/**`.

## Trace contract

The console reads per-turn NDJSON traces written by the Hub environment (one
JSON object per LM turn: raw grid, structured obs, rendered message, tool calls,
action, reward, dlvl, hp). The schema is versioned in the engine at
`nethack_core/trace_schema.py`.

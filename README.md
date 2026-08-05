# NetHack-console

**Live site: <https://liujonathan24.github.io/NetHack-console/>** — also mirrored
at <https://liu-jonathan.com/nethack/>.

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
| `.github/workflows/deploy-wasm-pages.yml` | Publishes `deploy/wasm-web/` to GitHub Pages (this repo is the only publisher — see below). |
| `.github/workflows/sync-personal-site.yml` | Mirrors the same bundle into `liu-jonathan.com/nethack/`. |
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
`index.html` (or serve the folder, since `fetch` of `nethack.data` needs
`http://`, not `file://`).

## The published site

**This repo owns the public site.** `deploy/wasm-web/` is deployed to
GitHub Pages from here and nowhere else:

| Where | URL | Published by |
|---|---|---|
| GitHub Pages | <https://liujonathan24.github.io/NetHack-console/> | `.github/workflows/deploy-wasm-pages.yml` |
| Personal site | <https://liu-jonathan.com/nethack/> | `.github/workflows/sync-personal-site.yml` |

Both workflows fire on pushes to `main` touching `deploy/wasm-web/**` (or the
workflow file itself), and both accept `workflow_dispatch` for a manual re-run.
The bundle uses only relative asset paths, so the same files work at a repo
subpath, at a site subdirectory, and from a local server unchanged.

> **History:** the site used to be published from `NetHack-engine` (and before
> that, `NetHackHarness`). When the console was extracted here in July 2026 the
> engine repo kept the workflows but lost `deploy/wasm-web/`, so its Pages
> deploys failed on every push while the old URL served a frozen copy. The
> engine repo no longer publishes the site; `NetHack-engine`'s Pages URL
> redirects here.

### One-time Pages setup (already done — for reference)

`actions/configure-pages` is configured with `enablement: true`, but the
workflow's `GITHUB_TOKEN` **cannot** create a Pages site — the first run against
a repo with Pages off dies with:

```
Create Pages site failed. Error: Resource not accessible by integration
```

Pages has to be switched on once by a repo admin — **Settings → Pages → Source:
GitHub Actions**, or:

```bash
gh api -X POST repos/liujonathan24/NetHack-console/pages -f build_type=workflow
```

After that the workflow deploys on its own.

### Trials shown by the replay viewer

`deploy/wasm-web/trials/` holds the recorded rollouts the Replays page lists,
and `trials/index.json` is that list. It is a **curated** subset — the selection
criteria and the roster are in `trials/CURATED.txt`, the format in
`trials/README.md`. A trial file that is not in `index.json` is not shown, and
every `id` in `index.json` must have a matching `<id>.json` beside it.

## Trace contract

The console reads per-turn NDJSON traces written by the Hub environment (one
JSON object per LM turn: raw grid, structured obs, rendered message, tool calls,
action, reward, dlvl, hp). The schema is versioned in the engine at
`nethack_core/trace_schema.py`.

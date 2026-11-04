# Handoff — starting a fresh session on `llmimage`

Everything a new session needs to work in this repo without re-deriving it. All figures below
were measured on **2026-10-26** at commit `21d005f`; re-verify cheaply using the checklist at
the end rather than trusting them blindly.

---

## 1. What this project is

A **web studio for any OpenAI-compatible image API**. Backend: FastAPI proxy. Frontend:
React 19 + Vite + Tailwind v4. The proxy relays generation/edit/variation bodies **verbatim**
and streams SSE through unchanged, so provider-specific fields survive and streaming works
without translation. The browser only ever talks to the proxy, never directly to the engine.

- Repo: `github.com/uv-genai/llmimage` (public, MIT, `master`)
- Sibling engine under test: `../imagegen` (Qwen-Image / Z-Image / Flux / MOSS via sd.cpp)
- Version: **0.1.5**, tags `v0.1.0 … v0.1.5`, working tree clean, in sync with `origin/master`
- Backend tests: **30 passed** (`uv run pytest`)
- E2E checks: **11 offline**, ~25 with a live endpoint armed (see §7 for the exact gating)

## 2. Get running in one minute

```bash
cd ~/software/llmimage
uv sync                       # python 3.11+; measured on 3.13.14
cd web && npm install && npm run build && cd ..   # node measured on v26.8.2
uv run llmimage serve         # http://127.0.0.1:8765  (serves web/dist)
```

On this machine the user starts both services with their own script:

```bash
bash scripts/launch.sh    # imagegen on :9090 + llmimage on :8765
```

`scripts/launch.sh` is the user's local convenience launcher (hardcoded paths, dev key
`sk-studio-test`, binds `0.0.0.0` for LAN access). It is intentionally machine-specific — do
not generalise it without being asked.

### ⚠️ Ports on this machine

- **Never touch port 8080.** Something unrelated runs there. Do not curl it, do not bind it,
  do not infer anything from it. (This mistake has already been made once; don't repeat it.)
- `imagegen`'s config defaults to 8080 — always override: `IMAGEGEN_PORT=9090`.
- Studio: 8765. Mock endpoint: 8099. Verify ownership before probing any port:
  `ss -ltnp | grep :PORT`.

## 3. Architecture map

```
src/llmimage/
  app.py          FastAPI app: /api/{health,config,models,profiles,images/*,media}, SPA host,
                  _credentials() precedence, not_found_diagnostic() (404 rewriting), allowlists
  upstream.py     URL normalisation (adds /v1, strips pasted endpoint suffixes, 404 retry),
                  Target, host allowlist matching, httpx client factory
  profiles.py     JSON profile store (settings.json, 0600, atomic replace), key masking
  config.py       Settings from env; _data_dir(), _resolve_web_dist()
  cli.py          `llmimage serve|info`; flags beat env
web/src/lib/      api.ts (fetch/SSE/error mapping), types.ts, params.ts (request body builder),
                  presets.ts, store.ts (localStorage v2), history.ts (IndexedDB),
                  layout.ts (MOSS/natural-language emitters), useStudio.ts (the state hub)
web/src/components/  Header, ControlsPanel, PromptField, ModelField, SizeField, Uploads,
                  MaskEditor, LayoutPanel, Stage, Lightbox, HistoryDrawer, SettingsDrawer,
                  CurlDrawer, ui.tsx (Button/Collapse/Segmented/SwitchRow/Toast)
web/e2e/studio.mjs   Playwright/Firefox scripted session (single file, `check()` helper)
scripts/          dev.sh, build.sh, mock_endpoint.py (stdlib mock: models, generations,
                  streaming SSE, edits), launch.sh (user's local launcher)
tests/            test_proxy.py (relay fidelity, normalisation, SSE timing, allowlists),
                  test_config.py (path resolution, checkout vs wheel),
                  test_cli.py (info/serve/flags)
```

## 4. Invariants that must not regress

Read `AGENTS.md` in full — it is the authoritative list. The ones most easily broken:

1. **Bodies are relayed verbatim.** Never re-serialise. Provider fields (`sd_cpp`,
   `negative_prompt`, `strength`, Extra JSON) must survive untouched. The single exception is
   an upstream **404** on a validated image path → `endpoint_not_found` with the URLs tried.
2. **Omit default-valued parameters.** Strict gateways 400 on unknown keys; `stream` (and
   `partial_images`) are only added when streaming is on.
3. **Credential precedence:** request headers → active stored profile → `LLMIMAGE_BASE_URL` /
   `LLMIMAGE_API_KEY`. Keys live in tab memory or the `0600` server store — **never**
   `localStorage`, never returned by `/api/profiles`, never logged.
4. **A silently ignored stream must stay visible** — `RunOutcome.streamIgnored` drives a
   warning chip and toast. Never let a plain-JSON reply pass as streamed.
5. **Theme tokens are contrast-tested.** The e2e measures `--text`, `--muted`, `--faint`
   against `--surface-solid` (AA: 4.5:1, primary 7:1). Don't darken them.
6. **The wheel ships the SPA.** `pyproject.toml` force-includes `web/dist`; `uv build` fails
   without it on purpose.
7. **Profiles:** `./data/settings.json` in a checkout, `$XDG_DATA_HOME/llmimage/` when
   installed, `LLMIMAGE_DATA_DIR` / `LLMIMAGE_CONFIG_FILE` override.

## 5. Configuration (summary — full table in README §Configuration)

`LLMIMAGE_HOST`, `LLMIMAGE_PORT`, `LLMIMAGE_BASE_URL`, `LLMIMAGE_API_KEY`,
`LLMIMAGE_ALLOWED_HOSTS`, `LLMIMAGE_REQUEST_TIMEOUT`, `LLMIMAGE_MAX_BODY_BYTES`,
`LLMIMAGE_DATA_DIR`, `LLMIMAGE_CONFIG_FILE`, `LLMIMAGE_WEB_DIST`.

- `.env` is **not** auto-loaded (`set -a; . ./.env; set +a`).
- `serve` flags (`--host --port --base-url --api-key --reload`) beat the environment.
- `uv run llmimage info` prints the resolved configuration — **run this first** when
  debugging "connection fails".
- `settings.json` = `{version:1, active_profile_id, profiles:[{id,name,base_url,api_key,headers}]}`.

## 6. The layout feature (newest work, just landed)

Motivation: some engines advertise per-model **structured layout** support. `imagegen` emits
an optional `layout` key per model on `GET /v1/models` (`"moss"` = the checkpoint parses a
MOSS-Image layout JSON document sent as the prompt).

Studio side (landed in `755a4bf`, README in `75d6a7d`):

- `ModelInfo.layout` parsed in `fetchModels`; dialect chip in the model picker + hint line.
- `LayoutPanel` (collapsed, controls column): add image/text elements, drag to move, corner to
  resize; canvas aspect follows the **Size** param.
- Coordinates stored as **fractions** and converted to pixels only on emit → changing Size
  re-maps automatically. Nothing is emitted while Size is `auto`.
- Two emitters in `web/src/lib/layout.ts`:
  - `toMossJson()` → `summary.caption`, `items[].{label,caption,bbox}`,
    `bbox_format:"yxyx"`, `bbox_coord_space:"abs_centralized"` (canvas centre origin;
    1024² spans −512…+512).
  - `toNaturalLanguage()` → coarse region words, best effort for other models.
- **Insert into prompt** writes the emitted text into `params.prompt`. The request shape never
  changes; layout travels as an ordinary prompt string.
- Mock endpoint serves a `moss-image` profile with `layout:"moss"` so it is GPU-free testable.

Known limitation to preserve: the natural-language fallback is advisory — the repo's poster
benchmark shows Flux Klein is systematically bottom-light, while MOSS fills the frame.

## 7. Testing — commands and their gating

```bash
uv run pytest                     # 30 tests, hermetic (tmp store, stub OpenAI server)
cd web && npm run typecheck       # tsc --noEmit
cd web && npm run e2e             # 11 checks offline (~15 s)
```

`npm run e2e` semantics (important, easy to misread):

- It **starts `scripts/mock_endpoint.py` itself** on 8099 and drives Firefox.
- With **no `UPSTREAM_KEY`** you get **11 checks** (shell, contrast, mock streaming, mock
  error advice). This is the default, documented path.
- With `UPSTREAM_URL` + `UPSTREAM_KEY` the live block runs too. Against a **real imagegen**
  this reached 32 checks before the layout work; against the **mock** it reaches ~25 and then
  stops, because one step asserts imagegen's *rejection* of `stream` in a JSON body while the
  mock implements streaming by design. Read the actual output instead of trusting a number.
- The suite is **hermetic about the profile store**: the npm script sets
  `LLMIMAGE_DATA_DIR=$(mktemp -d)`. If you start the server yourself for an armed run, do the
  same (see gotcha #2) and pass `--base-url`/`--api-key` so `/api/config` has a default.

## 8. Gotchas that have actually bitten

1. **`data/settings.json` outranks `--base-url`.** Precedence is header → *active profile* →
   env/flag, so a stale profile silently redirects everything. On this machine it currently
   holds `env → http://127.0.0.1:9090/v1`. Fix by pointing the profile at the engine, or run
   with a throwaway `LLMIMAGE_DATA_DIR`.
2. **Only 8765 is bound by llmimage.** Restarting while the old process lives looks like "the
   app ignores my flags" (the new instance silently fails to bind). Kill by port PID:
   `ss -ltnp | grep :8765` → `kill <pid>`.
3. **`pkill -f <pattern>` matches the shell running it.** Bracket the pattern *and* make sure
   the literal string appears nowhere else on that command line, or kill by PID from `ss`.
4. **`web/dist` must be rebuilt** after frontend changes — the backend serves the built
   bundle, not `web/src`. `npm run build`, then restart or refresh.
5. **Playwright `getByText` matches substrings**; strict-mode violations usually mean a toast
   and an inline card say the same thing → scope to `main`.
6. **Chromium is installed for `playwright`** in `web/` (used for the API-key/autofill
   verification). Firefox remains the e2e driver.
7. A bare `data:` URI in a CSS gradient breaks Lightning CSS; use `rgb(0 0 0 / 0.28)`.
8. A mock/stub that pre-renders its SSE payload does not test streaming — flush per chunk.

## 9. Process rules (non-negotiable here)

- **GitHub issue first.** Any feature, significant change, or bug fix gets an issue on
  `uv-genai/llmimage` before the work lands: motivation, plan, test plan, out of scope.
  Reference it in commits (`Refs #N`, `Closes #N` when done) and keep the checklist updated.
  Doc typo fixes are exempt. This is written into `AGENTS.md` §Issue tracking.
- **Releasing:** bump `src/llmimage/__init__.py`, `pyproject.toml`, `web/package.json`, both
  `package-lock.json` version fields, then `uv lock`; add a `CHANGELOG.md` entry; commit;
  `git tag -a vX.Y.Z -m "…"`; push `master` **and** the tag; `gh release create` with the
  wheel + sdist; verify the wheel contains `llmimage/web/dist/index.html`.
- **Never commit secrets.** The dev key `sk-studio-test` is a local test value, not a secret,
  but keep keys out of the repo, out of `localStorage`, and out of logs.

## 10. Current state: what's done, what's open

Done and verified:

- Proxy with verbatim relay (JSON + multipart + SSE), path allowlist, host allowlist,
  credential resolution, URL normalisation incl. pasted endpoint suffixes.
- Studio: Generate/Edit/Vary, shared params + per-task prompts, full OpenAI parameter surface
  + Extra JSON, mask editor (brush/eraser/zoom/invert/alpha convention), streaming previews
  with token usage, IndexedDB history + Reuse, lightbox, curl preview, light/dark themes.
- Packaging: wheel ships the SPA; installed copies use XDG data dir; CLI `info` fixed.
- Model picker: real dropdown (the old `<datalist>` fired no change on click), autofill opted
  out for the API-key and model fields.
- Layout feature: capability badge + panel + MOSS/natural-language emitters (see §6).
- Docs: README (install, configuration, pairing, LAN, troubleshooting, layout), `AGENTS.md`,
  `CHANGELOG.md` (0.1.0 → 0.1.5 + Unreleased), `LAYOUT` notes in the sibling repo.

Open / sensible next steps (no issue is currently open):

1. **Verify the layout feature end to end against a real MOSS model** — generate with a
   `moss-image` prompt carrying the emitted JSON and check bbox adherence. Everything so far
   is unit/e2e/mock-level.
2. **Run the live e2e half against imagegen** to restore a full green count (~33 checks);
   currently the mock cannot satisfy the imagegen-specific step.
3. **Layout panel polish:** keyboard nudging, snapping, a text-element list, element
   duplicate/delete-all, and showing the bbox numbers for debugging.
4. **Optional:** PyPI publish (`llmimage` name is free), Docker image, per-provider dialects
   beyond `moss`, prompt-history recall in the prompt box.
5. The contrast/`--faint` values and the e2e ratio assertions are load-bearing — extend, don't
   weaken.

## 11. Fresh-session checklist

Run these before touching anything; each takes seconds and prevents wrong assumptions.

```bash
cd ~/software/llmimage
git log --oneline -3 && git status -sb          # expect clean, in sync, 21d005f or later
uv run llmimage info                            # resolved config: ports, store path, SPA
uv run pytest -q                                # expect 30 passed
ss -ltnp | grep -E ':8765|:9090|:8099'          # what is actually listening (never :8080)
gh issue list --state open                      # issue-first rule
```

Then read, in this order: `AGENTS.md` (rules) → `README.md` §Configuration and §What it does
(behaviour) → `CHANGELOG.md` head (recent changes) → `web/src/lib/useStudio.ts` (state hub) →
`src/llmimage/app.py` + `upstream.py` (request path).

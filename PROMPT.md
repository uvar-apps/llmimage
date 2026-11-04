# Start a fresh session in this repository

You are picking up an existing project, not starting a new one. Do not write code, open
issues, or change anything until you have completed the onboarding below and reported back.

## 1. Read, in this order

1. `HANDOFF.md` — state, setup, architecture, invariants, gotchas, test gating, open work.
2. `AGENTS.md` — the process rules (issue-first, releasing, testing discipline). They are
   binding.
3. `README.md` — §Configuration, §What it does, §Endpoints and compatibility.
4. `CHANGELOG.md` — the head section, for what changed most recently.

## 2. Verify the current state (read-only)

Run these and note the results; they are cheap and they prevent wrong assumptions:

```bash
git log --oneline -5
git status -sb
uv run llmimage info
uv run pytest -q
ss -ltnp | grep -E ':(8765|9090|8099)' || true
gh issue list --state open --limit 20
```

Rules for what you find:

- **Port 8080 belongs to an unrelated local service. Never touch it, probe it, or infer
  anything from it.** `imagegen` must be run with `IMAGEGEN_PORT=9090`.
- A dirty or unexpectedly-pointed `data/settings.json` outranks `--base-url`
  (precedence: request headers → active profile → env/flag). When something "connects
  somewhere unexpected", inspect that file before suspecting a code regression.
- Do not kill processes by pattern alone (`pkill -f` matches its own shell). Resolve PIDs
  from `ss -ltnp | grep :PORT`.

## 3. Report back, then stop

Reply with a short status block:

- current commit, branch sync state, version (`src/llmimage/__init__.py`), working-tree state
- backend test result and the e2e command you would use (state both modes and their gating)
- what is currently listening on 8765 / 9090 / 8099, if anything
- open issues, and the single most relevant open item from `HANDOFF.md` §10
- anything in §2 that did **not** match what `HANDOFF.md` claims

Then wait for instructions. If the user asks for work, follow `AGENTS.md`: open a GitHub
issue first (motivation, plan, test plan, out of scope), reference it in commits
(`Refs #N`, `Closes #N`), keep the checklist updated, and verify with the real suites rather
than by reading code — `uv run pytest` for the backend, `npm run typecheck` plus
`npm run e2e` for the UI, remembering that `web/dist` must be rebuilt for the running server
to serve new UI code.

# cycle-app
Public support and privacy pages for the Cycle iOS app (source app: the local `period-tracker` repo). Hand-written HTML and one stylesheet; no build step.

Execution: CLOUD-OK
UI checks in the cloud: headless Playwright against a dev server inside the VM, or the PR preview URL; never the owner's Chrome.

## Layout
- `index.html`: support page (backup, restore, prediction limits)
- `privacy.html`: privacy policy
- `style.css`: the only stylesheet
- `scripts/check_site.py`: offline link, asset and fragment check
- `.github/workflows/ci.yml`: PR CI, job "check"

## Commands
- Preview: open `index.html` locally.
- Check: `python3 scripts/check_site.py`

## Verify
`scripts/check.sh` (full) and `scripts/check.sh --fast` (no simulator, no e2e; same offline check here); ends with `GATE: PASS`.
Browser/e2e checks: headless Playwright via `~/.agents/bin/heavy browser -- <cmd>`.

## Gotchas
- GitHub Pages serves `main` from the root at https://mhju0.github.io/cycle-app/, so merging to `main` publishes.
- The privacy page must match what the app does (no network code, analytics, ads or accounts). Check the app's `docs/spec.md` before changing it.
- At session start read `.memory/README.md` if it exists (private, git-ignored). Before ending a session that changed something, update `.memory/handoff.md`.

## Docs
- `README.md`

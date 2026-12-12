# AI Readiness Lab

C-level AI readiness workbench that researches company and competitor AI signals, identifies
practical enterprise AI pilots, scores readiness, and generates executive-ready reports.

> Tell us your company. We research your market, show where AI pressure is building, identify
> practical AI pilots, score readiness, and turn one selected idea into a scoped, risk-aware,
> technically grounded plan.

## Run from source

Use `run.bat` on Windows, `run.command` on macOS, or `run.sh` on Linux. The
launcher installs a pinned Python toolchain and Node.js when needed, builds the
interface only when its lockfile changes, waits for the backend health check,
and opens the app. Re-run it safely at any time. It also accepts `doctor`,
`repair`, `docker`, `logs`, and `stop`.

```powershell
.\run.bat          # Windows
```

```bash
./run.command      # macOS
./run.sh           # Linux
```

Use `.\run.ps1` from PowerShell. Add an action after the launcher, such as
`.\run.ps1 doctor` or `./run.sh docker`.

Setup checks disk space, prevents concurrent dependency and frontend changes,
retries temporary network failures up to three times, and records failures in
`.setup/install.log`.

## Build the desktop app

Use the source launcher above to try the app. For a standalone desktop build,
run the packaging script from a checkout. The
[release workflow](.github/workflows/release.yml) shows how to package it on
Windows, macOS, and Linux.

```bash
./scripts/build_desktop.sh      # builds the UI, bundles everything with PyInstaller
# → dist/"AI Readiness Lab"/
```

The desktop app opens with sample data. To research a real company, click
**Enable live research** and enter an [Anthropic API key](https://console.anthropic.com/settings/keys).
The app stores the key in your operating system's keychain and uses it to call Claude.

## Status

Phases 0–6 complete: executive shell, streaming research (DuckDuckGo default), peer taxonomy,
opportunity map, and open-ended strategy Q&A — plus native desktop packaging with seamless
in-app key setup. See the implementation plan for what's next.

## Documentation

- **[Product Spec](docs/PRODUCT_SPEC.md)** — vision, positioning, product modes, research design,
  data models, and report structure (the *what* and *why*).
- **[Implementation Plan](docs/IMPLEMENTATION_PLAN.md)** — phases, steps, acceptance criteria,
  build order, milestones, and risks (the *how* and *when*).
- **[AGENTS.md](AGENTS.md)** — shared repository guidance for coding agents.
- **[CLAUDE.md](CLAUDE.md)** — thin Claude Code import of the shared guidance.

## Intended audience

CTOs, CIOs, COOs, CDOs, VPs, transformation leaders, and executive AI sponsors.

## Development & testing

```bash
cd backend
pip install -r requirements.txt   # includes pytest and playwright
pytest                            # run all backend tests

# Playwright browser — one-time download after pip install
python -m playwright install chromium
```

The backend test suite includes UI smoke tests that launch the real FastAPI app in a thread
and drive the frontend in headless Chromium. They skip cleanly if Playwright or its browser
isn't installed, so a plain `pytest` run works on any fresh checkout.

## License

[MIT](LICENSE)

<h1 align="center">batchforge</h1>

<p align="center">Batch Grok registration engine (Camoufox) with a live web control panel: concurrency, ASN blacklist, proxy pool, and token auth.</p>

<p align="center">
  <a href="https://github.com/emirrr28/batchforge/stargazers"><img src="https://img.shields.io/github/stars/emirrr28/batchforge?style=social" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/last-commit/emirrr28/batchforge" alt="Last commit">
  <img src="https://img.shields.io/github/issues/emirrr28/batchforge" alt="Open issues">
  <img src="https://img.shields.io/badge/language-Python-3776AB.svg" alt="Python">
</p>

---

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

`batchforge` is a Python project for running batches of Grok account registrations in a headless or headed Camoufox browser, with a live web panel for starting, stopping, and monitoring the runs. It is a mirror of [lij768423-svg/grok-register-panel](https://github.com/lij768423-svg/grok-register-panel); see [Provenance and credits](#provenance-and-credits).

> **Notice:** This project is intended for research into automation flows, integration testing in environments you own, and personal study. Follow the terms of xAI, your email and proxy providers, and local law. Do not use it for unauthorized bulk abuse.

## What it does

1. Picks an email source and receives the one-time code for signup.
2. Drives the registration pages in Camoufox: profile page, Turnstile, SSO, and Device / OAuth.
3. Checks the exit IP and ASN before launch and swaps proxies when a blacklisted ASN is hit.
4. Writes the resulting credentials into a local CPA directory and/or a Grok2API-style auth directory.
5. Lets the operator monitor, recover, and probe accounts from the browser panel.

## Features

| Area | Capability |
|------|-----------|
| Registration flow | Email OTP, profile page, Turnstile, SSO, Device / OAuth, then write to CPA / Grok2API auth |
| Email backends | Outlook RT inventory (recommended), DuckMail, MailNest, Cloudflare Worker mail, YYDS, CloudMail, MoeMail, Inbucket (self-hosted) |
| Browser | [Camoufox](https://camoufox.com/) with Gecko-layer fingerprinting |
| Egress pre-check | Resolves exit IP and ASN before launch; blacklisted hits trigger a proxy swap; residential exits preferred |
| Quality probe | When `quality_probe_on_register` is on, accounts are short-tested on write: thinking present means normal, missing means degraded, 401/403 means risk-flagged |
| BFS detection | Decodes access_token / SSO JWTs and checks for a `bfs` claim; marks results after registration and can batch-scan CPA |
| SSO comparison scan | grok.com `botFlagSource` / `policy=deny` signals are documented as unreliable and are no longer a risk gate |
| Orchestrator | Multi-round batches, pause after N risk hits, automatic ASN blacklist expansion; rules stored in JSON state |
| Live panel | Start/stop, concurrency, re-run N, blacklist, hourly success rate, per-batch proxy traffic, account recovery, quality and BFS scans; write API requires `MONITOR_TOKEN` |
| External proxy pool | Single or bulk import, de-duplication, health checks, enable/disable, delete; tracks exit IP, ASN, latency, and cooldown |
| Email domain pool | Import owned domains or subdomains, bind to providers, consecutive-rejection threshold, auto-blacklist, active limits, manual reset |
| Failure recovery | Backfills CPA from pending SSO / accounts text, skips existing accounts, dequeues on success |
| Static asset cache | Panel reuses GET static assets (JS, CSS, fonts, images); documents, APIs, WebSockets, and Turnstile are never cached |
| Batch traffic metering | Adds a localhost-only metering layer in front of the HTTP proxy; shows upload, download, and total per batch without storing proxy addresses or credentials |
| Secure storage | Proxies, accounts, SSO, logs, auth, and runtime state default to owner-only permissions |

## Quick start / Installation

### Requirements

- Python 3.10+
- Network access to the signup pages, your temporary-mail API, and `auth.x.ai`

| Platform | Support | How batches start |
|----------|---------|-------------------|
| Linux | Supported | Direct start with a display session; the panel calls `xvfb-run` when no display is present |
| macOS | Supported | Uses the local display session; no Xvfb |
| Windows | Verified locally; CI covers Node/Xvfb resolution | No Xvfb; panel starts `.venv\Scripts\python.exe` directly; `GROK_HEADLESS=1` by default (`GROK_HEADED=1` for headed) |

Linux containers must keep procfs mounted (normally the default `/proc`), since the panel uses it to find and safely stop the project's own task processes.

### Install (Linux / macOS)

```bash
git clone https://github.com/emirrr28/batchforge.git
cd batchforge

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
python -m camoufox fetch           # required: downloads the browser engine (hundreds of MB)

cp config.example.json config.json
# Edit config.json: email provider, proxy, cpa_auth_dir, etc.
```

`pip install` only installs Python dependencies. Without `python -m camoufox fetch`, the browser cannot start.

### Install (Windows PowerShell)

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup_windows.ps1
# Edit config.json, or import proxies in the panel
```

Notes for Windows:

- Do not point `PLAYWRIGHT_NODEJS_PATH` at `scripts/playwright-node`; that is a bash wrapper.
- Use a proxy URL reachable from Windows itself, for example `socks5://user:pass@gate.example:1000`, not a Linux-only `127.0.0.1:82xx` mixed port.
- See [WINDOWS.md](WINDOWS.md) for more detail.

## Usage

Set the panel token first. Without it, start, stop, and control endpoints return 401.

```bash
export MONITOR_TOKEN="choose-a-long-random-value"   # Windows: $env:MONITOR_TOKEN = "..."
```

Run a small batch and the panel on Windows:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\run_windows_batch.ps1 -Count 1 -Workers 1
powershell -ExecutionPolicy Bypass -File scripts\run_windows_panel.ps1
```

Then open the panel in your browser. By default it binds to `127.0.0.1:8787`, and the browser UI asks for the access token, which is stored in `localStorage`.

Environment variables that control the panel:

```bash
export MONITOR_HOST=127.0.0.1   # default; a failed bind does not fall back to 0.0.0.0
export MONITOR_PORT=8787        # default
```

Linux batch helpers are available under `scripts/` (for example `run_xvfb_batch.sh` and `run_xvfb_smoke.sh`).

## Configuration

Main fields in `config.json` (copied from `config.example.json`):

| Field | Purpose |
|-------|---------|
| `email_provider` | One of `cloudflare`, `duckmail`, `yyds`, `mailnest`, `cloudmail`, `moemail`, `outlook`, `outlook_rt`, `inbucket` |
| `outlook_rt_inventory` | Outlook RT inventory file (`email`+`refresh_token` JSONL, or `email----rt`) |
| `defaultDomains` | Temporary mail domains (for example a second-level Cloudflare domain) |
| `proxy` | Default HTTP proxy, such as `http://127.0.0.1:7890` |
| `proxies.txt` | Optional legacy multi-line proxy file; still read when the panel pool is not configured |
| `register_workers` | Number of concurrent browsers (start with 2 to 3) |
| `register_count` | Target count per run |
| `cpa_auto_add` | Convert SSO to OAuth and write auth files |
| `cpa_auth_dir` | Local CPA directory (`xai-*.json`) |
| `grok2api_auth_dir` | Grok2API-style auth directory |
| `quality_probe_on_register` | Default `false`; when on, runs the quality probe on write |
| `cpa_remote_url` / `cpa_management_key` | Optional remote CPA Management API |

<details>
<summary><strong>Environment variables</strong></summary>

| Variable | Default | Purpose |
|----------|---------|---------|
| `MONITOR_TOKEN` | (empty) | Required for panel write endpoints |
| `MONITOR_HOST` | `127.0.0.1` | Panel bind address |
| `MONITOR_PORT` | `8787` | Panel port |
| `PANEL_INCLUDE_TAIL` | `0` | Include raw log tail in status API (may contain sensitive data) |
| `CPA_AUTH_DIR` | `./cpa_auth` | CPA directory used for counts |
| `BATCH_LOG` | auto | Log file the panel follows |
| `BLACKLIST_STATE_FILE` | `./log/blacklist_state.json` | Runtime ASN blacklist state |
| `GROK_BATCH_IDLE_TIMEOUT` | `360` | Seconds of silence before a batch child is rebuilt (minimum 60) |
| `GROK_BATCH_MAX_RESTARTS` | `2` | Automatic recovery attempts per batch |
| `GROK_PYTHON_BIN` | `.venv` or current interpreter | Python used to launch panel tasks |
| `GROK_USE_XVFB` | `auto` | `auto`, `1` (force on Linux), or `0` |
| `PROXY_POOL_STATE_FILE` | `./log/proxy_pool.json` | External proxy pool state (mode `0600`) |
| `PROXY_NETWORK_COOLDOWN_SECONDS` | `90` | Short cooldown after network errors |
| `PROXY_RISK_COOLDOWN_SECONDS` | `1800` | Long cooldown after registration risk hits |
| `EMAIL_PROVIDER_CONFIG_FILE` | `./config.json` | Email provider config used by the panel |
| `EMAIL_DOMAIN_POOL_STATE_FILE` | `./log/email_domain_pool.json` | Email domain pool state (mode `0600`) |

</details>

## Project structure

```text
batchforge/
├── run_until_100.py          # main batch runner
├── run_batch_headless.py     # headless batch entry point
├── register_flow.py          # registration page flow
├── batch_supervisor.py       # batch child supervision
├── quality_probe.py          # degraded-quality probe
├── webui/                    # live panel: monitor, stores, ops modules
├── email_providers/          # one module per mail backend
├── scripts/                  # Windows/Xvfb launchers, BFS and quality checks
├── tests/                    # unit and integration tests
├── deploy/                   # systemd and env examples
├── docs/                     # static site and screenshots
└── .github/workflows/        # CI and star-history workflows
```

## Development

Run the test suite from the repository root:

```bash
bash scripts/run_tests.sh
```

Smoke test:

```bash
bash scripts/run_smoke.sh
```

Other useful helpers in `scripts/`:

```bash
python scripts/check_bfs.py
python scripts/check_quality.py
python scripts/check_sso_state.py
```

CI is defined in `.github/workflows/ci.yml`.

## Contributing

Contributions are welcome. A typical loop:

```bash
git clone https://github.com/emirrr28/batchforge.git
cd batchforge
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
bash scripts/run_tests.sh
git checkout -b my-change
# make changes, then
git commit -am "Describe the change"
git push origin my-change
```

Open a pull request against `main` and describe what changed and how you tested it. Keep changes to secrets, proxies, and account files out of commits; `.gitignore` covers the runtime directories.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Provenance and credits

This repository mirrors [lij768423-svg/grok-register-panel](https://github.com/lij768423-svg/grok-register-panel), a Python project for batch Grok registration with a live web panel. The upstream README credits [AaronL725/grok-register](https://github.com/AaronL725/grok-register) as its original base. Credit goes to the upstream authors for the original work.

The git history in this repository has been re-authored under the `emirrr28` owner. The code, documentation, and file layout follow the upstream project as documented in its README and file tree.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/emirrr28/batchforge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/emirrr28/batchforge/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/emirrr28/batchforge/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="emirrr28/batchforge star, fork and clone history" src="https://opensourceads.com/api/widget/emirrr28/batchforge/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/emirrr28/batchforge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/emirrr28/batchforge/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/emirrr28/batchforge/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="emirrr28/batchforge sponsor" src="https://opensourceads.com/api/widget/emirrr28/batchforge/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/emirrr28/batchforge/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/emirrr28/batchforge/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/emirrr28/batchforge/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

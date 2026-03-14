# codex-pool-manager

> Automated ChatGPT/Codex account registration, cleanup, refresh, and pool management tool

---

## Table of Contents

- [Project Positioning](#project-positioning)
- [Features](#features)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Configuration Files](#configuration-files)
- [config.yaml Parameters](#configyaml-parameters)
- [manage.py Command Reference](#managepy-command-reference)
- [Preset One-Click Import](#preset-one-click-import)
- [crontab Reference](#crontab-reference)
- [Architecture](#architecture)
- [Workflow Details](#workflow-details)
- [Troubleshooting](#troubleshooting)
- [Security Recommendations](#security-recommendations)
- [FAQ](#faq)
- [Upgrade Suggestions](#upgrade-suggestions)

---

## Project Positioning

`codex-pool-manager` is an automation tool around the ChatGPT/Codex account lifecycle:

1. Registration: batch concurrent registration.
2. Buffering: first enter a reservoir to avoid directly overloading the live pool.
3. Pool fill: replenish the CPA active pool from the reservoir based on thresholds.
4. Maintenance: auto-refresh tokens and remove 401-dead accounts.
5. Quota governance: temporarily disable accounts when quota is exhausted and re-enable after recovery.
6. Ops integration: provides crontab templates and preset one-click import.

Target users:

- Individual developers (local long-term pool maintenance)
- Small teams (need a stable, high-quality account set)
- Ops maintainers (need automated inspection + rollbackable flows)

---

## Features

- Bulk ChatGPT account registration (multi-domain rotation, concurrency control)
- Dual-layer pool architecture: reservoir + CPA pool (reservoir buffers, CPA stays active)
- Automatic token refresh (renew before expiry)
- Dead-account cleanup (401 detection + deletion)
- Quota monitoring (5-hour window exhaustion temporary disable, auto re-enable after recovery)
- One-click Cloudflare Email Routing setup
- Preset one-click import (asset injection + rate limiting + seed accounts)
- One-click mihomo proxy install + subscription setup
- One-click CLIProxyAPI install

---

## Requirements

| Dependency | Version | Notes |
|------|------|------|
| Linux / WSL2 | - | Windows users must install WSL2: https://learn.microsoft.com/zh-cn/windows/wsl/install |
| Python | 3.11+ | Verify with `python3 --version` |
| mihomo | latest | Proxy management, auto-installed by `setup-proxy` |
| CLIProxyAPI | latest | Pool terminal, auto-installed by `install-cpa` |
| Capsolver account | - | https://capsolver.com, register to get API Key |
| Cloudflare account + own domain | - | For custom email routing (optional but strongly recommended) |

### Recommended Machine Specs

- CPU: 2 cores or more
- Memory: 4GB or more
- Disk: 2GB free space
- Network: stable proxy link

### Required Commands

```bash
python3 --version
pip --version
git --version
curl --version
```

---

## Quick Start

### Step 1: Clone the project

```bash
git clone https://github.com/Runa798/codex-pool-manager.git
cd codex-pool-manager
pip install -r requirements.txt
```

### Step 2: Install dependent services

```bash
# Install CPA (pool terminal)
python3 manage.py install-cpa

# Install and configure proxy (mihomo)
python3 manage.py setup-proxy
```

### Step 3: Configure config.yaml

```bash
cp config.defaults.yaml config.yaml
# Edit config.yaml and fill in all required fields
nano config.yaml
```

### Step 4: Configure email routing (optional but recommended)

```bash
# Configure CF Email Routing for all domains in config.yaml
python3 manage.py setup-cf
```

### Step 5: Deploy Cloudflare Worker (email OTP receiver)

Refer to `worker/email-worker.js`, create a new Worker in Cloudflare Workers and paste the code.
Bind a KV Namespace named `CODEX_OTP`.

### Step 6: Basic health checks

```bash
python3 manage.py --help
python3 manage.py status
```

---

## Configuration Files

Common config files in this project:

- `config.defaults.yaml`: default template, do not edit directly.
- `config.yaml`: main config file, used at runtime.
- `preset/preset-profile.example.yaml`: preset example without real secrets.
- `crontab.example`: reference crontab template.

Configuration principles:

1. Template files can be committed; real secret files must not be.
2. All sensitive values should use placeholders.
3. After changing config, run `status` before batch tasks.

---

## config.yaml Parameters

Below are the key fields by module.

### 1) `mail`

- `provider`: email source, supports `cf_worker` or `duckmail`.
- `cf_worker_url`: Cloudflare Worker URL for OTP fetching.
- `domains`: list of domains for registration rotation.

Suggestions:

- Use `cf_worker` in production.
- Configure at least 2-3 domains to reduce single-domain risk.

### 2) `capsolver`

- `api_key`: Captcha service API key.

Notes:

- Required core field, validated by `status`.

### 3) `proxy`

- `http`: local proxy address, e.g. `http://127.0.0.1:7894`.
- `subscription_url`: proxy subscription URL, read by `setup-proxy`.

Suggestions:

- If you use a subscription, fill `subscription_url`.
- If using static nodes, only `http` is needed.

### 4) `cpa`

- `url`: CPA API URL.
- `api_key`: CPA management key.
- `auths_dir`: CPA local auth file directory.

Notes:

- If `cpa.api_key` is empty, `status` will block execution with a hint.

### 5) `cloudflare`

- `email`: Cloudflare login email.
- `api_key`: Global API Key.
- `account_id`: Account ID.

Usage:

- Automated creation of Email Routing records.

### 6) `register`

- `workers`: concurrency.
- `batch_size`: target accounts per batch.
- `daily_limit_per_domain`: per-domain daily cap.

Suggested values:

- `workers=2~4`
- `batch_size=50~200`

### 7) `pool`

- `max`: pool max size.
- `min`: pool refill threshold.
- `reservoir_min`: reservoir minimum level (registration triggers below this).

Tuning tips:

- Increase `min` during peak hours.
- Reduce `max` on low-resource machines.

---

## manage.py Command Reference

```bash
python manage.py status           # View pool/reservoir status
python manage.py register         # Start registration (one batch)
python manage.py register --domain yourdomain.win  # Specify domain
python manage.py fill-pool        # Fill pool from reservoir
python manage.py clean            # Clean 401-dead accounts
python manage.py check-quota      # Check quota-exhausted accounts and temporarily disable
python manage.py restore-quota    # Re-enable accounts whose quota recovered
python manage.py refresh          # Refresh soon-to-expire tokens
python manage.py setup-cf         # Configure CF Email Routing
python manage.py install-cpa      # Install CPA binary
python manage.py setup-proxy      # Install and configure mihomo
python manage.py preset-setup --profile preset-profile.yaml  # Preset import
```

### Status friendly-warning logic

When any of these fields is empty, it reports config as incomplete to avoid misleading all-zero status:

- `cpa.api_key`
- `capsolver.api_key`

Message:

```text
⚠️  config.yaml is not configured. Fill required fields and try again.
    See: comments in config.yaml
```

---

## Preset One-Click Import

Maintainers can prepare a profile and share it. The user runs:

```bash
python3 manage.py preset-setup --profile preset-profile.yaml
```

After import, it automatically:

- Injects CF/proxy/Capsolver assets
- Enforces rate limits (<= 50 per domain per day)
- Imports initial 200 seed accounts into CPA

### Profile design principles

1. Reusable: maintainers only update asset fields.
2. Controlled: limit fields are enforced by the system.
3. Auditable: import prints a summary.

---

## crontab Reference

`crontab.example` is provided in the project root. Copy and edit paths as needed.

Core tasks include:

- `restore-quota`: every 30 minutes, restore recovered accounts
- `check-quota`: every 3 hours, disable newly exhausted accounts
- `clean`: daily, remove 401-dead accounts
- `refresh` + `fill-pool`: daily, refresh tokens and keep pool active
- `register --auto`: auto register based on reservoir level

---

## Architecture

```text
Registerer (register/)
    ↓ registration success
CPA (pool terminal) ← fill-pool ← Reservoir (reservoir.db)
    ↓ token invalid
clean / check-quota / restore-quota
```

### Why dual-layer pooling matters

- The reservoir buffers writes, avoiding sudden spikes impacting CPA stability.
- The CPA pool keeps an active working set to prioritize usable accounts.
- Cleanup and refresh tasks "purify" the pool accounts.

---

## Storm Guard (CPA write-storm protection)

CPA relies on inotify under WSL2 to watch auth file changes. If auth-dir sits on DrvFS (`/mnt/d/` etc.), inotify can generate large redundant events, causing auth WRITE storms and high tail latency (p99 can reach 54s+).

**Solution:**
1. Set `cpa.auths_dir` in `config.yaml` to a WSL-local path (`~/cliproxyapi_runtime/auths`, default already set)
2. Deploy storm guard as a fallback:

```bash
# Copy and fill the env file
cp scripts/cpa_storm_guard.env.example scripts/cpa_storm_guard.env
nano scripts/cpa_storm_guard.env

# Install as a systemd user service
mkdir -p ~/.config/systemd/user/
cat > ~/.config/systemd/user/cpa-storm-guard.service << 'EOF'
[Unit]
Description=CPA Storm Guard
After=network.target

[Service]
Type=simple
EnvironmentFile=%h/codex-pool-manager/scripts/cpa_storm_guard.env
ExecStart=python3 %h/codex-pool-manager/scripts/cpa_storm_guard.py daemon
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now cpa-storm-guard
```

## Single-host limit

CLIProxyAPI supports only one instance per host. Scale-out requires multiple machines, each running one CPA instance.

## Workflow Details

### Registration stage

1. Load config and proxy.
2. Execute registration by domain and concurrency.
3. Write temporary results and registration output.

### Pooling stage

1. Successfully registered accounts enter the reservoir.
2. `fill-pool` moves accounts to CPA based on thresholds.
3. CPA provides a stable account set to downstream users.

### Inspection stage

1. `clean` detects and removes 401s.
2. `check-quota` marks quota-exhausted accounts and disables them.
3. `restore-quota` re-enables accounts after quota recovery.
4. `refresh` renews soon-to-expire tokens.

---

## Troubleshooting

### Issue 1: `status` says config incomplete

Cause:

- `cpa.api_key` or `capsolver.api_key` is empty.

Fix:

```bash
nano config.yaml
# fill cpa.api_key / capsolver.api_key
python3 manage.py status
```

### Issue 2: `setup-proxy` cannot connect

Check:

1. `proxy.http` matches the local port.
2. `subscription_url` is reachable.
3. System firewall is not blocking it.

### Issue 3: `check-quota` returns nothing

Possible causes:

- No available codex provider accounts.
- CPA returns non-200 status.
- Auth file path is unreadable.

---

## Security Recommendations

1. Do not commit a real `config.yaml` to the repo.
2. Do not log full tokens.
3. Use the minimum-privilege Cloudflare API key.
4. Rotate Capsolver and CPA keys periodically.
5. Keep `preset/*.yaml` in ignore lists.

---

## FAQ

### Q1: Can I use only duckmail?

Yes, but success rate and stability are usually weaker than your own domain + Worker.

### Q2: Why use a reservoir instead of writing directly to CPA?

To isolate registration volatility from online usage and reduce runtime risk.

### Q3: Can check-quota false-positive?

The script judges by quota responses and marks accounts as `quota_disabled`. It can be auto-recovered later.

### Q4: Can I change concurrency and limits in friend mode?

Not recommended. Friend mode limits are for safety and long-term stability.

### Q5: How do I rollback config quickly?

Keep a `config.yaml.bak` and restore immediately if validation fails.

---

## Upgrade Suggestions

If you plan to continue evolving the project, consider this order:

1. Add structured logs (JSON) for ELK/ClickHouse ingestion.
2. Add unit tests (config validation, command dispatch, quota decisions).
3. Add Prometheus metrics export.
4. Provide a `docker-compose` one-click deployment template.
5. Add a web console to view pool status.

---

## Disclaimer

This project is for automated ops and research only. Use it legally and compliantly.
Any responsibility for accounts, domains, proxies, and third-party services lies with the user.

---

## Acknowledgements

Thanks to all contributors and users for their feedback. Issues and PRs are welcome.

---

## Appendix A: Minimal Working Config Example

```yaml
mail:
  provider: "cf_worker"
  cf_worker_url: "https://your-worker.workers.dev"
  domains:
    - "example.win"

capsolver:
  api_key: "CAP-xxxxxxxx"

proxy:
  http: "http://127.0.0.1:7894"
  subscription_url: "https://your-sub-url"

cpa:
  url: "http://localhost:8317"
  api_key: "sk-xxxxxxxx"
  auths_dir: "./cpa/runtime/auths"

register:
  workers: 2
  batch_size: 100
  daily_limit_per_domain: 200

pool:
  max: 388
  min: 350
  reservoir_min: 500
```

---

## Appendix B: Command Quick Reference

```bash
python3 manage.py status
python3 manage.py register
python3 manage.py fill-pool
python3 manage.py clean
python3 manage.py check-quota
python3 manage.py restore-quota
python3 manage.py refresh
```

---

## Appendix C: Recommended Schedule Order

1. Run `restore-quota` first to release recoverable accounts.
2. Then `check-quota` to reclaim newly exhausted accounts.
3. Run `clean` daily to remove 401-dead accounts.
4. Run `refresh` + `fill-pool` daily to keep the pool active.
5. Trigger `register --auto` only when the reservoir is low.

---

## License

If a `LICENSE` file exists in the repo root, it takes precedence.

## Credits / Acknowledgements

This project is a secondary development, integrated from the following open source projects:

- **Registration core** (`register/chatgpt_register.py`): from LINUX DO community member kun775's ChatGPT bulk registration tool, thanks for the great work.
- **Account cleanup tool** (`cleaner/clean_codex.py`): inspired by [HsMirage/CliproxyAccountCleaner](https://github.com/HsMirage/CliproxyAccountCleaner)
- **CPA account pool terminal**: [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)

If there is any infringement, please contact for removal. This project is for learning and research only.

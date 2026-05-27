# 🪽 Hermes Tools

> Custom tools, scripts, and utilities powering the Hermes autonomous AI agent.

Built by **Abdul Moez** · [github.com/ladylogsworth](https://github.com/ladylogsworth)

---

## 📦 What's In Here

Hermes Tools is the operational backbone of the Hermes agent system — a curated collection of scripts organized by domain. Each tool is designed to be callable by the agent directly or run standalone from the terminal.

---

## 🗂️ Categories

### 🚀 Deployment
Scripts for deploying and managing applications on production servers.

| Script | Description |
|---|---|
| `deploy/rsync_deploy.sh` | rsync-based deploy with pre-deploy validation gate |
| `deploy/service_restart.sh` | Restart systemd services with health check |
| `deploy/rollback.sh` | Roll back to the previous deployment |
| `deploy/pycache_clear.sh` | Purge all `__pycache__` and `.pyc` files |

### 📊 Monitoring
Health checks, uptime tracking, and alerting utilities.

| Script | Description |
|---|---|
| `monitoring/health_check.sh` | HTTP health check with status code reporting |
| `monitoring/log_tail.sh` | Tail multiple service logs simultaneously |
| `monitoring/disk_alert.sh` | Alert when disk usage exceeds threshold |
| `monitoring/service_status.sh` | Report status of all registered services |

### 🤖 Automation
Task automation scripts for recurring operations.

| Script | Description |
|---|---|
| `automation/git_sync.sh` | Pull latest changes and restart services |
| `automation/backup.sh` | Backup database and media to remote storage |
| `automation/cron_report.sh` | Generate daily summary of cron job results |
| `automation/cleanup.sh` | Remove temp files, old logs, and build artifacts |

---

## 🚀 Installation

```bash
git clone https://github.com/ladylogsworth/hermes-tools.git
cd hermes-tools
chmod +x **/*.sh
```

Copy to your agent's tools directory or add to `PATH`:
```bash
export PATH="$PATH:/path/to/hermes-tools/bin"
```

---

## ⚙️ Configuration

Most scripts read from a shared `.hermes.env` file at the repo root:

```env
DEPLOY_HOST=root@your-server.com
DEPLOY_PATH=/opt/your-app/
SERVICE_NAME=your-service
SLACK_WEBHOOK=https://hooks.slack.com/...   # optional alerts
```

---

## 🎮 Usage Examples

```bash
# Deploy with validation
bash deploy/rsync_deploy.sh

# Check all services
bash monitoring/service_status.sh

# Run a backup
bash automation/backup.sh --dest s3://my-bucket/backups/

# Tail logs for debugging
bash monitoring/log_tail.sh nginx gunicorn
```

---

## 🛠️ Adding a New Tool

1. Create your script in the appropriate category folder
2. Add a shebang line (`#!/usr/bin/env bash`) and `set -euo pipefail`
3. Register it in `tools.yml` so Hermes can discover it
4. Add a row to this README's category table

---

## 📄 License

MIT · © Abdul Moez · [github.com/ladylogsworth](https://github.com/ladylogsworth)

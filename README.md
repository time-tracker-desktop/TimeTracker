# TimeTracker



<div align="center">

<img src="app/static/images/timetracker-logo.svg" alt="TimeTracker" width="120">

### Self-hosted time tracking, invoicing and Peppol e-invoicing for freelancers and teams — with no per-seat fees.

<img src="docs/assets/demo.gif" alt="TimeTracker: login, dashboard, log time, invoices" width="800">

</div>

---

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [TimeTracker-Windows-x64.7z](../../releases) | Run installer → launch TimeTracker |
| **Linux x64** | [TimeTracker-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [TimeTracker-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

### First 5 minutes

1. Open [http://localhost:8080](http://localhost:8080) and create the admin account.
2. Add a client under **Clients → Create Client**.
3. Create a project under that client (**Projects → Create Project**).
4. Start a timer or log time against the project.
5. Optional: generate a draft invoice under **Invoices**.

---

## Why TimeTracker?

- **Peppol & EN 16931 e-invoicing** — Send invoices yourself via the bundled Peppol Bridge; embed Factur-X / ZUGFeRD XML in PDFs. No paid SaaS middleman for e-invoicing.
- **Self-hosted** — Your timers, clients, and invoices stay on your server (Docker, NAS, VPS, or Raspberry Pi).
- **GPL-3.0 open source** — Free to use, modify, and run commercially; features are never locked behind a paywall.
- **No per-user pricing** — Unlimited users and projects; optional one-time supporter key only hides donate prompts.

| Feature | TimeTracker | Toggl Track | Clockify | Harvest |
|---------|-------------|-------------|----------|---------|
| **Self-hosted** | ✅ Full control | ❌ Cloud only | ❌ Cloud only | ❌ Cloud only |
| **Open source** | ✅ GPL-3.0 | ❌ | ❌ | ❌ |
| **Built-in invoicing** | ✅ PDF + Peppol / Factur-X | ⚠️ Limited / paid add-ons | ⚠️ Limited | ✅ |
| **Peppol / EN 16931** | ✅ Bundled bridge | ❌ | ❌ | ❌ |
| **Per-seat pricing** | ✅ Unlimited users | ❌ Paid seats | ⚠️ Free tier limits | ❌ Paid seats |
| **Persistent server timers** | ✅ | ⚠️ Client-side | ⚠️ Client-side | ⚠️ Client-side |

---

## What is TimeTracker?

TimeTracker is a **self-hosted, web-based time tracking application** for freelancers, teams, and agencies who need professional time management with complete control over their data — an open-source alternative to Toggl Track, Clockify, and Harvest.

**Perfect for:**
- **Freelancers** tracking billable hours across multiple clients
- **Small teams** managing projects and productivity
- **Agencies** needing reporting and client billing
- **EU businesses** that must send Peppol / EN 16931 e-invoices
- **Privacy-focused organizations** that want self-hosted tooling

---

## Features

Timers, projects, clients, CRM pipeline, PDF + Peppol invoicing, expenses, reports, OIDC/SSO, REST API, and optional mobile/desktop apps.

---

## Screenshots

<div align="center">

### Login & profile
<div>
  <img src="docs/assets/screenshots/Login.png" alt="Login" width="45%">
  <img src="docs/assets/screenshots/Profile.png" alt="Profile" width="45%">
</div>

### Projects & tasks
<div>
  <img src="docs/assets/screenshots/Projects.png" alt="Projects" width="45%">
  <img src="docs/assets/screenshots/Tasks.png" alt="Tasks" width="45%">
</div>

### Kanban
<img src="docs/assets/screenshots/Kanban.png" alt="Kanban Board" width="700">

### Time tracking
<div>
  <img src="docs/assets/screenshots/LogTime.png" alt="Log Time" width="45%">
  <img src="docs/assets/screenshots/TimeEntryTemplates.png" alt="Time Entry Templates" width="45%">
</div>

### Invoicing & clients
<div>
  <img src="docs/assets/screenshots/Invoices.png" alt="Invoices" width="45%">
  <img src="docs/assets/screenshots/Clients.png" alt="Client Management" width="45%">
</div>

### Reports
<div>
  <img src="docs/assets/screenshots/Reports.png" alt="Reports" width="45%">
  <img src="docs/assets/screenshots/UserReports.png" alt="User Reports" width="45%">
</div>

### Admin
<img src="docs/assets/screenshots/AdminDashboard.png" alt="Admin Dashboard" width="700">

### Create flows
<div>
  <img src="docs/assets/screenshots/CreateProject.png" alt="Create Project" width="30%">
  <img src="docs/assets/screenshots/CreateTask.png" alt="Create Task" width="30%">
  <img src="docs/assets/screenshots/CreateClient.png" alt="Create Client" width="30%">
</div>

</div>

---

## 💻 System Requirements

### Minimum Requirements

**For Small Teams (1-5 users):**
- **CPU**: 1 core (2.0 GHz+)
- **RAM**: 2 GB
- **Storage**: 10 GB free space
- **OS**: Linux, macOS, or Windows (with Docker)
- **Docker**: 20.10+ and Docker Compose 2.0+

**For Production (5+ users):**
- **CPU**: 2+ cores (2.4 GHz+)
- **RAM**: 4 GB
- **Storage**: 20 GB free space (SSD recommended)
- **OS**: Linux (Ubuntu 20.04+, Debian 11+, or similar)
- **Docker**: 20.10+ and Docker Compose 2.0+
- **PostgreSQL**: 13+ (included in Docker Compose)

### Recommended Requirements

**For Optimal Performance:**
- **CPU**: 4+ cores (3.0 GHz+)
- **RAM**: 8 GB
- **Storage**: 50+ GB SSD
- **Network**: Stable internet connection (for updates and optional telemetry)
- **Backup**: Automated backup solution for database

### Platform Support

- ✅ **Linux** (Ubuntu, Debian, CentOS, RHEL, etc.)
- ✅ **macOS** (Intel and Apple Silicon)
- ✅ **Windows** (Windows 10/11 with WSL2 or Docker Desktop)
- ✅ **Raspberry Pi** (Raspberry Pi 4 with 2GB+ RAM)
- ✅ **Cloud Platforms** (AWS, Azure, GCP, DigitalOcean, etc.)

### Database Options

- **PostgreSQL** (Recommended for production)
  - Version 13+ required
  - Included in Docker Compose setup
  - Supports all features including full-text search

- **SQLite** (Development/Testing only)
  - No setup required
  - Suitable for single-user or testing
  - Limited concurrent write performance

### Browser Support

TimeTracker works with all modern browsers:
- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Opera 76+

---

## 💡 Use Cases

### For Freelancers
Track time across multiple client projects, generate professional invoices, and understand where your time goes. TimeTracker helps you bill accurately and identify your most profitable clients.

### For Teams
Assign tasks, track team productivity, and generate reports for stakeholders. See who's working on what, identify bottlenecks, and optimize team performance.

### For Agencies
Manage multiple clients and projects simultaneously. Track billable hours, generate client invoices, and analyze project profitability — all in one place.

### For Personal Projects
Even if you're not billing anyone, understanding where your time goes is valuable. Track personal projects, hobbies, and learning activities to optimize your time.

---

## AI Helper (Ollama or hosted)

TimeTracker includes an optional **server-side AI helper** for the web app and API clients. **New installs default to AI off** (`AI_ENABLED=false` in `env.example` and in the root `docker-compose.yml` app service) so time tracking works without downloading a large language model.

- **Enable (any setup)**: set `AI_ENABLED=true` (environment or **Admin → System Settings → AI Helper**).
- **Ollama**: set `AI_PROVIDER=ollama`, `AI_MODEL=...`, and `AI_BASE_URL` to `http://ollama:11434` when Ollama runs in Docker on the same Compose network, or `http://127.0.0.1:11434` when Ollama runs on the host.
- **OrcaRouter** (hosted multi-model gateway): set `AI_PROVIDER=orcarouter`, `AI_BASE_URL=https://api.orcarouter.ai`, and `AI_API_KEY=...`.
- **Hosted OpenAI-compatible**: set `AI_PROVIDER=openai_compatible` and `AI_API_KEY=...`

The AI helper is exposed as:

- Session web UI JSON: `POST /api/ai/chat` (same-origin, login required)
- REST API v1: `POST /api/v1/ai/chat` (API token required, scopes `read:ai`/`write:ai`)

**Time entry suggestions** (when `AI_ENABLED=true`):

- `GET /api/ai/suggest` — deterministic suggestions from recent patterns and active tasks; optional `?q=` filters by notes/project name; `?rich=true` merges LLM suggestions when configured. AI failures return deterministic results only.
- **Start Timer** modal: horizontal suggestion chips above the project field (refresh for LLM-enhanced suggestions).
- **Log Time** form: “✦ Autofill” popover and ghost-text autocomplete on the notes field (`app/static/js/ai_autocomplete.js`).

All suggestion UI is hidden when AI is disabled (`ai_enabled` in template context).

### Bundled Ollama service (Docker Compose, opt-in)

The root `docker-compose.yml` defines a CPU-only **`ollama`** service and a one-shot **`ollama-init`** sidecar that pulls `AI_MODEL` (default `llama3.1`, ~4.7 GB) into the `ollama_data` volume. These services use the Compose **`ai`** profile so they **do not start by default**.

**Enable bundled Ollama:**

1. In `.env`, set `AI_ENABLED=true`, `AI_PROVIDER=ollama`, `AI_BASE_URL=http://ollama:11434`, and your desired `AI_MODEL`.
2. Start the stack with the profile:

   ```bash
   docker compose --profile ai up -d
   ```

- The app reaches Ollama at `http://ollama:11434` over the Docker network — no host ports need to be opened.
- Change the model by setting `AI_MODEL` in `.env` (e.g. `AI_MODEL=qwen2.5:3b` for lighter hardware) and re-running `docker compose --profile ai up -d`; the init sidecar will pull the new model when needed.
- Pulled models are cached in the `ollama_data` named volume, so subsequent boots are faster.
- Verify in the UI: **Admin → System Settings → AI helper**, then click *Test connection*.
- To pull additional models manually: `docker compose exec ollama ollama pull <model>` (with the `ai` profile active).
- **Hosted provider only (no Ollama containers):** set `AI_PROVIDER=orcarouter` (or `openai_compatible`), `AI_BASE_URL`, and `AI_API_KEY` in `.env`; keep `docker compose up -d` without the `ai` profile.

### Encrypting stored secrets (recommended)

To store sensitive settings (OAuth secrets, mail password, AI API key, Peppol token, 2FA secret) encrypted at rest, set:

- `SETTINGS_ENCRYPTION_KEY` (Fernet key), or
- `SETTINGS_ENCRYPTION_KEY_FILE` (file path with the key on the first line)

---

## 🔧 Configuration

TimeTracker is highly configurable through environment variables. For a comprehensive list and recommended values, see `env.example`.

Common settings:

```bash
# Timezone and locale
TZ=America/New_York
CURRENCY=USD

# Timer behavior
SINGLE_ACTIVE_TIMER=true
IDLE_TIMEOUT_MINUTES=30
ROUNDING_MINUTES=1

# User management
# Note: Only the first username in ADMIN_USERNAMES is auto-created during initialization.
# Additional usernames must self-register (if ALLOW_SELF_REGISTER=true) or be created manually.
ADMIN_USERNAMES=admin,manager
ALLOW_SELF_REGISTER=false

# Security (production)
SECRET_KEY=your-secure-random-key
SESSION_COOKIE_SECURE=true
```

---

## 📊 Analytics & Telemetry

TimeTracker includes **optional** analytics and monitoring features to help improve the application and understand how it's being used. All analytics features are:

- ✅ **Disabled by default** — You must explicitly opt-in
- ✅ **Privacy-first** — No personally identifiable information (PII) is collected
- ✅ **Self-hostable** — Run your own analytics infrastructure
- ✅ **Transparent** — All data collection is documented

### What We Collect (When Enabled)

#### 1. **Structured Logs** (Always On, Local Only)
- Request logs and error messages stored **locally** in `logs/app.jsonl`
- Used for troubleshooting and debugging
- **Never leaves your server**

#### 2. **Prometheus Metrics** (Always On, Self-Hosted)
- Request counts, latency, and performance metrics
- Exposed at `/metrics` endpoint for your Prometheus server
- **Stays on your infrastructure**

#### 3. **Error Monitoring** (Optional - Sentry)
- Captures uncaught exceptions and performance issues
- Helps identify and fix bugs quickly
- **Opt-in:** Set `SENTRY_DSN` environment variable

#### 4. **Product Analytics** (Optional - Grafana OTLP)
- Tracks feature usage and user behavior patterns with advanced features:
  - **Person Properties**: Role, auth method, login history
  - **Group Analytics**: Segment by version, platform, deployment
  - **Rich Context**: Browser, device, environment on every event
- **Sink config:** Set `GRAFANA_OTLP_ENDPOINT` and `GRAFANA_OTLP_TOKEN`

**Rollouts and kill switches** in this application are not driven by remote PostHog feature flags. Use **environment variables** and `app/config.py` (for example `DEMO_MODE`, `ALLOW_SELF_REGISTER`, `ENABLE_TELEMETRY`, `SINGLE_ACTIVE_TIMER`). **Per-user UI visibility** preferences are stored on the user record in the database, not in PostHog. With **`DEMO_MODE`**, the auto-created login is a standard **user** (no admin or settings access).

#### 5. **Installation Telemetry** (Optional, Anonymous)
- Sends anonymous installation data via Grafana OTLP with:
  - Anonymized fingerprint (SHA-256 hash, cannot be reversed)
  - Application version
  - Platform information
- **No PII:** No IP addresses, usernames, or business data
- **Opt-in:** Set `ENABLE_TELEMETRY=true` for detailed analytics; base telemetry remains anonymous

### How to Enable Analytics

```bash
# Enable Sentry error monitoring (optional)
SENTRY_DSN=https://your-sentry-dsn@sentry.io/project-id
SENTRY_TRACES_RATE=0.1  # 10% sampling for performance traces

# Configure Grafana Cloud OTLP sink (optional)
GRAFANA_OTLP_ENDPOINT=https://otlp-gateway-prod-eu-west-2.grafana.net/otlp/v1/logs
GRAFANA_OTLP_TOKEN=your-grafana-otlp-token

# Enable detailed analytics (optional)
ENABLE_TELEMETRY=true
TELE_SALT=your-unique-salt
APP_VERSION=1.0.0
```

### Self-Hosting Analytics

You can self-host all analytics services for complete control:

```bash
# Use docker-compose with monitoring profile
docker-compose --profile monitoring up -d
```

This starts:
- **Prometheus** — Metrics collection and storage
- **Grafana** — Visualization dashboards
- **Loki** (optional) — Log aggregation
- **Promtail** (optional) — Log shipping

### Privacy & Data Protection

> **Telemetry**: TimeTracker can optionally send anonymized usage data to help improve the product (errors, feature usage, install counts). All telemetry is **opt-in**. No personal data is collected. To disable telemetry, set `ENABLE_TELEMETRY=false` or simply don't set the environment variable (disabled by default).

**What we DON'T collect:**
- ❌ Email addresses or usernames
- ❌ IP addresses
- ❌ Project names or descriptions
- ❌ Time entry notes or client data
- ❌ Any personally identifiable information (PII)

**Your rights:**
- 📥 **Access**: View all collected data
- ✏️ **Rectify**: Correct inaccurate data
- 🗑️ **Erase**: Delete your data at any time
- 📤 **Export**: Export your data in standard formats

---

## 🛣️ Roadmap

### Shipped (no longer “planned”)
- **Push notifications** — Browser/PWA web push + optional FCM device registration (VAPID / Firebase env)
- **Automation / workflows** — Rule engine, admin UI, and API (`workflows`)
- **Forecasting** — Budget/project forecasting + CRM deal forecast (optional LLM narrative)
- **FatturaPA / SDI** — Italian e-invoicing XML + intermediary adapter
- **Credit notes, dunning & line tax** — Credit notes, reminder policies/late fees, per-line tax/discounts

### Planned Features
- 📊 **Advanced Analytics** — Deeper charts, insights, and cross-module reporting options
- 🔌 **API Extensions** — Additional RESTful API endpoints for niche integrations and client parity
- 📱 **Mobile & Desktop App Enhancements** — CRM pipeline boards, finance extras, and OIDC browser redirect
- 📈 **Advanced Forecasting** — Richer AI-powered timeline and capacity predictions


---

## Technology stack

Flask, SQLAlchemy, PostgreSQL/SQLite, Tailwind CSS, Docker.

---

## 📄 License

TimeTracker is licensed under the **GNU General Public License v3.0**.

This means you can:
- ✅ Use it commercially
- ✅ Modify and adapt it
- ✅ Distribute it
- ✅ Use it privately

See LICENSE for full details.

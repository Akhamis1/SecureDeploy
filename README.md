<div align="center">

<img src="frontend/public/logo/securedeploy-icon.svg" alt="SecureDeploy logo" width="90"/>

# SecureDeploy

**AI-assisted application security scanning, built for developers.**

Identify security weaknesses before deployment. Scan source code, dependencies, and exposed secrets; prioritize findings; and understand how to remediate risks.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Django](https://img.shields.io/badge/Django-6-092E20?logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)

[Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started) · [Documentation](#documentation) · [Credits](#credits)

</div>

---

## Overview

SecureDeploy is a full-stack web application that brings multiple code security tools into a single developer-friendly workflow. Developers upload a ZIP archive, select a scan level, monitor progress, and review findings in a centralized interface. AI-assisted explanations help users understand vulnerabilities and possible remediation steps, while security scores and downloadable PDF reports make results easier to communicate.

This repository is my portfolio fork of the collaborative General Assembly Unit 4 project. It preserves the original team's work and commit history.

## Features

| Capability | What it provides |
| --- | --- |
| Project management | Create projects, upload source archives, and track scan history. |
| Multi-tool security scanning | Basic and advanced scans using Semgrep, TruffleHog, Trivy, and ClamAV. |
| Vulnerability triage | Filter by severity, locate affected files and lines where available, and review CWE and OWASP classifications. |
| AI-assisted remediation | Gemini-powered explanations and follow-up guidance for findings, plus scan summaries. |
| Security scoring | A numerical score for completed or partial scans, based on finding severity and quantity. |
| Reporting | Generate and download PDF reports for completed scans. |
| Authentication | JWT access and refresh tokens, Google sign-in support, and protected routes. |
| Administration | Platform analytics, common risks, configurable scan rules, and feedback review. |

### Scan levels

| Tool | Purpose | Basic | Advanced |
| --- | --- | :---: | :---: |
| Semgrep | Static analysis and insecure code patterns | ✓ | ✓ |
| TruffleHog | Exposed secrets and credentials | ✓ | ✓ |
| Trivy | Vulnerable dependencies | — | ✓ |
| ClamAV | Malware scanning | — | ✓ |

## Architecture

```mermaid
flowchart TD
    U[Developer] --> F["React / Vite frontend"]
    F --> A["Django REST API"]
    A --> D[(PostgreSQL)]
    A --> Q["Redis + Celery task queue"]
    Q --> W[Scan worker]
    W --> S["Isolated scanning tools"]
    S --> W
    W --> D
    A --> G["Gemini AI explanations"]
    A --> P["PDF reports"]
    P --> F
    D --> A
```

The frontend manages the user experience, and the Django API handles authentication, projects, findings, and administrative operations. Celery runs scans asynchronously using Redis as the broker. Real scanning tools are executed in isolated containers; results are normalized and stored for severity-based review and reporting.

### Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, React Router 7, Vite 7, Axios |
| Backend | Python, Django 6, Django REST Framework, Simple JWT |
| Database | PostgreSQL; SQLite option for local development |
| Background jobs | Celery, Redis |
| Security | Semgrep, TruffleHog, Trivy, ClamAV, Docker |
| AI | Google Gemini |

### Application workflow

1. Register or sign in.
2. Create a project and upload a code archive.
3. Choose a basic or advanced scan.
4. Monitor scan status and review the security score.
5. Investigate findings, review AI-assisted explanations, and track their resolution.
6. Generate a PDF report to share the results.

## Getting started

### Prerequisites

- Python 3.12+
- Node.js 20+ (use a current LTS release compatible with Vite 7)
- Docker Desktop with Docker Compose
- Git Bash on Windows for the simulated runner; Ubuntu/WSL for the real Docker scanner setup

### 1. Clone the repository

```bash
git clone https://github.com/Akhamis1/SecureDeploy.git
cd SecureDeploy
docker compose -f infra/docker-compose.dev.yml up -d
```

### 2. Configure the backend

```bash
cd backend
python -m venv venv
# Linux / WSL:
source venv/bin/activate
# Windows Git Bash alternative: source venv/Scripts/activate
pip install -r requirements.txt
cp .env.example .env
```

Set a unique `SECRET_KEY` in `.env`. To use the local Docker PostgreSQL service, set `DB_NAME=securedeploy` (host `localhost`, port `5433`, user `sd`, development password `dev`). Leave `DB_NAME` empty to use SQLite.

```bash
python manage.py migrate
python manage.py seed_scan_rules
python manage.py createsuperuser
python manage.py runserver
```

The API runs at `http://localhost:8000/api/`. Re-run `seed_scan_rules` after pulling updated default rules.

### 3. Start the background worker

In a new terminal, activate the same virtual environment from `backend/`.

For local development with sample findings, set `SCAN_RUNNER=fake` in `.env`:

```bash
celery -A project worker -l info -P solo
```

For real scans, use Ubuntu/WSL, set `SCAN_RUNNER=docker` and a valid absolute `SCAN_WORKSPACE`, prepare the scanner images and databases as described below, then run:

```bash
celery -A project worker -l info
```

### 4. Start the frontend

In a separate terminal from the repository root:

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Open **http://localhost:5173**. Set `VITE_API_URL` to the backend API if needed. Configure matching Google client IDs for Google sign-in and `GEMINI_API_KEY` in the backend for AI features; never commit actual credentials.

> The fake scan runner returns sample findings for development. It does not perform real security scans.

## Documentation

- [Scan flow and testing](docs/testing-the-scan-flow.md)
- [Scanner sandbox and resource limits](docs/scan-sandbox.md)
- [AI integration and data handling](backend/AI_INTEGRATION.md)
- [Database entity relationship diagram](docs/erd.png)
- [Design wireframes](docs/wireframes.html)

### Database design

![SecureDeploy entity relationship diagram](docs/erd.png)

The core entities are users, projects, scans, findings, reports, feedback, and scan rules.

<details>
<summary><strong>Detailed database design and API reference</strong></summary>

### Tables

| Table | Purpose |
| --- | --- |
| `users` | Accounts. `is_staff` marks administrators. |
| `projects` | A named upload (ZIP file) owned by a user. |
| `scans` | One run of a basic or advanced scan on a project. Stores status, timing, score (0-100), and a `tool_runs` JSON snapshot of the rules used plus progress. |
| `findings` | Individual issues from a scan: tool, rule, severity, CWE, OWASP category, file, line, description, AI explanation, and review status. |
| `reports` | The generated PDF for a scan (one per scan). |
| `feedback` | User ratings, issue reports, and proposals, optionally linked to a scan. Admins track them as new, reviewed, or resolved. |
| `scan_rules` | Admin-managed rules: which tool runs at which level, its config, timeout, and minimum severity. Unique on tool + level. |

### Relationships

| Relationship | Delete behavior |
| --- | --- |
| A user **owns** many projects | cascade |
| A project **has** many scans | cascade |
| A scan **produces** many findings | cascade |
| A scan **has one** report | cascade |
| A user **writes** many feedback entries | cascade |
| A scan is **rated in** many feedback entries (optional) | set null |

`scan_rules` is standalone. Its rules are copied into `scans.tool_runs` when a scan starts, so later rule changes do not alter past scans.

### Enumerations

| Field | Values |
| --- | --- |
| `scans.level`, `scan_rules.level` | `basic`, `advanced` |
| `scans.status` | `queued`, `running`, `completed`, `partial`, `failed` |
| `findings.severity`, `scan_rules.min_severity` | `critical`, `high`, `medium`, `low`, `info` |
| `findings.status` | `open`, `fixed`, `false_positive`, `accepted_risk` |
| `feedback.type` | `rating`, `issue`, `proposal` |
| `feedback.admin_status` | `new`, `reviewed`, `resolved` |

## Routes

All API routes are mounted under `/api/`. Routes marked **Implemented** exist in the code today. The rest are planned.

### Authentication

| Method | Route | Description | Access | Status |
| --- | --- | --- | --- | --- |
| POST | `/api/auth/signup/` | Create an account | Public | Implemented |
| POST | `/api/auth/login/` | Returns `access` and `refresh` tokens | Public | Implemented |
| POST | `/api/auth/google/` | Exchange a verified Google ID token for SecureDeploy JWTs | Public | Implemented |
| POST | `/api/auth/refresh/` | Refresh the access token | Public | Implemented |
| POST | `/api/auth/logout/` | Blacklist the refresh token | User | Implemented |
| GET | `/api/auth/me/` | Current user | User | Implemented |
| GET | `/api/dashboard/` | Dashboard data for the signed-in user | User | Implemented |

### Projects

| Method | Route | Description | Access | Status |
| --- | --- | --- | --- | --- |
| GET | `/api/projects/` | List my projects | User | Implemented |
| POST | `/api/projects/` | Create a project with an archive upload | User | Implemented |
| GET | `/api/projects/:id/` | Retrieve project details | Owner | Implemented |
| PUT/PATCH | `/api/projects/:id/` | Update project fields or replace the archive | Owner | Implemented |
| DELETE | `/api/projects/:id/` | Delete a project | Owner | Implemented |

### Scans

| Method | Route | Description | Access | Status |
| --- | --- | --- | --- | --- |
| POST | `/api/scans/` | Start a `basic` or `advanced` scan (body: `project`, `level`) and queue it | Owner | Implemented |
| GET | `/api/scans/:id/` | Scan status, progress, and score | Owner | Implemented |
| GET | `/api/scans/:id/findings/` | Findings, filterable by severity and status | Owner | Implemented |
| GET | `/api/scan-levels/` | Enabled tools per scan level (`{"basic": [...], "advanced": [...]}`) | User | Implemented |

### Reports

Each scan has at most one report (`reports.scan_id` is unique).

| Method | Route | Description | Access | Status |
| --- | --- | --- | --- | --- |
| POST | `/api/scans/:id/report/` | Generate the PDF report for a finished scan | Owner | Implemented |
| GET | `/api/scans/:id/report/` | Get the report details (`pdf_file`, `generated_at`) | Owner | Implemented |
| GET | `/api/scans/:id/report/download/` | Download the PDF file | Owner | Implemented |
| DELETE | `/api/scans/:id/report/` | Delete the report so it can be regenerated | Owner | Implemented |

### Findings

| Method | Route | Description | Access | Status |
| --- | --- | --- | --- | --- |
| GET | `/api/findings/:id/` | Finding details | Owner | Implemented |
| PUT | `/api/findings/:id/` | Update status (`open`, `fixed`, `false_positive`, `accepted_risk`). Only `status` is writable. | Owner | Implemented |
| POST | `/api/findings/:id/explain/` | Generate or retrieve a saved AI-assisted explanation | Owner | Implemented |

### Feedback

| Method | Route | Description | Access | Status |
| --- | --- | --- | --- | --- |
| POST | `/api/feedback/submit/` | Submit a rating, issue, or proposal | User | Implemented |
| GET | `/api/feedback/mine/` | List my own feedback and review status | User | Implemented |
| GET | `/api/feedback/` | List all feedback | Admin | Implemented |
| PUT | `/api/feedback/:id/` | Set `admin_status`. Only `admin_status` is writable. | Admin | Implemented |

### Admin Analytics

| Method | Route | Description | Access | Status |
| --- | --- | --- | --- | --- |
| GET | `/api/admin/analytics/overview/` | Platform totals, scan statuses, finding severities, average rating, and scans per day | Admin (`is_staff`) | Implemented |
| GET | `/api/admin/analytics/common-risks/` | Top 10 CWEs and OWASP Top 10 (2021) categories, each with its name, finding count and number of projects affected | Admin (`is_staff`) | Implemented |

The overview endpoint returns one platform-wide response spanning all users. It returns `401` when signed out and `403` for authenticated non-staff users.

Response fields:

| Field | Value |
| --- | --- |
| `total_users` | All user accounts, including staff |
| `total_projects` | All projects |
| `total_scans` | All scans, across every status and date |
| `scans_by_status` | Counts for `queued`, `running`, `completed`, `partial`, and `failed` |
| `findings_by_severity` | Counts for `critical`, `high`, `medium`, `low`, and `info` |
| `average_feedback_rating` | Average non-null `stars` for feedback with `type="rating"`; `0` when no ratings exist |
| `scans_per_day` | 30 ascending `{ "date": "YYYY-MM-DD", "count": 0 }` entries, including zero-scan days |

The chart covers today and the preceding 29 calendar days in the configured Django time zone (`Asia/Bahrain` by default). It groups scans by `created_at` and excludes timestamps outside that window. Totals and other groups remain all-time. Empty groups return zero. Counts and averages are calculated in the database; Python only fills missing dates from the grouped results.

Run the focused tests with `python manage.py test main_app.test_analytics`, and the required backend suite with `python manage.py test main_app` from `backend`.

### Scan Rules

| Method | Route | Description | Access | Status |
| --- | --- | --- | --- | --- |
| GET | `/api/scan-rules/` | List rules | Admin | Implemented |
| POST | `/api/scan-rules/` | Create a rule for a tool and scan level | Admin | Implemented |
| PUT | `/api/scan-rules/:id/` | Enable or disable a rule, change config, timeout, or minimum severity | Admin | Implemented |
| DELETE | `/api/scan-rules/:id/` | Delete a rule | Admin | Implemented |


### Frontend routes

| Area | Routes |
| --- | --- |
| Public | `/`, `/login`, `/signup` |
| Dashboard and projects | `/dashboard`, `/projects`, `/projects/new`, `/projects/:projectId`, `/projects/:projectId/edit` |
| Scans and findings | `/projects/:projectId/scans/new`, `/scans/:scanId`, `/findings/:findingId` |
| Feedback and help | `/feedback`, `/feedback/mine`, `/help` |
| Administration | `/admin`, `/admin/project-analysis`, `/admin/common-risks`, `/admin/rules`, `/admin/feedback` |

</details>

<details>
<summary><strong>Environment variables, scanner setup and worker recovery</strong></summary>

### Environment variables (`backend/.env`)

| Variable | Description |
| --- | --- |
| `SECRET_KEY` | Django secret key. Use a unique value outside development. |
| `DEBUG` | `True` for development only. |
| `ALLOWED_HOSTS` | Comma-separated hostnames. |
| `CORS_ALLOWED_ORIGINS` | Frontend origin, e.g. `http://localhost:5173`. |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | PostgreSQL settings. Leave `DB_NAME` empty to use SQLite. |
| `REDIS_URL` | Redis connection URL, e.g. `redis://localhost:6379/0`. |
| `SCAN_WORKSPACE` | Folder where uploaded code is unpacked for scanning. |
| `SCAN_RUNNER` | `docker` runs the real scanners, `fake` returns sample findings. |
| `TRUFFLEHOG_IMAGE`, `TRIVY_IMAGE`, `CLAMAV_IMAGE` | Scanner images (version tags). A missing image fails the scan with `SD-TOOL-IMAGE`; nothing is pulled at scan time. |
| `TRIVY_CACHE_PATH`, `CLAMAV_DB_PATH` | Preloaded Trivy database and ClamAV signatures (default `backend/tool-data/`). A missing one fails with `SD-TOOL-DATA`. |
| `TRUFFLEHOG_MEMORY_LIMIT`, `TRIVY_MEMORY_LIMIT`, `CLAMAV_MEMORY_LIMIT` | Memory limit per tool container. |

### Tool data setup (once, in WSL, with internet)

The scanners run with no network, so their data is downloaded once by an administrator, never at scan time. Repeat the commands to refresh it.

```bash
cd backend && mkdir -p tool-data/trivy-cache tool-data/clamav-db
docker pull trufflesecurity/trufflehog:3.94.1 && docker pull aquasec/trivy:0.77.0 && docker pull clamav/clamav:1.5.5
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD/tool-data/trivy-cache:/cache" \
  aquasec/trivy:0.77.0 --cache-dir /cache image --download-db-only
docker run --rm --user "$(id -u):$(id -g)" --entrypoint freshclam -v "$PWD/tool-data/clamav-db:/clamav-db" \
  clamav/clamav:1.5.5 --datadir=/clamav-db --log=/dev/null
```

Both run as your user, so the files belong to the same user as `TOOL_RUN_USER` (default `1000:1000`).

`ScanRule.config` is not read by the runner: each tool's options are fixed in `tool_runner.py`.

Sandbox options, per-tool limits and the `sandbox_check` command: [docs/scan-sandbox.md](docs/scan-sandbox.md).

### Worker crash check (manual, WSL, `SCAN_RUNNER=docker`)

1. Start a scan, and while it is `running` kill the worker (`Ctrl+C` twice, or `kill -9 <pid>`).
2. Start the worker again. It removes old tool containers at start (log: `removed N old tool containers`).
3. Redis delivers the scan again (within the visibility timeout, 1 hour). It restarts from a clean state and ends `completed`, `partial` or `failed`.
4. Check that nothing is left: `docker ps -a --filter label=securedeploy=tool-run` is empty and `$SCAN_WORKSPACE/<scan id>` does not exist.


Additional backend settings: `GOOGLE_CLIENT_ID`, `GEMINI_API_KEY`, `LANDING_BOT_MODEL`, `SCAN_BOT_MODEL`, and `CELERY_EAGER`. See the committed [backend environment template](backend/.env.example) and [frontend environment template](frontend/.env.example).

</details>

<details>
<summary><strong>Scoring model and AI data handling</strong></summary>

## Security score

Completed and partial scans get a score from 0 to 100; failed scans have none. Each severity takes a penalty that grows with the number of findings and levels off at a cap:

    penalty = cap × (1 − e^(−count / k))
    score   = 100 − sum of penalties, rounded down

| Severity | Cap | k |
| --- | --- | --- |
| Critical | 35 | 3 |
| High | 25 | 5 |
| Medium | 15 | 10 |
| Low | 5 | 20 |
| Info | 0 | – |

The caps add up to 80, so the lowest possible score is 20. Only a scan with no counted findings scores 100. Examples: 2 high + 2 medium → 89; 4 critical, 3 high, 5 medium, 1 low → 56; 32 critical, 76 high, 46 medium, 3 low → 24.

## AI data and limits

Finding explanations send a redacted copy of the finding ID, tool, rule ID,
title, severity, description, file path, line number, CVE, CWE/CWE list, and
OWASP category to Gemini, together with any redacted follow-up question.
Scan summaries send status and complete severity counts plus IDs, titles,
severities, and shortened redacted descriptions for up to 30 findings.
Original finding evidence is preserved in the database and PDF, so parsers
must sanitize sensitive stored evidence. Heuristic redaction can miss unusual
secrets or mask harmless identifiers.

The FAQ sends the user's question with approved product facts. Its limit is
10 requests per minute per authenticated user, falling back to the connecting
IP for guests. The private explainer allows 10 requests per minute per user.
Scans create an initial findings PDF and queue a separate summary task with
90-second soft and 120-second hard limits. The task refreshes the PDF when the
summary is available. See [AI integration](backend/AI_INTEGRATION.md).


</details>

## Testing and development

Run the backend tests from `backend/` with the development database configured:

```bash
python manage.py test main_app
```

Build the frontend from `frontend/`:

```bash
npm run build
```

The real Docker integration checks require the real scanner configuration. Static analysis and automated scanner findings are not guarantees of security. Verify findings and AI suggestions before applying changes.

## Roadmap

- Direct GitHub and GitLab repository integration
- Continuous scanning on code changes
- Scan comparison and richer trend analysis
- CSV and SARIF exports
- Team workspaces and notification integrations
- Broader language and scanner coverage

## Credits

Built collaboratively as a **General Assembly Unit 4** project.

- Upstream repository: [A-Alsaffaf/SecureDeploy](https://github.com/A-Alsaffaf/SecureDeploy)
- Project contributors: [Ahmed Alsaffaf](https://github.com/A-Alsaffaf), [Ammar Khamis](https://github.com/Akhamis1), and [3mm2ry](https://github.com/3mm2ry).
- Powered by the React, Django, Celery, Redis, PostgreSQL, Semgrep, TruffleHog, Trivy, ClamAV, and Gemini ecosystems.

This fork retains upstream attribution. No license is asserted here beyond the original repository's applicable terms.


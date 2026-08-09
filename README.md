# AfricSpend API

A production-grade fintech backend built with FastAPI. AfricSpend handles crypto-to-fiat conversions, NGN wallet management, bank withdrawals, utility bill payments, referrals, and an admin panel — all behind a REST API.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Local Setup](#local-setup)
- [Environment Variables](#environment-variables)
- [Database Setup](#database-setup)
- [Running the Server](#running-the-server)
- [API Overview](#api-overview)
- [Testing](#testing)
- [Database Migrations](#database-migrations)
- [Reconciliation Worker](#reconciliation-worker)
- [Cron Jobs](#cron-jobs)
- [Adding New Routes](#adding-new-routes)
- [Adding New Models](#adding-new-models)
- [Deployment](#deployment)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | FastAPI 0.119 |
| Server | Uvicorn |
| Database | PostgreSQL (prod) / SQLite (test) |
| ORM | SQLAlchemy 2.0 |
| Migrations | Alembic |
| Auth | JWT (python-jose), Google OAuth |
| Email | Mailjet / SMTP (fastapi-mail) |
| Payments | Flutterwave,  ,  , Korapay |
| SMS | Twilio |
| Rate Limiting | SlowAPI |
| Testing | Pytest + TestClient (SQLite in-memory) |

---

## Project Structure

```
.
├── api/
│   ├── core/               # Base services, dependencies, rate limiter
│   ├── db/                 # Database session & connection helpers
│   ├── utils/              # Config, logging, email, exceptions, settings
│   └── v1/
│       ├── models/         # SQLAlchemy ORM models
│       ├── routes/         # FastAPI route handlers (one file per feature)
│       ├── schemas/        # Pydantic request/response schemas
│       └── services/       # Business logic layer
├── alembic/                # Alembic migration environment
│   └── versions/           # Auto-generated migration scripts
├── templates/              # Jinja2 HTML templates
├── static/                 # Static assets (CSS, JS, images)
├── tests/                  # Pytest test suite
├── logs/                   # Application log files
├── main.py                 # FastAPI app entry point
├── reconciliation_worker.py  # Standalone withdrawal reconciliation worker
├── seed.py                 # Database seed script
├── requirements.txt
├── alembic.ini
├── .env.sample
└── vercel.json
```

---

## Local Setup

### Prerequisites

- Python 3.11+
- PostgreSQL 14+
- pip

### Steps

1. **Clone the repository**

   ```bash
   git clone <repo-url>
   cd fiatapp
   ```

2. **Create and activate a virtual environment**

   ```bash
   python3.11 -m venv .venv
   source .venv/bin/activate        # Linux / macOS
   .venv\Scripts\activate           # Windows
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**

   ```bash
   cp .env.sample .env
   # Edit .env with your actual values — see the Environment Variables section below
   ```

5. **Set up the database** — see [Database Setup](#database-setup)

6. **Start the server**

   ```bash
   python main.py
   ```

   The API will be available at `http://localhost:7026`. Interactive docs at `http://localhost:7026/docs`.

---

## Environment Variables

Copy `.env.sample` to `.env` and fill in every value before running the app.

```env
# Application
PYTHON_ENV=dev                          # dev | prod

# Database
DB_TYPE=postgresql                      # postgresql | sqlite
DB_NAME=africspend
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432
DB_URL=postgresql://user:password@localhost:5432/africspend

# JWT / Auth
SECRET_KEY=your_secret_key_here         # Generate with: openssl rand -hex 32
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=3000
JWT_REFRESH_EXPIRY=7                    # Days

# App URLs
APP_URL=https://your-api-domain.com
FRONTEND_URL=http://localhost:3000/login-success

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Email (SMTP)
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_FROM=noreply@yourdomain.com
MAIL_PORT=465
MAIL_SERVER=smtp.gmail.com

# Mailjet (transactional emails)
MAILJET_API_KEY=
MAILJET_API_SECRET=

# Twilio (SMS / OTP)
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=

# Payment Providers
FLUTTERWAVE_SECRET=                     # Used for bank transfers & utility bills
PAYSTACK_SECRET=                        # Optional fallback

# Testing flag (leave blank in production)
TESTING=
```

**Minimum required to run locally:** `DB_URL`, `SECRET_KEY`, `MAIL_*` or `MAILJET_*`, `FLUTTERWAVE_SECRET`.

---

## Database Setup

### Create the PostgreSQL database

```bash
sudo -u postgres psql
```

```sql
CREATE USER africspend_user WITH PASSWORD 'your_password';
CREATE DATABASE africspend;
GRANT ALL PRIVILEGES ON DATABASE africspend TO africspend_user;
\q
```

# Grant permissions to DB User

``` bash 
sudo -u postgres psql -d africspend
```

```sql
GRANT ALL ON SCHEMA public TO africspend_user;
ALTER SCHEMA public OWNER TO africspend_user;
\q
```

Update `DB_URL` in your `.env` to match.

### Apply migrations

On first setup (or after cloning on a fresh machine), apply all existing migrations:

```bash
alembic upgrade head
```

### Seed with dummy data (optional)

```bash
python seed.py
```

This creates sample users, wallets, and transactions for local development.

---

## Running the Server

```bash
python main.py
```

Or with Uvicorn directly:

```bash
uvicorn main:app --host 0.0.0.0 --port 7026 --reload
```

| URL | Description |
|---|---|
| `http://localhost:7026/docs` | Swagger UI (interactive API docs) |
| `http://localhost:7026/redoc` | ReDoc |
| `http://localhost:7026/health` | Health check endpoint |

---

## API Overview

All endpoints are prefixed with `/api/v1`.

| Module | Prefix | Description |
|---|---|---|
| Auth | `/auth` | Register, login, logout, refresh token, OTP, Google OAuth, KYC callbacks |
| Users | `/users` | Profile, password change, admin user management, audit logs |
| Wallets | `/wallets` | Create wallet, generate addresses, QR codes,   callbacks |
| Transactions | `/transactions` | User transaction history, P2P transfer, resolve user by ID, admin analytics |
| Withdrawals | `/withdraw` | Bank sync, account verification, fee calculation, initiate withdrawal |
| Exchange Rates | `/rate` | Fetch rates (NGN/USD), single token rate, admin rate update |
| Tokens & Chains | `/tokens` | List supported tokens and blockchains |
| Utility Bills | `/bills` | Airtime, data bundles, electricity top-up (Flutterwave) |
| Referrals | `/referrals` | Referral info, referral balance |
| Notifications | `/notifications` | Fetch, mark read/unread, delete notifications |
| Webhooks | `/webhooks` |   and Flutterwave incoming webhooks |
| Admin Settings | `/settings` | Key-value admin configuration (e.g. toggle cron reconciliation) |
| Newsletter | `/newsletter` | Campaign management, subscriber list, unsubscribe |
| Cron (HTTP) | `/cron` | HTTP-triggered cron endpoint (IP-restricted) |

---

## Testing

Tests use **Pytest** with a fresh **SQLite** database per test function — no real PostgreSQL required.

### Run all tests

```bash
pytest tests/ -v
```

### Run a specific test file

```bash
pytest tests/test_auth.py -v
pytest tests/test_transactions.py -v
```

### Run a specific test

```bash
pytest tests/test_users.py::test_admin_topup_user -v
```

### Test structure

```
tests/
├── conftest.py             # Shared fixtures: db, client, users, auth headers
├── test_auth.py            # Registration, login, logout, token flows
├── test_users.py           # Profile, password, admin user actions
├── test_transactions.py    # Transaction history, transfer, resolve, admin views
└── test_exchange_rates.py  # Rate fetching endpoints
```

### How tests work

- Each test gets a **clean SQLite database** (created fresh, dropped after).
- The FastAPI `get_db` dependency is overridden to use the test DB.
- Email sending is mocked with `@patch("api.core.dependencies.email_sender.send_email")` to prevent SMTP calls.
- `regular_user` and `admin_user` fixtures create pre-seeded users with known credentials.
- `auth_headers` and `admin_headers` fixtures provide ready-to-use Bearer token headers.

### Writing new tests

Follow this pattern:

```python
from unittest.mock import patch

def test_my_endpoint(client, auth_headers, regular_user):
    response = client.get("/api/v1/some-route", headers=auth_headers)
    assert response.status_code == 200
    assert "data" in response.json()

@patch("api.core.dependencies.email_sender.send_email")
def test_endpoint_that_sends_email(mock_email, client, db):
    response = client.post("/api/v1/auth/register", json={...})
    assert response.status_code == 201
```

---

## Database Migrations

Migrations are managed with Alembic and live in `alembic/versions/`.

### Apply all pending migrations

```bash
alembic upgrade head
```

### Create a new migration after changing a model

```bash
alembic revision --autogenerate -m "describe what changed"
alembic upgrade head
```

### Roll back one migration

```bash
alembic downgrade -1
```

### Common issue: "Target database is not up to date"

```bash
# Run this first, then retry your revision command
alembic upgrade head
alembic revision --autogenerate -m "your message"
```

> **Important:** Always import new models in `api/v1/models/__init__.py` so Alembic can detect them. You do not need to import models separately in `alembic/env.py`.

---

## Reconciliation Worker

The reconciliation worker is a **standalone Python process** that runs alongside the main API server. It processes pending bank withdrawal transactions every 15 seconds.

### What it does

1. Checks `AdminSettings` for `cron_reconciliation = "true"`. If disabled, it skips silently.
2. Queries the database for pending/stalled withdrawal transactions:
   - Status is `pending`, **or**
   - Status is `processing` and last updated more than `(2 × attempts)` minutes ago (retry backoff)
3. Marks matching transactions as `processing` and increments the attempt counter.
4. Calls **Flutterwave** to initiate the bank transfer.
5. On success: sets status to `submitted`, records the external reference.
6. On failure: applies retry logic — up to **3 attempts** before a transaction is marked permanently failed.
7. Uses `SELECT ... FOR UPDATE SKIP LOCKED` to safely handle concurrent worker processes.

### Starting the worker

In a separate terminal (or as a separate process in production):

```bash
python reconciliation_worker.py
```

The worker runs indefinitely. It logs errors to stdout and rolls back the DB session on failure before retrying on the next cycle.

### Enabling / disabling via admin

The worker respects a runtime toggle. You can enable or disable it without restarting the process:

```http
PATCH /api/v1/settings/admin/cron_reconciliation
Authorization: Bearer <admin_token>
Content-Type: application/json

{ "value": "true" }   # Enable
{ "value": "false" }  # Disable
```

### Worker configuration

| Setting | Default | Description |
|---|---|---|
| `INTERVAL` | `15` seconds | How often the worker polls for pending transactions |
| Max attempts | `3` | Transactions exceeding 3 failed attempts are abandoned |
| Batch size | `20` | Max transactions processed per cycle |
| Retry backoff | `2 × attempts` minutes | Stalled processing transactions are retried after this window |

---

## Cron Jobs

AfricSpend supports two mechanisms for running the withdrawal reconciliation job: the **standalone worker** (preferred) and an **HTTP-triggered cron endpoint**.

### Option 1 — Standalone Worker (Recommended)

Run `reconciliation_worker.py` as a persistent background process. This is the most reliable method.

**Using a systemd service (Linux / production):**

Create `/etc/systemd/system/africspend-worker.service`:

```ini
[Unit]
Description=AfricSpend Reconciliation Worker
After=network.target

[Service]
User=www-data
WorkingDirectory=/path/to/fiatapp
ExecStart=/path/to/fiatapp/.venv/bin/python reconciliation_worker.py
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable africspend-worker
sudo systemctl start africspend-worker
sudo systemctl status africspend-worker
```

View logs:

```bash
sudo journalctl -u africspend-worker -f
```

**Using a process manager (PM2):**

```bash
pm2 start reconciliation_worker.py --name africspend-worker --interpreter python3
pm2 save
pm2 startup   # Auto-start on reboot
```

**Using nohup (quick/simple):**

```bash
nohup python reconciliation_worker.py >> logs/worker.log 2>&1 &
```

---

### Option 2 — HTTP Cron Endpoint

The API exposes an IP-restricted HTTP endpoint that can be called by an external cron scheduler (e.g. cron.job, EasyCron, GitHub Actions schedule, or a server cron).

**Endpoint:**

```
POST /api/v1/cron/resolve-pending-withdrawal
```

**Allowed IPs:** `127.0.0.1`, `162.246.19.131`, `105.120.130.31`

Requests from any other IP receive `403 Forbidden`.

**Using system cron (crontab):**

```bash
crontab -e
```

Add this line to call the endpoint every minute:

```cron
* * * * * curl -s -X POST http://localhost:7026/api/v1/cron/resolve-pending-withdrawal >> /path/to/logs/cron.log 2>&1
```

**Using an external cron service:**

Point the service at your public API URL:

```
POST https://your-api-domain.com/api/v1/cron/resolve-pending-withdrawal
```

Make sure the service's outbound IP is in the allowed IP list. To add new allowed IPs, update the IP check in `api/v1/routes/cron.py`.

**Recommended schedule:** Every 1 minute (the worker itself batches and rate-limits internally).

---

### Cron Reconciliation Toggle

Both the worker and the HTTP endpoint respect the same admin setting. If `cron_reconciliation` is `"false"` in the `AdminSettings` table, no transactions are processed regardless of how the job is triggered.

---

## Adding New Routes

1. Check if a file for that feature already exists in `api/v1/routes/`. If yes, add your endpoint there.

2. If creating a new file, follow this pattern:

   ```python
   # api/v1/routes/my_feature.py
   from fastapi import APIRouter, Depends
   from sqlalchemy.orm import Session
   from api.db.database import get_db

   router = APIRouter(prefix="/my-feature", tags=["My Feature"])

   @router.get("/")
   def get_something(db: Session = Depends(get_db)):
       ...
   ```

3. Register the router in `api/v1/routes/__init__.py`:

   ```python
   from api.v1.routes.my_feature import router as my_feature_router
   api_version_one.include_router(my_feature_router)
   ```

   Do **not** include `/api/v1` in the prefix — it is applied automatically by the base router.

---

## Adding New Models

1. Create the model file in `api/v1/models/`:

   ```python
   # api/v1/models/my_model.py
   from api.v1.models.base_model import BaseTableModel
   from sqlalchemy import Column, String

   class MyModel(BaseTableModel):
       __tablename__ = "my_models"
       name = Column(String, nullable=False)
   ```

2. Import the model in `api/v1/models/__init__.py`:

   ```python
   from api.v1.models.my_model import MyModel
   ```

3. Generate and apply the migration:

   ```bash
   alembic revision --autogenerate -m "add my_model table"
   alembic upgrade head
   ```

---

## Deployment

The project is configured for **Vercel** (`vercel.json`) with the Python runtime. For a self-hosted deployment:

1. Set all production environment variables on the server.
2. Run `alembic upgrade head` before starting the app.
3. Start the API: `uvicorn main:app --host 0.0.0.0 --port 7026`
4. Start the reconciliation worker as a separate process (see [Cron Jobs](#cron-jobs)).
5. Set up log rotation for `logs/` if writing logs to disk.

> Always run tests before deploying: `pytest tests/ -v`

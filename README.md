# Znero International — Wholesale SMS Switching Platform

A high-throughput wholesale SMS switching platform built on a Go modular monolith backend with a SvelteKit admin frontend. Designed for multi-tenant wholesale telecom operations: platform operators, resellers, and customer organizations each get scoped access to routing, rate sheets, billing, SMPP sessions, and analytics.

---

## 1. Prerequisites & Local Setup

### Required Software

| Tool | Version | Notes |
|---|---|---|
| Go | 1.23+ | Backend runtime |
| Node.js | 20 LTS+ | Frontend build |
| PostgreSQL | 16 or 17 | Primary database |
| Apache Kafka | 3.6+ | KRaft mode (no ZooKeeper needed) |
| Java | JDK/JRE 17+ | Required to run Kafka |

### Clone & Configure

```bash
git clone https://github.com/Shovonx47/Znero-SMS-Gateway_SMPP.git
cd Znero-SMS-Gateway_SMPP
```

Copy the environment template and fill in your values:

```bash
cp .env.example .env
```

Open `.env` and set at minimum:

- `DATABASE_URL` — your PostgreSQL connection string
- `TEST_DATABASE_URL` — a separate database for the test suite
- `KAFKA_HOME` — absolute path to your Kafka installation directory
- `JWT_ACCESS_SECRET` — a random string, minimum 32 characters
- `MFA_ENCRYPTION_KEY` — 64-character hex string (32 bytes, AES-256-GCM)
- `SECRETS_ENCRYPTION_KEY` — 64-character hex string (32 bytes, AES-256-GCM)
- `CORS_ALLOWED_ORIGINS` — set to your frontend origin (e.g. `http://127.0.0.1:5173`)

### Start Everything Locally (Windows)

A single script starts Kafka, builds the Go binary, and launches all backend workers plus the frontend dev server:

```powershell
.\scripts\demo-up.ps1
```

Then open **http://127.0.0.1:5173** in your browser.

To stop all services cleanly:

```powershell
.\scripts\demo-down.ps1
```

### Start Services Individually

**Kafka:**
```powershell
.\scripts\start-kafka.ps1
```

**Backend (all roles in one process):**
```powershell
cd backend
go build -o ..\bin\znero.exe .\cmd\api
..\bin\znero.exe -role=all
```

Or start individual roles separately:
```powershell
znero.exe -role=api         # REST API + WebSocket on :8080
znero.exe -role=smpp        # Customer SMPP server on :2776
znero.exe -role=dispatcher  # Outbound provider bind manager
znero.exe -role=analytics   # Rollup worker
znero.exe -role=reaper      # Session/hold expiry worker
znero.exe -role=webhook     # Delivery receipt webhook relay
znero.exe -role=poller      # Provider DLR polling
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

---

## 2. Database Setup

### Create Databases & Role

Connect to PostgreSQL as a superuser and run:

```sql
CREATE ROLE znero_app WITH LOGIN PASSWORD 'your_password_here';
CREATE DATABASE znero_dev  OWNER znero_app;
CREATE DATABASE znero_test OWNER znero_app;
GRANT ALL PRIVILEGES ON DATABASE znero_dev  TO znero_app;
GRANT ALL PRIVILEGES ON DATABASE znero_test TO znero_app;
```

Update `DATABASE_URL` and `TEST_DATABASE_URL` in your `.env` with the matching credentials.

### Run Migrations

```powershell
.\scripts\migrate-up.ps1
```

Or using the `golang-migrate` CLI directly from the backend directory:

```bash
cd backend
migrate -path migrations -database "postgres://znero_app:password@localhost:5432/znero_dev?sslmode=disable" up
```

Migrations live in `backend/migrations/`. They are numbered sequentially (`000001` → `000016`). The schema covers organizations, users, RBAC roles/permissions, rate sheets, routing rules, wallets, billing, messaging, SMPP sessions, audit logs, and customer impersonation.

### Seed Initial Data

To create the platform super admin and system roles on a fresh database:

```powershell
.\scripts\bootstrap-admin.ps1
```

To seed a full demo dataset (30 days of traffic, sample customers, providers, rate cards):

```bash
cd backend
go run ./cmd/seeddemo -db="postgres://znero_app:password@localhost:5432/znero_dev?sslmode=disable"
```

---

## 3. Features

### Multi-Tenant Organization Hierarchy
- **Platform** (root) → **Resellers** → **Customers** — stored as a materialized path tree
- Each tier sees only its own data; resellers see aggregated rollups of their customers
- Full RBAC with system roles (Super Admin, Org Admin, Maker, Viewer) and custom roles per organization

### Routing Engine
- Priority-ordered provider route tables with country and prefix-level matching
- Masking and non-masking route categories with separate rate plan assignments
- Real-time route override and fallback chain management

### Rate Sheets & Billing
- Masking and non-masking rate cards with per-destination pricing
- Prepaid wallet deduction and postpaid credit-limit enforcement
- Automatic hold-on-submit with resolution on delivery or expiry
- VAT-inclusive rate display; buy/sell margin tracking per message

### Messaging & SMPP
- Customer-facing SMPP server on port 2776 (bind_transceiver, bind_transmitter, bind_receiver)
- Outbound provider bind manager with reconnect and TPS throttling
- Message Explorer with per-message status, cost, and delivery receipt tracking
- Inbound number assignment and inbound message routing
- Unmatched DLR reconciliation and webhook relay for delivery notifications

### Analytics & Visibility
- Real-time WebSocket live hub: live TPS, active session counts, online/offline provider state
- 1-second analytics rollup worker producing per-customer and platform-wide aggregates
- Traffic charts, KPI tiles, and session health panels on the dashboard

### Customer Impersonation
- Super Admin can log in as any customer user with one click (no password exchange)
- Reseller Org Admin can impersonate only users belonging to their own child customers
- Persistent impersonation banner with one-click return to admin session
- Full audit trail: `auth.impersonate.start` and `auth.impersonate.end` events logged

### Security
- Argon2id password hashing
- RFC 6238 TOTP-based MFA
- Rotating refresh tokens (opaque, hashed at rest)
- AES-256-GCM encryption for SMPP provider credentials and TOTP secrets at rest
- Default-deny RBAC on every API endpoint
- Immutable audit log (database trigger prevents updates/deletes)

---

## 4. Technology Stack

| Layer | Technology |
|---|---|
| **Backend language** | Go 1.23 |
| **HTTP framework** | Fiber v2 |
| **Database** | PostgreSQL 16/17 via `pgx/v5` |
| **Migrations** | `golang-migrate` |
| **Message broker** | Apache Kafka (KRaft, no ZooKeeper) via `franz-go` |
| **Frontend framework** | SvelteKit 2 + Svelte 5 Runes |
| **Frontend build** | Vite 7 |
| **Styling** | Tailwind CSS v4 |
| **Authentication** | JWT access tokens + opaque rotating refresh tokens |
| **Password hashing** | Argon2id |
| **MFA** | RFC 6238 TOTP |
| **At-rest encryption** | AES-256-GCM |
| **SMPP protocol** | Custom Go implementation |
| **Phone number parsing** | `nyaruka/phonenumbers` |
| **Decimal arithmetic** | `shopspring/decimal` |

### Repository Layout

```
.
├── backend/
│   ├── cmd/api/          # Main entrypoint; role flag selects which workers start
│   ├── cmd/seeddemo/     # Demo data seeder
│   ├── internal/         # All domain modules (auth, org, rbac, routing, rates, billing, smpp, …)
│   ├── migrations/       # Numbered SQL up/down migration files
│   └── pkg/              # Shared packages (httpx, database, crypto, kafkaclient, tokens, logx)
├── frontend/
│   └── src/
│       ├── lib/          # Shared components, API client, auth state
│       └── routes/       # SvelteKit file-based routes
├── scripts/              # PowerShell helper scripts (start, stop, seed, migrate, test)
├── docs/                 # Architecture and design documentation
└── .env.example          # Environment variable template
```

---

## 5. Production Deployment (aaPanel / cPanel / Linux Server)

### Overview

The backend compiles to a single static binary. The frontend builds to a folder of static files. Both can be served from any Linux server. aaPanel and cPanel are both supported.

---

### Step 1 — Server Requirements

- Ubuntu 22.04 / CentOS 8+ (or any modern Linux)
- PostgreSQL 16+ installed and running
- Kafka 3.6+ installed with Java 17+ (or use a managed Kafka service)
- Go 1.23+ installed (only needed if building on the server; you can also build locally and upload the binary)
- Node.js 20 LTS+ installed (only needed to build the frontend; not required at runtime)
- Nginx (available in aaPanel under Web → Nginx, or cPanel via Apache/Nginx Manager)

---

### Step 2 — Build the Artifacts

**On your local machine (recommended):**

```bash
# Backend binary for Linux (cross-compile from Windows)
cd backend
set GOOS=linux
set GOARCH=amd64
go build -o znero ./cmd/api

# Frontend static build
cd ../frontend
npm install
npm run build
# Output is in frontend/build/
```

Upload `znero` (binary) and `frontend/build/` (static folder) to your server via FTP, SFTP, or the aaPanel file manager.

---

### Step 3 — Database on the Server

Connect to PostgreSQL on the server and create the role and databases:

```sql
CREATE ROLE znero_app WITH LOGIN PASSWORD 'strong_password_here';
CREATE DATABASE znero_prod OWNER znero_app;
GRANT ALL PRIVILEGES ON DATABASE znero_prod TO znero_app;
```

Run migrations from the server (upload the `backend/migrations/` folder and the `migrate` binary):

```bash
migrate -path ./migrations \
  -database "postgres://znero_app:strong_password_here@localhost:5432/znero_prod?sslmode=disable" \
  up
```

Then run the bootstrap to create the first Super Admin:

```bash
./znero -role=bootstrap
```

Or set initial credentials through the seeder if applicable.

---

### Step 4 — Environment File on the Server

Create `/etc/znero/.env` (or place `.env` next to the binary) with production values:

```ini
APP_ENV=production
APP_HOST=127.0.0.1
APP_PORT=8080
DATABASE_URL=postgres://znero_app:strong_password_here@localhost:5432/znero_prod?sslmode=disable
KAFKA_BROKERS=localhost:9092
JWT_ACCESS_SECRET=<random 64+ char string>
MFA_ENCRYPTION_KEY=<64 hex chars>
SECRETS_ENCRYPTION_KEY=<64 hex chars>
CORS_ALLOWED_ORIGINS=https://your-domain.com
LOG_FORMAT=json
LOG_LEVEL=info
```

Generate encryption keys on the server:

```bash
# 64 hex characters = 32 bytes
openssl rand -hex 32
```

---

### Step 5 — Systemd Service for the Backend

Create `/etc/systemd/system/znero.service`:

```ini
[Unit]
Description=Znero International SMS Platform
After=network.target postgresql.service

[Service]
Type=simple
User=znero
WorkingDirectory=/opt/znero
EnvironmentFile=/opt/znero/.env
ExecStart=/opt/znero/znero -role=all
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable znero
sudo systemctl start znero
sudo systemctl status znero
```

---

### Step 6 — Nginx Reverse Proxy (aaPanel / cPanel Nginx)

In aaPanel: go to **Website → Add Site**, set the domain, then edit the site's Nginx config.  
In cPanel with Nginx: edit the vhost config for your domain.

Replace the default location block with:

```nginx
server {
    listen 80;
    server_name your-domain.com;

    # Serve SvelteKit static build
    root /opt/znero/frontend/build;
    index index.html;

    # API and WebSocket proxy to Go backend
    location /api/ {
        proxy_pass         http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection "upgrade";
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }

    # SvelteKit client-side routing fallback
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

After saving, reload Nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Enable HTTPS via **aaPanel → SSL → Let's Encrypt** or cPanel's **AutoSSL**.

---

### Step 7 — Kafka in Production

If running Kafka on the same server, start it as a systemd service pointing to your KRaft `server.properties`. Update `KAFKA_BROKERS` in `.env` to `localhost:9092`.

For production scale, use a managed Kafka service (Confluent Cloud, AWS MSK, or Redpanda) and set `KAFKA_BROKERS` to the managed bootstrap address.

---

### Updating the Application

```bash
# 1. Build new binary locally and upload to /opt/znero/znero
# 2. Run any new migrations
migrate -path ./migrations -database "$DATABASE_URL" up
# 3. Restart the service
sudo systemctl restart znero
```

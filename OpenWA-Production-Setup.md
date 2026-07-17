# OpenWA Production Setup

This guide covers deploying the **OpenWA Gateway** (WhatsApp Web API) in production. Choose Docker Compose (recommended) or Bare Metal.

---

## Option 1: Docker Compose (Recommended)

Docker handles Chromium isolation, security hardening, volume persistence, and resource limits automatically.

### Step 1: Install Docker & Docker Compose

```bash
# Install Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker

# Verify
docker --version
docker compose version
```

### Step 2: Clone & Configure

```bash
cd /opt
git clone https://github.com/open-wa/wa-automate-nodejs.git openwa 2>/dev/null || echo "Upload your OpenWA-main folder"
cd /opt/openwa
```

Copy your project files to the server (via scp, SFTP, or git):

```bash
scp -r "C:\Users\lenovo\Downloads\whatsapp MIT\OpenWA-main"/* user@your-server:/opt/openwa/
```

### Step 3: Install Redis (Required for Webhook Queues)

OpenWA uses **BullMQ** (backed by Redis) for webhook delivery queuing. Without Redis, OpenWA falls back to direct HTTP delivery, which loses messages during reconnects and can't retry failed webhooks.

**Option A: Redis via Docker Compose (simplest)**

The `full` Docker Compose profile includes Redis. Just use it:

```bash
docker compose --profile full up -d --build
```

This starts Redis on port `6379` (internal, not exposed to host).

**Option B: Redis on host machine (bare metal or separate)**

```bash
# Install Redis
sudo apt-get install -y redis-server

# Start & enable
sudo systemctl start redis-server
sudo systemctl enable redis-server

# Verify it's running
redis-cli ping
# Should return: PONG

# Set a password (required for production)
sudo tee -a /etc/redis/redis.conf << 'EOF'
requirepass your-redis-password-here
maxmemory 256mb
maxmemory-policy allkeys-lru
EOF

sudo systemctl restart redis-server

# Test with password
redis-cli -a your-redis-password-here ping
# Should return: PONG
```

### Step 4: Create .env File

```bash
cp .env.example .env
nano .env
```

Key values to set:

```env
NODE_ENV=production
PORT=2785
API_PORT=2785
LOG_LEVEL=info
DOMAIN=localhost
BASE_URL=http://your-server-ip:2785
CORS_ORIGINS=*
API_MASTER_KEY=your-strong-secret-key-here
ENGINE_TYPE=whatsapp-web.js
AUTO_START_SESSIONS=false
PUPPETEER_HEADLESS=true
PUPPETEER_ARGS=--no-sandbox,--disable-setuid-sandbox,--disable-dev-shm-usage,--disable-gpu

# Redis (required for webhook queues)
REDIS_HOST=localhost          # use "redis" for Docker Compose
REDIS_PORT=6379
REDIS_PASSWORD=your-redis-password-here
```

> **Note**: If using Docker Compose with the `full` profile, set `REDIS_HOST=redis` (the container name) instead of `localhost`.

### Step 5: Build and Start

**SQLite (simplest):**

```bash
docker compose up -d --build
```

**PostgreSQL (production recommended):**

First update `.env` with database settings:

```env
DATABASE_TYPE=postgres
DATABASE_HOST=postgres
DATABASE_PORT=5432
DATABASE_NAME=openwa
DATABASE_USERNAME=openwa
DATABASE_PASSWORD=Change-Me-Strong-Password-123!
DATABASE_SYNCHRONIZE=false
```

Then start with the `full` profile (includes Redis):

```bash
docker compose --profile full up -d --build
```

This spins up:
- `openwa-api` (port 2785) — the main API + dashboard
- `postgres` (internal, port 5432) — PostgreSQL database
- `docker-proxy` — for container orchestration
- Redis (internal, port 6379) — webhook queue backend
- Optionally MinIO with `full` profile

### Step 6: Verify It's Running

```bash
# Check logs
docker compose logs -f openwa-api

# Test health
curl http://localhost:2785/api/health/ready

# Verify Redis connection
docker compose exec redis redis-cli ping   # Docker
redis-cli ping                              # Bare metal
```

Access dashboard at: `http://your-server-ip:2785`

---

## Option 2: Bare Metal (Without Docker)

### Step 1: Install Node.js 22

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify
node -v  # should be v22.x
```

### Step 2: Install System Dependencies

```bash
sudo apt-get update
sudo apt-get install -y \
    chromium \
    fonts-liberation \
    libappindicator3-1 \
    libasound2 \
    libatk-bridge2.0-0 \
    libatk1.0-0 \
    libcups2 \
    libdbus-1-3 \
    libdrm2 \
    libgbm1 \
    libgtk-3-0 \
    libnspr4 \
    libnss3 \
    libx11-xcb1 \
    libxcomposite1 \
    libxdamage1 \
    libxrandr2 \
    xdg-utils \
    python3 \
    make \
    g++ \
    build-essential
```

### Step 3: Install & Configure Redis

OpenWA uses **BullMQ** (backed by Redis) for webhook delivery queuing. Without Redis, direct HTTP delivery loses messages during reconnects and can't retry failed webhooks.

```bash
# Install Redis
sudo apt-get install -y redis-server

# Start & enable on boot
sudo systemctl start redis-server
sudo systemctl enable redis-server

# Verify it's running
redis-cli ping
# Should return: PONG
```

**Secure Redis** (required for production):

```bash
# Set a password and memory limit
sudo tee -a /etc/redis/redis.conf << 'EOF'
requirepass your-redis-password-here
maxmemory 256mb
maxmemory-policy allkeys-lru
bind 127.0.0.1
EOF

sudo systemctl restart redis-server

# Test with password
redis-cli -a your-redis-password-here ping
# Should return: PONG
```

### Step 4: Setup App

```bash
cd /opt/openwa

# Install dependencies
npm ci

# Create env file
cp .env.example .env
nano .env
```

**SQLite** — set these in `.env`:

```env
NODE_ENV=production
PORT=2785
PUPPETEER_HEADLESS=true
PUPPETEER_ARGS=--no-sandbox,--disable-setuid-sandbox,--disable-dev-shm-usage,--disable-gpu
PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
SESSION_DATA_PATH=./data/sessions
DATABASE_TYPE=sqlite
ENGINE_TYPE=whatsapp-web.js
API_MASTER_KEY=your-strong-secret-key-here

# Redis (required for webhook queues)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your-redis-password-here
```

**PostgreSQL** — first install and configure PostgreSQL, then set `.env`:

```bash
# Install PostgreSQL
sudo apt-get install -y postgresql

# Start & enable
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Create user, database, and schema
sudo -u postgres psql << 'SQL'
CREATE USER openwa WITH PASSWORD 'Change-Me-Strong-Password-123!';
CREATE DATABASE openwa OWNER openwa;
CREATE SCHEMA IF NOT EXISTS openwa;
GRANT ALL PRIVILEGES ON DATABASE openwa TO openwa;
\q
SQL
```

Then set `.env`:

```env
NODE_ENV=production
PORT=2785
PUPPETEER_HEADLESS=true
PUPPETEER_ARGS=--no-sandbox,--disable-setuid-sandbox,--disable-dev-shm-usage,--disable-gpu
PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
SESSION_DATA_PATH=./data/sessions
DATABASE_TYPE=postgres
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=openwa
DATABASE_USERNAME=openwa
DATABASE_PASSWORD=Change-Me-Strong-Password-123!
DATABASE_SYNCHRONIZE=false
ENGINE_TYPE=whatsapp-web.js
API_MASTER_KEY=your-strong-secret-key-here

# Redis (required for webhook queues)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your-redis-password-here
```

> **Important**: Replace `Change-Me-Strong-Password-123!` with a real strong password in all places (`.env` and the `CREATE USER` command). Also set a real Redis password.

### Step 5: Build & Run

```bash
# Build everything (API + dashboard)
npm run prod
```

### Step 6: Run as a Service (systemd)

```bash
sudo tee /etc/systemd/system/openwa.service << 'EOF'
[Unit]
Description=OpenWA WhatsApp API
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/openwa
ExecStart=/usr/bin/node dist/main
Restart=always
RestartSec=5
Environment=NODE_ENV=production
Environment=PUPPETEER_ARGS="--no-sandbox --disable-setuid-sandbox --disable-dev-shm-usage"

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable openwa
sudo systemctl start openwa

# Check status
sudo systemctl status openwa
journalctl -u openwa -f
```

> **Critical**: The `PUPPETEER_ARGS` line is **required**. Without it, Chrome's security sandbox is blocked by systemd and the WhatsApp engine silently freezes until OpenWA times out with `"Engine initialization timed out"`. See [Engine Initialization Timed Out](#engine-initialization-timed-out) below.

**If Puppeteer can't find Chrome**, change `User=root` to your username or set `PUPPETEER_EXECUTABLE_PATH`:

```bash
# Option A: Run as your user (finds Chrome in ~/.cache/puppeteer)
sudo sed -i 's/User=root/User=your-username/' /etc/systemd/system/openwa.service

# Option B: Point to system Chromium
# Add to .env: PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
```

### Step 7: Setup Nginx Reverse Proxy (for Domain/HTTPS)

```bash
sudo apt-get install -y nginx certbot python3-certbot-nginx

sudo tee /etc/nginx/sites-available/openwa << 'EOF'
server {
    listen 80;
    server_name api.yourdomain.com;

    client_max_body_size 25m;

    location / {
        proxy_pass http://127.0.0.1:2785;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/openwa /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx
```

For HTTPS:

```bash
sudo certbot --nginx -d api.yourdomain.com
```

---

## Production .env Template

Copy this as your starting point:

```env
# =============================================================================
# CORE
# =============================================================================
NODE_ENV=production
PORT=2785
API_PORT=2785
LOG_LEVEL=info
DOMAIN=localhost
CORS_ORIGINS=*
AUTO_START_SESSIONS=true

# =============================================================================
# ENGINE
# =============================================================================
ENGINE_TYPE=whatsapp-web.js
SESSION_DATA_PATH=./data/sessions
PUPPETEER_HEADLESS=true
PUPPETEER_ARGS=--no-sandbox,--disable-setuid-sandbox,--disable-dev-shm-usage,--disable-gpu
# PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium  # uncomment if Chrome not found

# =============================================================================
# DATABASE (SQLite or PostgreSQL)
# =============================================================================
DATABASE_TYPE=sqlite
DATABASE_SYNCHRONIZE=false
# --- PostgreSQL (uncomment and set password) ---
# DATABASE_TYPE=postgres
# DATABASE_HOST=localhost          # use "postgres" for Docker Compose
# DATABASE_PORT=5432
# DATABASE_NAME=openwa
# DATABASE_USERNAME=openwa
# DATABASE_PASSWORD=Change-Me-Strong-Password-123!
# DATABASE_SYNCHRONIZE=false

# =============================================================================
# SECURITY
# =============================================================================
API_MASTER_KEY=your-strong-secret-key-here

# =============================================================================
# WEBHOOK
# =============================================================================
WEBHOOK_TIMEOUT=10000
WEBHOOK_MAX_RETRIES=3
SSRF_ALLOWED_HOSTS=localhost,192.168.1.15

# =============================================================================
# REDIS (required for BullMQ webhook queues)
# =============================================================================
REDIS_HOST=localhost            # use "redis" for Docker Compose
REDIS_PORT=6379
REDIS_PASSWORD=your-redis-password-here
# REDIS_USERNAME=               # uncomment if using ACL auth
# REDIS_CONNECT_TIMEOUT_MS=5000
# WEBHOOK_WORKER_CONCURRENCY=10  # parallel webhook deliveries
# INGRESS_WORKER_CONCURRENCY=10  # parallel inbound event processing

# =============================================================================
# MEDIA (disable to prevent memory floods on reconnect)
# =============================================================================
MEDIA_DOWNLOAD_ENABLED=false
STORE_EPHEMERAL_MESSAGES=false
```

---

## Quick Comparison

| Step | Docker | Bare Metal |
|------|--------|------------|
| Prereqs | Docker + Compose | Node.js 22 + Chromium |
| Config | `.env` file | `.env` file |
| Build | `docker compose up -d --build` | `npm run prod` |
| Access | `http://server:2785` | `http://server:2785` |
| Service | `restart: unless-stopped` | systemd unit |
| TLS | Add nginx/caddy reverse proxy | nginx + certbot |

---

## Troubleshooting

### "Could not find Chrome" Error

Puppeteer looks for Chrome in the **running user's** cache directory:
- Root: `/root/.cache/puppeteer/`
- Your user: `/home/your-username/.cache/puppeteer/`

**Fix** (pick one):
1. Change systemd `User=root` to `User=your-username`
2. Set `PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium` in `.env`
3. Install Chrome for root: `sudo npx puppeteer browsers install chrome`

### Engine Initialization Timed Out

Logs show `"Engine initialization timed out for session <name>"` — Chrome launched but froze in the background.

**Root cause**: systemd blocks Chrome's security sandbox by default. Without the right flags, Chrome silently hangs until OpenWA gives up.

**Fix**: Add `PUPPETEER_ARGS` to your systemd service file:

```ini
[Service]
...
Environment=PUPPETEER_ARGS="--no-sandbox --disable-setuid-sandbox --disable-dev-shm-usage"
```

Then restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart openwa
journalctl -u openwa -f
```

**Why these flags are needed:**
- `--no-sandbox` — Chrome's sandbox requires kernel capabilities (namespaces, seccomp) that systemd restricts. Without it, Chrome freezes silently.
- `--disable-setuid-sandbox` — Backup sandbox mechanism that also fails under systemd's user service model.
- `--disable-dev-shm-usage` — Chrome uses `/dev/shm` for shared memory. Systemd services often get a tiny or restricted `/dev/shm`, causing crashes when rendering pages (like dynamic header images).

> These flags are standard for **any** headless Chromium in a background service, Docker container, or CI pipeline.

### Session Disconnects After 1-2 Minutes

Set `MEDIA_DOWNLOAD_ENABLED=false` in `.env` — prevents media flood crashes on reconnect. See [Troubleshooting](Troubleshooting).

### OpenWA Not Reachable from Frappe

Add your Frappe server IP to `SSRF_ALLOWED_HOSTS` in OpenWA's `.env`:
```
SSRF_ALLOWED_HOSTS=localhost,192.168.1.15
```

### Port Already in Use

```bash
# Find what's using port 2785
sudo lsof -i :2785
# Kill it or change PORT in .env
```

### Redis Connection Refused

OpenWA logs show `Redis connection error` or webhooks fall back to direct delivery.

```bash
# Check if Redis is running
redis-cli ping
# If no response:
sudo systemctl status redis-server

# Check Redis config
redis-cli CONFIG GET requirepass
# Should show your password

# Check if port is listening
ss -tlnp | grep 6379
```

**Common fixes:**
1. Redis not installed: `sudo apt-get install -y redis-server`
2. Redis not started: `sudo systemctl start redis-server`
3. Wrong password in `.env` — must match `/etc/redis/redis.conf`
4. Using Docker but `REDIS_HOST=localhost` — change to `REDIS_HOST=redis`
5. Redis bound to wrong interface — check `bind` in `redis.conf`

**Docker Compose check:**
```bash
docker compose exec redis redis-cli -a your-password ping
```

### Webhooks Delayed or Lost Without Redis

If you skipped Redis setup, OpenWA falls back to direct HTTP delivery. This means:
- No retry on failure (webhooks are fire-and-forget)
- Messages lost during reconnect cycles
- No parallel delivery (one slow receiver blocks all others)

**Fix**: Install Redis and set the `REDIS_*` env vars in `.env`, then restart OpenWA.

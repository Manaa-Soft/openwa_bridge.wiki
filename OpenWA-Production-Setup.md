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

### Step 3: Create .env File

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
DATABASE_TYPE=sqlite
ENGINE_TYPE=whatsapp-web.js
AUTO_START_SESSIONS=false
PUPPETEER_HEADLESS=true
PUPPETEER_ARGS=--no-sandbox,--disable-setuid-sandbox,--disable-dev-shm-usage,--disable-gpu
```

### Step 4: Build and Start

```bash
# Build the image and start
docker compose up -d --build
```

This starts:
- `openwa-api` (port 2785) — the main API + dashboard
- `docker-proxy` — for container orchestration

### Step 5: Verify It's Running

```bash
# Check logs
docker compose logs -f openwa-api

# Test health
curl http://localhost:2785/api/health/ready
```

Access dashboard at: `http://your-server-ip:2785`

### Step 6 (Optional): Enable PostgreSQL & Redis

For a more robust production setup:

```bash
# Set a strong DB password in .env first
nano .env
# DATABASE_PASSWORD=your-strong-db-password

docker compose --profile full up -d
```

This adds PostgreSQL, Redis, and MinIO containers.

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

### Step 3: Setup App

```bash
cd /opt/openwa

# Install dependencies
npm ci

# Create env file
cp .env.example .env
nano .env
```

Set these in `.env`:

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
```

### Step 4: Build & Run

```bash
# Build everything (API + dashboard)
npm run prod
```

### Step 5: Run as a Service (systemd)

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

**If Puppeteer can't find Chrome**, change `User=root` to your username or set `PUPPETEER_EXECUTABLE_PATH`:

```bash
# Option A: Run as your user (finds Chrome in ~/.cache/puppeteer)
sudo sed -i 's/User=root/User=your-username/' /etc/systemd/system/openwa.service

# Option B: Point to system Chromium
# Add to .env: PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
```

### Step 6: Setup Nginx Reverse Proxy (for Domain/HTTPS)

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
# DATABASE
# =============================================================================
DATABASE_TYPE=sqlite
DATABASE_SYNCHRONIZE=false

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

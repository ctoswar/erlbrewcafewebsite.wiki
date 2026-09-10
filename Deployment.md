# Deployment

## Prerequisites

- Docker 20.10+
- Docker Compose 2.0+
- MySQL 8.0+
- Cloudflare account (for Zero Trust)

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/ctoswar/erlbrewcafewebsite.git
cd erlbrewcafewebsite
```

### 2. Configure Environment
```bash
cd server
cp .env.example .env
```

### 3. Start with Docker Compose
```bash
docker compose up -d --build
```

The application will be available at `http://localhost:3002`.

---

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_HOST` | MySQL host | `192.168.75.101` |
| `DB_PORT` | MySQL port | `3306` |
| `DB_USER` | MySQL username | `erlbrew` |
| `DB_PASSWORD` | MySQL password | - |
| `DB_NAME` | Database name | `erlbrew` |
| `PORT` | Server port | `3000` |
| `NODE_ENV` | Environment | `production` |
| `ADMIN_USERNAME` | Admin username | `admin` |
| `ADMIN_PASSWORD_HASH` | Bcrypt password hash | - |
| `SMTP_HOST` | SMTP server (for emails) | - |
| `SMTP_PORT` | SMTP port | `587` |
| `SMTP_USER` | SMTP username | - |
| `SMTP_PASS` | SMTP password | - |
| `NOTIFICATION_EMAIL` | Email for notifications | - |

---

## Cloudflare Zero Trust

1. Create tunnel: `cloudflared tunnel create erlbrew-tunnel`
2. Configure `~/.cloudflared/config.yml`
3. Route DNS: `cloudflared tunnel route dns erlbrew-tunnel admin.yourdomain.com`
4. Set up access policies in Cloudflare dashboard

---

## Manual Deployment

```bash
cd server
npm ci --production
npm run build:css
npm start
```

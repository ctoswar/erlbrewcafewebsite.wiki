# Architecture

## System Overview

Erlbrew Cafe is a full-stack web application consisting of a public-facing website and an admin panel for managing content.

```
┌─────────────────────────────────────────────────────────────┐
│                      Client (Browser)                       │
├─────────────────────────────────────────────────────────────┤
│  erlbrew-cafe-website.html  │  erlbrew-admin.html          │
│  (Public Website)            │  (Admin Panel)                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Express.js Backend                        │
├─────────────────────────────────────────────────────────────┤
│  server.js          │  middleware/auth.js                   │
│  routes/            │  db.js                               │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     MySQL Database                          │
└─────────────────────────────────────────────────────────────┘
```

## Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Frontend | HTML, Tailwind CSS | Static website with responsive design |
| Backend | Node.js, Express.js | REST API server |
| Database | MySQL 8 | Persistent data storage |
| Security | Cloudflare Zero Trust | Admin panel protection |
| Deployment | Docker, Docker Compose | Containerized deployment |

## Project Structure

```
erlbrewcafewebsite/
├── server/
│   ├── bin/                    # Setup and utility scripts
│   ├── middleware/
│   │   ├── auth.js            # Session-based authentication
│   │   └── email.js           # Email notifications
│   ├── public/                 # Static assets
│   ├── routes/                 # API route handlers
│   │   ├── gallery.js         # Gallery photo CRUD
│   │   ├── about.js           # About photo management
│   │   ├── hours.js           # Business hours
│   │   ├── menu.js            # Menu categories & items
│   │   ├── recommendations.js # Seasonal recommendations
│   │   ├── seasonal.js        # Seasonal items
│   │   ├── events.js          # Event inquiries
│   │   └── export.js          # CSV/JSON export
│   ├── uploads/                # User-uploaded images
│   ├── server.js              # Main Express server
│   ├── db.js                  # MySQL connection pool
│   └── init.sql               # Database schema
├── erlbrew-cafe-website.html  # Public website
├── erlbrew-admin.html         # Admin panel
├── Dockerfile                 # Multi-stage Docker build
└── docker-compose.yml         # Container orchestration
```

## Database Schema

### Tables

| Table | Purpose |
|-------|---------|
| `gallery_photos` | Gallery slot assignments and file metadata |
| `business_hours` | Operating hours for each day |
| `about_photo` | Single "about" photo for the cafe |
| `admin_users` | Admin credentials (bcrypt hashed) |
| `menu_categories` | Menu category groupings (English + Japanese) |
| `menu_items` | Individual menu items with prices |
| `seasonal_items` | Limited-time menu offerings |
| `event_inquiries` | Customer event booking requests |

## Security Features

- **Cloudflare Zero Trust**: Admin panel protected at network level
- **Session-based Auth**: In-memory sessions with 24h TTL
- **Rate Limiting**: 5 attempts per 15 minutes on login
- **bcrypt**: Password hashing with salt
- **WebP Optimization**: Automatic image conversion for faster loading

# Urban Fix - Production Deployment Checklist

## 1. Infrastructure Required

| Service | Local | VPS | Cloud |
|---------|-------|-----|-------|
| PostgreSQL w/ PostGIS | Docker | `postgresql-15-postgis` | RDS + PostGIS extension |
| MongoDB | Docker | `mongod` | Atlas cluster |
| Redis (sessions/rate-limit) | - | `redis-server` | ElastiCache |
| Backend (Node/Express) | `npm run dev` | `pm2 start` | ECS / Fargate |
| Frontend (React) | `npm run dev` | `nginx` | S3 + CloudFront |
| Email | ethereal (test) | Gmail SMTP | SES / SendGrid |
| SMS | - | Twilio | Twilio |

## 2. Environment Secrets

```bash
# Required in .env
POSTGRES_HOST=<hostname>
POSTGRES_PASSWORD=<strong-password>
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/urban_fix
JWT_ACCESS_SECRET=<32-char-random>
JWT_REFAKE_SECRET=<32-char-random>
RAZORPAY_KEY_ID=rpl_test_...
RAZORPAY_KEY_SECRET=...
RAZORPAY_WEBHOOK_SECRET=...
SMTP_HOST=smtp.gmail.com
SMTP_USER=urbanfix@example.com
SMTP_PASS=app-specific-password
REDIS_URL=redis://:pass@redis:6379
```

⚠️  **Never commit .env to git!**

## 3. One-Click Production Stack (docker-compose.prod.yml)

```yaml
version: '3.9'
services:
  api:
    build: ./backend
    env_file: .env.prod
    ports: ["5000:5000"]
    restart: always
    depends_on: [postgres, mongo, redis]

  web:
    build: ./frontend
    env_file: .env.prod
    ports: ["80:80"]

  postgres:
    image: postgis/postgis:15-3.4
    environment:
      POSTGRES_DB: urban_fix
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes: ["pg_data:/var/lib/postgresql/data"]
    restart: always

  mongo:
    image: mongo:7
    volumes: ["mongo_data:/data/db"]
    restart: always

  redis:
    image: redis:7-alpine
    volumes: ["redis_data:/data"]
    restart: always

volumes:
  pg_data:
  mongo_data:
  redis_data:
```

## 4. HTTPS & Security

```bash
# Using Caddy (simplest)
# Install Caddy
curl -O https://dl.cloudsmith.io/caddy/stable/setup.sh
apt install caddy -y

# Caddyfile in /etc/caddy/
urbanfix.com {
  reverse_proxy localhost:3000
  reverse_proxy localhost:5000 { path /api* }

  header {
    Strict-Transport-Security "max-age=31536000; includeSubDomains"
  }
}

systemctl restart caddy
```

## 5. Database Migrations (Production)

```bash
# Run once on deploy
psql -h $POSTGRES_HOST -d urban_fix -U $POSTGRES_USER -f ./backend/migrations/001_initial_schema.sql
```

Create migration templates:
```bash
# backend/migrations/002_add_indexes.sql
CREATE INDEX CONCURRENTLY idx_bookings_status ON bookings(status);
```

## 6. Rate Limiting & Abuse Protection

```javascript
// Express rate limit per IP
app.use(rateLimit({
  windowMs: 15 * 60 * 1000, // 15 min
  max: 100, // limit each IP to 100 requests per window
  standardHeaders: true,
  legacyHeaders: false,
}));

// Redis-backed for multi-instance
import RedisStore from 'rate-limit-redis';
```

## 7. Logging & Monitoring

```javascript
// Winston to CloudWatch / Papertrail
import { createLogger, transports, format } from 'winston';

const logger = createLogger({
  level: 'info',
  format: format.json(),
  transports: [
    new transports.File({ filename: '/log/app.log' }),
    new transports.Console(),
  ],
});
```

## 8. Health Checks

```bash
# Backend
curl -f http://localhost:5000/health

# Frontend
curl -f http://localhost:3000

# DB
pg_isready -h postgres -p 5432
```

## 9. Secrets Rotation (Quarterly)

| Secret | Rotation Command |
|--------|------------------|
| JWT_ACCESS_SECRET | Generate new 32-char, deploy, revoke all refresh tokens |
| DATABASE password | Change → update `.env.prod` → restart pods |
| RAZORPAY keys | Dashboard → regenerate → update env |
| SMTP app password | Gmail → Security → 2FA → App passwords |

## 10. Checklist (Pre-Launch)

- [ ] SSL certificate installed (Caddy/Let’s Encrypt)
- [ ] DNS A-record → VPS IP
- [ ] SMTP verified (email deliverability test)
- [ ] Razorpay webhook URL registered (`https://urbanfix.com/api/v1/webhooks`)
- [ ] Google Maps API key configured (for map display)
- [ ] Rate limits tested (abuse simulation)
- [ ] DB backups scheduled (daily `pg_dump`, `mongodump`)
- [ ] Monitoring alert: response time > 5s
- [ ] Load test: 100 concurrent users
- [ ] Analytics: Google/GA4, Mixpanel

---

## Quick Deploy Script (for VPS)

```bash
#!/bin/bash
set -e
git clone https://github.com/your-org/urban-fix.git
cd urban-fix/backend
npm ci --omit dev
npm run build
pm2 start dist/server.js --name urbanfix-api

cd ../frontend
npm ci
npm run build
pm2 start npx serve -s dist -l 3000 --name urbanfix-web

docker compose -f ../docker-compose.prod.yml up -d
```
# Urban Fix - Quick Start Guide

## This is the COMPLETE Production-Ready Package

### One-Time Setup:

```bash
# 1. Clone or extract this package to any folder
# 2. Open VS Code in that folder

# 3. Install dependencies
cd backend && npm install
cd ../frontend && npm install

# 4. Set environment variables
cp backend/.env.example backend/.env
# Edit .env: set your POSTGRES_PASSWORD, JWT_* secrets, RAZORPAY keys

# 5. Start databases (PostgreSQL + MongoDB) - use Docker or install locally
#   Option A: Docker
docker run -d --name pg -e POSTGRES_PASSWORD=pass -p 5432:5432 postgis/postgis:15-3.4
docker run -d --name mongo -p 27017:27017 mongo:7

# 6. Run migrations
cd backend
psql -h localhost -U postgres -d urban_fix -c "$(cat migrations/001_initial_schema.sql)"

# 7. Start the servers
npm run dev     # Terminal 1: Backend on http://localhost:5000
cd ../frontend && npm run dev   # Terminal 2: Frontend on http://localhost:3000
```

### Production (Docker):
```bash
# Set .env.prod with real secrets
docker compose -f docker-compose.prod.yml up -d
```

### Admin Login (pre-seeded):
```
Email: admin@urbanfix.com
Password: Admin@1234
```

### Test Flow (All Done!)
1. Register new user
2. Book a service
3. Accept/start/complete booking
4. Write review

### Project Structure:
```
urban-fix/
├── backend/           # Node.js + Express API
│   ├── src/           # Source code
│   ├── migrations/    # SQL schema
│   ├── Dockerfile     # Production build
│   └── package.json
├── frontend/          # React.js
│   ├── src/           # React component/pages
│   └── vite.config.js
├── docker-compose.yml  # Local DB stack
├── docker-compose.prod.yml  # Production stack
└── README_QUICKSTART.md
```

### Next Steps:
1. Set real domain in `.env.FRONTEND_URL`
2. Add Stripe/Razorpay webhook URL
3. Configure email provider

That's it! Your system is fully wired.
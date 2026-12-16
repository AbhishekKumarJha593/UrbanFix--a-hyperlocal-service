# Urban Fix - Phase 2: Backend Setup Guide

Backend code is complete in `backend/`. Follow these steps to run it.

## 1. Prerequisites

- Node.js 18+
- PostgreSQL 14+ (with **PostGIS** extension)
- MongoDB 6+
- Git

## 2. Databases Setup

```bash
# PostgreSQL
psql -U postgres
CREATE DATABASE urban_fix;
\q
psql -U postgres -d urban_fix -f migrations/001_initial_schema.sql

# If PostGIS isn't installed (Windows: use Stack Builder / EDB, or skip geo features)
CREATE EXTENSION IF NOT EXISTS postgis;

# MongoDB - just make sure it's running
mongod --version
```

## 3. Backend Setup

```bash
cd backend
cp .env.example .env        # edit values, esp. POSTGRES_PASSWORD and JWT secrets
npm install
npm run dev
```

Server starts on `http://localhost:5000`. Health check: `http://localhost:5000/health`

> **Note:** If PostGIS is unavailable, remove the `idx_providers_location` GIST index
> from the migration and the geospatial query in `providerRepository.findNearby()`
> (fall back to simple list search) — everything else works fine.

## 4. What's Implemented

| Area | Files | Status |
|------|-------|--------|
| Config (env validation, PG pool, Mongo) | `src/config/` | ✅ |
| Auth (register/login/refresh/logout, JWT rotation, password reset) | `services/authService.ts`, `routes/authRoutes.ts` | ✅ |
| Users & addresses CRUD | `routes/userRoutes.ts` | ✅ |
| Categories CRUD (admin) | `routes/categoryRoutes.ts` | ✅ |
| Provider profiles, services, availability, time-off | `routes/providerRoutes.ts` | ✅ |
| Booking lifecycle (create → accept/reject → start → complete/cancel/dispute) | `routes/bookingRoutes.ts` | ✅ |
| Centralized error handling (Zod, PG, Mongo, Multer) | `middleware/errorHandler.ts` | ✅ |
| Validation (Zod schemas for every endpoint) | `utils/validators.ts` | ✅ |
| Rate limiting (global + stricter on auth) | `middleware/rateLimiter.ts` | ✅ |
| Mongo models (Review, ActivityLog, Conversation, Message, Notification) | `src/models/` | ✅ |
| SQL migration + seed data (8 categories, admin user) | `migrations/001_initial_schema.sql` | ✅ |

## 5. Seeded Admin Login

```
Email:    admin@urbanfix.com
Password: Admin@1234
```
(Change immediately. If the bcrypt hash doesn't match, register a user then run:
`UPDATE users SET role='admin' WHERE email='you@example.com';`)

## 6. Quick API Test Flow

```bash
# 1. Register a customer
curl -X POST http://localhost:5000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"Test@1234","confirmPassword":"Test@1234","fullName":"Test User","role":"customer"}'

# 2. Login
curl -X POST http://localhost:5000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"Test@1234"}'

# 3. Use the accessToken in Authorization: Bearer <token> for protected routes
curl http://localhost:5000/api/v1/users/profile -H "Authorization: Bearer <token>"
```

## 7. Full Booking Flow (e2e)

1. Register customer + register provider (role: "provider")
2. Admin approves provider: `PUT /api/v1/providers/:id/approve {"action":"approve"}`
3. Provider adds service: `POST /api/v1/providers/me/services`
4. Customer adds address: `POST /api/v1/users/addresses`
5. Customer books: `POST /api/v1/bookings`
6. Provider accepts: `POST /api/v1/bookings/:id/accept` → start → complete
7. Review saved to MongoDB (next: reviews API in Phase 3 wiring)

---

**Ready for Phase 3 (React frontend)?** Say "Phase 3" and I'll build the frontend setup, pages, and API integration.

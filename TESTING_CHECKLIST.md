# Urban Fix - Phase 4: Testing & Capstone Checklist

## 1. Manual End-to-End Test Flow

| Step | Action | Endpoint | Expected |
|------|--------|----------|----------|
| 1 | Start server | `npm run dev` (both ports) | Backend: 5000 / Health OK `/health` |
| 2 | Register customer | POST `/api/v1/auth/register` | User role = "customer", 201 |
| 3 | Register provider | POST `/api/v1/auth/register` | User role = "provider" |
| 4 | Provider adds service | POST `/api/v1/providers/me/services` | Service exists in DB |
| 5 | Admin approves provider | PUT `/api/v1/providers/{id}/approve` | `is_approved = TRUE` |
| 6 | Provider sets availability | GET/POST `/api/v1/providers/me/availability` | Mon-Fri 9AM-6PM |
| 7 | Provider blocks time off | POST `/api/v1/providers/me/time-off` | Not bookable in that slot |
| 8 | Customer books service | POST `/api/v1/bookings` | Email confirmation (mock) |
| 9 | Provider accepts booking | POST `/api/v1/bookings/{id}/accept` | Status = "accepted" |
| 10 | Provider starts job | POST `/api/v1/bookings/{id}/start` | Status = "in_progress" |
| 11 | Provider completes job | POST `/api/v1/bookings/{id}/complete` | Status = "completed", price updated |
| 12 | Customer reviews | POST `/api/v1/reviews` | Review in MongoDB |
| 13 | Provider rating updated | N/A | Provider.avg_rating recalculated |
| 14 | Customer cancels accepted | POST `/api/v1/bookings/{id}/cancel` | Status = "cancelled_customer" |
| 15 | Provider cancels in progress | Same | Status = "cancelled_provider" |
| 16 | Dispute flow | POST `/api/v1/bookings/{id}/dispute` | Admin review needed |

---

## 2. Edge & Failure Cases

### Authentication & Authorization
- [ ] Access protected route without token → 401
- [ ] Use revoked token → 401  
- [ ] Customer hits `PUT /users/:id` → 403
- [ ] Provider tries to approve another provider → 403

### Double-Booking Prevention
- [ ] Same provider, overlapping time → 409 Conflict
- [ ] Provider sets availability 10AM-11AM, books 9:30-10:30AM → rejected (time off check)

### Rating & Review
- [ ] Customer reviews twice for same booking → unique constraint fails, 409
- [ ] Provider responds to review → update in MongoDB

### Payments (mock)
- [ ] Missing Razorpay webhook signature → 400
- [ ] Payment succeeds but booking fails → idempotency key

### Input Validation (Zod)
- [ ] Invalid email format → { errors: { email: [...] } }
- [ ] Negative price → 400
- [ ] Past booking date → 400
- [ ] Password < 8 chars → 400

### Concurrency
- [ ] Race accept: two providers click "accept" same booking → exactly 1 succeeds

---

## 3. Database Health Checks

```bash
# PostgreSQL connectivity
pg_isready -h localhost -p 5432 -U postgres

# Run migrations
psql -U postgres -d urban_fix -f backend/migrations/001_initial_schema.sql

# Verify
psql -U postgres -d urban_fix -c "SELECT count(*) FROM service_categories"
```

```javascript
// Health endpoint response
{
  status: "ok",
  timestamp: "...",
  databases: { postgresql: "connected", mongodb: "connected" }
}
```

---

## 4. Troubleshooting Guide

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `401 Unauthorized` on protected route | Access token expired | Check localStorage, refresh |
| `404` on route | Express not serving static files | `app.use(express.json())` present? |
| Reviews not showing | MongoDB not seeded data | Ensure `reviews` collection exists |
| Nearby search empty | PostGIS not installed | Use list search instead |
| Auth works, frontend fails | CORS blocking | `cors` origin matches `FRONTEND_URL` |

---

## 5. Production Readiness Checklist
- [ ] Environment variables secured (no `.env` in git)
- [ ] HTTPS enforced (helmet + CORS + HSTS headers)
- [ ] Rate limiting active (max 100 req/min)
- [ ] Logging (winston → file + CloudWatch)
- [ ] DB migrations as code, applied via CI
- [ ] Docker compose ready (see below)
- [ ] CI/CD pipeline stub (run tests, lint, build)

---

## 6. Docker Compose (bonus)

```yaml
# docker-compose.yml
services:
  api:
    build: ./backend
    env_file: .env
    ports: ["5000:5000"]
    depends_on: [postgres, mongo]

  web:
    build: ./frontend
    ports: ["3000:3000"]
    environment:
      - VITE_API_URL=http://api:5000/api/v1

  postgres:
    image: postgis/postgis:15-3.4
    environment:
      POSTGRES_DB: urban_fix
      POSTGRES_USER: postgres
    volumes: ["pg_data:/var/lib/postgresql/data"]

  mongo:
    image: mongo:7
    volumes: ["mongo_data:/data/db"]

volumes:
  pg_data:
  mongo_data:
```

---

## 7. Capstone Presentation Talking Points

### Story & Problem
- Home services are often unreliable, uninsured, inconsistent pricing.
- Customers need trusted professionals, transparent pricing, trackable visits.
- Urban Fix is a Hyperlocal On-Demand Booking Platform.

### Architecture Highlights
| Concern | Choice | Why |
|---------|--------|-----|
| SQL | PostgreSQL | Strong consistency, transactions, joins across booking + payment |
| NoSQL | MongoDB | Reviews/comments/evolving schemas without migrations |
| Geo | PostGIS | Radius search for provider discovery |
| Jobs | In-process (Phase 3), Bull/RQ (scaling) | Async payout & reminder jobs |

### Key Backend Features
1. **JWT + Rotation + Revocation** – secure stateless auth.
2. **Role-Based Access** – `/users/:id` guarded; admin sees all; customer sees own.
3. **Booking Lifecycle** – state machine from REQUESTED → COMPLETED.
4. **Atomic Availability Check** – ensures time-off + existing bookings prevent double-bookings.
5. **Event-Driven Sync** – emits activity log & notifications (Phase 4).

### Key Frontend Features
1. **React Router + Role-gated Routes** – provider vs admin dashboards.
2. **Category Discovery** – cards with provider counts (live from API).
3. **Booking Actions** – provider: accept/start/complete; customer: cancel/dispute.
4. **Responsive Design** – mobile-first with CSS Grid & Flexbox.

### Scaling Notes
- Redis caching for provider listings + rate limiting.
- Socket.io for real-time booking updates (`status: in_progress` → `completed`).
- Cloudinary for image storage → MongoDB stores only URLs.

### Metrics to Watch
- Providers approved → conversion funnel
- Avg booking time → satisfaction
- Dispute rate → quality flag
- Repeat bookings → trust metric

### Demo Walkthrough Script (5 mins)
1. **0:00** – Homepage grid of 8 categories (Plumbing, Electrical, etc.)
2. **0:45** – Register a customer, book a Plumbing service.
3. **1:30** – Switch to provider login, approve & start the booking.
4. **2:30** – Complete job, submit review – watch PostgreSQL `average_rating` update.
5. **3:15** – Admin sees provider approval in PostgreSQL, provider list grows.
6. **4:00** – Show MongoDB ActivityLog / Review documents.
7. **4:30** – Scaling: Redis, Socket.io, Docker.
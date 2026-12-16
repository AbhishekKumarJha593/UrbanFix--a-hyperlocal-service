# Urban Fix - Phase 1: System Architecture & Database Schema Design

## 1. High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           URBAN FIX ARCHITECTURE                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐                │
│  │   React.js   │────▶│  Express.js  │────▶│  PostgreSQL  │                │
│  │   Frontend   │     │   Backend    │     │  (Relational)│                │
│  │  (Port 3000) │◀────│  (Port 5000) │◀────│  (Port 5432) │                │
│  └──────────────┘     └──────┬───────┘     └──────────────┘                │
│                              │                                              │
│                              ▼                                              │
│                     ┌──────────────┐                                       │
│                     │   MongoDB    │                                       │
│                     │  (Documents) │                                       │
│                     │  (Port 27017)│                                       │
│                     └──────────────┘                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Communication Flow
1. **Frontend (React)** → REST API calls → **Backend (Express)**
2. **Backend** → SQL queries → **PostgreSQL** (structured, transactional data)
3. **Backend** → Document operations → **MongoDB** (flexible, high-volume data)
3. **Backend** aggregates responses → returns to Frontend

---

## 2. Database Design Decision: PostgreSQL vs MongoDB

### Why Dual Database?

| Factor | PostgreSQL (Relational) | MongoDB (Document) |
|--------|------------------------|-------------------|
| **Data Structure** | Fixed schema, strong relationships | Flexible schema, nested documents |
| **ACID Compliance** | Full ACID | Eventual consistency (tunable) |
| **Query Complexity** | Complex joins, transactions | Simple queries, aggregation pipelines |
| **Scaling** | Vertical + read replicas | Horizontal sharding native |
| **Use Case Fit** | Transactional integrity critical | Evolving attributes, high write volume |

---

### 2.1 PostgreSQL Schema (Structured, Relational Data)

**Tables go here when:**
- Strong referential integrity required
- Complex multi-table transactions (booking + payment + provider update)
- Fixed, well-defined schema
- Need complex JOINs and reporting

#### Core Tables

```sql
-- ============================================
-- USERS & AUTHENTICATION
-- ============================================
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    role VARCHAR(20) NOT NULL CHECK (role IN ('customer', 'provider', 'admin')),
    is_verified BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    avatar_url VARCHAR(500),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_addresses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    label VARCHAR(50), -- 'home', 'office', 'other'
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    pincode VARCHAR(10) NOT NULL,
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ============================================
-- SERVICE PROVIDERS (Extended Profile)
-- ============================================
CREATE TABLE service_providers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    business_name VARCHAR(255),
    description TEXT,
    experience_years INTEGER DEFAULT 0,
    service_radius_km INTEGER DEFAULT 10,
    base_latitude DECIMAL(10, 8),
    base_longitude DECIMAL(11, 8),
    is_approved BOOLEAN DEFAULT FALSE,
    approval_status VARCHAR(20) DEFAULT 'pending' CHECK (approval_status IN ('pending', 'approved', 'rejected')),
    rejection_reason TEXT,
    average_rating DECIMAL(3, 2) DEFAULT 0.00,
    total_reviews INTEGER DEFAULT 0,
    total_jobs_completed INTEGER DEFAULT 0,
    verification_documents JSONB, -- document URLs, IDs
    bank_account_details JSONB, -- encrypted
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ============================================
-- SERVICE CATEGORIES (Fixed taxonomy)
-- ============================================
CREATE TABLE service_categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) UNIQUE NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    icon VARCHAR(100),
    display_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ============================================
-- PROVIDER SERVICES (Many-to-Many with pricing)
-- ============================================
CREATE TABLE provider_services (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id UUID NOT NULL REFERENCES service_providers(id) ON DELETE CASCADE,
    category_id UUID NOT NULL REFERENCES service_categories(id) ON DELETE CASCADE,
    base_price DECIMAL(10, 2) NOT NULL,
    price_type VARCHAR(20) DEFAULT 'fixed' CHECK (price_type IN ('fixed', 'hourly', 'estimate')),
    duration_minutes INTEGER,
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(provider_id, category_id)
);

-- ============================================
-- BOOKINGS (Core Transactional Entity)
-- ============================================
CREATE TABLE bookings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_number VARCHAR(20) UNIQUE NOT NULL, -- Human-readable: UF-20241129-0001
    customer_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    provider_id UUID NOT NULL REFERENCES service_providers(id) ON DELETE RESTRICT,
    category_id UUID NOT NULL REFERENCES service_categories(id) ON DELETE RESTRICT,
    service_address_id UUID NOT NULL REFERENCES user_addresses(id) ON DELETE RESTRICT,
    
    -- Booking Details
    scheduled_at TIMESTAMP WITH TIME ZONE NOT NULL,
    estimated_duration_minutes INTEGER,
    status VARCHAR(30) NOT NULL DEFAULT 'requested' CHECK (status IN (
        'requested', 'accepted', 'rejected', 'provider_enroute', 
        'in_progress', 'completed', 'cancelled_customer', 
        'cancelled_provider', 'disputed', 'refunded'
    )),
    
    -- Pricing
    quoted_price DECIMAL(10, 2),
    final_price DECIMAL(10, 2),
    platform_fee DECIMAL(10, 2) DEFAULT 0.00,
    provider_payout DECIMAL(10, 2),
    
    -- Timestamps
    requested_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    accepted_at TIMESTAMP WITH TIME ZONE,
    started_at TIMESTAMP WITH TIME ZONE,
    completed_at TIMESTAMP WITH TIME ZONE,
    cancelled_at TIMESTAMP WITH TIME ZONE,
    cancellation_reason TEXT,
    
    -- Metadata
    customer_notes TEXT,
    provider_notes TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ============================================
-- PAYMENTS / INVOICES
-- ============================================
CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id UUID NOT NULL REFERENCES bookings(id) ON DELETE RESTRICT,
    payment_gateway VARCHAR(50), -- 'razorpay', 'stripe', 'cod'
    gateway_payment_id VARCHAR(255),
    gateway_order_id VARCHAR(255),
    amount DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'INR',
    status VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN (
        'pending', 'processing', 'completed', 'failed', 'refunded', 'partially_refunded'
    )),
    payment_method VARCHAR(30), -- 'card', 'upi', 'netbanking', 'wallet', 'cod'
    paid_at TIMESTAMP WITH TIME ZONE,
    refunded_at TIMESTAMP WITH TIME ZONE,
    refund_amount DECIMAL(10, 2) DEFAULT 0.00,
    failure_reason TEXT,
    metadata JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ============================================
-- PROVIDER AVAILABILITY (Schedule)
-- ============================================
CREATE TABLE provider_availability (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id UUID NOT NULL REFERENCES service_providers(id) ON DELETE CASCADE,
    day_of_week INTEGER NOT NULL CHECK (day_of_week BETWEEN 0 AND 6), -- 0=Sunday
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(provider_id, day_of_week, start_time, end_time)
);

-- ============================================
-- PROVIDER TIME OFF / BLOCKED SLOTS
-- ============================================
CREATE TABLE provider_time_off (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id UUID NOT NULL REFERENCES service_providers(id) ON DELETE CASCADE,
    start_datetime TIMESTAMP WITH TIME ZONE NOT NULL,
    end_datetime TIMESTAMP WITH TIME ZONE NOT NULL,
    reason VARCHAR(255),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ============================================
-- ADMIN AUDIT LOG (Critical actions)
-- ============================================
CREATE TABLE admin_audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    admin_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    action VARCHAR(100) NOT NULL,
    target_type VARCHAR(50), -- 'user', 'provider', 'booking', 'category'
    target_id UUID,
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

#### Key PostgreSQL Indexes

```sql
-- Performance indexes
CREATE INDEX idx_bookings_customer_id ON bookings(customer_id);
CREATE INDEX idx_bookings_provider_id ON bookings(provider_id);
CREATE INDEX idx_bookings_status ON bookings(status);
CREATE INDEX idx_bookings_scheduled_at ON bookings(scheduled_at);
CREATE INDEX idx_bookings_booking_number ON bookings(booking_number);

CREATE INDEX idx_provider_services_provider_id ON provider_services(provider_id);
CREATE INDEX idx_provider_services_category_id ON provider_services(category_id);

CREATE INDEX idx_user_addresses_user_id ON user_addresses(user_id);
CREATE INDEX idx_payments_booking_id ON payments(booking_id);
CREATE INDEX idx_payments_status ON payments(status);

-- Geospatial for nearby search (PostGIS extension)
CREATE EXTENSION IF NOT EXISTS postgis;
ALTER TABLE service_providers ADD COLUMN location GEOGRAPHY(POINT);
CREATE INDEX idx_providers_location ON service_providers USING GIST (location);

ALTER TABLE user_addresses ADD COLUMN location GEOGRAPHY(POINT);
CREATE INDEX idx_addresses_location ON user_addresses USING GIST (location);
```

---

### 2.2 MongoDB Collections (Flexible, High-Volume, Evolving Data)

**Collections go here when:**
- Schema varies per document (service catalogs with dynamic attributes)
- High write volume (reviews, activity logs, chat)
- Nested/embedded data structures
- Rapid iteration on data model
- Document size < 16MB (sufficient for our use cases)

#### Collections

```javascript
// ============================================
// SERVICE CATALOG (Dynamic attributes per category)
// ============================================
// db.service_catalogs
{
    _id: ObjectId,
    categorySlug: "plumbing",           // References PostgreSQL category
    categoryName: "Plumbing",
    // Dynamic attributes - varies by category
    attributes: {
        // Plumbing-specific
        pipeTypes: ["PVC", "Copper", "Galvanized"],
        commonIssues: ["Leak", "Clog", "Installation", "Repair"],
        emergencyService: true,
        // Electrical-specific (different doc)
        // voltage: ["110V", "220V", "380V"],
        // certificationRequired: true
    },
    // Sub-services with dynamic pricing factors
    subServices: [
        {
            name: "Pipe Leak Repair",
            basePrice: 299,
            priceFactors: ["pipeType", "accessibility", "emergency"],
            estimatedDuration: 60,
            requiredTools: ["pipe_wrench", "sealant"],
            skillLevel: "intermediate"
        }
    ],
    // SEO / Discovery
    tags: ["emergency", "repair", "installation"],
    searchKeywords: ["plumber", "pipe", "leak", "drain"],
    isActive: true,
    createdAt: ISODate,
    updatedAt: ISODate
}

// ============================================
// REVIEWS & RATINGS (High volume, append-only)
// ============================================
// db.reviews
{
    _id: ObjectId,
    bookingId: UUID,                    // References PostgreSQL booking
    customerId: UUID,                   // References PostgreSQL user
    providerId: UUID,                   // References PostgreSQL provider
    
    // Core rating
    overallRating: 4.5,                 // 1-5, one decimal
    
    // Detailed ratings (category-specific)
    detailedRatings: {
        punctuality: 5,
        quality: 4,
        communication: 4,
        valueForMoney: 5,
        professionalism: 5
    },
    
    // Review content
    title: "Great service!",
    comment: "Arrived on time, fixed the leak quickly...",
    
    // Media
    photos: [
        { url: "https://...", caption: "Before", uploadedAt: ISODate },
        { url: "https://...", caption: "After", uploadedAt: ISODate }
    ],
    
    // Provider response
    providerResponse: {
        comment: "Thank you for your feedback!",
        respondedAt: ISODate
    },
    
    // Metadata
    isVerifiedBooking: true,
    isAnonymous: false,
    helpfulCount: 12,
    reportedCount: 0,
    status: "published",                // published, hidden, flagged
    createdAt: ISODate,
    updatedAt: ISODate
}

// ============================================
// ACTIVITY / AUDIT LOGS (High volume, time-series)
// ============================================
// db.activity_logs
{
    _id: ObjectId,
    // Actor
    userId: UUID,
    userRole: "customer",               // customer, provider, admin
    
    // Action
    action: "booking_created",          // booking_created, booking_accepted, payment_completed, review_submitted, etc.
    actionCategory: "booking",          // booking, payment, review, auth, profile, admin
    
    // Context
    entityType: "booking",              // booking, user, provider, payment, review
    entityId: UUID,
    
    // Details (flexible)
    details: {
        oldStatus: "requested",
        newStatus: "accepted",
        providerId: UUID,
        amount: 499
    },
    
    // Request context
    ipAddress: "192.168.1.1",
    userAgent: "Mozilla/5.0...",
    sessionId: "sess_abc123",
    
    // Timing
    timestamp: ISODate,
    createdAt: ISODate
}

// TTL Index for auto-cleanup (optional - keep 2 years)
// db.activity_logs.createIndex({ "createdAt": 1 }, { expireAfterSeconds: 63072000 })

// ============================================
// CHAT / CONVERSATIONS (Between customer & provider)
// ============================================
// db.conversations
{
    _id: ObjectId,
    bookingId: UUID,                    // References PostgreSQL booking
    participants: [
        { userId: UUID, role: "customer", name: "John Doe" },
        { userId: UUID, role: "provider", name: "ABC Plumbing" }
    ],
    
    // Last message for preview
    lastMessage: {
        senderId: UUID,
        content: "I'm on my way!",
        messageType: "text",            // text, image, location, system
        sentAt: ISODate
    },
    unreadCount: { 
        customer: 0, 
        provider: 1 
    },
    
    // Status
    status: "active",                   // active, archived, blocked
    createdAt: ISODate,
    updatedAt: ISODate
}

// ============================================
// MESSAGES (Embedded in conversation or separate)
// ============================================
// db.messages
{
    _id: ObjectId,
    conversationId: ObjectId,           // References conversation
    senderId: UUID,
    senderRole: "customer",             // customer, provider, system
    content: "I'll be there in 15 mins",
    messageType: "text",                // text, image, location, system, file
    mediaUrl: null,
    metadata: {
        // For location messages
        latitude: 12.9716,
        longitude: 77.5946,
        address: "123 Main St, Bangalore"
    },
    readBy: [
        { userId: UUID, readAt: ISODate }
    ],
    status: "delivered",                // sent, delivered, read, failed
    sentAt: ISODate,
    createdAt: ISODate
}

// ============================================
// NOTIFICATIONS (User-specific, high volume)
// ============================================
// db.notifications
{
    _id: ObjectId,
    userId: UUID,
    userRole: "customer",               // customer, provider, admin
    
    // Notification content
    type: "booking_accepted",           // booking_requested, booking_accepted, booking_completed, payment_received, review_received, promo, system
    title: "Booking Confirmed!",
    body: "ABC Plumbing has accepted your booking for Pipe Leak Repair.",
    
    // Action
    actionUrl: "/bookings/UF-20241129-0001",
    actionLabel: "View Booking",
    
    // Metadata
    referenceId: UUID,                  // bookingId, paymentId, reviewId
    referenceType: "booking",
    
    // Status
    isRead: false,
    readAt: null,
    priority: "normal",                 // low, normal, high, urgent
    
    // Delivery channels
    channels: {
        inApp: { sent: true, sentAt: ISODate },
        push: { sent: false, sentAt: null, token: null },
        email: { sent: false, sentAt: null },
        sms: { sent: false, sentAt: null }
    },
    
    // Expiry
    expiresAt: ISODate,                 // Auto-hide after 30 days
    createdAt: ISODate
}

// TTL Index for notifications
// db.notifications.createIndex({ "expiresAt": 1 }, { expireAfterSeconds: 0 })
```

#### MongoDB Indexes

```javascript
// Service Catalogs
db.service_catalogs.createIndex({ "categorySlug": 1 }, { unique: true });
db.service_catalogs.createIndex({ "tags": 1 });
db.service_catalogs.createIndex({ "searchKeywords": "text" });

// Reviews
db.reviews.createIndex({ "providerId": 1, "createdAt": -1 });
db.reviews.createIndex({ "bookingId": 1 }, { unique: true });
db.reviews.createIndex({ "customerId": 1, "createdAt": -1 });
db.reviews.createIndex({ "overallRating": -1 });
db.reviews.createIndex({ "status": 1 });

// Activity Logs
db.activity_logs.createIndex({ "userId": 1, "timestamp": -1 });
db.activity_logs.createIndex({ "entityType": 1, "entityId": 1, "timestamp": -1 });
db.activity_logs.createIndex({ "actionCategory": 1, "timestamp": -1 });
db.activity_logs.createIndex({ "timestamp": -1 });

// Conversations
db.conversations.createIndex({ "bookingId": 1 }, { unique: true });
db.conversations.createIndex({ "participants.userId": 1, "updatedAt": -1 });
db.conversations.createIndex({ "status": 1, "updatedAt": -1 });

// Messages
db.messages.createIndex({ "conversationId": 1, "sentAt": -1 });
db.messages.createIndex({ "senderId": 1, "sentAt": -1 });

// Notifications
db.notifications.createIndex({ "userId": 1, "isRead": 1, "createdAt": -1 });
db.notifications.createIndex({ "userId": 1, "expiresAt": 1 });
db.notifications.createIndex({ "referenceId": 1, "referenceType": 1 });
```

---

## 3. Data Flow: PostgreSQL ↔ MongoDB Synchronization

### When Data Spans Both Databases

| Operation | PostgreSQL (Source of Truth) | MongoDB (Derived/Cached) |
|-----------|-----------------------------|-------------------------|
| Booking Created | `bookings` row inserted | `activity_logs` entry, `conversations` created |
| Booking Status Change | `bookings.status` updated | `activity_logs` entry, `notifications` created |
| Payment Completed | `payments` row inserted | `activity_logs` entry, `notifications` created |
| Review Submitted | N/A (optional ref) | `reviews` document, provider `average_rating` recalculated in PG |
| Provider Profile Update | `service_providers` updated | `activity_logs` entry |

### Synchronization Strategy

```
┌─────────────────────────────────────────────────────────────────┐
│                    EVENT-DRIVEN SYNC                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PostgreSQL          Event Bus           MongoDB                │
│  ─────────          ─────────           ────────                │
│                                                                 │
│  INSERT booking  ──▶  Kafka/RabbitMQ  ──▶  Create activity_log  │
│  UPDATE status   ──▶  (or in-memory   ──▶  Create notification  │
│  INSERT payment    event emitter)       Update conversation     │
│                                                                 │
│  ◀─────────────────────────────────────────────                 │
│         Provider rating recalc (async job)                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Implementation:** Use a simple in-process event emitter for MVP, upgrade to Redis Streams/RabbitMQ for production.

---

## 4. Backend Folder Structure

```
backend/
├── src/
│   ├── config/                 # Configuration files
│   │   ├── database.ts         # PostgreSQL connection (pg/pg-pool)
│   │   ├── mongodb.ts          # MongoDB connection (mongoose)
│   │   ├── redis.ts            # Redis for caching/sessions (optional)
│   │   ├── env.ts              # Environment validation (zod)
│   │   └── constants.ts        # App-wide constants
│   │
│   ├── controllers/            # Request handlers (thin, delegate to services)
│   │   ├── authController.ts
│   │   ├── userController.ts
│   │   ├── providerController.ts
│   │   ├── bookingController.ts
│   │   ├── categoryController.ts
│   │   ├── paymentController.ts
│   │   ├── reviewController.ts
│   │   ├── chatController.ts
│   │   ├── notificationController.ts
│   │   └── adminController.ts
│   │
│   ├── services/               # Business logic (fat, testable)
│   │   ├── authService.ts
│   │   ├── userService.ts
│   │   ├── providerService.ts
│   │   ├── bookingService.ts
│   │   ├── categoryService.ts
│   │   ├── paymentService.ts
│   │   ├── reviewService.ts
│   │   ├── chatService.ts
│   │   ├── notificationService.ts
│   │   ├── geolocationService.ts
│   │   └── emailService.ts
│   │
│   ├── repositories/           # Data access layer (PostgreSQL)
│   │   ├── userRepository.ts
│   │   ├── providerRepository.ts
│   │   ├── bookingRepository.ts
│   │   ├── categoryRepository.ts
│   │   ├── paymentRepository.ts
│   │   └── addressRepository.ts
│   │
│   ├── models/                 # MongoDB models (Mongoose)
│   │   ├── Review.ts
│   │   ├── ActivityLog.ts
│   │   ├── Conversation.ts
│   │   ├── Message.ts
│   │   ├── Notification.ts
│   │   └── ServiceCatalog.ts
│   │
│   ├── middleware/             # Express middleware
│   │   ├── auth.ts             # JWT verification, role guards
│   │   ├── validation.ts       # Request validation (zod)
│   │   ├── errorHandler.ts     # Centralized error handling
│   │   ├── rateLimiter.ts      # API rate limiting
│   │   ├── requestLogger.ts    # Request logging
│   │   └── fileUpload.ts       # Multer config
│   │
│   ├── utils/                  # Shared utilities
│   │   ├── jwt.ts              # JWT helpers
│   │   ├── password.ts         # Bcrypt helpers
│   │   ├── geolocation.ts      # Distance, nearby calculations
│   │   ├── dateHelpers.ts      # Date formatting, timezone
│   │   ├── apiResponse.ts      # Standardized API responses
│   │   ├── pagination.ts       # Pagination helpers
│   │   └── validators.ts       # Custom validators
│   │
│   ├── routes/                 # Route definitions
│   │   ├── authRoutes.ts
│   │   ├── userRoutes.ts
│   │   ├── providerRoutes.ts
│   │   ├── bookingRoutes.ts
│   │   ├── categoryRoutes.ts
│   │   ├── paymentRoutes.ts
│   │   ├── reviewRoutes.ts
│   │   ├── chatRoutes.ts
│   │   ├── notificationRoutes.ts
│   │   └── adminRoutes.ts
│   │
│   ├── events/                 # Event-driven sync (PG → Mongo)
│   │   ├── eventEmitter.ts
│   │   ├── bookingEvents.ts
│   │   ├── paymentEvents.ts
│   │   └── userEvents.ts
│   │
│   ├── jobs/                   # Background jobs (cron/bull)
│   │   ├── ratingCalculationJob.ts
│   │   ├── bookingReminderJob.ts
│   │   ├── cleanupJob.ts
│   │   └── payoutJob.ts
│   │
│   ├── types/                  # TypeScript types/interfaces
│   │   ├── express.d.ts        # Extended Express types
│   │   ├── user.ts
│   │   ├── booking.ts
│   │   ├── provider.ts
│   │   └── api.ts
│   │
│   ├── app.ts                  # Express app setup
│   └── server.ts               # Entry point
│
├── prisma/                     # ORM alternative (optional)
│   └── schema.prisma
│
├── migrations/                 # SQL migrations (if not using Prisma)
│   ├── 001_initial_schema.sql
│   └── ...
│
├── tests/                      # Test files
│   ├── unit/
│   ├── integration/
│   └── fixtures/
│
├── .env.example
├── .env
├── package.json
├── tsconfig.json
├── nodemon.json
└── README.md
```

---

## 5. Frontend Folder Structure

```
frontend/
├── public/
│   ├── index.html
│   ├── favicon.ico
│   ├── manifest.json
│   └── assets/
│       └── images/
│
├── src/
│   ├── assets/                 # Static assets imported in components
│   │   ├── images/
│   │   ├── icons/
│   │   └── styles/
│   │       ├── variables.css   # CSS custom properties
│   │       ├── globals.css     # Global styles, resets
│   │       ├── components.css  # Reusable component styles
│   │       └── utilities.css   # Utility classes
│   │
│   ├── components/             # Reusable UI components
│   │   ├── common/             # Generic reusable
│   │   │   ├── Button/
│   │   │   ├── Input/
│   │   │   ├── Select/
│   │   │   ├── Modal/
│   │   │   ├── Card/
│   │   │   ├── Badge/
│   │   │   ├── Avatar/
│   │   │   ├── Spinner/
│   │   │   ├── Toast/
│   │   │   ├── Dropdown/
│   │   │   ├── Tabs/
│   │   │   ├── Pagination/
│   │   │   ├── RatingStars/
│   │   │   └── index.ts
│   │   │
│   │   ├── layout/             # Layout components
│   │   │   ├── Header/
│   │   │   ├── Footer/
│   │   │   ├── Sidebar/
│   │   │   ├── Layout/
│   │   │   └── ProtectedRoute/
│   │   │
│   │   ├── forms/              # Form-specific components
│   │   │   ├── LoginForm/
│   │   │   ├── RegisterForm/
│   │   │   ├── BookingForm/
│   │   │   ├── ReviewForm/
│   │   │   ├── ProviderProfileForm/
│   │   │   └── AddressForm/
│   │   │
│   │   ├── booking/            # Booking-specific
│   │   │   ├── BookingCard/
│   │   │   ├── BookingStatus/
│   │   │   ├── BookingTimeline/
│   │   │   └── ProviderActionButtons/
│   │   │
│   │   ├── provider/           # Provider-specific
│   │   │   ├── ProviderCard/
│   │   │   ├── ProviderProfile/
│   │   │   ├── ServiceList/
│   │   │   └── AvailabilityCalendar/
│   │   │
│   │   ├── dashboard/          # Dashboard widgets
│   │   │   ├── StatsCard/
│   │   │   ├── RecentBookings/
│   │   │   ├── EarningsChart/
│   │   │   └── QuickActions/
│   │   │
│   │   └── admin/              # Admin-specific
│   │       ├── UserTable/
│   │       ├── ProviderApproval/
│   │       ├── BookingManagement/
│   │       └── AnalyticsCharts/
│   │
│   ├── pages/                  # Page components (route-level)
│   │   ├── auth/
│   │   │   ├── Login/
│   │   │   ├── Register/
│   │   │   ├── ForgotPassword/
│   │   │   └── ResetPassword/
│   │   │
│   │   ├── customer/
│   │   │   ├── Home/
│   │   │   ├── ServiceDiscovery/
│   │   │   ├── ProviderProfile/
│   │   │   ├── BookingDetail/
│   │   │   ├── MyBookings/
│   │   │   ├── Profile/
│   │   │   ├── AddressBook/
│   │   │   ├── Chat/
│   │   │   └── Reviews/
│   │   │
│   │   ├── provider/
│   │   │   ├── Dashboard/
│   │   │   ├── Bookings/
│   │   │   ├── BookingDetail/
│   │   │   ├── Profile/
│   │   │   ├── Services/
│   │   │   ├── Availability/
│   │   │   ├── Earnings/
│   │   │   ├── Reviews/
│   │   │   └── Chat/
│   │   │
│   │   ├── admin/
│   │   │   ├── Dashboard/
│   │   │   ├── Users/
│   │   │   ├── Providers/
│   │   │   ├── Bookings/
│   │   │   ├── Categories/
│   │   │   ├── Payments/
│   │   │   ├── Reviews/
│   │   │   └── Analytics/
│   │   │
│   │   └── common/
│   │       ├── NotFound/
│   │       ├── ServerError/
│   │       └── Maintenance/
│   │
│   ├── hooks/                  # Custom React hooks
│   │   ├── auth/
│   │   │   ├── useAuth.ts
│   │   │   ├── useLogin.ts
│   │   │   └── useRegister.ts
│   │   │
│   │   ├── booking/
│   │   │   ├── useBookings.ts
│   │   │   ├── useBooking.ts
│   │   │   ├── useCreateBooking.ts
│   │   │   └── useBookingActions.ts
│   │   │
│   │   ├── provider/
│   │   │   ├── useProviderProfile.ts
│   │   │   ├── useProviderBookings.ts
│   │   │   └── useProviderServices.ts
│   │   │
│   │   ├── search/
│   │   │   └── useServiceSearch.ts
│   │   │
│   │   ├── chat/
│   │   │   └── useChat.ts
│   │   │
│   │   ├── notification/
│   │   │   └── useNotifications.ts
│   │   │
│   │   └── common/
│   │       ├── useApi.ts
│   │       ├── useLocalStorage.ts
│   │       ├── useDebounce.ts
│   │       └── useMediaQuery.ts
│   │
│   ├── context/                # React Context providers
│   │   ├── AuthContext.tsx
│   │   ├── NotificationContext.tsx
│   │   ├── ThemeContext.tsx
│   │   └── SocketContext.tsx   # If using WebSockets
│   │
│   ├── services/               # API service layer
│   │   ├── api.ts              # Axios instance + interceptors
│   │   ├── authApi.ts
│   │   ├── userApi.ts
│   │   ├── providerApi.ts
│   │   ├── bookingApi.ts
│   │   ├── categoryApi.ts
│   │   ├── paymentApi.ts
│   │   ├── reviewApi.ts
│   │   ├── chatApi.ts
│   │   └── notificationApi.ts
│   │
│   ├── store/                  # State management (Zustand/Redux)
│   │   ├── authStore.ts
│   │   ├── bookingStore.ts
│   │   ├── providerStore.ts
│   │   ├── uiStore.ts          # Modals, sidebars, toasts
│   │   └── index.ts
│   │
│   ├── utils/                  # Frontend utilities
│   │   ├── formatters.ts       # Date, currency, phone formatting
│   │   ├── validators.ts       # Form validation helpers
│   │   ├── geolocation.ts      # Browser geolocation helpers
│   │   ├── constants.ts        # App constants
│   │   ├── helpers.ts          # General helpers
│   │   └── cn.ts               # classnames utility (clsx/tailwind-merge)
│   │
│   ├── types/                  # TypeScript types
│   │   ├── user.ts
│   │   ├── booking.ts
│   │   ├── provider.ts
│   │   ├── category.ts
│   │   ├── review.ts
│   │   ├── chat.ts
│   │   └── api.ts
│   │
│   ├── routes/                 # Routing configuration
│   │   ├── AppRoutes.tsx
│   │   ├── routeGuards.tsx
│   │   └── routePaths.ts
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts
│
├── .env.example
├── .env
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js          # If using Tailwind
├── postcss.config.js
├── index.html
└── README.md
```

---

## 6. API Design Principles

### RESTful Endpoints Structure

```
/api/v1
├── /auth
│   ├── POST   /register              # Register (customer/provider)
│   ├── POST   /login                 # Login
│   ├── POST   /logout                # Logout
│   ├── POST   /refresh               # Refresh access token
│   ├── POST   /forgot-password       # Request password reset
│   ├── POST   /reset-password        # Reset password
│   └── GET    /me                    # Get current user profile
│
├── /users
│   ├── GET    /                      # List users (admin)
│   ├── GET    /:id                   # Get user profile
│   ├── PUT    /:id                   # Update profile
│   ├── DELETE /:id                   # Deactivate account
│   ├── GET    /:id/addresses         # List addresses
│   ├── POST   /:id/addresses         # Add address
│   ├── PUT    /:id/addresses/:addrId # Update address
│   └── DELETE /:id/addresses/:addrId # Delete address
│
├── /providers
│   ├── GET    /                      # Search providers (with filters)
│   ├── GET    /nearby                # Nearby providers (geo)
│   ├── GET    /:id                   # Get provider profile
│   ├── PUT    /:id                   # Update provider profile (provider)
│   ├── GET    /:id/services          # List provider services
│   ├── POST   /:id/services          # Add service (provider)
│   ├── PUT    /:id/services/:svcId   # Update service (provider)
│   ├── DELETE /:id/services/:svcId   # Remove service (provider)
│   ├── GET    /:id/availability      # Get availability schedule
│   ├── POST   /:id/availability      # Set availability (provider)
│   ├── GET    /:id/bookings          # Provider bookings
│   ├── GET    /:id/earnings          # Earnings summary
│   ├── GET    /:id/reviews           # Provider reviews
│   └── POST   /:id/time-off          # Block time off (provider)
│
├── /categories
│   ├── GET    /                      # List all categories
│   ├── GET    /:id                   # Get category details
│   ├── POST   /                      # Create category (admin)
│   ├── PUT    /:id                   # Update category (admin)
│   └── DELETE /:id                   # Delete category (admin)
│
├── /bookings
│   ├── GET    /                      # List bookings (filtered by role)
│   ├── POST   /                      # Create booking (customer)
│   ├── GET    /:id                   # Get booking details
│   ├── PUT    /:id                   # Update booking (limited fields)
│   ├── POST   /:id/accept            # Accept booking (provider)
│   ├── POST   /:id/reject            # Reject booking (provider)
│   ├── POST   /:id/start             # Start service (provider)
│   ├── POST   /:id/complete          # Complete service (provider)
│   ├── POST   /:id/cancel            # Cancel booking (customer/provider)
│   ├── POST   /:id/dispute           # Raise dispute (customer)
│   ├── GET    /:id/timeline          # Booking status timeline
│   └── GET    /:id/chat              # Booking chat messages
│
├── /payments
│   ├── POST   /create-order          # Create payment order
│   ├── POST   /verify                # Verify payment (webhook/callback)
│   ├── GET    /:id                   # Get payment details
│   ├── POST   /:id/refund            # Initiate refund (admin)
│   └── GET    /booking/:bookingId    # Get payment for booking
│
├── /reviews
│   ├── GET    /provider/:providerId  # List provider reviews
│   ├── POST   /                      # Submit review (customer)
│   ├── PUT    /:id                   # Update review (customer)
│   ├── DELETE /:id                   # Delete review (customer/admin)
│   └── POST   /:id/response          # Provider response to review
│
├── /chat
│   ├── GET    /conversations         # List conversations
│   ├── GET    /conversations/:id     # Get conversation with messages
│   ├── POST   /conversations/:id/messages # Send message
│   ├── PUT    /messages/:id/read     # Mark as read
│   └── GET    /unread-count          # Get unread count
│
├── /notifications
│   ├── GET    /                      # List notifications
│   ├── PUT    /:id/read              # Mark as read
│   ├── PUT    /read-all              # Mark all as read
│   └── DELETE /:id                   # Delete notification
│
└── /admin
    ├── GET    /dashboard/stats       # Admin dashboard stats
    ├── GET    /users                 # Manage users
    ├── PUT    /users/:id/role        # Change user role
    ├── PUT    /users/:id/status      # Activate/deactivate user
    ├── GET    /providers             # Manage providers
    ├── PUT    /providers/:id/approve # Approve/reject provider
    ├── GET    /bookings              # All bookings
    ├── PUT    /bookings/:id/status   # Override booking status
    ├── GET    /categories            # Manage categories
    ├── POST   /categories            # Create category
    ├── GET    /payments              # All payments
    ├── GET    /analytics             # Platform analytics
    └── GET    /audit-logs            # Admin audit logs
```

---

## 7. Authentication & Authorization

### JWT Token Structure

```typescript
// Access Token (15 min expiry)
interface AccessTokenPayload {
    sub: string;           // user ID
    email: string;
    role: 'customer' | 'provider' | 'admin';
    providerId?: string;   // Only for providers
    iat: number;
    exp: number;
}

// Refresh Token (7 days expiry, stored in DB)
interface RefreshTokenPayload {
    sub: string;           // user ID
    tokenId: string;       // Unique token identifier for revocation
    iat: number;
    exp: number;
}
```

### Role-Based Access Control

| Resource | Customer | Provider | Admin |
|----------|----------|----------|-------|
| Bookings (own) | CRUD | R (assigned) | CRUD |
| Bookings (all) | - | - | CRUD |
| Provider Profile (own) | - | CRUD | CRUD |
| Provider Approval | - | - | CRUD |
| Categories | R | R | CRUD |
| Payments (own) | R | R (payouts) | CRUD |
| Reviews (own) | CRUD | R (respond) | CRUD |
| Chat (own bookings) | CRUD | CRUD | R |
| Admin Dashboard | - | - | R |
| Audit Logs | - | - | R |

---

## 8. Key Technical Decisions Summary

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **PostgreSQL ORM** | `pg` + manual queries / `Prisma` | Type safety, migration management |
| **MongoDB ODM** | `Mongoose` | Schema validation, middleware, population |
| **Auth** | JWT (access + refresh) | Stateless, scalable, industry standard |
| **Password Hashing** | `bcryptjs` (12 rounds) | Battle-tested, configurable cost |
| **Validation** | `Zod` (schema + runtime) | TypeScript-first, composable |
| **Error Handling** | Custom error classes + middleware | Consistent responses, proper HTTP codes |
| **File Upload** | `multer` + cloud storage (S3/Cloudinary) | Scalable, CDN-ready |
| **Geolocation** | PostGIS (PG) + manual calc (Mongo) | Accurate nearby search |
| **Real-time** | Socket.io (optional Phase 3) | Chat, live booking updates |
| **Caching** | Redis (sessions, rate limit, nearby) | Performance at scale |
| **Background Jobs** | `bull` + Redis / `node-cron` | Reliable job processing |
| **API Docs** | Swagger/OpenAPI (`swagger-jsdoc`) | Auto-generated, always current |
| **Testing** | `vitest` + `supertest` | Fast, TypeScript-native |

---

## 9. Environment Variables

```bash
# .env.example

# Server
NODE_ENV=development
PORT=5000
API_PREFIX=/api/v1
FRONTEND_URL=http://localhost:3000

# PostgreSQL
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=urban_fix
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_SSL=false
POSTGRES_POOL_MIN=2
POSTGRES_POOL_MAX=10

# MongoDB
MONGODB_URI=mongodb://localhost:27017/urban_fix
MONGODB_MAX_POOL_SIZE=10

# Redis (optional but recommended)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0

# JWT
JWT_ACCESS_SECRET=your_super_secret_access_key_min_32_chars
JWT_REFRESH_SECRET=your_super_secret_refresh_key_min_32_chars
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# Bcrypt
BCRYPT_ROUNDS=12

# File Upload
UPLOAD_MAX_SIZE=5242880
UPLOAD_ALLOWED_TYPES=image/jpeg,image/png,image/webp,application/pdf
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Payment Gateway (Razorpay example)
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

# Email (Nodemailer)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
EMAIL_FROM=noreply@urbanfix.com

# Maps/Geolocation
GOOGLE_MAPS_API_KEY=
# OR use OpenStreetMap/Nominatim (free)

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info
LOG_FILE_PATH=./logs/app.log
```

---

## 10. Next Steps (Phase 2 Preview)

Phase 2 will cover:
1. **Backend Setup** - Initialize Node.js/Express project with TypeScript
2. **Database Connections** - PostgreSQL (pg pool) + MongoDB (Mongoose) setup
3. **Configuration Module** - Zod-validated env config
4. **Auth Middleware** - JWT verification, role guards, refresh token rotation
5. **Core REST APIs** - Auth, Users, Categories, Providers (CRUD)
6. **Error Handling** - Centralized error middleware with custom error classes
7. **Validation Middleware** - Zod schemas for all endpoints
8. **API Documentation** - Swagger setup

---

*Document Version: 1.0*  
*Created: 2026-11-29*  
*Project: Urban Fix - Capstone*
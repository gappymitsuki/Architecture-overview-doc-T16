# Gappy Architecture Overview

## 1. Introduction & Context

**Gappy** is an AI-powered "gap-time things-to-do" platform designed specifically for inbound travelers in Japan. The platform addresses a common pain point in travel: what to do during unexpected free time—those 15 to 120 minute gaps between planned activities, during transit delays, or while waiting for check-in/check-out.

Gappy operates on two interconnected sides:

- **ToC (Traveler-facing)**: An intelligent, location-aware web application that helps travelers discover and book activities that fit their available time, location, preferences, and travel style. Travelers access Gappy through QR codes placed in hotels, tourist information centers, and partner locations, or via direct web access.

- **B2B (Business-to-Business)**: A suite of tools enabling hotels, DMOs (Destination Management Organizations), tourist information centers, and other partners to:
  - Generate and manage QR code entry points
  - Access analytics on traveler behavior and gap-time patterns
  - Provide better service through staff-assisted recommendation tools
  - Monetize gap-time moments through affiliate partnerships and data insights

Gap-time is particularly valuable from both a **data perspective** (understanding micro-moment travel behavior) and a **monetization perspective** (high-intent, time-constrained decision-making). The platform is being built iteratively with components T03–T15 establishing core functionality, all aimed at reaching product-market fit (PMF) through rapid experimentation and learning.

## 2. High-Level Architecture

### 2.1 System Overview

Gappy is built as a **TypeScript monorepo** using Next.js, with clear separation between traveler-facing and business-facing applications. The architecture emphasizes:

- **Shared domain logic** and UI components for consistency and development speed
- **Event-driven analytics** to capture granular behavior data
- **Partner-contextual experiences** that adapt based on entry point and user preferences
- **Iteration-friendly structure** that supports rapid feature development toward PMF

The system consists of:

- **Two main web applications** (`apps/web` for travelers, `apps/admin` for partners/internal)
- **Shared packages** for domain logic, database access, UI components, and i18n
- **PostgreSQL database** with Prisma ORM for data persistence
- **Event logging infrastructure** feeding analytics views and dashboards
- **QR code/short URL system** for physical-to-digital entry points

### 2.2 System Context Diagram

```mermaid
graph TB
    subgraph External_Actors
        T[Traveler in Japan]
        P[Hotel/DMO Partner]
        I[Info Center Staff]
        A[Activity Provider/OTA]
    end

    subgraph Gappy_Platform
        subgraph Frontend_Apps
            WEB[apps/web<br/>Traveler Experience<br/>Quiz, Explore, Landing]
            ADMIN[apps/admin<br/>Partner Tools<br/>Insight, QR Tool, DX Screen]
        end

        subgraph Backend_Services
            API[API Routes<br/>/api/gaptime/recommend<br/>/api/activities/from-url<br/>/api/logs/event<br/>Quiz & Explore APIs]
        end

        subgraph Shared_Packages
            CORE[packages/core<br/>Domain Logic<br/>Quiz, Recommendation]
            DB[packages/db<br/>Prisma + PostgreSQL]
            UI[packages/ui<br/>Shared Components]
            I18N[packages/i18n<br/>Localization]
        end

        subgraph Data_Layer
            PG[(PostgreSQL<br/>User, Partner, Activity<br/>QrEntry, EventLog<br/>TravelProfile, Session)]
            VIEWS[Analytics Views<br/>Funnel, Performance<br/>Session Summary]
        end
    end

    subgraph External_Services
        OBJ[Object Storage<br/>Images, Media]
        EXT[External APIs<br/>Maps, Content]
    end

    T -->|Scan QR / Open Link| WEB
    T -->|View Activities| WEB
    T -->|Click Booking Link| A

    P -->|Manage QRs| ADMIN
    P -->|View Analytics| ADMIN
    I -->|Use DX Screen| ADMIN

    WEB --> API
    ADMIN --> API

    API --> CORE
    API --> DB
    CORE --> DB

    DB --> PG
    PG --> VIEWS
    VIEWS --> ADMIN

    WEB -.-> UI
    ADMIN -.-> UI
    WEB -.-> I18N
    ADMIN -.-> I18N

    API -.-> EXT
    WEB -.-> OBJ
    ADMIN -.-> OBJ
```

### 2.3 Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Next.js 14+ (App Router), React, TypeScript | Server and client components, routing, SSR/SSG |
| **Backend** | Next.js API Routes, Server Actions | API endpoints, server-side logic |
| **Database** | PostgreSQL + Prisma | Data persistence, type-safe queries |
| **Styling** | Tailwind CSS (assumed) | UI styling, responsive design |
| **i18n** | Custom i18n package | Multi-locale support (en, ja, zh, ko) |
| **Analytics** | PostgreSQL views + custom dashboard | Partner funnel, activity performance |
| **Deployment** | Node.js runtime (Vercel/similar) | Serverless/edge-friendly |
| **Object Storage** | S3-compatible storage | Images, media assets |

## 3. Core Domains & Data Model

### 3.1 Domain Entities Overview

| Entity | Purpose | Key Fields (Conceptual) | Who Uses It? |
|--------|---------|------------------------|--------------|
| **User/Traveler** | Anonymous or identified travelers using Gappy | `id`, `sessionId`, `locale`, `lastSeenAt` | ToC flows, analytics |
| **Partner** | Hotels, DMOs, info centers partnering with Gappy | `id`, `name`, `type`, `contactInfo`, `status` | B2B dashboard, QR tool, analytics filtering |
| **Activity/ThingToDo** | Discoverable activities/places in gap-time catalog | `id`, `name`, `location`, `duration`, `category`, `bookingUrl`, `imageUrl` | Recommendation engine, explore UI |
| **QrEntry** | QR codes and short URLs for entry points | `id`, `code`, `partnerId`, `location`, `metadata`, `createdAt` | QR scan tracking, partner attribution |
| **GapTimeSession** | A traveler's gap-time browsing session (「スキマ時間の1セッション」) | `id`, `qrEntryId`, `startTime`, `endTime`, `location`, `timeBudget`, `travelProfileId` | Session analytics, recommendation context |
| **TravelProfile** | Quiz result capturing traveler's style and preferences | `id`, `styleCode`, `preferences` (JSON), `scores`, `quizVersion` | Personalized recommendations, user segmentation |
| **EventLog** | Granular behavior tracking events | `id`, `eventType`, `timestamp`, `sessionId`, `userId`, `activityId`, `metadata` (JSON) | Analytics, funnel analysis, ML features |
| **AnalyticsView** | Materialized/computed views for dashboards | Various aggregated metrics | Gappy Insight dashboard, reporting |

### 3.2 Entity Relationships

```mermaid
erDiagram
    Partner ||--o{ QrEntry : creates
    Partner ||--o{ Activity : "lists/sponsors"
    QrEntry ||--o{ GapTimeSession : "initiates"
    GapTimeSession ||--o| TravelProfile : "uses"
    GapTimeSession ||--o{ EventLog : "generates"
    User ||--o{ GapTimeSession : "has"
    User ||--o| TravelProfile : "has"
    Activity ||--o{ EventLog : "subject of"
    EventLog }o--|| GapTimeSession : "belongs to"

    Partner {
        string id PK
        string name
        string type
        json contactInfo
        string status
    }

    QrEntry {
        string id PK
        string code
        string partnerId FK
        json location
        json metadata
    }

    GapTimeSession {
        string id PK
        string qrEntryId FK
        datetime startTime
        datetime endTime
        json location
        int timeBudget
        string travelProfileId FK
    }

    TravelProfile {
        string id PK
        string styleCode
        json preferences
        json scores
        string quizVersion
    }

    Activity {
        string id PK
        string name
        json location
        int durationMinutes
        string category
        string bookingUrl
        string imageUrl
    }

    EventLog {
        string id PK
        string eventType
        datetime timestamp
        string sessionId FK
        string userId FK
        string activityId FK
        json metadata
    }
```

### 3.3 Key Event Types in EventLog

The `EventLog` table captures fine-grained user behavior with the following core event types:

- **`QR_SCAN`**: QR code scanned at partner location
- **`SESSION_START`**: New gap-time session initiated
- **`QUIZ_START`** / **`QUIZ_COMPLETE`**: Travel style quiz engagement
- **`ACTIVITY_VIEW`**: Activity card viewed in explore UI
- **`ACTIVITY_DETAIL_VIEW`**: Detailed activity page opened
- **`BOOKING_CLICK`**: External booking link clicked (high-intent signal)
- **`MAP_INTERACTION`**: Map zoom/pan/marker click
- **`FILTER_CHANGE`**: User adjusted category/duration filters
- **`SESSION_END`**: Session concluded (explicit or timeout)

Each event includes:
- Timestamp (for time-series analysis)
- Session/User ID (for funnel tracking)
- Activity ID (for performance metrics)
- Metadata JSON (flexible additional context)

## 4. Application Architecture

### 4.1 Monorepo Structure

```
gappy-monorepo/
├── apps/
│   ├── web/                    # Traveler-facing Next.js app
│   │   ├── app/
│   │   │   ├── [locale]/       # i18n-enabled routes (T13)
│   │   │   │   ├── page.tsx    # Landing page
│   │   │   │   ├── gaptime/    # Main gap-time experience
│   │   │   │   ├── quiz/       # Travel Style Quiz (T11)
│   │   │   │   ├── explore/    # Activity explore UI (T12)
│   │   │   │   └── activity/[id]/  # Activity detail pages
│   │   │   ├── q/[code]/       # QR short URL handler
│   │   │   └── api/            # API routes for traveler flows
│   │   └── components/         # Web-specific components
│   │
│   └── admin/                  # Partner/internal Next.js app
│       ├── app/
│       │   ├── dashboard/      # Main admin dashboard
│       │   ├── partners/       # Gappy for Partners
│       │   │   ├── qr-tool/    # QR generation & management (T09)
│       │   │   └── insight/    # Gappy Insight analytics (T14)
│       │   ├── tools/
│       │   │   ├── email-helper/   # Email Helper tool (T10)
│       │   │   └── dx-screen/      # Info Center DX screen (T15)
│       │   └── api/            # API routes for admin flows
│       └── components/         # Admin-specific components
│
├── packages/
│   ├── core/                   # Shared domain logic
│   │   ├── quiz/               # Quiz scoring & style detection
│   │   ├── recommendation/     # Recommendation input/output types & helpers
│   │   ├── scoring/            # Activity scoring algorithms
│   │   ├── types/              # Shared TypeScript types
│   │   └── utils/              # Helper functions
│   │
│   ├── db/                     # Database package
│   │   ├── prisma/
│   │   │   ├── schema.prisma   # Full data model
│   │   │   └── migrations/     # Migration history
│   │   └── index.ts            # Exported Prisma client
│   │
│   ├── ui/                     # Shared UI components
│   │   ├── components/
│   │   │   ├── ActivityCard.tsx
│   │   │   ├── MapView.tsx
│   │   │   ├── Charts/         # Chart components for Insight
│   │   │   └── ...
│   │   └── styles/             # Shared styles/theme
│   │
│   └── i18n/                   # Internationalization (T13)
│       ├── locales/
│       │   ├── en.json
│       │   ├── ja.json
│       │   ├── zh.json
│       │   └── ko.json
│       ├── hooks/              # useI18n() hook
│       └── utils/              # Locale detection, formatting
│
├── ARCHITECTURE.md             # This document
├── package.json                # Root workspace config
└── turbo.json                  # Turborepo config (if used)
```

**Key Design Decisions:**

- **`apps/web`** and **`apps/admin`** are fully separate applications, allowing independent deployment and scaling
- **`packages/core`** contains pure domain logic with no React dependencies, making it testable and reusable
- **`packages/db`** centralizes all data access, ensuring consistent schema across apps
- **`packages/ui`** enables consistent design language while avoiding duplication
- **`packages/i18n`** implements T13's multi-locale support with shared dictionaries

### 4.2 Traveler Flow: QR → Explore → Booking

This is the core user journey that Gappy optimizes for.

#### 4.2.1 Flow Description

1. **Entry Point**: Traveler scans QR code at hotel lobby, tourist info center, or partner location
2. **QR Resolution**: Short URL (`gappy.app/q/abc123`) resolves to landing experience
3. **Session Creation**: System creates `GapTimeSession` and logs `QR_SCAN` event
4. **Context Detection**: System infers or prompts for:
   - Current location (from QR metadata or browser geolocation)
   - Available time budget (quick prompts: 15min / 30min / 60min / 2hr)
   - Travel preferences (from quiz if completed, or defaults)
5. **Recommendation Request**: Frontend calls `/api/gaptime/recommend` with context
6. **Activity Selection**: Backend scores and ranks activities based on:
   - Proximity to location
   - Fit with time budget
   - Match with travel style/preferences
   - Partner priority/context
   - Activity popularity and ratings
7. **Exploration**: Traveler browses activity cards (list/map view), filters by category
8. **Detail View**: Traveler clicks interesting activity → detail page with booking options
9. **Booking Click**: Traveler clicks affiliate/booking link → `BOOKING_CLICK` event logged → redirect to provider

#### 4.2.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor T as Traveler
    participant QR as QR Code/Short URL
    participant Web as apps/web
    participant API as /api/gaptime/recommend
    participant Core as packages/core
    participant DB as PostgreSQL
    participant Ext as External Booking Site

    T->>QR: Scans QR code at hotel
    QR->>Web: GET /q/abc123
    Web->>DB: Lookup QrEntry by code
    DB-->>Web: QrEntry (partnerId, location, metadata)
    Web->>DB: Create GapTimeSession
    Web->>DB: Log EventLog (QR_SCAN)
    Web->>Web: Redirect to /gaptime?session=xyz

    Web->>T: Show time budget prompt
    T->>Web: Select "60 minutes"
    Web->>DB: Update GapTimeSession (timeBudget=60)

    Note over Web,API: Optional: Travel Style Quiz
    T->>Web: Complete quiz (or skip)
    Web->>Core: Score quiz answers
    Core-->>Web: TravelProfile (styleCode, preferences)
    Web->>DB: Save/update TravelProfile
    Web->>DB: Log EventLog (QUIZ_COMPLETE)

    Web->>API: POST /api/gaptime/recommend<br/>{location, timeBudget=60, travelProfileId, partnerId}
    API->>DB: Query Activities near location
    DB-->>API: List of candidate activities
    API->>Core: Score activities<br/>(location, time, preferences, partner)
    Core-->>API: Ranked activity list with scores
    API-->>Web: Top 20 recommended activities

    Web->>T: Display activity cards (map + list)
    Web->>DB: Log EventLog (SESSION_START)

    loop Exploration
        T->>Web: View activity card
        Web->>DB: Log EventLog (ACTIVITY_VIEW)
        T->>Web: Click for details
        Web->>DB: Log EventLog (ACTIVITY_DETAIL_VIEW)
        Web->>T: Show full activity details
    end

    T->>Web: Click "Book Now"
    Web->>DB: Log EventLog (BOOKING_CLICK)
    Web->>Ext: Redirect to booking URL
    Ext->>T: Booking page
```

### 4.3 B2B Flows Overview

#### 4.3.1 QR Tool (T09)

**Purpose**: Enable partners to create and manage QR codes for their physical locations.

**Flow**:
1. Partner logs into `apps/admin`
2. Navigates to `/partners/qr-tool`
3. Creates new QR entry by specifying:
   - Location name/address
   - Physical placement (e.g., "Front desk", "Elevator lobby")
   - Target landing page variant (if any)
   - Optional metadata (language hint, initial filters)
4. System generates:
   - Short code (e.g., `abc123`)
   - Short URL (`gappy.app/q/abc123`)
   - QR code image (SVG/PNG)
   - Printable PDF with instructions
5. Partner downloads and prints QR materials
6. System tracks QR performance in Gappy Insight

**Technical**: Uses `packages/core` QR generation utilities, stores `QrEntry` records with partner association.

#### 4.3.2 Gappy Insight (T14)

**Purpose**: Analytics dashboard showing partner and platform-level metrics.

**Key Views**:
- **Funnel Overview**: QR Scans → Sessions → Activity Views → Booking Clicks
- **Time Series**: Daily/weekly trends for key metrics
- **Activity Performance**: Top activities by views, clicks, conversion
- **Partner Comparison**: Multi-partner benchmarking (for internal use)
- **Session Analytics**: Average time budget, quiz completion rate, preferences distribution

**Data Sources**:
- `vw_partner_funnel_daily` – aggregated funnel by partner/day
- `vw_gaptime_session_summary` – session-level rollups
- `vw_activity_performance` – activity-level metrics
- Direct queries on `EventLog` for detailed drill-down

**Technical**: Next.js pages in `apps/admin/app/partners/insight/`, uses `packages/ui` chart components (recharts or similar), queries via `packages/db` Prisma client.

#### 4.3.3 Info Center DX Screen (T15)

**Purpose**: Staff-facing tool at tourist information centers for assisted recommendations.

**Flow**:
1. Traveler approaches info center desk with a question
2. Staff member uses DX screen (`apps/admin/app/tools/dx-screen/`)
3. Staff inputs traveler context:
   - Current location (pre-filled to info center location)
   - Destination or area of interest
   - Available time
   - Interests/preferences (via quick buttons)
4. System calls same `/api/gaptime/recommend` API with staff-input context
5. DX screen shows curated activity list optimized for staff presentation
6. Staff discusses options with traveler
7. Staff generates handoff:
   - **Option A**: Show QR code on screen for traveler to scan
   - **Option B**: Send SMS/email with link (future)
8. Handoff creates new `GapTimeSession` linked to info center partner
9. Traveler continues browsing on their phone via handed-off link

**Technical**: React UI with large touch-friendly controls, generates dynamic QR codes for handoff, logs staff-assisted sessions differently for analytics.

#### 4.3.4 Email Helper (T10)

**Purpose**: Internal tool for drafting partner communications efficiently.

**Flow**:
1. Internal team member needs to email a partner (onboarding, reporting, support)
2. Opens Email Helper in `apps/admin/app/tools/email-helper/`
3. Selects email template type:
   - Partner onboarding
   - Monthly report
   - QR code delivery
   - Custom
4. Fills in dynamic fields (partner name, metrics, dates)
5. Tool generates formatted email with:
   - Proper Japanese business language (keigo) or English as selected
   - Relevant metrics pulled from database
   - Attached resources (QR codes, reports)
6. Copy to clipboard or send via integrated email service

**Technical**: Template engine with i18n support, can query partner data and recent metrics via `packages/db`.

### 4.4 Backend API Architecture

Key API endpoints and their responsibilities:

| Endpoint | Method | Purpose | Input | Output |
|----------|--------|---------|-------|--------|
| `/api/gaptime/recommend` | POST | Core recommendation engine | Location, timeBudget, travelProfileId, partnerId, filters | Ranked list of activities with scores |
| `/api/activities/from-url` | POST | Content creation from URL scraping | URL, partnerId | Created Activity object |
| `/api/logs/event` | POST | Behavior event logging | eventType, sessionId, activityId, metadata | Success confirmation |
| `/api/quiz/submit` | POST | Travel Style Quiz submission (T11) | Quiz answers array | TravelProfile with styleCode & preferences |
| `/api/explore/activities` | GET | Activity listing for explore UI (T12) | Location, filters, pagination | Paginated activity list |
| `/api/partners/qr/create` | POST | QR entry creation (T09) | Partner details, location, metadata | QrEntry with generated code |
| `/api/analytics/funnel` | GET | Funnel data for Insight (T14) | partnerId, dateRange | Aggregated funnel metrics |

**Design Principles**:
- APIs are **context-aware**: accept partnerId, sessionId for proper attribution
- APIs are **locale-aware**: return localized content based on user's language
- APIs are **fast**: simple queries first, can add caching layer as needed
- APIs are **logged**: all recommendations and user actions flow to EventLog
- APIs use **shared types** from `packages/core` for consistency

## 5. Data & Analytics Architecture

### 5.1 Event Logging Strategy

#### 5.1.1 Event Collection

Every significant user interaction is captured as an `EventLog` record:

```json
{
  "id": "evt_abc123",
  "eventType": "BOOKING_CLICK",
  "timestamp": "2025-11-14T10:23:45.123Z",
  "sessionId": "sess_xyz789",
  "userId": "user_123",
  "activityId": "act_456",
  "partnerId": "partner_hotel_tokyo",
  "metadata": {
    "qrEntryId": "qr_lobby_001",
    "activityName": "Meiji Shrine Garden Walk",
    "bookingUrl": "https://example.com/book/...",
    "timeBudget": 60,
    "travelStyle": "culture_explorer",
    "position": 3,
    "viewDuration": 12.5
  }
}
```

#### 5.1.2 Event Emission Points

Events are emitted from:
- **Client-side** (web/admin apps):
  - UI interactions (clicks, views) via `/api/logs/event`
  - Batched when possible to reduce requests
- **Server-side** (API routes):
  - System events (session creation, recommendations generated)
  - Direct DB inserts for reliability

#### 5.1.3 Event Processing

- **Real-time**: Immediately written to `EventLog` table
- **Batch aggregation**: Scheduled jobs (or views) compute daily rollups
- **Retention**: Raw events kept for 90 days (configurable), aggregates retained indefinitely

### 5.2 Analytics Views & Data Warehouse Layer

To optimize dashboard performance and simplify queries, we maintain **PostgreSQL views** (or materialized views for larger datasets):

#### 5.2.1 Core Analytics Views

**`vw_partner_funnel_daily`** (T06)
```sql
-- Aggregates key funnel metrics by partner and day
SELECT
  partner_id,
  date,
  COUNT(DISTINCT qr_entry_id) as qr_scans,
  COUNT(DISTINCT session_id) as sessions,
  COUNT(DISTINCT CASE WHEN event_type = 'ACTIVITY_VIEW' THEN session_id END) as sessions_with_views,
  COUNT(DISTINCT CASE WHEN event_type = 'BOOKING_CLICK' THEN session_id END) as sessions_with_bookings,
  SUM(CASE WHEN event_type = 'ACTIVITY_VIEW' THEN 1 ELSE 0 END) as total_activity_views,
  SUM(CASE WHEN event_type = 'BOOKING_CLICK' THEN 1 ELSE 0 END) as total_booking_clicks
FROM event_logs
GROUP BY partner_id, date
```

**`vw_gaptime_session_summary`** (T05/T06)
```sql
-- Session-level metrics for analysis
SELECT
  session_id,
  partner_id,
  qr_entry_id,
  MIN(timestamp) as session_start,
  MAX(timestamp) as session_end,
  EXTRACT(EPOCH FROM (MAX(timestamp) - MIN(timestamp))) as duration_seconds,
  COUNT(DISTINCT CASE WHEN event_type = 'ACTIVITY_VIEW' THEN activity_id END) as activities_viewed,
  BOOL_OR(event_type = 'BOOKING_CLICK') as had_booking_click,
  (metadata->>'timeBudget')::int as time_budget,
  metadata->>'travelStyle' as travel_style
FROM event_logs
GROUP BY session_id, partner_id, qr_entry_id, metadata
```

**`vw_activity_performance`** (T06)
```sql
-- Activity-level performance metrics
SELECT
  activity_id,
  COUNT(DISTINCT session_id) as total_sessions_viewed,
  COUNT(DISTINCT CASE WHEN event_type = 'ACTIVITY_VIEW' THEN session_id END) as detail_views,
  COUNT(DISTINCT CASE WHEN event_type = 'BOOKING_CLICK' THEN session_id END) as booking_clicks,
  CAST(COUNT(DISTINCT CASE WHEN event_type = 'BOOKING_CLICK' THEN session_id END) AS FLOAT) /
    NULLIF(COUNT(DISTINCT CASE WHEN event_type = 'ACTIVITY_VIEW' THEN session_id END), 0) as click_through_rate,
  AVG((metadata->>'position')::int) as avg_position_in_results
FROM event_logs
WHERE activity_id IS NOT NULL
GROUP BY activity_id
```

#### 5.2.2 Future Evolution: Data Warehouse

As data volume grows, we may evolve to:
- **Dedicated analytics database** (e.g., ClickHouse, BigQuery, Snowflake)
- **ELT pipeline** syncing EventLog → warehouse daily
- **Pre-computed aggregation tables** for faster dashboard loads
- **Real-time streaming** for live metrics (Kafka, Kinesis)

For now, PostgreSQL views provide sufficient performance for PoC/early-stage needs.

### 5.3 Data & Analytics Flow Diagram

```mermaid
graph LR
    subgraph Data_Collection
        WEB[apps/web<br/>Traveler Actions]
        ADMIN[apps/admin<br/>Staff Actions]
        API[API Endpoints<br/>System Events]
    end

    subgraph Event_Storage
        LOG[EventLog Table<br/>Raw Events<br/>All Types, All Time]
    end

    subgraph Aggregation_Layer
        V1[vw_partner_funnel_daily<br/>Partner Metrics by Day]
        V2[vw_gaptime_session_summary<br/>Session-Level Data]
        V3[vw_activity_performance<br/>Activity CTR & Engagement]
    end

    subgraph Analytics_Apps
        INSIGHT[Gappy Insight Dashboard<br/>Partner & Platform KPIs]
        REPORTS[Automated Reports<br/>Email, PDF]
        ML[Future: ML Models<br/>Recommendation Training]
    end

    WEB -->|Log Events| API
    ADMIN -->|Log Events| API
    API --> LOG

    LOG --> V1
    LOG --> V2
    LOG --> V3

    V1 --> INSIGHT
    V2 --> INSIGHT
    V3 --> INSIGHT

    V1 --> REPORTS
    V2 --> REPORTS

    LOG -.->|Future| ML
    V2 -.->|Future| ML
    V3 -.->|Future| ML

    style LOG fill:#e1f5ff
    style INSIGHT fill:#fff4e1
    style ML fill:#f0f0f0,stroke-dasharray: 5 5
```

### 5.4 Gappy Insight Dashboard Integration

The **Gappy Insight** dashboard (T14) queries analytics views through:

1. **Server Components** in Next.js App Router for initial data fetch
2. **Prisma** `queryRaw` for view access:
   ```typescript
   const funnelData = await prisma.$queryRaw`
     SELECT * FROM vw_partner_funnel_daily
     WHERE partner_id = ${partnerId}
     AND date >= ${startDate}
     ORDER BY date DESC
   `
   ```
3. **Client Components** with charts from `packages/ui`:
   - Funnel charts (Sankey or waterfall)
   - Time-series line/bar charts (recharts)
   - KPI cards (conversions, CTR, session duration)
4. **Date range filters** and partner selectors for dynamic exploration
5. **Export functionality** (CSV download of underlying data)

**Performance Considerations**:
- Views can be materialized and refreshed hourly/daily
- Initial page load uses server-side rendering for speed
- Interactive filtering uses client-side state + API calls for sub-queries

## 6. Cross-Cutting Concerns

### 6.1 Localization & i18n (T13)

#### Strategy

Gappy targets international travelers with primary support for:
- **English** (`en`) – default
- **Japanese** (`ja`) – for Japanese travelers and partners
- **Chinese Simplified** (`zh`) – large inbound market
- **Korean** (`ko`) – large inbound market

#### Implementation

**URL Structure**:
```
/[locale]/gaptime
/[locale]/quiz
/[locale]/explore
```

**Locale Detection**:
1. URL path segment (explicit)
2. User cookie/session preference
3. Browser `Accept-Language` header
4. Partner QR metadata hint (e.g., Chinese tour bus QR → `zh` default)

**Dictionary Structure** (`packages/i18n/locales/en.json`):
```json
{
  "common": {
    "app_name": "Gappy",
    "tagline": "Find the perfect thing to do in your gap time"
  },
  "gaptime": {
    "time_budget_prompt": "How much time do you have?",
    "options": {
      "15min": "15 minutes",
      "30min": "30 minutes",
      "60min": "1 hour",
      "120min": "2 hours"
    }
  },
  "quiz": { ... },
  "explore": { ... }
}
```

**Usage**:
```typescript
import { useI18n } from '@gappy/i18n'

export function TimeBudgetPrompt() {
  const { t } = useI18n()
  return <h2>{t('gaptime.time_budget_prompt')}</h2>
}
```

**Database Content**:
- Activities store localized fields as JSON:
  ```typescript
  {
    name: { en: "Meiji Shrine", ja: "明治神宮", zh: "明治神宫", ko: "메이지 신궁" },
    description: { en: "...", ja: "...", ... }
  }
  ```
- API returns localized content based on request locale header

### 6.2 Performance & Caching

#### Current Strategy (MVP/PoC)

- **Next.js caching**:
  - Static pages: Landing pages, quiz intro (SSG where possible)
  - Dynamic pages: Explore, recommendations (SSR with short cache)
  - API routes: Lightweight caching headers (e.g., `s-maxage=60`)

- **Database query optimization**:
  - Indexes on `EventLog.sessionId`, `EventLog.timestamp`, `Activity.location`
  - PostGIS spatial indexes for location-based queries
  - View materialization for heavy analytics queries

- **Image optimization**:
  - Next.js Image component with automatic optimization
  - WebP format with fallbacks
  - CDN distribution via object storage

#### Future Optimization Paths

- **Edge caching**: Move recommendation logic to edge functions for low-latency worldwide
- **Redis layer**: Cache hot activities, frequent recommendation contexts
- **GraphQL**: Replace REST APIs for more efficient data fetching (if client complexity grows)
- **ISR**: Incremental Static Regeneration for semi-static pages (activity details)

### 6.3 Security & Access Control

#### Authentication & Authorization

**Traveler Side** (`apps/web`):
- **Anonymous access** by default (low friction)
- **Optional account creation** for saved preferences, history
- **Session-based tracking** via cookies (GDPR-compliant, opt-in)

**Partner/Admin Side** (`apps/admin`):
- **Required authentication** for all partner tools
- **Role-based access control (RBAC)**:
  - **Partner User**: Access own QRs, own analytics in Insight
  - **Partner Admin**: Manage team, billing (future)
  - **Info Center Staff**: Access DX screen for assigned center
  - **Gappy Internal**: Full admin access, all partners' data, Email Helper, cross-partner Insight
- **Auth implementation**: NextAuth.js or similar (email/password, OAuth providers)

#### Data Protection

- **PII minimization**: Avoid collecting unnecessary personal data
- **EventLog anonymization**: UserIds are pseudonymized; no names/emails in logs
- **Partner data isolation**: Partners can only access their own data via row-level security or application-level filtering
- **HTTPS everywhere**: All endpoints enforce TLS
- **CORS policies**: Restrict API access to known origins

#### Security Best Practices

- **SQL injection prevention**: Prisma parameterized queries only
- **XSS protection**: React escapes by default; sanitize any raw HTML
- **CSRF protection**: Next.js CSRF tokens for mutations
- **Rate limiting**: Apply to public API endpoints to prevent abuse
- **Secrets management**: Environment variables for API keys, DB credentials
- **Dependency scanning**: Automated vulnerability checks in CI/CD

### 6.4 Environments & Deployment

#### Environment Strategy

| Environment | Purpose | Database | Deploy Trigger |
|-------------|---------|----------|----------------|
| **Local** | Development, testing | Local PostgreSQL or dev DB | Manual (`pnpm dev`) |
| **Staging** | PoC demos, partner testing, QA | Staging PostgreSQL | Push to `staging` branch |
| **Production** | Live traveler traffic | Production PostgreSQL | Push to `main` branch |

#### Database Migrations

- **Source of truth**: `packages/db/prisma/schema.prisma`
- **Migration workflow**:
  1. Developer modifies schema
  2. Runs `pnpm prisma migrate dev` locally (generates migration)
  3. Tests migration on local DB
  4. Commits migration to Git
  5. CI/CD runs `pnpm prisma migrate deploy` in staging/prod
- **Rollback**: Migrations are versioned; can revert by restoring DB backup and deploying earlier Git commit (last resort)

#### Deployment Architecture

- **Hosting**: Vercel, fly.io, or similar Node.js platform with:
  - Automatic deployments from Git
  - Environment variable management
  - Edge network for global performance
- **Database**: Managed PostgreSQL (Supabase, RDS, Neon, etc.)
- **Object Storage**: S3 or S3-compatible (Cloudflare R2, Backblaze B2)
- **Monitoring**: Basic logging + error tracking (Sentry or similar)

#### CI/CD Pipeline

```mermaid
graph LR
    DEV[Developer<br/>Local Work] -->|git push| GIT[Git Repository<br/>GitHub/GitLab]
    GIT -->|Trigger| CI[CI Pipeline<br/>Tests, Lint, Build]
    CI -->|Success| STAGE[Deploy to Staging<br/>Run DB Migrations]
    STAGE -->|QA Pass| PROD[Deploy to Production<br/>Run DB Migrations]
    CI -->|Failure| NOTIFY[Notify Team<br/>Slack/Email]

    style CI fill:#e1f5ff
    style STAGE fill:#fff4e1
    style PROD fill:#d4edda
```

**CI Checks**:
- TypeScript compilation
- ESLint + Prettier
- Unit tests (Jest/Vitest)
- Build verification (Next.js build succeeds)
- Prisma schema validation

### 6.5 Monitoring & Observability

#### Metrics to Track

**Application Health**:
- Response times (p50, p95, p99) for key APIs
- Error rates (500s, failed DB queries)
- Deployment success/failure

**Business Metrics**:
- QR scan volume by partner
- Session creation rate
- Recommendation API usage
- Booking click conversion
- Dashboard load times (Insight)

**Infrastructure**:
- Database connection pool usage
- Database query performance (slow query log)
- CDN hit rates
- Memory/CPU usage (if self-hosted)

#### Tools (Recommended)

- **Application Monitoring**: Sentry, DataDog, New Relic
- **Log Aggregation**: Vercel logs, CloudWatch, or ELK stack
- **Uptime Monitoring**: Pingdom, UptimeRobot
- **Analytics**: Gappy Insight for business metrics; Plausible/Fathom for page analytics (privacy-friendly)

## 7. Evolution & Next Steps

### 7.1 Current State (as of T16)

Gappy has completed or is completing:
- ✅ **Core data model** (T05: Event logs schema)
- ✅ **Analytics foundation** (T06: SQL views)
- ✅ **QR Tool** (T09: QR generation & management)
- ✅ **Email Helper** (T10: Partner communication)
- ✅ **Travel Style Quiz** (T11: Preference capture)
- ✅ **Explore UI** (T12: Activity browsing)
- ✅ **i18n Infrastructure** (T13: Multi-locale support)
- ✅ **Gappy Insight** (T14: Analytics dashboard)
- ✅ **Info Center DX** (T15: Staff-assisted recommendations)
- ✅ **Architecture Documentation** (T16: This document)

**Status**: MVP/PoC ready for initial partner pilots and traveler testing.

### 7.2 Path to Product-Market Fit (PMF)

#### Phase 1: Validation (Next 3 months)

**Goals**:
- Validate that travelers find gap-time recommendations valuable
- Validate that partners see value in QR placement and analytics
- Identify which travel styles and activity categories have highest engagement

**Key Activities**:
- Deploy with 3-5 pilot partners (hotels, info centers)
- Drive 1000+ traveler sessions
- Analyze funnel conversion and booking click rates
- Iterate on recommendation algorithm based on EventLog data
- Refine quiz questions based on correlation with booking behavior

**Technical Priorities**:
- Ensure stability and fast load times
- Implement basic A/B testing framework for recommendation variants
- Add more granular EventLog events (e.g., scroll depth, filter usage)

#### Phase 2: Scaling (Months 4-9)

**Goals**:
- Expand to 20-50 partners across major tourist cities in Japan
- Achieve 10,000+ monthly active travelers
- Establish revenue model (affiliate commissions, partner subscriptions)

**Key Activities**:
- Build partner self-service onboarding flow
- Enhance Gappy Insight with more advanced segmentation
- Integrate with more booking platforms (OTA APIs)
- Launch marketing site and SEO strategy for direct web traffic
- Implement white-label experiences for large partners

**Technical Priorities**:
- **Advanced recommendation**: ML-based ranking using EventLog features
- **Performance optimization**: Redis caching, edge computing, CDN
- **API for partners**: Enable partners to embed Gappy in their own apps/sites
- **Mobile app**: React Native app for iOS/Android (or PWA enhancements)
- **Experimentation platform**: Proper A/B testing infrastructure (Statsig, GrowthBook)

#### Phase 3: Platform Expansion (Months 10+)

**Goals**:
- Expand beyond Japan to other tourist-heavy countries/regions
- Build two-sided marketplace dynamics (activity providers can list directly)
- Develop premium B2B products (advanced analytics, predictive demand)

**Key Activities**:
- Geographic expansion (Korea, Taiwan, SE Asia)
- Direct listing platform for activity providers
- Real-time inventory and pricing integration
- Predictive analytics for partners (demand forecasting)
- API partnerships with DMOs and tourism boards

**Technical Priorities**:
- **Multi-region deployment**: Edge functions, regional DBs, CDN
- **Marketplace infrastructure**: Provider onboarding, content moderation, ratings
- **Data science team**: ML engineers for recommendation, NLP for content, forecasting
- **Data warehouse**: Move to dedicated analytics DB (Snowflake, BigQuery)
- **Real-time streaming**: Kafka/Kinesis for event processing

### 7.3 Technical Debt & Improvement Areas

#### Known Limitations (To Address)

1. **Recommendation Algorithm**: Currently simple heuristic (distance + time + basic scoring)
   - **Future**: Collaborative filtering, learning-to-rank, personalization

2. **Content Creation**: Manual activity creation or URL scraping (T03)
   - **Future**: Automated scraping pipeline, partnerships with content APIs (Google Places, TripAdvisor)

3. **Authentication**: Basic NextAuth setup without fine-grained permissions
   - **Future**: Implement proper RBAC, audit logs for admin actions

4. **Testing**: Limited test coverage initially
   - **Future**: Comprehensive unit tests, integration tests, E2E tests (Playwright)

5. **Mobile Experience**: Mobile-responsive web only
   - **Future**: Native mobile apps or enhanced PWA with offline support

6. **Real-time Features**: No real-time updates (e.g., live activity availability)
   - **Future**: WebSockets or Server-Sent Events for live data

#### Architectural Evolution Paths

**Current Architecture** (Monolithic Next.js Apps):
```
[apps/web + apps/admin] → [PostgreSQL]
```

**Near-term Evolution** (Separated Concerns):
```
[apps/web] ──┐
             ├──→ [API Layer / BFF] → [PostgreSQL]
[apps/admin] ┘                       → [Redis Cache]
```

**Long-term Vision** (Microservices + Data Platform):
```
[Web App] ──┐
             ├──→ [API Gateway] ──→ [Recommendation Service] → [ML Models]
[Admin App]─┤                   ├──→ [Content Service] → [Content DB]
[Mobile App]┘                   ├──→ [Analytics Service] → [Data Warehouse]
                                └──→ [Partner Service] → [CRM DB]
```

**Guiding Principle**: **Optimize for learning speed now, architect for scale later.** The monorepo structure allows us to refactor when we find PMF without premature complexity.

### 7.4 Open Questions & Experiments

- **Recommendation personalization**: How much does quiz-based personalization improve conversion vs. location+time alone?
- **Partner value prop**: Do partners value analytics/data or lead generation more?
- **Pricing model**: Per-booking commission, fixed fee, freemium tiers, or hybrid?
- **Content strategy**: Partner-provided vs. Gappy-curated activities?
- **Monetization timing**: When to introduce paid partner tiers without hurting growth?
- **International expansion**: Which markets have similar gap-time behavior patterns?

### 7.5 Success Metrics & North Star

**North Star Metric**: **Gap-time bookings enabled per month**

Supporting metrics:
- **ToC**: Session-to-booking conversion rate (target: 5-15%)
- **B2B**: Active partners using Gappy monthly (target: 50+ by Month 9)
- **Engagement**: Average session duration (target: 3+ minutes)
- **Growth**: Month-over-month growth in QR scans (target: 20%+)
- **Satisfaction**: NPS from travelers and partners (target: 40+)

---

## Appendix: Terminology Glossary

| Term | Definition |
|------|------------|
| **Gap-time** (スキマ時間) | Short periods of unplanned free time during travel, typically 15-120 minutes |
| **Thing-to-Do** | An activity, place, or experience that can be discovered and booked via Gappy (synonymous with "Activity") |
| **Travel Style** | A categorization of traveler preferences (e.g., "Culture Explorer", "Foodie", "Nature Lover") derived from quiz |
| **QR Entry** | A physical QR code or short URL entry point placed at partner locations |
| **GapTimeSession** | A single user session representing one gap-time browsing and decision journey |
| **Partner** | A business (hotel, DMO, info center) that integrates Gappy into their traveler touchpoints |
| **Gappy Insight** | The analytics dashboard product for partners |
| **Info Center DX** | The staff-facing digital experience tool for tourist information centers |
| **EventLog** | The database table storing all granular user behavior events |
| **TravelProfile** | The result of the Travel Style Quiz, capturing user preferences and style code |
| **PMF** | Product-Market Fit – the stage where product strongly resonates with target market |

---

## Document Maintenance

**Owner**: Engineering Team
**Last Updated**: 2025-11-14 (T16)
**Review Frequency**: Monthly during PoC phase, quarterly post-PMF
**Feedback**: Open GitHub issues or discuss in #eng-architecture Slack channel

**Change Log**:
- 2025-11-14: Initial architecture overview (T16) covering T01-T15 components

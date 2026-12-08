# MarketPulse — High-Level System Architecture

> **Document type:** System architecture  
> **Architecture style:** Three-tier architecture with RESTful APIs and event-driven activity processing  
> **Primary stack:** MongoDB, Express.js, React.js, Node.js (MERN)  
> **Status:** High-level logical design

## 1. Purpose and scope

MarketPulse is a B2B sales and marketing intelligence platform. It helps teams identify and manage target companies, organize contacts and leads, understand buying interest from website activity, run targeted campaigns, coordinate follow-ups, and monitor sales performance.

This document describes the system at a high level: its building blocks, responsibilities, data flow, security boundaries, and deployment view. It is a logical architecture, not a claim that every component is already implemented or deployed.

## 2. Architecture goals

- Provide a role-aware workspace for Admins, Sales Managers, Sales Representatives, and Marketing Managers.
- Keep business rules and intent-score calculation on the server.
- Separate the React user interface, Express application services, and MongoDB persistence.
- Track demonstration-website events and connect them to a known demo company or visitor identity.
- Make account prioritization, campaign targeting, and follow-up workflows understandable and auditable.
- Keep modules independently understandable so the platform can evolve without tightly coupling the UI to database details.

## 3. System context

~~~mermaid
flowchart TB
    subgraph People[Platform users]
      A[Admin]
      SM[Sales Manager]
      SR[Sales Representative]
      MM[Marketing Manager]
    end
    UI[MarketPulse React Web Application]
    Demo[Demonstration ERP Website]
    API[MarketPulse Express REST API]
    DB[(MongoDB)]
    Notify[Real-time notification channel - optional Socket.IO]
    A --> UI
    SM --> UI
    SR --> UI
    MM --> UI
    UI <-->|HTTPS / JSON| API
    Demo -->|Activity events| API
    API <-->|Mongoose| DB
    API --> Notify
    Notify -->|Live alerts| UI
~~~

The platform has two browser-facing experiences:
1. **MarketPulse application:** authenticated workspace for internal users.
2. **Demonstration ERP website:** sample business website whose page visits and conversion actions generate activity events for the scoring workflow.

For this project, visitor-to-company association may use a demo login, a supplied company identifier, or a demonstration form. Commercial-grade anonymous visitor identification and third-party IP-to-company enrichment are outside the required scope.

## 4. High-level architecture

~~~mermaid
flowchart TB
    subgraph Presentation[1. PRESENTATION LAYER]
      React[React.js SPA]
      Pages[Dashboard | Companies | Contacts | Leads]
      More[Campaigns | Analytics | Tasks | Notifications]
      State[Client state and API client]
      React --> Pages
      React --> More
      Pages --> State
      More --> State
    end
    subgraph Application[2. APPLICATION LAYER - Node.js + Express.js]
      Routes[REST API routes]
      Auth[Authentication and RBAC middleware]
      Users[User management]
      Accounts[Company and account management]
      CRM[Contact and lead management]
      Tracking[Website activity tracking]
      Scoring[Buying intent scoring engine]
      Campaigns[Campaign management]
      Work[Tasks and notifications]
      Analytics[Analytics and reporting]
      Routes --> Auth
      Auth --> Users
      Auth --> Accounts
      Auth --> CRM
      Auth --> Tracking
      Auth --> Campaigns
      Auth --> Work
      Auth --> Analytics
      Tracking --> Scoring
      Scoring --> Accounts
      Campaigns --> Accounts
      CRM --> Work
    end
    subgraph Data[3. DATA LAYER]
      Mongo[(MongoDB)]
      Models[Mongoose models and repositories]
      Mongo --- Models
    end
    State <-->|HTTPS / JSON| Routes
    Users --> Models
    Accounts --> Models
    CRM --> Models
    Tracking --> Models
    Scoring --> Models
    Campaigns --> Models
    Work --> Models
    Analytics --> Models
~~~

### Layer responsibilities

| Layer | Technology | Responsibility |
|---|---|---|
| Presentation | React.js | Renders role-specific pages, forms, tables, charts, and status indicators; calls backend APIs. |
| Application | Node.js + Express.js | Exposes REST endpoints, validates requests, enforces permissions, executes business rules, and coordinates workflows. |
| Data | MongoDB + Mongoose | Persists users, companies, contacts, leads, activities, campaigns, tasks, and notifications. |

The React client must not calculate authoritative buying-intent scores or bypass server-side authorization.

## 5. Application modules

| Module | Main responsibilities |
|---|---|
| Authentication and User Management | Sign-in, password verification, JWT issuance/validation, user lifecycle, and role assignment. |
| Company and Account Management | Company profiles, industry, location, size, ownership/assignment, account details, and intent summary. |
| Contact Management | People associated with companies, contact details, and relationship to leads. |
| Lead Management | Lead creation, assignment, status transitions, notes, interactions, and conversion tracking. |
| Website Activity Tracking | Receives and records demo-site page views, brochure downloads, contact submissions, and repeat visits. |
| Buying Intent Scoring Engine | Applies configured event weights, caps scores, classifies intent, and updates account-level intent. |
| Marketing Campaign Management | Defines target criteria, selects eligible accounts/contacts, tracks campaign status and outcomes. |
| Tasks and Notifications | Follow-up tasks, due dates, reminders, and optional real-time alerts. |
| Analytics and Reporting | Aggregates account, lead, campaign, conversion, and sales-performance metrics for dashboards. |

## 6. User roles and access boundaries

| Role | Typical permissions |
|---|---|
| Admin | Manage users and roles; access platform-wide companies, leads, campaigns, and analytics. |
| Sales Manager | Manage sales representatives, assign accounts/leads, and review team conversion and performance. |
| Sales Representative | Access assigned accounts and leads; update statuses; record notes/interactions; create follow-up tasks. |
| Marketing Manager | Create campaigns, define target audiences, select eligible accounts, and monitor campaign performance. |

Authorization is enforced by backend middleware and service-level ownership checks. Hiding a button in React is not a security control. Every protected API must verify both the user's role and the relevant record scope.

## 7. Core data model

The following are logical MongoDB collections. Exact field names and schemas may evolve during implementation.

| Collection | Purpose | Key relationships |
|---|---|---|
| users | Credentials, profile, role, and account status | Owns assignments and created records |
| companies | Target business accounts and intent summary | Has many contacts, leads, and activities |
| contacts | People working at a company | References a company; may be linked to leads |
| leads | Sales opportunities and lifecycle status | References company, contact, and assigned user |
| activities | Website and engagement events | References company and/or demo visitor/session |
| campaigns | Campaign configuration, audience criteria, and status | Selects companies and contacts |
| campaignAccounts | Campaign-to-account membership and outcomes | References campaign and company |
| tasks | Follow-up actions, owners, due dates, and completion | References user and optionally company/lead |
| notifications | In-app alerts and read state | References recipient user |

### Relationship overview

~~~mermaid
erDiagram
    USER ||--o{ LEAD : assigned_to
    USER ||--o{ TASK : owns
    USER ||--o{ NOTIFICATION : receives
    COMPANY ||--o{ CONTACT : has
    COMPANY ||--o{ LEAD : generates
    COMPANY ||--o{ ACTIVITY : records
    COMPANY ||--o{ CAMPAIGN_ACCOUNT : targeted_by
    CAMPAIGN ||--o{ CAMPAIGN_ACCOUNT : includes
    CONTACT ||--o{ LEAD : associated_with
    LEAD ||--o{ TASK : followed_up_by
~~~

In MongoDB, these relationships are commonly represented through ObjectId references, with embedded subdocuments used only where they suit the access pattern. Index frequently filtered fields such as company name, lead status, assigned user, event timestamp, campaign status, and intent score.

## 8. Website activity tracking flow

The demonstration ERP website generates events for:
- Homepage visit
- Product page visit
- Pricing page visit
- Brochure download
- Contact form submission
- Repeated visits

Each activity record should capture, where available: company or demo visitor reference, event type, page, timestamp, session identifier, and relevant metadata.

~~~mermaid
sequenceDiagram
    participant V as Demo Website Visitor
    participant W as ERP Demo Website
    participant API as Express API
    participant T as Activity Tracker
    participant DB as MongoDB
    V->>W: Browse page or perform action
    W->>API: POST activity event
    API->>T: Validate and normalize event
    T->>DB: Check event idempotency
    T->>DB: Persist accepted activity
    T->>T: Trigger intent score update
    T->>DB: Update company intent summary
    API-->>W: Event accepted
~~~

The backend should validate event types and payloads, apply rate limits where appropriate, and use a unique event identifier or idempotency key to avoid counting the same event more than once.

## 9. Buying intent scoring engine

The initial deterministic scoring rules are:

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated visits | +10 |

**Score cap:** 100

| Score range | Classification |
|---|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

Processing rules:
1. Accept and validate an activity event.
2. Reject or ignore duplicate event identifiers.
3. Persist the accepted event.
4. Apply the matching server-side scoring rule.
5. Cap the resulting company score at 100.
6. Recalculate the intent classification.
7. Persist the score and, where useful, a score breakdown for the UI.

The score is an initial configurable business rule, not a machine-learning prediction. The UI displays the backend result and may sort/filter accounts by score. Any future change to weights should be versioned or auditable so score changes can be explained.

## 10. Campaign targeting and outcomes

Campaign audiences can be defined using criteria such as industry, location, intent score threshold, and company size.

Example: target jewellery companies in India with an intent score of at least 60 and a medium or large company size.

~~~mermaid
flowchart LR
    M[Marketing Manager] --> C[Create campaign]
    C --> F[Define audience filters]
    F --> Q[Backend queries eligible companies]
    Q --> S[Save campaign audience]
    S --> L[Campaign launched]
    L --> R[Track enquiries and converted leads]
    R --> A[Campaign analytics]
~~~

Campaign reporting can include targeted companies, contacts reached, enquiries, converted leads, and conversion rate. Campaign status and outcome updates are handled by the backend.

## 11. Key API domains

The following route groups are a suggested API boundary, not a claim that all endpoints currently exist.

| API domain | Example route pattern | Purpose |
|---|---|---|
| Authentication | /api/auth/* | Login, logout/refresh where implemented, and identity |
| Users | /api/users/* | User and role administration |
| Companies | /api/companies/* | Account CRUD, assignment, filters, and intent view |
| Contacts | /api/contacts/* | Contact CRUD and company association |
| Leads | /api/leads/* | Lead lifecycle, assignment, notes, and conversion |
| Activities | /api/activities/* | Receive and query demo-site events |
| Campaigns | /api/campaigns/* | Campaign setup, audience, status, and results |
| Tasks | /api/tasks/* | Create, assign, update, and complete follow-ups |
| Notifications | /api/notifications/* | List and mark alerts as read |
| Analytics | /api/analytics/* | Dashboard metrics and report aggregates |

Use consistent JSON response structures, input validation, pagination for list endpoints, meaningful HTTP status codes, and centralized error handling.

## 12. Security and reliability

- Hash passwords with bcrypt; never store plaintext passwords.
- Use signed JWTs with expiry and validate them on protected routes.
- Enforce role-based authorization and record-level access checks on the server.
- Validate and sanitize incoming data; do not trust client-supplied roles or intent scores.
- Keep secrets and database credentials in environment variables or a secret manager; never commit them.
- Use HTTPS in deployed environments and configure CORS for trusted origins.
- Apply rate limiting to authentication and public/demo event endpoints.
- Avoid logging passwords, tokens, or unnecessary personal data.
- Add indexes for common query patterns and paginate potentially large result sets.
- Use event idempotency to prevent duplicate activity scoring.
- Back up MongoDB and define retention/access policies appropriate to the deployment.

## 13. Analytics data flow

The analytics layer reads persisted business data and returns aggregated metrics for the dashboard, including:
- Total companies, contacts, and leads
- High-intent accounts
- Active campaigns
- Converted leads and conversion rate
- Revenue pipeline, if opportunity value is captured
- Lead status, industry, monthly lead, campaign, and sales-representative breakdowns

Aggregations should run on the backend. For larger datasets, frequently requested summaries can later be cached or precomputed.

## 14. Deployment view

~~~mermaid
flowchart TB
    Browser[User Browser]
    Hosting[Static Web Hosting / CDN]
    Server[Node.js + Express Application]
    Mongo[(MongoDB Atlas or Managed MongoDB)]
    Secrets[Environment Configuration / Secret Store]
    Observability[Application Logs and Monitoring]
    Browser -->|HTTPS| Hosting
    Hosting -->|API requests over HTTPS| Server
    Server -->|Mongoose connection over TLS| Mongo
    Secrets -.-> Server
    Server --> Observability
~~~

A typical deployment separates the React static frontend, Node/Express API service, and managed MongoDB database. Configure environment-specific origins, secrets, health checks, logs, backups, and database network access. The exact hosting provider and production topology are deployment decisions and are intentionally not prescribed here.

## 15. End-to-end business workflow

1. Admin creates users and assigns roles.
2. Companies are added to the account database.
3. Contacts are linked to their respective companies.
4. Sales Managers assign accounts and leads to representatives.
5. The demo ERP website sends activity events to the tracking API.
6. The backend records valid events and updates company intent scores.
7. Sales teams prioritize high-intent accounts and follow up.
8. Marketing Managers create campaigns using account filters and intent criteria.
9. Campaign engagement, enquiries, and lead conversions are recorded.
10. Managers review dashboard analytics and team performance.

## 16. Scalability and future evolution

The initial system can be implemented as a modular Express application. This avoids premature microservice complexity while keeping clear module boundaries.

As usage grows, consider:
- A background job/queue for high-volume activity processing and notifications.
- Caching for frequently requested dashboard aggregates.
- Dedicated analytics/read models for reporting-heavy workloads.
- Stronger event schemas and versioned scoring policies.
- Separate deployable services only when scaling, ownership, or operational needs justify them.
- Optional AI-generated account summaries, sales assistance, natural-language company search, and campaign suggestions. These are extensions, not prerequisites for the core platform.

## 17. Architecture decisions and boundaries

| Decision | Rationale |
|---|---|
| MERN stack | One JavaScript-oriented application stack across UI and server, with MongoDB persistence. |
| Three-tier separation | Separates presentation, business rules, and persistence responsibilities. |
| Modular monolith initially | Keeps development and deployment manageable while maintaining domain boundaries. |
| Backend-owned scoring | Ensures consistent, trusted, auditable intent calculations. |
| Explicit role and record checks | Protects company and lead data across different user roles. |
| Demo identity association | Makes website tracking demonstrable without requiring invasive commercial visitor identification. |
| Optional real-time channel | Socket.IO can deliver notifications live; REST remains the baseline API contract. |

---
**Document maintenance:** Update this file when module boundaries, scoring rules, data relationships, security assumptions, or deployment topology materially change.

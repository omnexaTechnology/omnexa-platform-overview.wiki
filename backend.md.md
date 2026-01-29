# Omnexa Learn — Project Overview

**Project:** Omnexa Academy Server  
**Tagline:** Multi-tenant learning management backend for academies and institutions.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture Overview](#2-architecture-overview)
3. [Core Features](#3-core-features)
4. [Technical Architecture](#4-technical-architecture)
5. [Design Patterns & Principles](#5-design-patterns--principles)
6. [Data Architecture](#6-data-architecture)
7. [API Architecture](#7-api-architecture)
8. [Security Architecture](#8-security-architecture)
9. [Scalability & Performance](#9-scalability--performance)
10. [Error Handling & Logging](#10-error-handling--logging)
11. [Testing Strategy](#11-testing-strategy)
12. [Code Quality & Best Practices](#12-code-quality--best-practices)
13. [Deployment Architecture](#13-deployment-architecture)
14. [Third-Party Integrations](#14-third-party-integrations)
15. [Development Workflow](#15-development-workflow)
16. [Known Limitations & Trade-offs](#16-known-limitations--trade-offs)
17. [Glossary](#17-glossary)

---

## 1. Project Overview

### Project Name and Tagline

- **Name:** Omnexa Learn
- **Tagline:** Multi-tenant learning management backend for academies and institutions.

### Core Purpose and Problem It Solves

The backend powers **Omnexa Learn**, a SaaS learning platform where **academies** (tenants) run their own branded learning sites. It solves:

- **Multi-tenancy:** Many organizations (individuals or institutes) on one deployment, each with subdomain, theme, and isolated data.
- **Learning management:** Courses → sections → lessons, with video hosting, enrollments, and access control.
- **Instructor vs student flows:** Instructors create and manage content; students consume it based on enrollment and permissions.
- **Content and storage:** Direct uploads to CDN (Bunny.net) for images and videos, with video encoding and playback via Bunny Stream.

### Target Audience / Users

| Actor | Description |
|-------|-------------|
| **Tenant owners** | Create an academy (tenant), manage users, theme, and subscription. |
| **Instructors** | Create courses, sections, lessons; onboard students; upload thumbnails and lesson videos. |
| **Students** | Enrolled learners; access published courses and lessons; free previews for marketing. |
| **Platform admins** | Users in the special `platform` tenant; manage tenants, roles, and permissions across the system. |

### Key Value Propositions

- **Tenant isolation:** All data scoped by `tenantId`; subdomain-based routing and JWT tenant context.
- **RBAC:** Resource–action permissions (`resource:action`), tenant-scoped and platform-scoped (`platform:*`).
- **Direct-to-CDN uploads:** Client uploads to Bunny.net; server issues signed URLs and tracks status. Reduces server load and improves scalability.
- **Centralized learning access:** `LearningAccessService` enforces “published + enrolled” for students and “free preview” for unauthenticated users; 404 for unauthorized access to reduce enumeration.

---

## 2. Architecture Overview

### High-Level Architecture

```mermaid
flowchart TB
  subgraph Clients
    Web[Web / Frontend]
  end

  subgraph API["API Layer (NestJS)"]
    Controllers[Controllers]
    Guards[Guards]
    Pipes[Pipes]
  end

  subgraph Services
    Auth[Auth]
    Courses[Courses]
    Storage[Storage]
    LearningAccess[Learning Access]
    Tenant[Tenant / Platform]
  end

  subgraph Data
    DB[(PostgreSQL)]
  end

  subgraph External
    BunnyStorage[Bunny Storage]
    BunnyStream[Bunny Stream]
    Email[Email]
  end

  Web --> Controllers
  Controllers --> Guards
  Guards --> Pipes
  Pipes --> Auth
  Pipes --> Courses
  Pipes --> Storage
  Pipes --> LearningAccess
  Pipes --> Tenant
  Auth --> DB
  Courses --> DB
  Storage --> DB
  LearningAccess --> DB
  Tenant --> DB
  Storage --> BunnyStorage
  Storage --> BunnyStream
  Tenant --> Email
```

### Architectural Pattern

- **Layered + modular:** NestJS modules with clear separation: **API layer** (controllers, guards, pipes) → **domain/services** → **data** (Prisma + PostgreSQL).
- **Multi-tenant:** Tenant context is derived from host/subdomain or `x-tenant` headers and validated against JWT. All queries filter by `tenantId` unless explicitly platform-scoped.
- **RBAC-driven:** Permission checks via `@RequirePermission(resource, action)` and `PermissionGuard`; optional resource ownership guards (course, section, lesson, upload).

### System Components and Responsibilities

| Component | Responsibility |
|-----------|----------------|
| **Auth** | Login (tenant-scoped), JWT access + refresh tokens, httpOnly refresh cookie, logout. |
| **Tenant resolution** | `TenantGuard` resolves tenant from host; `TenantContextGuard` ensures JWT tenant matches request tenant. |
| **Platform** | Special `platform` subdomain tenant; platform controllers for tenants, roles, permissions. |
| **Courses / Sections / Lessons** | CRUD for instructors; student-facing “my courses” and lesson playback. |
| **Learning Access** | Centralized policy for student course/lesson access and public free previews. |
| **Storage** | Upload-init (signed URLs), confirm, status; Bunny Storage (images) and Bunny Stream (videos); webhook for encoding completion. |
| **Upload association** | When uploads become READY, link to User (avatar), Course (thumbnail), Lesson (video), TenantTheme (logo). |
| **Students** | Onboard students (tenant usage, welcome email); list students with enrollment counts. |
| **Email** | Templates and sending (e.g. welcome, account status); configurable via API key / SMTP. |
| **Health** | `/api/health` for liveness and DB connectivity. |

### Data Flow Between Components

1. **Request → tenant resolution:** `TenantGuard` (where used) resolves tenant from host → `request.tenant` / `request.tenantId`.
2. **Auth:** Login uses tenant + credentials → validate user → issue access + refresh tokens; refresh uses httpOnly cookie.
3. **Protected routes:** `JwtGuard` → optional `TenantGuard` + `TenantContextGuard` → `PermissionGuard` → controller. Student routes use `LearningAccessService` for access checks.
4. **Uploads:** Client calls upload-init → server creates `Upload`, returns signed URL → client uploads to Bunny → client confirms → server updates status; for videos, webhook drives PROCESSING → READY and association.

### Key Architectural Decisions and Rationale

| Decision | Rationale |
|----------|-----------|
| **Tenant from host/subdomain** | Enables `academy1.omnexa-learn.com` style tenancy without passing tenant in every API call. |
| **JWT access + httpOnly refresh** | Short-lived access tokens limit exposure; refresh tokens in cookies reduce XSS theft surface. |
| **Global JWT + Permission guards** | All routes authenticated by default; `@Public()` and `@RequirePermission` define exceptions and required permissions. |
| **LearningAccessService as single policy** | One place for “who can see what” for students and public previews; easier to audit and change. |
| **Direct-to-CDN uploads** | Offloads file transfer to Bunny; server only orchestrates URLs and state. |
| **Prisma + PostgreSQL** | Type-safe ORM, migrations, and good fit for relational multi-tenant model. |

---

## 3. Core Features

### Major Features

| Feature | Description |
|--------|-------------|
| **Tenant management** | Create tenant (public signup), theme, config; platform admins manage status and subscription. |
| **Auth** | Tenant-scoped login, JWT access/refresh, logout; bcrypt passwords, stored refresh tokens. |
| **Users & RBAC** | Users belong to a tenant and role; roles have permissions (`resource:action`); platform roles for cross-tenant admin. |
| **Courses** | Instructor CRUD; sections and lessons; draft/published/archived; pricing (EGP/SAR). |
| **Student learning** | List my courses, course detail, sections, lessons; lesson playback URL (Bunny Stream). |
| **Public lesson preview** | Unauthenticated access to lessons marked `isFreePreview` in a published course. |
| **Storage & uploads** | Init, confirm, status for images (Bunny Storage) and videos (Bunny Stream); categories: avatar, thumbnail, logo, content, video, document. |
| **Upload association** | Auto-link READY uploads to user (avatar), course (thumbnail), lesson (video), tenant (logo). |
| **Student onboarding** | Create student users, enforce plan limits, optional welcome email. |
| **Dashboard** | Tenant-level counts (courses, published, students, lessons, instructors). |
| **Email** | Configurable provider; templates for welcome, account status, etc. |
| **Health** | Liveness and DB check at `/api/health`. |

### Feature Categories / Modules

```text
├── Auth           → login, refresh, logout
├── Public         → tenant signup, public lesson preview
├── Tenants        → tenant CRUD, dashboard; platform tenant management
├── Users          → user CRUD
├── Roles          → tenant roles; platform roles
├── Permissions    → tenant permissions; platform permissions
├── Courses        → instructor courses; student “my courses” and lessons
├── Sections       → section CRUD
├── Lessons        → lesson CRUD
├── Storage        → upload-init, confirm, status; Bunny webhook
├── Students       → onboard, list students
├── Instructors    → instructor CRUD
├── Email          → send emails, templates
├── Health         → /api/health
├── LearningAccess → centralized student/preview access policy (common)
└── (Plans, Subscriptions, Enrollments, AccessCodes) → present in code, partially disabled in AppModule
```

### Feature Dependencies and Relationships

- **Auth** → all protected routes depend on JWT and optionally tenant context.
- **Learning access** → used by student courses/lessons and public preview; depends on enrollments and course/lesson publish state.
- **Storage** → upload-init requires `course:create` (and ownership guards for category); association updates User, Course, Lesson, TenantTheme.
- **Students** → onboarding may send email; respects tenant usage and plan limits.
- **Dashboard** → aggregate counts over tenant courses, users, lessons.

### Planned / Future Features (from codebase and docs)

- Email verification for new users.
- Enrollments and access codes APIs (modules exist but are commented out in `AppModule`).
- Plans and subscriptions fully wired and used in UI.
- Custom domain per tenant (schema supports `domain`; resolution logic noted as TODO).
- Stricter tenant status checks (e.g. only ACTIVE) in tenant resolution.
- Rate limiting and throttling: **ThrottlerModule** is configured (e.g. 10 req/min global); auth endpoints override with specific limits.

---

## 4. Technical Architecture

### Directory / Folder Structure

```text
src/
├── main.ts                 # Bootstrap, CORS, global prefix, ValidationPipe, Helmet, morgan
├── app.module.ts           # Root module, config, global guards, feature modules
├── config/                 # Config factories (app, auth, database, bunny, bunnyStream, email)
├── prisma/                 # PrismaService, PrismaModule (global)
├── generated/client/       # Prisma-generated client and enums
├── common/                 # Shared guards, decorators, access policies, utils, constants
│   ├── access/             # LearningAccessService, policy types
│   ├── decorators/         # @CurrentUser, @CurrentTenant, @RequirePermission, @Public, etc.
│   ├── guards/             # JWT, Tenant, TenantContext, Permission, ownership, platform
│   ├── types/
│   └── utils/
└── modules/                # Feature modules
    ├── auth/
    ├── public/
    ├── tenants/            # + tenant-dashboard
    ├── users/
    ├── roles/
    ├── permissions/
    ├── courses/            # instructor + student controllers/services
    ├── sections/
    ├── lessons/
    ├── storage/            # upload + Bunny Stream webhook
    ├── students/
    ├── instructors/
    ├── email/
    ├── health/
    └── ...
```

### Module Organization and Boundaries

- **Domain modules** own their entities and use cases (e.g. courses, lessons, storage).
- **Cross-cutting:** `PrismaModule`, `LearningAccessModule`, and `ConfigModule` are global; shared guards and decorators live under `common/`.
- **Public vs tenant vs platform:**  
  - Public: signup, public preview; no JWT, often `TenantGuard` only.  
  - Tenant: most APIs; JWT + tenant context + optional `TenantGuard` + `PermissionGuard`.  
  - Platform: `platform` subdomain, platform controllers, `platform:*` permissions.

### Dependency Management

- **Runtime:** `package.json`; NestJS injects services via DI.
- **DB and config:** Prisma + `@nestjs/config`; env-based config modules.
- **Generated code:** Prisma client under `src/generated/client`; used across services and guards.

### Configuration Management

- **ConfigModule** loads `app`, `database`, `auth`, `bunny`, `bunnyStream`, `email` configs from env.
- Each config is `registerAs('key', () => ({ ... }))`; access via `ConfigService.get('key.path')`.
- No config files committed; `.env` (or env vars) hold secrets and environment-specific values.

### Environment Handling

- **Dev:** `localhost` / `*.localhost` → tenant resolution uses subdomain as dev tenant (e.g. `local`); optional strict `ACTIVE` checks relaxed.
- **Staging / prod:** Same codebase; env vars for DB, JWT, Bunny, email, `APP_URL`, `FRONTEND_URL`, etc. CORS and security headers can be tightened per environment (e.g. `main.ts` comments).

---

## 5. Design Patterns & Principles

### Design Patterns Used

| Pattern | Usage |
|--------|--------|
| **Repository-style** | Prisma as data access layer; services use `PrismaService` rather than raw SQL. |
| **Guard-based auth** | JWT, tenant, tenant-context, permission, and ownership enforced via Nest guards. |
| **Decorator-based metadata** | `@Public()`, `@RequirePermission()`, `@CurrentUser()`, `@CurrentTenant()` drive guards and handlers. |
| **Strategy** | Passport JWT strategy for validation and request `user` attachment. |
| **Policy abstraction** | `LearningAccessPolicy` interface with `LearningAccessService` implementation. |
| **Factory-style config** | `registerAs` config modules as factories returning env-derived objects. |

### SOLID

- **S**ingle responsibility: Services focused on one domain (e.g. `AuthService`, `LearningAccessService`, `UploadAssociationService`).
- **O**pen/closed: New permissions and guards extend behavior without changing core auth flow.
- **L**iskov: N/A at a coarse level.
- **I**nterface segregation: Small, focused interfaces (e.g. `LearningAccessPolicy`).
- **D**ependency inversion: Controllers and services depend on abstractions (e.g. Prisma, config) injected by Nest.

### DRY, KISS, YAGNI

- **DRY:** Learning access centralized; permission checks via guard + decorator; shared decorators and guards.
- **KISS:** Straightforward request → guard → service → DB flows; no unnecessary indirection.
- **YAGNI:** Features like enrollments/access-codes are implemented but gated; plans/subs partially used.

### Code Organization

- **Modules** by feature; **common** for shared cross-cutting concerns.
- **DTOs** per module for validation and API contracts; **class-validator** with **ValidationPipe**.
- **Config** and **generated** code kept separate from domain logic.

### Naming Conventions

- **Files:** `kebab-case` for modules (e.g. `learning-access.service.ts`).
- **Classes:** PascalCase (e.g. `LearningAccessService`, `TenantGuard`).
- **Controllers:** `*Controller`; **Services:** `*Service`; **Guards:** `*Guard`.
- **Enums:** PascalCase (Prisma enums, e.g. `CourseStatus`, `UploadCategory`).
- **DB:** `camelCase` in Prisma schema; tables/columns follow Prisma defaults.

---

## 6. Data Architecture

### Database Schema Overview

- **RDBMS:** PostgreSQL via Prisma.
- **Multi-tenant:** Core entities carry `tenantId`; tenant-scoped unique constraints where relevant (e.g. `tenantId` + `email` for users).

### Data Models and Relationships

```mermaid
erDiagram
  Tenant ||--o{ User : has
  Tenant ||--o{ Role : has
  Tenant ||--o{ Course : has
  Tenant ||--o{ Enrollment : has
  Tenant ||--o{ Upload : has
  Tenant ||--|| TenantTheme : has
  Tenant ||--o| TenantConfig : has
  Tenant ||--o| TenantUsage : has
  Tenant ||--o| TenantSubscription : has

  Role ||--o{ User : has
  Role ||--o{ RolePermission : has
  Permission ||--o{ RolePermission : has

  Course ||--o{ CourseSection : has
  CourseSection ||--o{ Lesson : has
  Course ||--o{ Enrollment : has
  User ||--o{ Enrollment : has
  Course ||--o{ EnrollmentCode : has

  Lesson }o--o| Video : has
  User ||--o{ RefreshToken : has
  Tenant ||--o{ RefreshToken : has

  Plan ||--o{ TenantSubscription : has
  Upload }o--o| Course : "courseId"
  Upload }o--o| Lesson : "lessonId"
  Upload }o--o| User : "userId"
```

### Key Entities

| Entity | Purpose |
|--------|---------|
| **Tenant** | Academy; subdomain, domain, type (INDIVIDUAL/INSTITUTE), status. |
| **User** | Belongs to tenant and role; email, password, profile, status. |
| **Role** | Tenant-scoped (or platform); name (e.g. OWNER, INSTRUCTOR, STUDENT, PLATFORM_ADMIN). |
| **Permission** | Global `resource` + `action`; linked to roles via **RolePermission**. |
| **Course** | Instructor, status (DRAFT/PUBLISHED/ARCHIVED), price, currency. |
| **CourseSection** | Course, title, position. |
| **Lesson** | Section, title, position, `videoId` (Bunny Stream id), `isFreePreview`, `isPublished`. |
| **Video** | Legacy Mux-style; lesson link, external ids. **Lesson.videoId** is used for Bunny Stream playback. |
| **Enrollment** | User + course; source (CODE/PAYMENT), optional `codeId`. |
| **EnrollmentCode** | Code, type (MANUAL_ACCESS/DISCOUNT), maxUses, usedCount. |
| **Upload** | Category, status lifecycle, storage path, CDN URL, Bunny Stream ids, association tracking. |
| **RefreshToken** | User, tenant, hashed token, expiry, revoked. |
| **TenantSubscription** | Tenant, plan, status, dates. **TenantUsage** tracks instructors/courses/students/storage. |

### Data Storage Strategy

- **Transactional data:** PostgreSQL only; Prisma migrations for schema changes.
- **File assets:** Stored on Bunny (Storage + Stream); DB holds metadata, `storagePath`, `cdnUrl`, and `bunnyStreamVideoId` where applicable.

### Caching Strategy

- **Application-level:** No Redis or in-memory cache in current setup; optional `REDIS_URL` mentioned in deployment docs for future use.
- **HTTP:** Caching headers and CDN caching are effectively delegated to Bunny CDN for static/video assets.

### Data Migration Approach

- **Prisma Migrate:** Migrations under `prisma/migrations` with descriptive names.
- **Workflow:** `prisma migrate dev` locally; `prisma migrate deploy` in CI/production.
- **Seed:** `prisma/seed.ts` seeds permissions, default roles, localhost + platform tenants, owner and platform-admin users; idempotent where possible (upserts).

---

## 7. API Architecture

### API Design Philosophy

- **REST-style** over HTTP; JSON request/response.
- **Global prefix:** `/api`.
- **Consistent responses:** Many endpoints return `{ success, message?, data? }`; list endpoints often add `meta` (pagination).

### Endpoint Organization

| Area | Base Path | Notes |
|------|-----------|-------|
| Auth | `/api/auth` | login, refresh, logout |
| Public | `/api/public/tenant`, `/api/public/lessons` | signup, lesson preview |
| Health | `/api/health` | GET |
| Storage | `/api/storage` | upload-init, confirm, status; webhook at `/api/storage/bunny-stream/webhook` |
| Tenant dashboard | `/api/...` (tenant-scoped) | dashboard overview |
| Courses | `/api/...` | instructor vs student routes differ |
| Users, roles, permissions, sections, lessons, students, instructors, etc. | `/api/...` | Under respective modules |

### Authentication / Authorization Flow

1. **Login:** `POST /api/auth/login` with tenant context (e.g. subdomain or headers). Body: `email`, `password`. Returns access token (body) and refresh token (httpOnly cookie).
2. **Protected routes:** `Authorization: Bearer <accessToken>`. Optional tenant headers if not using subdomain.
3. **Refresh:** `POST /api/auth/refresh`; refresh token read from cookie; new access + refresh issued, old refresh revoked.
4. **Logout:** `POST /api/auth/logout`; refresh token cleared (cookie + server-side revoke).

### Authorization Model

- **Permission-based:** `@RequirePermission(resource, action)`. `PermissionGuard` checks role permissions; `platform:*` resources bypass tenant scoping.
- **Ownership guards:** Upload (category-specific), course, section, lesson ownership enforced where applicable.
- **Tenant context:** `TenantContextGuard` ensures `user.tenantId === request.tenantId` when both are present.

### API Versioning

- **Current:** No URL or header-based versioning (e.g. no `/api/v1`). Versioning can be added later via Nest versioning features.

### Rate Limiting and Throttling

- **ThrottlerModule:** Global default (e.g. 10 requests per 60s per IP).
- **Overrides:** Auth endpoints use `@Throttle` (e.g. login 10/min, refresh and logout 5/min).

---

## 8. Security Architecture

### Authentication Mechanisms

- **Passwords:** bcrypt; never stored in plain text.
- **JWT access:** Short-lived (e.g. 15m); signed with `JWT_ACCESS_SECRET`; verified by Passport JWT strategy.
- **Refresh tokens:** Stored hashed in DB; httpOnly, secure (in prod), SameSite=Strict cookie; rotation on refresh.
- **Otp:** Schema has `otp_hash`, `otp_expires` for future use (e.g. 2FA).

### Authorization and Tenant Isolation

- **RBAC:** Roles have permissions (`resource:action`). Guards enforce `@RequirePermission` and optional ownership.
- **Tenant isolation:** Queries filter by `tenantId`; platform routes use `platform:*` permissions and `PlatformGuard` for `platform` tenant users.
- **Student access:** `LearningAccessService` enforces published + enrolled; returns 404 for unauthorized to limit enumeration.

### Data Encryption

- **At rest:** DB and file storage rely on provider capabilities (PostgreSQL, Bunny). Passwords and refresh tokens hashed.
- **In transit:** HTTPS in production; deployment docs recommend SSL/TLS.

### Security Practices Implemented

- **Helmet:** Security headers; CSP and COEP disabled for easier embedding (see `main.ts`).
- **CORS:** Configurable; `credentials: true` for cookie-based refresh.
- **Validation:** `ValidationPipe` with whitelist, transform, forbidUnknownValues.
- **Throttling:** Reduces brute-force and abuse on auth and overall API.
- **Webhook verification:** Bunny Stream webhook verifies `x-bunny-signature` when secret configured.

### Vulnerability Mitigation

- **Injection:** Parameterized queries via Prisma.
- **XSS:** JSON APIs; frontend responsible for escaping. httpOnly cookies reduce token theft via XSS.
- **CSRF:** SameSite cookies; token-based API auth where cookies not used for normal API calls.

---

## 9. Scalability & Performance

### Scalability Approach

- **Horizontal:** Stateless API; scale by adding instances behind a load balancer. Tenant and auth context per request.
- **Vertical:** Single instance can be scaled up for DB and CPU if needed.

### Performance Optimizations

- **Direct uploads:** Files go to Bunny, not through the app; reduces server I/O and bandwidth.
- **Batched DB work:** E.g. dashboard uses `Promise.all` for parallel counts.
- **Selective queries:** Prisma `select`/`include` to limit fetched columns and relations.
- **Indexes:** Prisma schema indexes on `tenantId`, `status`, foreign keys, and frequently filtered fields.

### Load Balancing

- **Deployment:** Single-node setup in docs (PM2). For multiple nodes, use a reverse proxy (e.g. Nginx) or cloud LB; stickiness not required for JWT-only auth, but consider if refining cookie-based flows.

### Caching Layers

- **Current:** No app-level cache. Bunny CDN caches assets. Redis noted as optional for future use.

### Database Optimization

- **Indexes:** On tenant, status, and relation keys.
- **Migrations:** Applied via `prisma migrate deploy`; connection pooling via PG adapter.
- **Transactions:** Used for multi-step ops (e.g. tenant signup, student onboarding) to keep consistency.

---

## 10. Error Handling & Logging

### Error Handling Strategy

- **Nest built-ins:** `NotFoundException`, `BadRequestException`, `ForbiddenException`, `UnauthorizedException`, etc.
- **No global exception filter:** Default Nest behavior; validation errors surface as 400 with message array.
- **Guards:** Auth and permission failures return 401/403 with clear messages.
- **Learning access:** Unauthorized access → 404 “Course not found” / “Lesson not found” to avoid enumeration.
- **Storage/upload:** Confirm idempotent; expired or invalid state returns 400 with explicit message.

### Logging Levels and Practices

- **Morgan:** HTTP request logging (`combined`).
- **Logger:** Nest `Logger` in services (e.g. storage, webhook, students); `console.log` in a few legacy spots (e.g. auth, tenant guard). Consider standardizing on Logger and levels.

### Monitoring and Observability

- **Health:** `/api/health` returns status, uptime, DB connectivity.
- **No APM/tracing** in codebase; can be added via middleware or external agents.

### Debugging

- **Dev:** Watch mode, debug scripts; localhost tenant resolution and relaxed checks.
- **Logs:** Application and PM2 logs; structure kept minimal.

### Alerting

- **Current:** No in-app alerting. Deployment and failure detection rely on process managers, health checks, and external monitoring.

---

## 11. Testing Strategy

### Testing Pyramid

- **Unit:** Fast, isolated service/module tests.
- **Integration:** API + DB (or test DB); guards, permissions, tenant context.
- **E2E:** Critical user journeys against running app.

### Unit Testing

- **Tool:** Jest; `*.spec.ts` next to source; config in `package.json` (e.g. `rootDir: "src"`).
- **Coverage:** `jest --coverage`; `collectCoverageFrom` includes `**/*.(t|j)s` (implementation code).

### Integration Testing

- **Approach:** Use Nest testing module, mock or use test DB; exercise services and guards with real Prisma where appropriate.

### E2E Testing

- **Config:** `test/jest-e2e.json`; `testRegex`: `*.e2e-spec.ts`.
- **Current state:** No `*.e2e-spec.ts` files yet; pipeline and config are prepared.

### Test Coverage Goals

- **Target:** Not formally defined; coverage runs via `npm run test:cov`. Aim for meaningful coverage on auth, learning access, and storage flows.

---

## 12. Code Quality & Best Practices

### Code Review

- **Process:** Not formally documented; typical PR review before merge to `main`.

### Linting and Formatting

- **ESLint:** `eslint.config.mjs`; TypeScript recommended rules, Prettier integration; some relaxed rules (e.g. `no-explicit-any` off, `no-floating-promises` warn).
- **Prettier:** `.prettierrc` (single quotes, trailing commas, semicolons, 100 print width, LF).
- **Scripts:** `npm run lint`, `npm run format`.

### Documentation Standards

- **Code:** JSDoc where helpful; module-level comments for non-obvious flows (e.g. learning access, upload association).
- **Docs:** `docs/` for deployment, storage upload API, and upload flow. This overview complements them.

### Git Workflow and Branching

- **CI/CD:** GitHub Actions deploy on push to `main` (see `.github/workflows/deploy.yml`).
- **Branching:** Feature branches (e.g. `OP-297-...`) merged into `main`; exact strategy not codified in repo.

### Commit Message Conventions

- **Current:** No formal convention (e.g. Conventional Commits) enforced in repo; descriptive messages recommended.

---

## 13. Deployment Architecture

### Deployment Pipeline Overview

```mermaid
flowchart LR
  A[Push to main] --> B[GitHub Actions]
  B --> C[Checkout]
  C --> D[Node 20]
  D --> E[npm ci]
  E --> F[npm run build]
  F --> G[SSH: Stop PM2]
  G --> H[SCP: dist, package*, prisma]
  H --> I[SSH: install, prisma generate, migrate deploy, PM2 start]
  I --> J[Health check]
```

### CI/CD Workflow

- **Trigger:** Push to `main`.
- **Jobs:** Checkout → Node 20 → `npm ci` → `npm run build` → SSH to target server → stop app → SCP build artifacts → install prod deps, `prisma generate`, `prisma migrate deploy`, PM2 start → basic health check.
- **Secrets:** `SERVER_HOST`, `SERVER_USER`, `SERVER_SSH_KEY`, `SERVER_PORT`, `APP_PATH`, `APP_NAME`, etc.

### Infrastructure as Code

- **Current:** No Terraform/Pulumi etc.; server setup and app path documented in `docs/DEPLOYMENT.md`. Manual or ad-hoc scripts.

### Blue-Green / Canary

- **Current:** Single PM2 app; stop → deploy → start. No blue-green or canary.

### Rollback

- **Process:** Redeploy previous commit (or revert + push), then re-run pipeline; or manually SSH, `git checkout`, rebuild, `prisma migrate deploy`, PM2 restart. DB migrations are forward-only; rollback may require additional migration or restore.

---

## 14. Third-Party Integrations

### External Services Used

| Service | Purpose |
|--------|---------|
| **PostgreSQL** | Primary database. |
| **Bunny.net Storage** | Image and generic file storage; signed upload URLs, CDN delivery. |
| **Bunny.net Stream** | Video upload, encoding, playback IDs; webhook for status updates. |
| **Email** | Configurable (e.g. API key or SMTP); Brevo mentioned in config. |
| **Passport + JWT** | Auth strategy and token handling. |

### Integration Patterns

- **Bunny Storage:** Server generates signed URL → client uploads → client confirms; server associates upload with entity when READY.
- **Bunny Stream:** Same init/confirm flow; server creates Stream video, returns upload URL; webhook updates processing state and triggers association when READY.
- **Email:** Fire-and-forget from domain logic (e.g. student welcome); failures logged, do not fail the use case.

### Fallbacks

- **Email:** Send failures are logged; student creation still succeeds.
- **Upload association:** Failure marked on `Upload`; confirm flow still returns success so client is not blocked.
- **Webhook:** Invalid payload or processing errors return `{ success: false }`; signature mismatch returns 401.

### API Client Implementations

- **Bunny:** Custom services (`BunnyService`, `BunnyStreamService`) using `fetch` or HTTP client against Bunny APIs.
- **Email:** Nodemailer or similar behind `EmailService`; config-driven.

---

## 15. Development Workflow

### Feature Development Process

- **Typical flow:** Branch from `main` → implement in relevant modules → add guards/permissions as needed → run lint/test → open PR → review → merge to `main` → deploy via CI.

### Local Development Setup

- **Runtime:** Node 20; `npm install`, `npx prisma generate`, `npx prisma migrate dev`, optional `npm run seed`.
- **Env:** `.env` with `DATABASE_URL`, JWT secrets, Bunny and email config as needed.
- **Run:** `npm run start:dev`.
- **Tenant:** Use `local` (or configured) subdomain (e.g. `local.localhost:3000`); seed creates localhost tenant and owner.

### Development Practices

- Use **Prisma Studio** for DB inspection when needed.
- **Validation:** Add/update DTOs and `class-validator` rules for new endpoints.
- **Permissions:** Add `platform:*` or tenant-scoped permissions in seed; use `@RequirePermission` on new routes.
- **Tenant:** Ensure new queries are tenant-scoped unless explicitly platform-wide.

### Code Contribution Guidelines

- **Not formalized in repo.** Recommended: follow existing patterns, run lint/format, add tests for new behavior, update docs when changing APIs or deployment.

---

## 16. Known Limitations & Trade-offs

### Current Limitations

- **Enrollments / access codes:** Implemented but modules commented out in `AppModule`; enrollment logic used internally (e.g. learning access).
- **Plans / subscriptions:** Partially used (e.g. student limits, usage); full subscription UI and enforcement TBD.
- **E2E tests:** No `*.e2e-spec.ts` files yet.
- **Role resolution:** Some helpers (e.g. student role lookup) do not filter by `tenantId`; can be ambiguous with multiple tenants.
- **Logging:** Mix of `Logger` and `console.log`; no structured log format or log levels.
- **API versioning:** None; breaking changes would need a strategy.

### Architectural Trade-offs

- **Direct uploads:** Simpler and more scalable, but upload lifecycle and association logic are more involved; webhook dependency for video READY state.
- **Monolith:** Single Nest app; simpler ops, fewer network hops; scaling is horizontal duplication of the full API.
- **Tenant from host:** Simple mental model and DX; custom domains and multi-domain per tenant need extra work.

### Technical Debt

- **Console logging** in auth and tenant resolution to be replaced with Logger.
- **PermissionGuard** debug logs left in code.
- **Commented CORS** and tenant-guard-as-global in `main`/`AppModule`; production hardening partially deferred.
- **Duplicate or dead code** (e.g. unused `auth.config` `jwtExpiresIn`) can be cleaned up.

### Future Refactoring

- **Structured logging** and consistent Logger usage.
- **Remove debug logs** from guards and services.
- **Formalize tenant resolution** (custom domain, status checks) and document behavior.
- **Add E2E tests** for auth, learning, and upload flows.
- **Introduce API versioning** when making breaking changes.

---

## 17. Glossary

| Term | Definition |
|------|------------|
| **Tenant** | An academy or organization; isolation boundary. Identified by subdomain (and optionally custom domain). |
| **Subdomain** | Host prefix (e.g. `academy1` in `academy1.omnexa-learn.com`) used to resolve tenant. |
| **Platform** | Special tenant (`subdomain: platform`) for platform admins; cross-tenant management. |
| **RBAC** | Role-based access control; permissions are `resource:action` assigned to roles. |
| **Learning access** | Policy governing who can see courses/lessons: published + enrolled (students) or free preview (public). |
| **Upload association** | Linking a READY upload to User (avatar), Course (thumbnail), Lesson (video), or TenantTheme (logo). |
| **Bunny Storage** | Bunny.net object storage for images and files; signed URLs for direct upload. |
| **Bunny Stream** | Bunny.net video hosting and encoding; upload API + webhook for status. |
| **JWT** | JSON Web Token; used for access tokens. |
| **Refresh token** | Long-lived token stored hashed in DB; sent via httpOnly cookie; rotated on refresh. |
| **OWNER / INSTRUCTOR / STUDENT** | Default tenant roles. OWNER has broad permissions; INSTRUCTOR creates content and onboard students; STUDENT consumes content. |
| **PLATFORM_ADMIN** | Role in platform tenant with `platform:*` permissions. |
| **Prisma** | ORM used for PostgreSQL; schema in `prisma/schema.prisma`, client under `src/generated/client`. |
| **DTO** | Data transfer object; request/response shapes with validation (e.g. `class-validator`). |

### Acronyms and Abbreviations

- **API** – Application Programming Interface  
- **CDN** – Content Delivery Network  
- **CRUD** – Create, Read, Update, Delete  
- **CORS** – Cross-Origin Resource Sharing  
- **CSP** – Content Security Policy  
- **DB** – Database  
- **DI** – Dependency Injection  
- **DTO** – Data Transfer Object  
- **E2E** – End-to-end  
- **EGP / SAR** – Currencies (Egyptian Pound, Saudi Riyal)  
- **JWT** – JSON Web Token  
- **ORM** – Object-Relational Mapping  
- **RBAC** – Role-Based Access Control  
- **REST** – Representational State Transfer  
- **UI** – User Interface  
- **XSS** – Cross-Site Scripting  

---

*This document describes the **omnexa-academy-server** codebase as of the last review. For runbooks, env vars, and deployment steps, see `docs/DEPLOYMENT.md` and `docs/STORAGE_UPLOAD_API.md`.*

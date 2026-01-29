# Omnexa Learn - Frontend Responsibilities Overview

## Frontend Scope & Responsibilities

### What Frontend Owns

The frontend application is responsible for the complete user-facing layer of the Omnexa platform:

- **Presentation & UI Composition**: Page layouts, component rendering, route-based views
- **Client-Side Routing**: Subdomain-based navigation, protected routes, dynamic page resolution
- **UI State Management**: Theme preferences, form state, sidebar toggles, filter selections
- **API Integration Layer**: HTTP client configuration, request/response handling, data transformation
- **User Experience Flows**: Multi-step wizards, animated transitions, loading states, error boundaries
- **Tenant-Aware Navigation**: Context switching, template rendering, status-based routing

### What Is Intentionally Out of Scope

Backend responsibilities handled by the API layer:

- **Authentication Validation**: Token verification, session management, credentials validation
- **Authorization Enforcement**: Permission checks, role validation, resource access control
- **Data Integrity**: Business logic validation, referential integrity, transaction management
- **Tenant Isolation**: Database-level separation, data access restrictions, cross-tenant protection

### Frontend/Backend Boundaries

**Shared Contract:**
- Typed API payloads with Zod schemas
- Status enumerations (ACTIVE, PENDING, SUSPENDED)
- Role definitions (SUPER_ADMIN, TENANT_ADMIN, OWNER)
- Tenant-scoped request patterns (subdomain context headers)

The frontend performs UX-level access checks and guards but treats the backend as the source of truth for all authorization decisions.

## Platform Overview (Frontend Perspective)

Omnexa Learn is a multi-tenant SaaS platform enabling educational institutions and individual instructors to operate branded learning experiences under isolated subdomains. Each tenant receives a complete white-label environment with customizable templates, independent branding, and full administrative control.

### Frontend's Core Responsibilities

1. **Public Acquisition**: Self-service registration flows with multi-step wizards
2. **Tenant Experiences**: Subdomain-based landing pages, dashboard interfaces, course management
3. **Platform Administration**: Tenant management UI, activation workflows, system oversight
4. **Cross-Tenant Isolation**: URL-based context switching without state leakage

### Domain Structure

- **Main Domain** (`omnexa.com`): Platform administration, public signup, marketing pages
- **Tenant Subdomains** (`{tenant}.omnexa.com`): Isolated tenant landing pages and dashboards
- **Internal Routes**: Middleware-rewritten paths transparent to end users

## Frontend Architecture

### App Router & Route Groups

The application uses Next.js App Router with three primary route groups:

**`(platform)` Group**: Platform administration routes
- `/admin/login` - Platform admin authentication
- `/admin/dashboard` - System-wide analytics
- `/admin/tenants` - Tenant management and activation
- `/admin/tenants/[id]` - Individual tenant details and actions

**`(public)` Group**: Unauthenticated public routes
- `/signup` - Multi-step tenant registration wizard
- `/signup/step-[n]` - Individual registration steps

**`(tenant)` Group**: Tenant-scoped authenticated routes
- `/` - Dynamic landing page (template-based)
- `/login` - Tenant-specific authentication
- `/pending` - Account awaiting activation
- `/suspended` - Account suspension notice
- `/dashboard/*` - Full tenant dashboard suite

### Feature-Based Structure

Code is organized by domain, not by technical layer:

```
src/
├── app/                    # Next.js routes (organized by group)
├── components/             # Feature-specific components
│   ├── auth/              # Authentication UI
│   ├── courses/           # Course management
│   ├── signup/            # Registration wizard
│   ├── tenant/            # Tenant-specific components
│   └── ui/                # Shared design system components
├── hooks/                 # Custom React hooks per feature
├── stores/                # Zustand state stores
├── lib/                   # Utilities, API clients, helpers
└── types/                 # TypeScript definitions
```

### Middleware & Routing

Middleware handles subdomain-based routing at the edge:

1. **Subdomain Extraction**: Parse hostname to identify tenant context
2. **Tenant Validation**: Verify tenant exists (currently mocked, designed for API integration)
3. **URL Rewriting**: `academy.omnexa.com/` → `/tenant/academy` (internal only, browser URL unchanged)
4. **Route Protection**: Block direct access to internal routes (`/template-1/*`, `/tenant/*`)

### Dynamic Tenant Route Resolution

The `/tenant/[slug]/page.tsx` route serves as the universal tenant entry point:

1. Receives tenant slug from middleware rewrite
2. Fetches tenant configuration (template selection, branding, theme)
3. Resolves template component from registry
4. Renders with tenant-specific data

### Template Registry System

Templates are registered in `src/app/templates/index.tsx` and never exposed to users:

- Template selection driven by tenant configuration
- Templates receive tenant data as props
- Dynamic import support for code splitting
- Protected by middleware (no direct URL access)

## Multi-Tenant Strategy

### Subdomain Detection

Subdomain extraction supports local development and production environments:

**Local**: `academy.localhost:3000` → `academy`  
**Production**: `academy.omnexa.com` → `academy`  
**Future**: Custom domains with CNAME mapping

### Middleware Rewriting Flow

```
User Request: academy.omnexa.com/courses
       ↓
Middleware: Extract "academy" subdomain
       ↓
Validate: Check tenant existence
       ↓
Rewrite: /tenant/academy (internal route)
       ↓
Browser: URL remains academy.omnexa.com/courses
```

### Tenant Context in API Requests

The Axios client automatically injects tenant context:

- **Subdomain Header**: Extracted from current URL
- **Authorization Header**: Bearer token from cookies
- **Base URL Resolution**: Dynamic per tenant (designed for future multi-region support)

All API requests carry tenant identity, enabling backend to enforce data isolation.

### Template Resolution Per Tenant

Each tenant selects a landing page template during registration:

- Selection stored in tenant configuration
- Frontend fetches config and resolves template component
- Templates are pure presentation components receiving tenant data
- No template identifiers in public URLs

## Authentication & Authorization (Frontend)

### Login/Register Flows

**Platform Admin Login** (`/admin/login`):
- Email/password authentication
- Role validation (SUPER_ADMIN only)
- Redirect to admin dashboard

**Tenant Registration** (`/signup`):
- Multi-step wizard (basic info → account type → platform setup → template selection)
- Creates account with PENDING status
- Form state persisted to localStorage for recovery

**Tenant Login** (`/login`):
- Subdomain-scoped authentication
- Status-based redirect (ACTIVE → dashboard, PENDING → pending page, SUSPENDED → suspended page)
- Role-based access (TENANT_ADMIN, OWNER)

### Token Storage Strategy

**Access Token**: Stored in cookies (non-httpOnly, frontend-managed)
- Path: `/`
- Max-Age: 7 days
- Secure: `true` in production
- SameSite: `lax`

**User/Role/Tenant Data**: Stored in localStorage via Zustand persistence
- Auth store: User object + role with permissions
- Tenant store: Full tenant configuration including theme

**Authorization Header**: Axios interceptor reads token from cookie and attaches to all requests

### Tenant Status Handling

Three status states control access:

- **ACTIVE**: Full dashboard access, all features enabled
- **PENDING**: Restricted to pending page, awaiting admin activation
- **SUSPENDED**: Restricted to suspended page with support contact options

Status enforcement occurs at multiple layers:
1. Middleware (initial routing)
2. Layout guards (component-level checks)
3. API responses (backend validation)

### Route Protection

**Middleware-Level**: Blocks unauthenticated access to protected route groups  
**Layout-Level**: Dashboard layout validates authentication and ACTIVE status  
**Component-Level**: Error boundaries catch unauthorized access attempts

## State & Data Management

### Zustand Responsibilities

Client-side state management for UI concerns:

**Auth Store** (`auth-store.ts`):
- Current user object (id, email, name)
- User role with permissions array
- Authentication status flags
- Login/logout actions
- Persisted to localStorage

**Tenant Store** (`tenant-store.ts`):
- Current tenant configuration
- Tenant branding (logo, colors, theme)
- Selected template identifier
- Account type and status
- Persisted to localStorage

**Signup Store** (`signup-store.ts`):
- Multi-step form data
- Current step tracking
- Progress recovery
- Persisted for wizard state recovery

**UI Store** (`ui-store.ts`):
- Sidebar collapse state
- Theme preference (light/dark)
- Language selection (EN/AR)
- Non-persisted transient UI state

### React Query Responsibilities

Server state management for API data:

**Queries**:
- `useTenants()` - List all tenants (admin)
- `useCourses()` - Paginated courses with filters
- `useCourse(id)` - Single course details
- `useCurrentTenant()` - Fetch active tenant data

**Mutations**:
- `useLogin()` - Authentication
- `useSignup()` - Tenant registration
- `useCreateCourse()` - Course creation
- `useActivateTenant()` - Tenant activation (admin)

**Caching Strategy**:
- List queries: 30s stale time, 5min cache
- Detail queries: 1min stale time, 10min cache
- Automatic background refetch
- Optimistic updates for mutations

### Separation of Concerns

**UI State** (Zustand): What the user is currently interacting with  
**Server State** (React Query): What exists in the database

This separation prevents mixing ephemeral UI concerns with cacheable server data, enabling proper invalidation strategies and offline-capable experiences.

## UI & Design System

### shadcn/ui Component Library

All UI components built on shadcn/ui foundation:
- Accessible by default (WCAG 2.1 AA compliance)
- Radix UI primitives for complex interactions
- Full TypeScript support
- Composable component patterns

Core components: Button, Card, Dialog, Form, Input, Select, Table, Tabs, Badge, Dropdown Menu, Sidebar

### Theme System

Implemented with `next-themes`:

**Light Mode**: White backgrounds, slate text, blue/purple accents  
**Dark Mode**: Slate-950 backgrounds, slate-100 text, blue-400 accents  
**System Preference**: Auto-detection with `prefers-color-scheme`  
**Persistence**: localStorage with hydration-safe rendering

CSS custom properties enable seamless theme switching without layout shifts. All components use `dark:` Tailwind variants for dark mode styling.

### Multi-Language Support (EN/AR)

Full bilingual implementation with professional copy:

**Language Files**: `src/locales/en.ts`, `src/locales/ar.ts`  
**Translation Hook**: `useTranslation()` provides current locale and helper functions  
**RTL Support**: Automatic layout direction switching via `dir` attribute  
**Content Quality**: Native-level translations for both languages, avoiding literal translations

Special handling for URLs and technical fields (subdomains always LTR, even in Arabic UI).

### Responsive Design Approach

Mobile-first breakpoints:
- Base: < 640px (mobile)
- sm: ≥ 640px (tablet)
- md: ≥ 768px (small laptop)
- lg: ≥ 1024px (desktop)
- xl: ≥ 1280px (large desktop)

All interfaces adapt to screen size with touch-friendly targets (minimum 44x44px) and progressive enhancement patterns.

### Animation System

GSAP for sophisticated animations:

**Signup Wizard**: Entrance animations, step transitions, loading orchestration  
**Status Pages**: Entrance sequences, continuous floating animations, icon pulsing  
**Dashboard**: Micro-interactions, hover states, smooth transitions

Animation timing: 300ms for color transitions, 500-700ms for layout animations, reduced-motion media query support.

### Accessibility Standards

WCAG 2.1 AA compliance across all interfaces:
- Semantic HTML structure
- ARIA labels and roles
- Keyboard navigation support
- Screen reader compatibility
- Color contrast validation (4.5:1 for text, 3:1 for UI components)
- Focus indicators on all interactive elements

## Implemented Features (Current State)

### Tenant Dashboard

**Layout**: Collapsible sidebar navigation, dynamic header, themed footer  
**Navigation**: Dashboard, Courses, Students, Instructors, Landing Page, Billing, Settings  
**Profile Management**: User details, account settings, logout  
**Statistics**: Overview cards with trends and mini-charts

### Courses Management

**List View**: Tabbed filtering (All, Draft, Published), search, level filters  
**Course Cards**: Thumbnail, badges (level, status), price, creation date  
**Create Course**: Modal dialog with validation, fields (title, description, level, price, currency, thumbnail)  
**Course Details**: Full course page with instructor info, sections list, metadata sidebar  
**Empty States**: Context-specific messages for each tab and filter combination

**Implementation**: React Query for data, Zustand for UI filters, loading skeletons, error boundaries, accessibility features.

### Status Pages

**Pending Page** (`/pending`): Calm design, clock icon animation, approval process visualization  
**Suspended Page** (`/suspended`): Urgent design, alert icon, support contact options  
**404 Page** (`/not-found`): Friendly design, large animated 404, actionable suggestions

All status pages include:
- GSAP entrance animations
- Dark mode support
- Responsive layouts
- Theme toggle
- Professional copy in both languages

### Template System

**Template 1**: Clean professional design with hero section and feature cards  
**Template 2**: Modern gradient design with statistics and benefits section

Templates are:
- Registered in central registry
- Selected during tenant registration
- Protected from direct URL access
- Dynamic components receiving tenant props
- Designed for easy extension

### Multi-Step Signup

Four-step registration wizard:
1. Basic Information (name, email, password, phone)
2. Account Type Selection (Instructor vs Academy)
3. Platform Setup (subdomain, specialization, capacity)
4. Template Selection (visual previews)

**Technical Features**:
- Form state persistence across page reloads
- Step resolution on mount (returns to last completed step)
- GSAP animation orchestration
- Loading screen with animation delay
- Race-condition-free initialization
- Validation with Zod schemas
- Professional bilingual copy

### i18n Support

Complete English/Arabic implementation:
- Professional translations (not literal)
- RTL/LTR layout switching
- URL fields always LTR
- Context-specific placeholders
- Localized validation messages
- Smooth language toggle

## Development Standards

### Code Organization

**Feature-Based Structure**: Related components, hooks, and stores grouped by domain  
**Component Composition**: Small, focused components with single responsibilities  
**Custom Hooks**: Extract reusable logic (data fetching, form handling, animations)  
**Utility Functions**: Pure functions in `lib/` for transformations, formatting, validation

### Error Handling

Multi-layer approach:

1. **API Interceptor**: Global error handling, toast notifications for network errors
2. **React Query**: Per-query error states, retry logic, error callbacks
3. **Error Boundaries**: Catch React errors, display fallback UI, prevent full app crashes
4. **Form Validation**: Zod schemas with user-friendly error messages
5. **Component-Level**: Empty states, fallback content, graceful degradation

### Reusability Patterns

**Shared UI Components**: Design system components in `components/ui/`  
**Custom Hooks**: Data fetching (`use-courses.ts`), auth (`use-auth.ts`), animations (`useSignupAnimation.ts`)  
**API Client**: Single Axios instance with interceptors, shared across all requests  
**Type Definitions**: Centralized TypeScript types in `types/`, shared between features

### Accessibility Considerations

**Semantic HTML**: Proper element usage (nav, main, article, aside, header, footer)  
**ARIA Labels**: Descriptive labels on icons, buttons, and interactive elements  
**Keyboard Navigation**: Tab order, Enter/Space activation, Escape to close dialogs  
**Focus Management**: Visible indicators, focus trapping in modals, restore on close  
**Screen Readers**: Announcing dynamic content, live regions, descriptive link text

### Type Safety

Full TypeScript coverage:
- Strict mode enabled
- Interface-first design
- No `any` types (use `unknown` when type is genuinely unknown)
- Explicit return types on functions
- Zod for runtime validation with type inference

## Future Frontend Roadmap

### Planned Improvements

**Complete CRUD Operations**:
- Edit course functionality (form pre-population, update mutation)
- Delete course with confirmation dialog
- Publish/unpublish toggle
- Course sections management (add, edit, reorder, delete)
- Student enrollment management

**Performance Optimization**:
- Enable ISR (Incremental Static Regeneration) for tenant pages
- Implement edge caching for tenant configurations
- Route-level code splitting for heavy features
- Image optimization with WebP conversion and responsive srcsets
- Bundle size reduction (analyze and remove unused dependencies)

**Permissions & Roles Expansion**:
- Granular permission checks in UI (hide unavailable actions)
- Role-based component visibility
- Instructor-level permissions (create/edit own courses only)
- Student role implementation

### Pending Integrations

**Custom Domain Support**:
- Domain verification flow
- DNS configuration instructions
- SSL certificate automation
- Domain → tenant mapping

**Advanced Analytics Dashboard**:
- Student engagement metrics
- Course completion rates
- Revenue analytics
- Enrollment trends

**Real-Time Features**:
- WebSocket integration for live notifications
- Real-time student activity tracking
- Collaborative editing for instructors

### Scalability Considerations

**Backend Integration**: Replace mocked tenant config with API calls, implement proper error handling, add retry logic  
**Multi-Region Support**: Geolocation-based API routing, CDN for static assets, edge deployment  
**Caching Strategy**: Redis for tenant configs, edge caching for templates, service worker for offline support  
**Monitoring**: Error tracking (Sentry), performance monitoring (Vercel Analytics), user behavior tracking

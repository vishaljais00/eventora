# Wedding SaaS Platform

> A multi-tenant wedding management and digital invitation platform for couples, families, and wedding planners.

## 1. Project Overview

Build a SaaS platform where customers create and manage wedding websites using reusable templates. Each wedding has a unique public URL and QR code, multiple events, RSVP management, venue navigation, countdown, guest photo uploads, gallery, optional wedding music, and an administration dashboard.

The architecture must support multiple customer accounts, multiple weddings per account, multiple wedding administrators, and future subscriptions.

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React + Vite |
| UI | Tailwind CSS |
| Backend | Node.js + Vercel Functions |
| Database | TiDB Cloud |
| ORM / Query layer | Sequelize or lightweight SQL query layer |
| Media storage | Cloudflare R2 |
| Hosting | Vercel |
| Authentication | Secure HTTP-only cookie sessions |
| Version control | Git + GitHub |

Use one Vercel project initially for the frontend and API. Use Vercel's supported `api/` routing conventions. Do not assume local filesystem storage persists in production. Keep secrets on the server.

## 3. Suggested Monorepo Structure

```text
wedding-saas/
├── apps/
│   └── web/
│       ├── src/
│       │   ├── assets/
│       │   ├── components/
│       │   ├── layouts/
│       │   ├── pages/
│       │   ├── hooks/
│       │   ├── services/
│       │   ├── contexts/
│       │   ├── routes/
│       │   ├── utils/
│       │   └── styles/
│       └── package.json
├── api/
│   ├── auth/
│   ├── public/
│   ├── weddings/
│   ├── guests/
│   ├── uploads/
│   ├── platform/
│   └── lib/
├── packages/
│   └── shared/
│       ├── constants/
│       ├── validators/
│       ├── types/
│       └── utils/
├── database/
│   ├── migrations/
│   ├── seeds/
│   └── schema.sql
├── docs/
│   ├── architecture.md
│   ├── database.md
│   ├── api.md
│   └── deployment.md
├── .env.example
├── .gitignore
├── vercel.json
├── package.json
└── README.md
```

Evolve the structure when justified. Do not create empty modules without a purpose.

## 4. Multi-Tenant Architecture

The platform must be multi-tenant from the beginning.

```text
Platform
├── Customer A
│   ├── Wedding 1
│   └── Wedding 2
├── Customer B
│   ├── Wedding 3
│   └── Wedding 4
└── Customer C
    └── Wedding 5
```

One customer account can own multiple weddings. A wedding can have multiple administrators. Each wedding has independent settings, events, guests, RSVP records, and photos.

Public URL examples:

```text
yourdomain.com/w/rahul-weds-priya
yourdomain.com/w/amit-weds-neha
```

Wedding slugs must be unique. Do not expose database IDs in public URLs. Knowing a wedding ID or slug must never grant permission to modify it.

## 5. Roles and Permissions

### Platform Owner
- Manage customer accounts and all weddings.
- Manage templates, packages, subscriptions, and platform configuration.
- View platform analytics.
- Suspend or activate accounts.

### Account Owner / Customer
- Create and manage weddings within their account.
- Manage account members and wedding access.
- View account-level usage and billing information.

### Wedding Owner / Administrator
- Manage wedding details, events, guests, RSVPs, photos, and settings.
- Invite additional administrators according to their permissions.

### Guest
- View the public wedding website.
- Submit RSVP.
- View event details and venue directions.
- Upload photos within configured limits.
- View permitted gallery content.

All permissions must be enforced on the backend. Frontend route protection is only a usability feature, not a security boundary.

## 6. Core Product Features

### 6.1 Wedding Website
- Couple names and cover image.
- Wedding date and countdown.
- Family introduction.
- Multiple events.
- Venue details and map links.
- RSVP section.
- Photo gallery.
- Contact information.

The website must be mobile-first and responsive.

### 6.2 Templates
Initial templates:
1. Royal
2. Traditional
3. Modern

Templates must share a common wedding data model. Separate template presentation from business logic. Do not duplicate the entire application for each template.

### 6.3 Multiple Events
Example events: Engagement, Haldi, Mehendi, Sangeet, Wedding, Reception.

Each event supports:
- Name, description, date, start/end time.
- Venue name and address.
- Google Maps URL.
- Cover image.
- Display order.

Store dates and times consistently and retain the wedding's configured timezone.

### 6.4 RSVP
Guests can:
- Enter name and phone number.
- Confirm attendance.
- Select events they will attend.
- Specify accompanying guest count.
- Add an optional message.

Administrators can:
- View and filter responses.
- See event-wise attendance.
- Export RSVP data.

Validate all input on the backend. Consider duplicate submissions and define an explicit RSVP update policy.

### 6.5 QR Code
Each wedding has a QR code pointing to its public wedding URL. Generate it from the URL when practical rather than storing redundant copies.

### 6.6 Guest Photo Uploads
Initial Memories package assumptions:
- Maximum 5 photos per guest (package-configurable).
- Maximum 5 MB per image.
- JPG, JPEG, PNG, WebP.
- Associate each photo with the correct wedding and, optionally, event.
- Store objects in Cloudflare R2 and metadata in TiDB.

Enforce quotas on the backend. Do not trust browser counters. Use short-lived presigned upload URLs. Verify authorization, object ownership, file size, content type and actual uploaded object before accepting metadata.

For a meaningful per-guest limit, use a durable guest identity mechanism such as a unique invitation/upload token or verified phone flow. A resettable browser cookie alone is not reliable identity.

### 6.7 Gallery
- Wedding-wide and event-wise views.
- Responsive image grid and image preview.
- Upload timestamp and guest association where appropriate.
- Administrative moderation and deletion.
- Private R2 storage by default; serve images through controlled access or an intentionally configured delivery layer.

### 6.8 Countdown
Calculate from the wedding's configured date and timezone. Do not hardcode wedding dates in reusable components.

### 6.9 Wedding Music

Allow each wedding to configure an optional song that guests can play while viewing the invitation website.

Initial functionality:
- One configurable background song per wedding for the first release.
- Visible play and pause controls that work well on mobile.
- Display the song title and artist when available.
- Allow guests to mute or stop playback.
- Music is optional; the website must work fully when music is disabled.
- Let the wedding owner/admin choose from platform-approved tracks or upload audio they have the rights to use.
- Store uploaded audio in Cloudflare R2 and track metadata in TiDB.
- Configure allowed audio formats, maximum file size, and maximum duration.
- Show a graceful fallback if the audio cannot load.

Browser and accessibility rules:
- Do not force autoplay with sound. Modern browsers commonly block it.
- Start playback only after a clear guest action, such as pressing a Play Music control.
- Do not repeatedly prompt guests to enable music.
- Respect the guest's pause/mute choice during the visit.
- Keep controls accessible, keyboard-operable, and clearly labelled.
- Do not make music necessary to understand or use the invitation.

Copyright and licensing:
- Do not bundle or provide copyrighted commercial songs unless the platform has the required rights or license.
- Require customers to confirm they own the rights or have permission to use uploaded audio.
- Provide a way to replace/remove tracks and handle valid copyright complaints.
- Do not scrape, download, or re-host songs from YouTube, Spotify, or other streaming services.
- Treat any future streaming-service integration as a separate feature and follow that provider's playback and licensing rules.

## 7. Database Design

Use a relational database. Initial candidate tables:

| Table | Purpose |
|---|---|
| users | User accounts |
| customer_accounts | Customer or planner accounts |
| account_members | Account-level membership |
| templates | Available website templates |
| weddings | Wedding records |
| wedding_members | Wedding-level roles |
| wedding_settings | Wedding configuration |
| wedding_events | Wedding functions |
| guests | Guest records or identities |
| rsvps | RSVP submissions |
| guest_upload_sessions | Guest upload authorization and quotas |
| photos | Uploaded photo metadata |
| wedding_music | Per-wedding audio track metadata and playback settings |
| subscription_plans | Package definitions |
| subscriptions | Customer subscriptions |
| payments | Payment records |
| invitations | Administrator invitations |

Database rules:
- Use primary keys, foreign keys, unique constraints, and appropriate indexes.
- Use migrations for every schema change.
- Use transactions for related multi-record operations.
- Store timestamps consistently.
- Never store image binaries in relational tables.
- Maintain explicit tenant/account ownership relationships.
- Review deletion and retention behavior before adding cascade deletes.

Every tenant-specific operation must establish tenant context and verify authorization before accessing or changing records.

## 8. Backend API Organization

Logical API areas:

```text
/api
├── auth/       # register, login, logout, session
├── public/     # public wedding, events, RSVP, gallery and music metadata
├── weddings/   # create, update, details, archive/delete
├── guests/     # list, create, export
├── uploads/    # initiate, complete, delete for authorized media
├── platform/   # accounts, templates, analytics
└── lib/        # db, auth, permissions, storage, validation
```

This is a logical organization, not a promise that every nested folder automatically maps to a route. Follow Vercel's actual function-routing conventions.

API standards:
- Consistent response format and HTTP status codes.
- Validate every external input.
- Use parameterized SQL.
- Centralize error handling where practical.
- Keep database access out of frontend components.
- Never return secrets, stack traces, or raw database errors.
- Paginate list endpoints.
- Rate-limit public and authentication endpoints.

Example:

```json
{
  "success": true,
  "message": "Wedding created successfully",
  "data": {}
}
```

## 9. Authentication and Security

1. Use secure, HTTP-only cookies for sessions.
2. Never store session tokens in localStorage.
3. Hash passwords with a suitable password-hashing algorithm.
4. Enforce authorization on the server for every protected operation.
5. Prevent cross-tenant data access.
6. Validate and sanitize all external input.
7. Use parameterized queries to prevent SQL injection.
8. Apply CSRF protection where applicable to cookie-authenticated requests.
9. Configure restrictive CORS policies.
10. Rate-limit login, RSVP, and upload authorization endpoints.
11. Never expose server environment variables to the frontend.
12. Keep R2 credentials server-side.
13. Validate file size, format, authorization, and uploaded object.
14. Prevent unauthorized photo access and deletion.
15. Do not log passwords, session tokens, or unnecessary guest personal data.

## 10. Cloudflare R2 Storage and Upload Flows

Use Cloudflare R2 for wedding cover images, event images, guest uploads, gallery images, and authorized wedding audio.

### Guest photo upload flow

1. Guest requests upload authorization.
2. Backend validates wedding and guest identity/authorization.
3. Backend checks package quota and rate limits.
4. Backend creates a short-lived presigned URL and server-generated object key.
5. Browser uploads directly to R2.
6. Backend verifies the uploaded object and its metadata.
7. Backend records photo metadata in TiDB.
8. Gallery API exposes only photos permitted by wedding settings.

Never allow unlimited anonymous uploads. Never expose R2 secret keys to the browser.

### Wedding audio flow

1. Wedding owner/admin selects an approved track or requests an audio upload.
2. Backend verifies wedding membership and the relevant package entitlement.
3. For uploads, backend validates file size, allowed audio format, duration where practical, and upload authorization.
4. Backend creates a short-lived presigned URL and server-generated object key.
5. Browser uploads the audio directly to R2.
6. Backend verifies the uploaded object and records its metadata in `wedding_music`.
7. Public wedding API returns only the playback information needed by the guest website.

Keep audio objects private by default unless a deliberate, secured delivery strategy is configured. Do not expose storage credentials or accept arbitrary third-party audio URLs without validation and a clear security policy.

## 11. Pricing and Subscription Architecture

Initial proposed family packages (business assumptions; validate before launch):

| Package | Proposed Price | Main Features |
|---|---:|---|
| Essential | ₹999 | Website, templates, events, countdown, RSVP |
| Memories | ₹1,999 | Essential + photo uploads and gallery |
| Premium | ₹3,499 | Advanced features, higher upload allowance, analytics, more administrators |

Planner subscriptions:

| Package | Proposed Price |
|---|---:|
| Professional | ₹9,999/year |
| Studio | ₹19,999/year |
| Enterprise | ₹39,999+/year |

Rules:
- Package limits and feature entitlements must be configurable.
- Enforce entitlements on the backend.
- Track subscription status, renewal and expiry.
- Keep payments separate from subscription state.
- Design for add-ons, but defer full billing implementation until the core product works.
- Do not treat these proposed prices as validated market pricing.

## 12. Development Roadmap

### Phase 1 — Foundation
- Initialize monorepo and package scripts.
- Configure React + Vite and Tailwind.
- Configure Vercel functions.
- Configure TiDB connectivity.
- Configure R2 storage.
- Add `.env.example`.
- Set up migrations and shared utilities.
- Verify local development and deployment baseline.

### Phase 2 — Authentication and Accounts
- Registration, login, logout.
- Session handling.
- Customer accounts and membership.
- Backend authorization and tenant isolation.

### Phase 3 — Wedding Management
- Create and edit weddings.
- Unique slug generation.
- Wedding settings.
- Wedding administrator membership.
- Template selection.

### Phase 4 — Public Wedding Website
- Royal, Traditional and Modern templates.
- Public landing page.
- Countdown and event sections.
- Venue/map links.
- QR code.

### Phase 5 — RSVP
- RSVP form and API.
- Guest records and event attendance.
- Wedding admin RSVP dashboard.
- Export functionality.

### Phase 6 — Photo Uploads
- Guest upload authorization.
- Presigned R2 uploads.
- Backend quota enforcement.
- Photo metadata and gallery.
- Moderation and deletion.

### Phase 6B — Wedding Music
- Add per-wedding music configuration and metadata.
- Add approved track selection or authorized audio upload.
- Implement secure audio storage and delivery.
- Add accessible play/pause/mute controls.
- Test browser autoplay restrictions, mobile playback, and fallback behavior.

### Phase 7 — Platform Administration
- Platform owner dashboard.
- Customer and wedding management.
- Template management.
- Basic analytics.

### Phase 8 — Commercial Features
- Subscription plans and payment gateway.
- Package enforcement and add-ons.
- Planner accounts and usage tracking.

### Phase 9 — Production Readiness
- API and authorization tests.
- Tenant-isolation tests.
- Upload and quota tests.
- Mobile responsiveness and accessibility.
- Performance and security review.
- Deployment verification, backups and operational monitoring.

## 13. Mandatory Rules for AI Coding Assistants

These instructions apply whenever an AI assistant works in this repository.

### Rule 1 — Understand Before Coding
- Inspect the repository and relevant files first.
- Read existing implementation and package dependencies.
- Check existing database models and migrations.
- Reuse established components and utilities.
- Do not rewrite working code without a clear reason.

### Rule 2 — Do Not Overengineer
- Implement only what the current milestone needs.
- Do not introduce microservices without a demonstrated need.
- Avoid unnecessary dependencies and premature abstractions.
- Prefer simple, maintainable solutions.

### Rule 3 — Deliver Working Implementations
When asked to implement a feature, include the necessary frontend, API, validation, error handling, loading/empty states, database migration and setup instructions. Do not present pseudocode as completed implementation.

### Rule 4 — Preserve Existing Functionality
- Do not remove features without approval.
- Check usage before changing routes or shared interfaces.
- Avoid unnecessary schema changes.
- Explain breaking changes before implementing them.

### Rule 5 — Database Discipline
- Use migrations for all schema changes.
- Never silently modify production data.
- Never drop tables or columns without explicit approval.
- Use transactions for related operations.
- Add indexes for important queries and relationships.

### Rule 6 — Multi-Tenant Security (Non-Negotiable)
- Every tenant-owned record must have an explicit ownership relationship.
- Every private operation must verify account or wedding membership.
- Never trust tenant IDs supplied by the browser as authorization.
- Derive user identity and access from the authenticated session.
- Verify access before reading, changing, or deleting tenant data.
- Test cross-tenant access attempts.

### Rule 7 — Frontend Standards
- Use reusable, focused components.
- Keep API calls in service modules.
- Separate presentation from business logic.
- Use consistent naming.
- Make pages responsive and accessible.
- Provide loading, error, empty, and success states.
- Avoid unnecessary prop drilling.

### Rule 8 — Backend Standards
- Separate business logic from route handlers.
- Validate every external input.
- Use parameterized SQL.
- Use consistent API responses.
- Centralize error handling where practical.
- Do not expose stack traces or database internals.
- Add authorization to every protected endpoint.

### Rule 9 — Environment Variables
- Never hardcode database credentials, session secrets, R2 keys, API secrets, or payment credentials.
- Maintain `.env.example` with placeholder values.
- Never commit `.env` or real secrets.
- Keep server-only variables out of client bundles.

### Rule 10 — Upload Safety
- Enforce file size and allowed content types.
- Apply separate, configurable validation limits for image and audio uploads.
- Do not add copyrighted music assets unless usage rights are confirmed.
- Do not trust file extensions alone.
- Use server-generated object keys.
- Enforce per-guest and per-package quotas on the backend.
- Validate audio uploads and enforce audio duration/size limits.
- Never expose storage credentials.
- Prevent unauthorized object access and deletion.

### Rule 11 — Code Quality
- Use meaningful names and readable functions.
- Avoid duplicated business logic.
- Remove unused imports and dependencies.
- Do not suppress errors without a valid reason.
- Comment complex decisions, not obvious code.
- Keep shared types and validation schemas consistent.

### Rule 12 — Testing
Before declaring a feature complete, test:
- The normal workflow.
- Invalid and missing input.
- Unauthenticated and unauthorized access.
- Cross-tenant access attempts.
- Error and retry scenarios.
- Mobile behavior where relevant.
- Database changes and existing functionality.

### Rule 13 — Explain Every Change
After implementation, summarize:
1. What was implemented.
2. Files created or modified.
3. Database migrations.
4. API endpoints added or changed.
5. Required environment variables.
6. How to run and test it.
7. Known limitations.

### Rule 14 — Work in Small Milestones
- Do not generate the entire SaaS in one response.
- Implement and verify one milestone at a time.
- Do not claim a milestone is complete until it has been tested.
- Plan ahead when useful, but keep implementation scope focused.

### Rule 15 — Ask Before Major Decisions
Get approval before:
- Changing the technology stack or database.
- Changing tenant or authentication architecture.
- Introducing a new paid service.
- Performing destructive database changes.
- Adding a major dependency or architectural pattern.

For minor choices, use sensible defaults and explain them.

## 14. MVP Priorities

### First release — Must have
- Authentication and customer accounts.
- Wedding creation and management.
- Three templates.
- Unique public wedding URLs.
- Multiple events.
- RSVP.
- Maps and countdown.
- QR codes.
- Guest photo uploads and gallery.
- Optional wedding music with guest-controlled playback.
- Basic wedding administration.

### Later releases
- Subscription payments.
- Planner dashboard.
- White-label functionality and custom domains.
- Advanced analytics.
- Seating arrangements and check-in.
- WhatsApp reminders.
- AI photo discovery.
- Advanced guest management.

Do not build later-release features before the core product works reliably.

## 15. Initial Repository Setup Instructions

When beginning work:
1. Inspect the repository and confirm the environment.
2. Create the monorepo structure and package scripts.
3. Configure the frontend and Vercel API.
4. Configure database connectivity.
5. Create only the initial required schema and migrations.
6. Configure Cloudflare R2.
7. Document environment variables.
8. Verify local development.
9. Add a basic health-check endpoint and test it.
10. Commit the working foundation.

Do not generate every page, API, and database table immediately. Start with the foundation and verify it runs.

## 16. Definition of Done

A feature is complete only when:
- The frontend works.
- The backend works.
- Database integration works where required.
- Validation and authorization work.
- Error handling is implemented.
- Responsive behavior is verified.
- Relevant tests pass.
- Documentation is updated.

A visible UI alone does not mean a feature is complete.

## 17. Project Principles

Always prioritize:
1. Security over convenience.
2. Tenant isolation over shortcuts.
3. Maintainability over clever code.
4. Working functionality over mockups.
5. Mobile-first user experience.
6. Controlled infrastructure costs.
7. Incremental development.
8. Reusable architecture without unnecessary complexity.

**Goal:** Build a secure, maintainable wedding SaaS product that can start small and grow commercially without requiring a complete architectural rewrite.

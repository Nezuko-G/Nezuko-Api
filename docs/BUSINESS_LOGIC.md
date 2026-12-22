# Nezuko API — Business Logic Reference

> This document is a full implementation-level description of the business logic in `Nezuko-Api`, extracted from the source code (routes, controllers, services, repositories, validations, middleware, Prisma schema, translation files and configuration).
>
> **Source of truth:** the code in this repository. Where the `README.md` disagrees with the code, the code behavior is documented here and the discrepancy is called out in the "Known Gaps, Bugs and Security Observations" section.

## Table of Contents

1. [Purpose and Scope](#1-purpose-and-scope)
2. [System Overview](#2-system-overview)
3. [Runtime, Middleware, Startup and Deployment](#3-runtime-middleware-startup-and-deployment)
4. [Configuration and Environment](#4-configuration-and-environment)
5. [Global HTTP Behaviour and Cross-Cutting Rules](#5-global-http-behaviour-and-cross-cutting-rules)
6. [Authentication, Authorization and RBAC](#6-authentication-authorization-and-rbac)
7. [Data Model](#7-data-model)
8. [Module-by-Module Business Logic](#8-module-by-module-business-logic)
   - [8.1 Auth](#81-auth)
   - [8.2 Super Admin](#82-super-admin)
   - [8.3 Company and Settings](#83-company-and-settings)
   - [8.4 Employees and Documents](#84-employees-and-documents)
   - [8.5 Departments](#85-departments)
   - [8.6 Leave Requests](#86-leave-requests)
   - [8.7 Attendance](#87-attendance)
   - [8.8 Timesheets](#88-timesheets)
   - [8.9 Assets and Custody](#89-assets-and-custody)
   - [8.10 Insurance](#810-insurance)
   - [8.11 Projects and Tasks](#811-projects-and-tasks)
   - [8.12 Payroll](#812-payroll)
   - [8.13 Reports](#813-reports)
   - [8.14 Dashboard](#814-dashboard)
   - [8.15 Chatbot](#815-chatbot)
   - [8.16 Notifications](#816-notifications)
   - [8.17 Booking Demo Requests](#817-booking-demo-requests)
9. [State Machines and Lifecycle Rules](#9-state-machines-and-lifecycle-rules)
10. [Background Jobs and Scheduled Logic](#10-background-jobs-and-scheduled-logic)
11. [Invariants and Business Rule Catalogue](#11-invariants-and-business-rule-catalogue)
12. [Known Gaps, Bugs, Security Observations and README Discrepancies](#12-known-gaps-bugs-security-observations-and-readme-discrepancies)

---

## 1. Purpose and Scope

Nezuko API is a multi-tenant HR management backend. It provides:

- Tenant/company onboarding and configuration.
- Authentication for tenant users and super administrators.
- Employee records and employee documents.
- Departments and reporting hierarchy.
- Leave request creation, review and cancellation.
- Attendance marking with optional geofencing and location checks.
- Timesheets with late/early/overtime calculations.
- Asset inventory, assignment, custody history, transfer, retirement and depreciation.
- Insurance plans, enrollment, dependents, cost preview and coverage reporting.
- Projects, tasks and sub-tasks with progress and overdue reporting.
- Payroll runs, entries, incentives, payslips and payroll summaries.
- Role-based dashboard overview.
- Analytics/report generation, preview, CSV/PDF export and export history.
- AI HR assistant (Gemini) with tool calls and session history.
- In-app notifications, including a task deadline background check.
- Public demo-booking requests and super-admin review.

The API is exposed under `/api/v1`, apart from the root health endpoint `GET /health`.

---

## 2. System Overview

### 2.1 Technology Stack

- **Runtime:** Node.js with TypeScript, ESM modules.
- **Web framework:** Express 5.
- **Database:** PostgreSQL.
- **ORM:** Prisma 7 using `@prisma/adapter-pg`.
- **Authentication:** JWT (`jsonwebtoken`), carried primarily in an HTTP-only cookie named `jwt`; Bearer tokens are also accepted by the user auth middleware.
- **Password hashing:** bcrypt (cost factor 10).
- **Validation:** Joi with a custom `validate` middleware.
- **File uploads:** Multer memory storage; Cloudinary for asset/document/logo storage.
- **AI:** Google Gemini via `@google/genai`, model `gemini-3.1-flash-lite`.
- **PDF generation:** PDFKit.
- **Internationalization:** i18next / i18next-http-middleware, locales `en` and `ar` (English default).
- **Security/utility middleware:** Helmet, CORS, compression, cookie-parser, hpp, morgan, express-timeout (50 seconds).
- **Deployment:** standard Node server or Vercel serverless entry (`src/vercel-entry.ts` compiled with esbuild to `api/index.js`).

### 2.2 Inventory

- **17 API modules:** `asset`, `attendance`, `auth`, `booking-demo-request`, `chatbot`, `company`, `dashboard`, `department`, `employee`, `insurance`, `leave-request`, `notification`, `payroll`, `project`, `reports`, `super-admin`, `timesheet`.
- **23 Prisma models:** `SuperAdmin`, `Tenant`, `CompanySettings`, `AttendanceSettings`, `User`, `Department`, `EmployeeDocument`, `DemoRequest`, `LeaveRequest`, `Timesheet`, `InsurancePlan`, `InsuranceEnrollment`, `InsuranceDependent`, `ChatSession`, `ChatMessage`, `Asset`, `AssetCustody`, `Project`, `Task`, `PayrollRun`, `PayrollEntry`, `Incentive`, `Notification`.
- **20 Prisma enums:** `Plan` (unused), `UserRole`, `LeaveStatus`, `TimesheetStatus`, `Gender`, `EmployeeStatus`, `InsurancePlanType`, `DependentRelation`, `PayrollStatus`, `IncentiveType`, `MessageRole`, `EmployeeCount`, `Interest`, `AssetStatus`, `AssetCondition`, `ProjectStatus`, `TaskStatus`, `TaskPriority`, `NotificationType`, `NotificationPriority`.
- **Migrations:** 16 migration directories, from `20260413102416_init` to `20260627101035_add_notifications`.
- **Locales:** `src/locales/en.json`, `src/locales/ar.json`.

### 2.3 Module Mounting Map

All routes below are prefixed by `/api/v1` unless stated otherwise.

| Module | Base path under `/api/v1` | Mount notes |
|---|---|---|
| Auth | `/auth` | User authentication |
| Super Admin | `/super-admin` | Super-admin login/logout |
| Booking Demo Request | `/booking-demo-request` | Public create, super-admin list |
| Insurance | `/` | Route paths start with `/insurance-plans` and `/insurance-enrollments` |
| Company | `/company` | Company profile, settings, attendance settings, logo |
| Employee | `/employee` | Employees and employee documents |
| Leave Requests | `/leave-requests` | Leave creation/review/cancel |
| Department | `/department` | Department CRUD |
| Asset | `/asset` | Assets, custody, depreciation |
| Project | `/project` | Projects, tasks, sub-tasks |
| Timesheets | `/timesheets` | Timesheet CRUD, review, overtime report |
| Attendance | `/attendance` | Location marking and attendance lists |
| Payroll | `/payrolls` | Payroll runs, entries, incentives, summary |
| Reports | `/reports` | Report generation, preview, exports, history |
| Dashboard | `/dashboard` | Overview endpoint |
| Chatbot | `/chatbot` | AI chatbot message, sessions, config |
| Notifications | `/notifications` | User/super-admin notification centre |

Ordering in `GlobalRouter`: `/super-admin`, `/auth`, `/booking-demo-request`, `/` (insurance), `/company`, `/employee`, `/leave-requests`, `/department`, `/asset`, `/project`, `/timesheets`, `/attendance`, `/payrolls`, `/reports`, `/dashboard`, `/chatbot`, `/notifications`.

---

## 3. Runtime, Middleware, Startup and Deployment

### 3.1 Application Middleware Pipeline (`src/app.ts`)

`NODE_ENV` is defaulted to `"production"` if unset, with a warning. `trust proxy` is set to `1`.

Request processing order:

1. **Node environment default/warning.**
2. **Proxy trust:** `app.set("trust proxy", 1)`.
3. **Helmet:** CSP and HSTS with `maxAge: 31536000`, `includeSubDomains: true`, `preload: true`.
4. **Manual security headers:** `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection`, removal of `X-Powered-By`.
5. **CORS:**
   - Originates allowed from comma-separated `ALLOWED_ORIGINS`.
   - Credentials enabled.
   - Requests without an `Origin` header are always allowed.
6. **Request timeout:** 50 seconds.
7. **Body parsers:** JSON and URL-encoded, limit `10kb`.
   - A raw body capture is configured only for URLs containing `/webhook`; no webhook feature uses it.
8. **Cookie parser.**
9. **i18n initialization.**
   - Aliases: `req._t = req.__`, `req._tn = req.__n`, `res._t`, `res._tn`.
10. **HTTP parameter pollution protection (`hpp`)** with whitelist `["filter", "sort"]`.
11. **Morgan logging** (`dev` in development, `combined` otherwise).
12. **Compression.**
13. **Mounted API router:** `/api/v1` → `GlobalRouter`.
14. **Timeout guard** (request timeout handling).
15. **Health endpoint:** `GET /health` returns:
    ```json
    { "status": "OK", "timestamp": "<current timestamp>", "uptime": "<process uptime>" }
    ```
16. **404 handler:** throws `NotFoundError("Route <originalUrl> not found")`.
17. **Global error handler.**

### 3.2 Global Error Handler

- HTTP status: `err.statusCode || 500`.
- Message is translated via `req._t` when the translation result differs from the original message.
- Response shape:
  ```json
  {
    "status": "<status/code>",
    "message": "<translated message>",
    "code": "<optional error code>",
    "errors": "<optional error data>"
  }
  ```
- `code` is populated from `err.code`; `errors` is populated from `err.data`.
- Prisma errors and Multer errors are not specially mapped and become **HTTP 500** with the raw error message.
- Validation errors returned by the `validate` middleware use HTTP 400 with the first Joi error key translated.

### 3.3 Error Classes (`src/shared/errors/errors.ts`)

- 17 concrete HTTP error classes spanning 400–504.
- `BadRequestError` and `ForbiddenError` additionally accept `code` and `data`.
- `HttpError` is abstract and not used directly.
- Common domain errors use classes such as `NotFoundError`, `BadRequestError`, `ConflictError`, `ForbiddenError`, `UnauthorizedError`, etc.

### 3.4 Validation Middleware (`validate.middleware.ts`)

- Validates **only `req.body`**.
- Uses `abortEarly: true`, so only the first validation error is returned.
- Replaces `req.body` with the Joi-validated value.
  - Unknown fields are stripped.
  - Trim/lowercase/default transformations configured in Joi schemas are applied.
- Returns HTTP 400 with the first error's key translated through i18n.
- **Important consequence:** `validate(...)` placed on `GET` routes still validates `req.body`, not `req.query`. Therefore query parameters are not actually validated or normalized by these middleware declarations.

### 3.5 Server Startup (`src/server.ts`)

- Starts after `prisma.$connect()` succeeds; on connection failure, logs and exits with code 1.
- On startup, schedules/runs `notificationService.checkTaskDeadlines()` immediately and then every 24 hours.
- `SIGINT` / `SIGTERM`: disconnect Prisma and exit with code 0.
- Port normalization helper.
- Handles `EACCES` and `EADDRINUSE` startup errors.

### 3.6 Vercel Deployment

- `npm run build:vercel` runs esbuild on `src/vercel-entry.ts` producing `api/index.js`.
- `vercel.json` rewrites all routes to `/api/index`.
- The generated `api/index.js` bundle is checked into the repository.

### 3.7 Build and Scripts

- `dev`: `tsx watch` on the server.
- `build`: `prisma generate && tsc`.
- `build:vercel`: esbuild serverless bundle.
- `start`: runs the built server.
- The static landing page at `public/index.html` is **not served** by the Express app (no static middleware is configured).

### 3.8 i18n Configuration

- Supported locales: `en`, `ar`.
- Default language: `en`.
- Language detection order includes query parameter `lang` and cookie `lang`.
- `autoReload: true`, `objectNotation: true`.
- Locale directory resolution tries:
  1. bundled `../../src/locales`
  2. `../../locales`
  3. cwd `src/locales`
  4. cwd `locales`
- Namespaces include `auth`, `employee`, `leave_request`, `timesheet`, `insurance`, `project`, `task`, `payroll`, `company`, `booking_demo_request`, `reports`, `middleware`, `Department`, `attendance`, `asset`, `dashboard`, `chatbot`, `validation`, `notification`.
- The notification trigger helper hardcodes English locale `"en"` when translating notification templates, so notification titles/messages are always stored in English regardless of the requesting user's language.

### 3.9 Uploads

- Multer memory storage.
- File size limit: **5 MB**.
- Allowed MIME types: `image/jpeg`, `image/png`, `application/pdf`.
- Invalid MIME produces an English `BadRequestError("Only JPEG, PNG, and PDF files are allowed")`.
- Multer file-size and other Multer errors fall through to the error handler as **HTTP 500**.

### 3.10 Rate Limiting

- A global rate limiter (15 minutes / 5 requests) is defined but **not used**.
- Chatbot message endpoint uses a limiter of **30 requests per minute**.
  - Rate-limit response: `{ "success": false, "error": "Please slow down – too many requests." }`.
- No rate limiting is applied to login, demo booking, or other public endpoints.

### 3.11 Dates, Money and Numeric Conventions

- Many date/day keys use UTC date math; some payroll period calculations use local server time. This mixed timezone behavior is documented per module below.
- Monetary fields use Prisma `Float`; results are frequently rounded to 2 decimal places using fixed rounding helpers.
- Employee counts/durations are integer or float depending on the entity.

### 3.12 Response Envelope Inconsistency

The API does not use one single success envelope everywhere:

- Most modules: `{ "status": "success", "data": ... }`.
- Asset list/operations: `{ "success": true, "data": ..., "meta": ... }`.
- Dashboard: `{ "status": "success", "data": { ... } }`.
- Chatbot: `{ "success": true, "data": ... }`.
- Booking demo list: `{ "status": "success", "items": ..., "meta": ... }`.
- Exports return binary PDF/CSV streams with headers, not JSON.

### 3.13 Tenant Isolation

Most repository queries include `tenantId` from the authenticated user. Exceptions and weaknesses are called out in the module sections and in the final observations section, notably:

- `GET /auth/me` looks up user by ID only and does not check tenant.
- Employee code generation checks global uniqueness.
- Chatbot tool functions execute global Prisma queries with no tenant scoping or authorization check; they rely on the prompt.
- Several updates (`leave`, `timesheet`, `payroll`, `insurance`, `department`, `asset`) first fetch a tenant-scoped record and then issue an update keyed only by `id`, sometimes with no tenant in the write filter.
- Notification queries use exact context matching (`tenantId`, `userId`, `superAdminId`) including `null` values.
- Super-admin routes are global by design.

---

## 4. Configuration and Environment

### 4.1 Environment Variables and Defaults

| Variable | Behavior |
|---|---|
| `NODE_ENV` | Defaults to `"production"` with warning if unset. |
| `PORT` | Default `5000`. |
| `DATABASE_URL` | Required for normal Prisma adapter usage. If missing, Prisma is initialized without a URL (with warning). |
| `DIRECT_URL` | Used by `prisma.config.ts` for migrations/direct database access. |
| `ALLOWED_ORIGINS` | Comma-separated CORS allow-list. |
| `JWT_SECRET` | Mandatory. `getJwtSecret()` throws `Error("JWT_SECRET is not defined")` if missing. |
| `JWT_EXPIRES_IN` | Default `"7d"`. |
| `JWT_COOKIE_EXPIRES_IN` | No default. Used as days; if missing, cookie expiry calculation becomes invalid (`NaN`). |
| `CLOUDINARY_*` | Cloudinary configuration; logs warning if missing. |
| `GOOGLE_GEMINI_API_KEY` | Gemini API key; generative AI client is `null` if missing. |

### 4.2 Declared but Unused or Inactive Variables

The README lists these but the code does not actively use them:

- `SESSION_SECRET`
- `SMTP_*`
- `BOOKING_NOTIFICATION_EMAIL`

The email service is entirely commented out/inert. Demo-booking submissions do not send email.

### 4.3 Prisma Configuration

- The Prisma schema contains no inline `url` for the datasource.
- `prisma.config.ts` supplies `DIRECT_URL`.
- Runtime Prisma uses the `@prisma/adapter-pg` adapter backed by `DATABASE_URL`.
- 16 migration directories exist; README count differs.

---

## 5. Global HTTP Behaviour and Cross-Cutting Rules

### 5.1 Request Body Validation

- `validate(schema)` validates `req.body`.
- `abortEarly: true` → first error only.
- Error response is HTTP 400 with the first error's key translated.
- Because query validation is not implemented, GET endpoints that appear to validate query parameters actually validate the (usually empty) request body. In payroll, `GET /report/summary` has a required body schema and can fail if middleware is invoked with an empty body; in other modules query parameters are unvalidated and may reach Prisma directly.

### 5.2 Internationalization

- Locale resolution from query `lang`, cookie `lang`, default `en`.
- Aliases exposed: `req._t`, `req._tn`, `res._t`, `res._tn`.
- Some controllers/middleware use `req.t` (for example asset module), which is `undefined`; those errors fall back to hardcoded English strings.
- Notification templates are translated with `i18n.__` and hardcoded locale `"en"`.

### 5.3 Error Handling

- Global handler returns `{ status, message, code?, errors? }`.
- Unhandled Prisma and Multer errors become 500.
- Department and several other services throw plain `Error(...)` values with uppercase codes; these become HTTP 500 rather than domain 4xx responses.

### 5.4 File Upload Rules

- All uploads are in-memory then streamed/base64-encoded to Cloudinary.
- Multer field names:
  - Company logo: `logo`.
  - Employee document: `file`.
  - Auth avatar: `avatar`.

### 5.5 Response Shapes

Use endpoints individually; see module sections. Most successful responses use `{ status: "success", data: ... }`, but asset, chatbot, booking-demo and dashboard differ.

### 5.6 Authentication Transport

- Cookie `jwt` is preferred when present; otherwise `Authorization: Bearer <token>` is accepted for regular user auth.
- Super-admin middleware reads **only** the `jwt` cookie, not Bearer tokens.
- Both regular users and super admins share the same cookie name `jwt`.

---

## 6. Authentication, Authorization and RBAC

### 6.1 Roles

Tenant user roles (`UserRole`):

- `TENANT_OWNER`
- `HR_ADMIN`
- `MANAGER`
- `EMPLOYEE`

Super administrator is not a `UserRole`; it is represented by the token payload field `type: "super_admin"` and the `SuperAdmin` model.

JWT payloads:

- Regular user:
  ```json
  { "userId": "<id>", "role": "<UserRole>", "type": "user", "tenantId": "<tenantId>" }
  ```
- Super admin:
  ```json
  { "userId": "<adminId>", "role": "SUPER_ADMIN", "type": "super_admin" }
  ```

Tokens use `JWT_SECRET` and `JWT_EXPIRES_IN` (default `7d`).

### 6.2 Regular User Authentication

#### `POST /api/v1/auth/login`

- Public.
- Validated with `loginSchema`:
  - `companyEmail`: valid email, required.
  - `userEmail`: valid email, required.
  - `password`: min 6, required.
- Flow:
  1. Resolve tenant by `companyEmail` with `isActive: true`.
  2. Find user by `email` and `tenantId` with `isActive: true`.
  3. Compare password with bcrypt.
  4. Invalid credentials in any step → HTTP 401 with `auth.invalid_credentials`.
  5. If `user.status === "TERMINATED"` → HTTP 401 with `auth.account_inactive`.
     - Note: tenant/user `isActive: false` branches are largely unreachable due to the active filters in the lookup.
- Token generated from user ID, role, `"user"`, and tenant ID.
- Cookie `jwt`:
  - `httpOnly: true`.
  - `expires`: `Date.now() + Number(JWT_COOKIE_EXPIRES_IN) * 24 * 60 * 60 * 1000`. There is no default for `JWT_COOKIE_EXPIRES_IN`; if unset the expiry becomes `NaN`.
  - `secure`: in production when `req.secure` or `x-forwarded-proto === "https"`.
  - `sameSite`: `"none"` in production, `"lax"` otherwise.
- Response: `{ status: "success", data: { user } }`.
  - `cleanUser` removes `passwordHash` and `isActive` and adds `tenantName`.
- Login validation does not trim/lowercase email, while repository lookup is exact; an email differing only by case/whitespace will fail login.

#### `POST /api/v1/auth/logout`

- Public.
- Clears cookie `jwt` using default cookie options (not the same options used when setting).
- Response: `{ status: "success", message: ... }`.

#### `GET /api/v1/auth/me`

- Requires `requireAuth`.
- Looks up user by token `userId` and `isActive: true`.
- Explicit profile select, no tenant filter.
- If not found: HTTP 404 with `auth.user_not_found`.
- Does not check `status === TERMINATED` on subsequent requests; an already-issued token can keep working until expiry.

#### `PATCH /api/v1/auth/avatar`

- Requires `requireAuth`; upload field `avatar`.
- If no file: controller error `"No image uploaded"`.
- Uploads to Cloudinary folder `avatars`, public ID `user_<id>`, overwrite enabled, 400×400 fill with face gravity.
- Updates user `avatarUrl`.

### 6.3 Auth Middleware

#### `requireAuth`

- Reads `jwt` cookie first; otherwise Bearer token from `Authorization`.
- Verifies JWT.
- Requires payload:
  - `type === "user"`
  - `userId` present
  - `role` is a valid `UserRole`
  - `tenantId` present
- Sets `req.user = { id, tenantId, role, type }`.
- Does **not** re-check user existence, `isActive`, or `status` on each request.
- Does **not** verify tenant is active.

#### `checkRole(allowedRoles)`

- Missing `req.user` → HTTP 401 `auth.unauthorized`.
- Role not in allowed list → HTTP 403 `auth.forbidden`.
- Otherwise calls `next()`.

### 6.4 Super Admin Authentication

#### `POST /api/v1/super-admin/login`

- Public.
- **No `validate` middleware** is attached; the `superAdminLoginSchema` exists but is unused.
- Lookup by exact email in `SuperAdmin`.
- bcrypt password compare.
- Inactive admin → HTTP 401 `auth.account_inactive`.
- Token: `generateToken(admin.id, "SUPER_ADMIN", "super_admin")`.
- Sets the same `jwt` cookie as regular users, overwriting any user cookie.
- Returns `{ id, email, name }`.

#### `POST /api/v1/super-admin/logout`

- Clears `jwt` cookie.

#### `requireSuperAdmin`

- Reads **only** cookie `jwt`.
- Requires payload `type === "super_admin"`.
- If user-type token or missing token: attempts to throw `ForbiddenError`, but its catch converts all failures to HTTP 401.
- Sets `req.superAdmin = { id }`.
- Does not support Bearer tokens.

#### `requireUserOrSuperAdminAuth`

- Used by notifications.
- Tries `requireAuth`; if that fails, tries `requireSuperAdmin`.

### 6.5 Endpoint RBAC Matrix

| Module / Route | Required role / access |
|---|---|
| `POST /auth/login`, `POST /auth/logout` | Public |
| `GET /auth/me`, `PATCH /auth/avatar` | Any authenticated tenant user |
| `POST /super-admin/login`, `POST /super-admin/logout` | Public |
| `POST /booking-demo-request` | Public |
| `GET /booking-demo-request` | Super admin (cookie JWT only) |
| `GET /company/info`, `GET /company/settings`, `GET /company/attendance-settings` | Any authenticated tenant user |
| `PATCH /company/info`, `POST/DELETE /company/logo`, `PATCH /company/settings`, `PATCH /company/attendance-settings` | `TENANT_OWNER`, `HR_ADMIN` |
| All `/employee/*` routes | `TENANT_OWNER`, `HR_ADMIN` |
| All `GET` `/department/*` routes | Any authenticated tenant user |
| `POST/PATCH/DELETE` `/department/*` routes | `TENANT_OWNER`, `HR_ADMIN` |
| `GET /leave-requests/me` | Any authenticated tenant user (no role check) |
| `GET /leave-requests` | `HR_ADMIN`, `MANAGER` (note: not `TENANT_OWNER`) |
| `POST /leave-requests` | `EMPLOYEE` |
| `PATCH /leave-requests/:id/review` | `HR_ADMIN`, `MANAGER` |
| `PATCH /leave-requests/:id/cancel` | `EMPLOYEE` |
| `POST /attendance/location/mark` | `EMPLOYEE` |
| `GET /attendance/timesheets` | `TENANT_OWNER`, `HR_ADMIN`, `MANAGER` |
| `GET /attendance/timesheets/me` | `EMPLOYEE` |
| `POST /timesheets`, `PATCH /timesheets/:id`, `GET /timesheets/report/overtime` | `TENANT_OWNER`, `HR_ADMIN` |
| `GET /timesheets`, `PATCH /timesheets/:id/status` | `TENANT_OWNER`, `HR_ADMIN`, `MANAGER` |
| `GET /timesheets/me` | `EMPLOYEE` |
| `GET /asset/me` | Any authenticated tenant user |
| `GET /asset/users/:userId` | `TENANT_OWNER`, `HR_ADMIN`, `MANAGER` |
| `GET /asset/report/depreciation`, `/asset/:id/history`, `/asset/:id`, `/asset/` | `TENANT_OWNER`, `HR_ADMIN` |
| `POST /asset/`, `PATCH /asset/:id`, `DELETE /asset/:id`, assign/return/transfer/retire | `TENANT_OWNER`, `HR_ADMIN` |
| `GET /insurance-plans`, `POST /insurance-plans`, `PATCH/DELETE /insurance-plans/:id`, `GET /insurance-plans/coverage-report`, `POST /insurance-plans/:id/enroll` | `TENANT_OWNER`, `HR_ADMIN` |
| `GET /insurance-enrollments/me` | `EMPLOYEE` |
| `GET /insurance-enrollments/:id/cost-preview` | `TENANT_OWNER`, `HR_ADMIN`, `EMPLOYEE` |
| `POST/DELETE /insurance-enrollments/:id/dependents...` | `EMPLOYEE` |
| `GET /project`, `POST /project`, `GET /project/:id`, `PATCH /project/:id`, `GET /project/:id/progress`, `GET /project/:id/tasks`, `GET /project/tasks/overdue-report`, `POST /project/tasks`, `PATCH /project/tasks/:id`, `POST /project/tasks/:id/subtasks` | `TENANT_OWNER`, `HR_ADMIN`, `MANAGER` |
| `GET /project/tasks/me`, `GET /project/tasks/:id`, `PATCH /project/tasks/:id/status` | Any authenticated tenant user |
| All `/payrolls/*` routes | `TENANT_OWNER`, `HR_ADMIN` |
| `GET /payrolls/runs/entries/:id/:userId` | Any authenticated tenant user at route level; service allows only self or `TENANT_OWNER`/`HR_ADMIN`/`MANAGER` for others |
| `GET /reports/types`, `GET /reports/:type/preview`, `GET /reports/:type/export/pdf`, `GET /reports/:type/export`, `GET /reports/:type` | `TENANT_OWNER`, `HR_ADMIN`, `MANAGER` (overtime report type additionally enforces Owner/HR in service) |
| `GET /reports/history` | `TENANT_OWNER`, `HR_ADMIN` |
| `GET /dashboard/overview` | `TENANT_OWNER`, `HR_ADMIN`, `MANAGER` |
| All `/chatbot/*` routes | Any authenticated tenant user role (`EMPLOYEE`, `MANAGER`, `HR_ADMIN`, `TENANT_OWNER`) |
| All `/notifications/*` routes | Any authenticated tenant user or super admin |
| `GET /health` | Public |

---

## 7. Data Model

### 7.1 Enums

- **Plan** — defined but unused.
- **UserRole:** `TENANT_OWNER`, `HR_ADMIN`, `MANAGER`, `EMPLOYEE`.
- **LeaveStatus:** `PENDING`, `APPROVED`, `REJECTED`, `CANCELLED`.
- **TimesheetStatus:** `DRAFT`, `SUBMITTED`, `APPROVED`, `REJECTED`.
- **Gender:** `MALE`, `FEMALE`.
- **EmployeeStatus:** `ACTIVE`, `INACTIVE`, `TERMINATED`.
- **InsurancePlanType:** `BASIC`, `STANDARD`, `PREMIUM`.
- **DependentRelation:** `SPOUSE`, `CHILD`, `PARENT`.
- **PayrollStatus:** `DRAFT`, `APPROVED`, `PAID`.
- **IncentiveType:** `BONUS`, `COMMISSION`, `OVERTIME`, `DEDUCTION`, `OTHER`.
- **MessageRole:** `USER`, `ASSISTANT`.
- **EmployeeCount:** enum values for booking demo requests.
- **Interest:** enum values include `CORE_HR`, `TALENT`, `SPEND`, `ALL`. `ALL` exists in the database enum but is rejected by booking validation.
- **AssetStatus:** `AVAILABLE`, `ASSIGNED`, `UNDER_MAINTENANCE`, `RETIRED`.
- **AssetCondition:** `NEW`, `GOOD`, `FAIR`, `POOR`, `DAMAGED`.
- **ProjectStatus:** `PLANNING`, `ACTIVE`, `ON_HOLD`, `COMPLETED`, `CANCELLED`.
- **TaskStatus:** `TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`, `BLOCKED`.
- **TaskPriority:** `LOW`, `MEDIUM`, `HIGH`, `URGENT`.
- **NotificationType:** `TASK`, `LEAVE`, `TIMESHEET`, `ASSET`, `INSURANCE`, `PAYROLL`, `SYSTEM`.
- **NotificationPriority:** `LOW`, `MEDIUM`, `HIGH`, `URGENT`.

### 7.2 Models and Constraints

#### SuperAdmin

- Platform-level administrator account.
- Used for super-admin login and notification context.
- No tenant association.

#### Tenant

- Represents a company/workspace.
- Unique `slug`, unique `companyEmail`, unique `emailDomain`.
- Profile fields include company identity/contact fields and relations to settings/users/etc.
- Deletion cascades to tenant-owned data except where explicitly non-cascading.

#### CompanySettings

- One-to-one with Tenant: unique `tenantId`, cascade on tenant deletion.
- Defaults:
  - `language`: `"ar"`
  - `dateFormat`: `"DD/MM/YYYY"`
  - `fiscalYearStart`: `1`

#### AttendanceSettings

- One-to-one with Tenant: unique `tenantId`, cascade on tenant deletion.
- Defaults:
  - `workDayStart`: `"09:00"`
  - `workDayEnd`: `"17:00"`
  - `workingDays`: `[0, 1, 2, 3, 4]`
  - `lateGraceMinutes`: `0`
  - `earlyLeaveGraceMinutes`: `0`
  - `overtimeThreshold`: `0`
  - `roundingEnabled`: `false`
  - `roundingMinutes`: nullable
  - `requireBiometric`: `false`
  - `geofenceEnabled`: `false`
  - `geofenceLat`, `geofenceLng`, `geofenceRadius`: nullable
  - `locationAttendanceEnabled`: `false`
  - `requireLocation`: default **`true`** in the Prisma schema, but the repository upsert creates it as **`false`** (inconsistency).

#### User

- Tenant employee/user account.
- Unique constraint: `(tenantId, email)`.
- Defaults:
  - `role`: `EMPLOYEE`
  - `status`: `ACTIVE`
  - `isActive`: `true`
- Fields include identity/contact/profile/emergency fields, `salary` (Float), `avatarUrl`, `departmentId`, dates, and relations for departments managed/parenting, documents, leave requests, timesheets, insurance enrollments, assets, tasks, notifications.
- No cascade from Department to User for department membership (department deletion is blocked if users exist via business logic).

#### Department

- Unique constraint: `(tenantId, name)`.
- Self-referencing `parent`/`children` hierarchy.
- Manager relation to User.
- No cascade defined.

#### EmployeeDocument

- Belongs to Tenant and User; cascades from user/tenant.
- Fields: `fileUrl`, `fileName`, `expiryDate`, `uploadedAt`.

#### DemoRequest

- Public demo-booking lead.
- Enums for employee count and interests (array).
- `converted` boolean, default `false`.

#### LeaveRequest

- Unique constraint: `(tenantId, userId, startDate, endDate)`.
- Default status `PENDING`.
- Reviewer relation, `reviewNote`, `reviewedAt`.
- Dates stored as date-only values from validation.

#### Timesheet

- Unique constraint: `(tenantId, userId, date)`.
- Fields: `checkIn`, `checkOut`, `totalHours`, `overtimeHours` (nullable), `status` default `DRAFT`, `notes`, `submittedBy`.
- Relations to user and submitter.

#### InsurancePlan

- Unique constraint: `(tenantId, name)`.
- Fields: `type` (`BASIC`/`STANDARD`/`PREMIUM`), `salaryPercentage` Float, `maxDependents` default `4`, `isActive` default `true`, `coverageDetails`.
- Relations to enrollments.

#### InsuranceEnrollment

- Unique constraint: `(tenantId, userId, planId)`.
- Fields: `monthlyCost`, `salaryAtEnrollment`, `startDate`, `endDate`, `isActive` default `true`.
- Relations to plan, user, dependents.

#### InsuranceDependent

- Unique constraint: `(enrollmentId, nationalId)`.
- PostgreSQL allows multiple null `nationalId` values because uniqueness treats nulls as distinct.
- Fields: `name`, `relation`, `dateOfBirth`, `nationalId`.
- Cascades from enrollment deletion.

#### ChatSession

- Belongs to Tenant and User.
- Stores messages and timestamps.
- Relations to messages.

#### ChatMessage

- Belongs to ChatSession; cascades on session deletion.
- Fields: `role` (`USER`/`ASSISTANT`), `content`.

#### Asset

- Unique constraint: `(tenantId, serialNumber)`; serial number nullable.
- Defaults:
  - `status`: `AVAILABLE`
  - `condition`: `NEW`
- Fields: purchase cost/date, name/category/etc., notes.
- Relations to custody records.

#### AssetCustody

- Links Asset, User (custodian), assignedBy user.
- Fields: `conditionOut`, `conditionIn`, `returnedAt`, `notes`, `assignedAt`.
- Used for history and active custody (`returnedAt: null`).

#### Project

- Requires `ownerId` (User).
- Default status `PLANNING`.
- Fields: name, description, start/due dates.
- Relations to owner and tasks.

#### Task

- `projectId` nullable.
- Self-referencing `parentTaskId` for sub-tasks.
- `assigneeId` optional, `createdById` required.
- Defaults: `status` `TODO`, `priority` `MEDIUM`.
- Fields: title, description, estimatedHours, actualHours, dueDate, completedAt.
- Relations to project, assignee, creator, parent/subtasks.

#### PayrollRun

- Unique constraint: `(tenantId, month, year)`.
- Default `status`: `DRAFT`.
- Fields: `createdBy`, `approvedBy`, `approvedAt`, `paidAt`.
- Relations to entries; cascading entries on run deletion.

#### PayrollEntry

- Unique constraint: `(payrollRunId, userId)`.
- Fields: `baseSalary`, `hourlyRate`, `overtimeHours`, `overtimePay`, `totalIncentives`, `totalDeductions`, `insuranceAmount`, `netSalary`.
- Relations to run, user, incentives.

#### Incentive

- `payrollEntryId` nullable (unlinked incentives can be attached when a run is created).
- Fields: `type`, `amount`, `description`, `effectiveDate`, `createdBy`.
- Types: `BONUS`, `COMMISSION`, `OVERTIME`, `DEDUCTION`, `OTHER`.

#### Notification

- Context fields: `tenantId`, `userId`, `superAdminId` (nullable depending on recipient).
- Fields: `title`, `message`, `type`, `priority` default `MEDIUM`, `isSeen` default `false`, `seenAt`, `actionUrl`, `metadata` JSON, `deletedAt`.
- Indexes on relevant context fields.
- Cascades on tenant/user/super-admin deletion.

---

## 8. Module-by-Module Business Logic

## 8.1 Auth

**Base path:** `/api/v1/auth`

### Routes

| Method | Path | Middleware | Purpose |
|---|---|---|---|
| POST | `/login` | `validate(loginSchema)` | Login tenant user |
| POST | `/logout` | none | Clear JWT cookie |
| GET | `/me` | `requireAuth` | Current profile |
| PATCH | `/avatar` | `requireAuth`, `upload.single("avatar")` | Upload/update avatar |

### Logic Summary

- Login uses company email + user email + password to resolve a tenant and active user.
- Invalid credentials → 401 `auth.invalid_credentials`.
- Terminated user → 401 `auth.account_inactive`.
- Login response cleans password hash and returns tenant name.
- JWT cookie transport as described in section 6.
- `/me` does not filter by tenant; it fetches the user by token ID and `isActive: true`.
- Avatar upload uses Cloudinary folder `avatars`, public ID `user_<id>`, overwrite, 400×400 face crop.

### Edge Cases and Weaknesses

- Inactive tenant/user checks are mostly unreachable because lookups filter `isActive: true`.
- Email comparison is case-sensitive/exact despite validation wording; no trim/lowercase in login schema.
- `JWT_COOKIE_EXPIRES_IN` has no default, making cookie expiry `NaN` when unset.
- `clearCookie` uses default options while `setCookie` uses production options.
- No login rate limiting, account lockout, password reset, email verification or refresh-token rotation.
- JWT revocation is impossible; terminated/inactive users continue working until token expiry.
- Production `sameSite: "none"` with cookie-based auth and no CSRF token.
- Both regular user and super-admin tokens share cookie `jwt`; logging in one role can overwrite the other.

---

## 8.2 Super Admin

**Base path:** `/api/v1/super-admin`

### Routes

| Method | Path | Middleware | Purpose |
|---|---|---|---|
| POST | `/login` | none (schema unused) | Super-admin login |
| POST | `/logout` | none | Clear cookie |

### Logic

- Exact email lookup in `SuperAdmin`.
- bcrypt password compare.
- Inactive admin → 401 `auth.account_inactive`.
- Token payload: role `"SUPER_ADMIN"`, type `"super_admin"`.
- Sets regular `jwt` cookie.
- Returns `{ id, email, name }`.

### Edge Cases

- Missing `validate(superAdminLoginSchema)` despite schema file existing.
- `requireSuperAdmin` catches all auth failures and returns 401, including a valid user token.
- Cookie-only authentication means Bearer tokens do not work for super-admin routes.
- No super-admin management/CRUD endpoints (create admin, list admins, etc.) exist.

---

## 8.3 Company and Settings

**Base path:** `/api/v1/company`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| GET | `/info` | Any tenant user | Get company profile |
| PATCH | `/info` | Owner/HR | Update company profile |
| POST | `/logo` | Owner/HR | Upload logo |
| DELETE | `/logo` | Owner/HR | Remove logo |
| GET | `/settings` | Any tenant user | Get company settings |
| PATCH | `/settings` | Owner/HR | Update company settings |
| GET | `/attendance-settings` | Any tenant user | Get attendance settings |
| PATCH | `/attendance-settings` | Owner/HR | Update attendance settings |

### Company Info

- Update schema:
  - `name`: optional, 2–120 characters.
  - Other string/contact fields optional, nullable where configured.
  - Phone validates via optional phone schema.
  - Website has its own URL validation.
  - Empty strings are normalized to `null`.
- Slug:
  - Automatically generated from `name`; any client-supplied slug is ignored.
- Logo upload:
  - `logo` file required.
  - Cloudinary folder `tenants/company-logos`.
  - Uploaded as image using a base64 data URI.
  - Deletes the previous Cloudinary asset parsed from the previous URL.
  - Stores the new URL on the tenant.
- Delete logo:
  - Destroys previous Cloudinary asset when a URL exists.
  - Sets logo field to `null`.

### Company Settings

- Upsert defaults when missing:
  - `language`: `"ar"`
  - `dateFormat`: `"DD/MM/YYYY"`
  - `fiscalYearStart`: `1`
- Update schema:
  - `language`: `"ar"` or `"en"`
  - `dateFormat`: enum of allowed formats
  - `fiscalYearStart`: integer 1–12

### Attendance Settings

- Update schema:
  - `workDayStart`, `workDayEnd`: `HH:mm` format.
  - `workingDays`: unique integers 0–6, at least one.
  - `lateGraceMinutes`: 0–120.
  - `earlyLeaveGraceMinutes`: 0–240.
  - `overtimeThreshold`: 0–480 minutes.
  - `roundingEnabled`: boolean.
  - `roundingMinutes`: only 5, 10, 15 or 30.
  - `geofenceLat`, `geofenceLng`, `geofenceRadius`: radius 1–100000 when provided.
  - `requireBiometric`, `geofenceEnabled`, `locationAttendanceEnabled`, `requireLocation`: booleans.
- Update merges existing settings with incoming payload.
- Business validations:
  - `workDayStart < workDayEnd`.
  - If `roundingEnabled` is true, `roundingMinutes` is required.
  - If `geofenceEnabled` is true, latitude, longitude and radius must all be present.
  - Explicit `roundingEnabled === false` clears `roundingMinutes` to `null`.
  - Explicit `geofenceEnabled === false` clears geofence latitude/longitude/radius.
- Returned `workingDays` are mapped to day names `Sunday` through `Saturday`.

### Edge Cases

- `requireLocation` schema default is `true`, while repository upsert creates `false`.
- Slug generation has no collision handling/unique conflict mapping.
- Company email/domain fields are not editable through the info endpoint.
- Logo delete public-ID extraction relies on URL path parsing and may fail for transformed Cloudinary URLs.

---

## 8.4 Employees and Documents

**Base path:** `/api/v1/employee`

### Routes

| Method | Path | Middleware / Role | Purpose |
|---|---|---|---|
| POST | `/` | Owner/HR, `validate(createEmployeeSchema)` | Create employee |
| GET | `/` | Owner/HR | List employees |
| GET | `/:id` | Owner/HR | Get employee |
| PATCH | `/:id` | Owner/HR, `validate(updateEmployeeSchema)` | Update employee |
| DELETE | `/:id` | Owner/HR | Soft-terminate employee |
| GET | `/documents/:id` | Owner/HR | List employee documents |
| POST | `/documents/:id` | Owner/HR, `upload.single("file")`, `validate(uploadDocumentSchema)` | Upload document |
| DELETE | `/documents/:id/:docId` | Owner/HR | Delete document |

### Create Employee

- Validation:
  - `firstName`, `lastName`: 2–50 chars.
  - `email`: valid email.
  - `salary`: positive number, optional.
  - `jobTitle`: max 100.
  - `hireDate`: ISO date.
  - `gender`: `MALE` or `FEMALE`.
  - `dateOfBirth`: ISO date, not after now.
  - `phone`: regex `^\+?[0-9]{7,15}$`.
  - `departmentId`: UUID or null.
- Duplicate email within tenant → 409 `employee.email_already_exists`.
- Employee code generation:
  - Format `EMP-YYYYMM-<4 hex>`.
  - Globally uniqueness-checked up to 10 attempts.
  - Fallback uses 12 hex characters.
- Temporary password:
  - `randomUUID().slice(0, 8)`.
  - Hashed with bcrypt cost 10.
- Defaults: role `EMPLOYEE`, status `ACTIVE`.
- Welcome email is commented out/inactive.
- Immediately triggers a "missing documents" notification to `HR_ADMIN` users.
- Returns the temporary password in the response.

### List / Get

- List:
  - Default pagination (`page`, `limit`).
  - Returns users of the tenant, not only `EMPLOYEE` role.
  - Selects employee fields and returns pagination meta.
  - No sorting/filtering implemented.
- Get by ID: tenant-scoped employee lookup.

### Update

- Update schema requires at least one field.
- Does not check duplicate email on update.
- Does not allow role or status changes.
- Converts incoming date strings to `Date`.

### Delete

- Soft delete: sets `status` to `TERMINATED`.
- `isActive` remains `true`.
- No restore endpoint.

### Documents

- Upload:
  - File field `file`.
  - `fileName` in body required.
  - `expiryDate` ISO date, minimum now, nullable.
  - Cloudinary folder `employees/{userId}/documents`.
  - Cloudinary resource type `auto`.
- Delete:
  - Derives Cloudinary public ID from the URL's last 3 path segments.
  - This likely misses the `employees/{userId}/` prefix, so Cloudinary destroy may fail while the database row is still deleted.
- List verifies the employee exists, then returns documents.

### Edge Cases

- `departmentId` is not validated to exist in tenant.
- List includes all roles and terminated users.
- Document upload Multer size errors surface as 500.
- Temporary password returned in plaintext; no delivery mechanism.

---

## 8.5 Departments

**Base path:** `/api/v1/department`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| POST | `/` | Owner/HR | Create department |
| GET | `/` | Any tenant user | List departments |
| GET | `/:id` | Any tenant user | Get department |
| PATCH | `/:id` | Owner/HR | Update |
| DELETE | `/:id` | Owner/HR | Delete |

### Validation / Schema

- `name`: 2–100 chars.
- `description`: max 500.
- `managerId`, `parentId`: UUID, optional/nullable.

### Business Rules

- Create:
  - Validates manager and parent department belong to the same tenant.
  - Uniqueness is `(tenantId, name)`.
  - Prisma `P2002` is converted to plain `Error("DEPARTMENT_NAME_ALREADY_EXISTS")`, becoming HTTP 500 rather than 409.
- Update:
  - Parent cannot be itself.
  - Walks ancestor chain to prevent circular parent references.
  - Circular reference throws plain `Error("CIRCULAR_REFERENCE_ERROR")` → HTTP 500.
  - Update accepts an empty object due to schema optionality.
- GetOne:
  - Throws plain `Error("DEPARTMENT_NOT_FOUND")` → HTTP 500.
  - Returns direct children only (not recursive hierarchy) despite possible expectations.
- List:
  - Pagination page/limit defaults.
  - Search on name (case-insensitive).
  - Exact `parentId` filter.
  - Returns `employeeCount` and meta.
- Delete:
  - Counts any users assigned to the department (all users) and blocks deletion if count > 0 via plain `Error("DEPARTMENT_HAS_EMPLOYEES")` → HTTP 500.
- Manager role is not checked (any user in tenant could be set).
- No FK cascade for department references.

---

## 8.6 Leave Requests

**Base path:** `/api/v1/leave-requests`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| GET | `/me` | Any authenticated tenant user | My leave requests |
| GET | `/` | `HR_ADMIN`, `MANAGER` | List leave requests |
| POST | `/` | `EMPLOYEE` | Create leave request |
| PATCH | `/:id/review` | `HR_ADMIN`, `MANAGER` | Approve/reject |
| PATCH | `/:id/cancel` | `EMPLOYEE` | Cancel own pending request |

No `GET /:id` endpoint.

### Create Leave Request

- Validation:
  - `startDate`: ISO date, minimum now.
  - `endDate`: ISO date, minimum `startDate`.
  - `reason`: trimmed, 10–500 characters.
- Employee validation:
  - Must exist in caller's tenant.
  - Must be active (`isActive`).
  - Must have role `EMPLOYEE`.
- Date rules:
  - `endDate < startDate` → 400.
  - Duplicate pending request for same user with same reason case-insensitively → 409 `duplicate_reason_pending`.
  - Exact duplicate same tenant/user/start/end regardless of status → 409 `duplicate_request` (also enforced by DB unique constraint).
  - Dates treated as UTC date-only.
  - Leave days = count of Monday–Friday weekdays inclusive; Saturday/Sunday excluded.
  - If leave days < 1 → 400 duration invalid.
  - If leave days > 30 → 409 duration_exceeded.
- Creates status `PENDING`.
- Notifications:
  - All `HR_ADMIN` users: new leave request, priority `HIGH`.
  - All `MANAGER` users: pending leave request, priority `HIGH`.
- Metadata includes `leaveRequestId`; message includes applicant name/email.

### List Leave Requests

- Tenant-scoped.
- Optional `status` filter.
- `search` on user name/email (case-insensitive).
- Pagination.
- Ordered by `createdAt` descending.
- Includes user and reviewer selected fields.

### Review Leave Request

- Fetch tenant-scoped request; not found → 404.
- Cannot review own request → 403.
- Request must be `PENDING`; otherwise 409.
- Validation:
  - `status`: `APPROVED` or `REJECTED`.
  - `reviewNote`: 2–1000 characters; required when rejecting.
- Conditional update via `updateMany` where `id` and `status: PENDING`.
- Count 0 → 409 (concurrent review conflict).
- Notifications to applicant:
  - Approved: priority `HIGH`.
  - Rejected: priority `MEDIUM`.
  - Message contains start/end dates in `en-US` numeric format.
- `reviewedAt` and reviewer set.

### Cancel Leave Request

- Fetch tenant-scoped request.
- If not found or not owned by caller → 404 (ownership concealed as not found).
- Must be `PENDING`.
- Conditional update `updateMany` where `id` and `status: PENDING` → `CANCELLED`.
- Count 0 → 409.
- No notification.

### Edge Cases

- Weekend-only date range yields `< 1` leave days and is rejected.
- A cancelled leave with the exact same dates blocks a new request due to exact duplicate check across all statuses and the DB unique constraint.
- Review update filter uses `id`/`status` after scoped fetch, without tenant in the write filter.

---

## 8.7 Attendance

**Base path:** `/api/v1/attendance`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| POST | `/location/mark` | `EMPLOYEE` | Mark check-in/check-out |
| GET | `/timesheets` | Owner/HR/Manager | List attendance timesheets |
| GET | `/timesheets/me` | `EMPLOYEE` | My attendance timesheets |

### Location Marking

- Validation: `lat` and `lng` optional numbers.
- Requires attendance settings to exist; otherwise 403 with code `FEATURE_DISABLED`.
- Requires `locationAttendanceEnabled === true`; otherwise same 403 `FEATURE_DISABLED`.
- If `requireLocation` is true and coordinates are missing → 400 `location_required`.
- Geofence check runs only when:
  - `geofenceEnabled === true`, and
  - coordinates are provided, and
  - geofence configuration is non-null.
- Geofence formula:
  - Haversine distance with Earth radius `6371000` metres.
  - Distance > radius → 403 with code `OUTSIDE_GEOFENCE`.
  - Error data includes `{ distance, maxDistance }`; message contains a distance placeholder.
- Date key: UTC date.
- Existing timesheet handling:
  - **No row for user/date:** create timesheet with `checkIn = now`, status `DRAFT`; response action `checked_in` (201).
  - **Row with `checkIn` and no `checkOut`:** compute:
    - Standard hours from `workDayStart` and `workDayEnd` on the UTC date.
    - `totalHours = (now - checkIn) / 3_600_000`.
    - `overtime = max(0, totalHours - standardHours)`.
    - Update `checkOut` and totals (fixed 2 decimals).
    - Response action `checked_out` (200).
  - **Row with both check-in and check-out:** 400 `ALREADY_RECORDED`.
- No working-day enforcement, late grace, early leave grace or rounding enforcement is applied in location marking.
- Location/geofence result is not persisted on the timesheet.
- Work-day start/end equal values can produce negative standard hours / weird overtime; not guarded for end > start here.

### Attendance Lists

- `GET /attendance/timesheets`:
  - Filters `userId`, `from`, `to`, `status`.
  - Tenant-scoped.
  - Ordered by `date` descending.
  - Returns raw array (no pagination envelope).
  - Includes user and submitter.
- `GET /attendance/timesheets/me`:
  - Only caller's records.
  - No user object included.

---

## 8.8 Timesheets

**Base path:** `/api/v1/timesheets`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| POST | `/` | Owner/HR | Create timesheets (batch) |
| GET | `/` | Owner/HR/Manager | List timesheets |
| GET | `/me` | `EMPLOYEE` | My timesheets |
| PATCH | `/:id` | Owner/HR | Edit draft/rejected timesheet |
| PATCH | `/:id/status` | Owner/HR/Manager | Approve/reject submitted timesheet |
| GET | `/report/overtime` | Owner/HR | Overtime report |

### Create Timesheets

- Validation:
  - `status`: optional, any timesheet status.
  - `entries`: minimum 1:
    - `userId`: UUID.
    - `date`: ISO.
    - `checkIn`, `checkOut`: ISO, nullable.
    - `notes`: max 1000.
  - Default status: `SUBMITTED`.
- User checks:
  - User exists in tenant.
  - `isActive` true.
  - Role must be `EMPLOYEE`.
- Date cannot be in the future (UTC).
- If status is `SUBMITTED`, both times are required.
- Attendance settings fetched once per batch.
- Transaction:
  - Duplicate `(tenant, user, date)` → 409 `duplicate_for_day`.
  - Missing either time → total and overtime stored as `null`.
  - `checkOut <= checkIn` → 400 `checkOut.afterCheckIn`.
  - Raw hours = difference.
  - Threshold hours default `8` when no settings; if threshold > 24, it is interpreted as minutes (`threshold / 60`); otherwise hours.
  - Scheduled start/end built from the date + `workDayStart`/`workDayEnd` in UTC.
  - `lateMinutes = max(0, floor((checkIn - scheduledStart) / 60000) - lateGraceMinutes)`.
  - `earlyLeaveMinutes = max(0, floor((scheduledEnd - checkOut) / 60000) - earlyLeaveGraceMinutes)`.
  - `totalHours = floor(max(0, rawHours - (lateMinutes + earlyLeaveMinutes) / 60))` rounded to 2 decimals.
  - `overtimeHours = round2(max(0, totalHours - thresholdHours))`.
  - Stores notes trimmed or null and `submittedBy = caller`.
- **Bypass:** create accepts `APPROVED`, `REJECTED` or `DRAFT` directly with missing times because the both-times rule is only enforced for `SUBMITTED`.

### List / My Timesheets

- List validates:
  - Date range.
  - Filters tenant, `userId`, `status`, date, department via user.
  - Sanitized controlled pagination `page`/`limit`.
  - Ordered by `date` descending, then `createdAt` descending.
  - Includes user/submitter.
  - Meta returned.
- `/me` returns caller's own timesheets only.

### Update Timesheet

- Fetch tenant-scoped timesheet; not found 404.
- Only `DRAFT` or `REJECTED` editable; otherwise 409 `edit_locked`.
- Merges:
  - `date`: incoming or current.
  - `status`: incoming status or current; Joi only allows `DRAFT` or `SUBMITTED`.
  - `checkIn`/`checkOut`: incoming or current.
  - `notes`.
- Rejects future dates.
- If resulting status is `SUBMITTED`, both times required.
- If date changes and another row exists for same user/date → 409.
- Recalculates total/overtime using the same calculation.
- `updateMany` where `id` and current status in `DRAFT`/`REJECTED`; no tenant in write filter after scoped read.
- Count 0 → 409.

### Update Timesheet Status

- Fetch tenant-scoped; 404 if absent.
- Must currently be `SUBMITTED`; otherwise 409 `status_requires_submitted`.
- `updateMany` where `id` and `status: SUBMITTED` → `APPROVED` or `REJECTED`.
- Notification to timesheet owner: priority `MEDIUM`, date formatted `en-US` numeric, metadata `{ timesheetId, status }`.

### Overtime Report

- Required query/schema: `startDate`, `endDate` valid dates; `startDate <= endDate`.
- Dates treated as UTC date-only.
- Threshold from attendance settings or default 8 hours; >24 treated as minutes.
- Where:
  - tenant,
  - `date` within range,
  - `totalHours > threshold`,
  - status `SUBMITTED` or `APPROVED`,
  - optional department.
- Ordered by `totalHours` desc, `date` desc.
- Maps `overtimeHours = round2(max(0, totalHours - thresholdHours))`.
- Returns pagination meta.

### Edge Cases

- Creation status bypass as noted.
- Overnight shifts can make `checkOut <= checkIn` and be rejected.
- Late/early deductions are subtracted from total hours and then floored, so partial-hours handling can produce zero.
- Threshold > 24 interpreted as minutes while <= 24 interpreted as hours.
- Timesheets are stored as float hours.

---

## 8.9 Assets and Custody

**Base path:** `/api/v1/asset`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| GET | `/me` | Any tenant user | My currently held assets |
| GET | `/report/depreciation` | Owner/HR | Depreciation report |
| GET | `/users/:userId` | Owner/HR/Manager | Assets held by user |
| GET | `/:id/history` | Owner/HR | Asset custody history |
| GET | `/:id` | Owner/HR | Get asset |
| GET | `/` | Owner/HR | List assets |
| POST | `/` | Owner/HR | Create asset |
| PATCH | `/:id` | Owner/HR | Generic update |
| DELETE | `/:id` | Owner/HR | Delete asset and custody history |
| POST | `/:id/assign` | Owner/HR | Assign to user |
| POST | `/:id/return` | Owner/HR | Return asset |
| POST | `/:id/transfer` | Owner/HR | Transfer custody |
| POST | `/:id/retire` | Owner/HR | Retire asset |

### Validation / Error Handling Notes

- There is **no asset validation schema file** and **no `validate` middleware** on asset routes.
- Controllers use `(req as any).t`, but only `req._t` is defined. Asset error messages therefore fall back to hardcoded English.

### List and Get

- List:
  - Query pagination with weak clamp (`page` min 1, `limit` min 1; no upper clamp observed in summary).
  - Invalid status → 409 `invalid_status`.
  - Search name case-insensitive.
  - Order by `createdAt` desc.
  - Response `{ success: true, data, meta }`.
- GetOne: tenant-scoped lookup; not found error.
- No pagination max limit clamp.

### Create Asset

- Duplicate serial number in tenant → 409 `serial_exists`.
- Converts purchase date to Date.
- Defaults from schema/model: status `AVAILABLE`, condition `NEW`.
- Assigning does not verify the target user belongs to the tenant.

### Assign Asset

- Asset must be `AVAILABLE`; otherwise 409 `not_available`.
- Transaction:
  - `updateMany` where asset `id`, tenant, status `AVAILABLE` → set `ASSIGNED`, `conditionOut`.
  - Count 0 is supposed to indicate race condition, but service compares `error.message === "RACE_CONDITION"` while actual error text differs → race becomes HTTP 500.
  - Creates `AssetCustody` with `assignedBy`.
- Notification to assignee: asset assigned, priority `MEDIUM`, metadata `{ assetId }`.

### Return Asset

- Requires active custody (`tenant`, `assetId`, `returnedAt: null`), latest by `assignedAt desc`; otherwise 409 `no_active_custody`.
- Transaction:
  - Asset `updateMany` where status `ASSIGNED` → `AVAILABLE`, set `conditionIn`.
  - Count 0 race handling has the same message mismatch problem.
  - Updates custody `returnedAt`, `conditionIn`, notes.
- Returns result with optional `warning` if returned condition rank is worse than condition at checkout.
- No notification.

### Transfer Asset

- Requires active custody; if none → 409 `no_active_custody`.
- Same target user as current → 409 `already_assigned_to_user`.
- Transaction:
  - Update asset while remaining `ASSIGNED`, changing `conditionOut`.
  - Close old custody.
  - Create new custody for target user.
- Notification step accesses `activeCustodyAny.asset.id`, but repository's active custody query does not include `asset`; this causes a synchronous `TypeError` **after** the transaction commits. The API returns 500 even though the transfer has already been persisted.

### Retire Asset

- If an active custody exists → 409 `active_custody_exists`.
- Otherwise sets status `RETIRED`.

### Update Asset (Generic)

- Checks existence, then `updateMany` by `id` and tenant with arbitrary fields, including status.
- No validation or state controls; can bypass lifecycle methods.

### Delete Asset

- Checks existence.
- If status is `ASSIGNED` → 409 `cannot_delete_assigned`.
- Transaction deletes all custody records for asset, then deletes asset by `{ id, tenantId }`.

### Depreciation Report

- Selects all tenant assets with non-null `purchaseCost` and `purchaseDate`, including all statuses (retired included).
- Formula:
  - `elapsedYears = max(0, (now - purchaseDate) / (365.25 days))`.
  - `depreciation = (purchaseCost / 5) * elapsedYears`.
  - `currentBookValue = max(0, purchaseCost - depreciation)`.
- Straight-line 5-year assumption, no residual value/category-specific life.
- Returns fixed-2 `currentBookValue` and `elapsedYears`; no accumulated depreciation column.

### Custody History / User Assets

- History:
  - Verifies asset exists.
  - Lists tenant/asset custodies ordered by `assignedAt` desc, includes user and assigner.
- `/me` or `/users/:userId`:
  - Active custodies (`returnedAt: null`) for tenant/user, include asset, order desc.
  - Maps `{ ...asset, custodyInfo }`.
  - Does not verify that `userId` exists.

---

## 8.10 Insurance

**Base path:** `/api/v1` (the insurance router is mounted at `/`)

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| GET | `/insurance-plans` | Owner/HR | List plans |
| GET | `/insurance-plans/coverage-report` | Owner/HR | Coverage report |
| POST | `/insurance-plans` | Owner/HR | Create plan |
| PATCH | `/insurance-plans/:id` | Owner/HR | Update plan |
| DELETE | `/insurance-plans/:id` | Owner/HR | Deactivate plan |
| POST | `/insurance-plans/:id/enroll` | Owner/HR | Enroll employee |
| GET | `/insurance-enrollments/me` | `EMPLOYEE` | My active enrollment |
| GET | `/insurance-enrollments/:id/cost-preview` | Owner/HR/Employee | Preview cost |
| POST | `/insurance-enrollments/:id/dependents` | `EMPLOYEE` | Add dependent |
| DELETE | `/insurance-enrollments/:id/dependents/:depId` | `EMPLOYEE` | Remove dependent |

### Plan Rules

- List:
  - Pagination default page 1 / limit 10, no upper clamp.
  - Search on name (case-insensitive).
  - Optional `type` filter.
  - `status=active|inactive` maps to `isActive`.
  - Ordered by `createdAt` desc.
  - Includes enrollment count.
- Create validation:
  - `name`: 2–120.
  - `type`: uppercase `BASIC|STANDARD|PREMIUM`, required.
  - `coverageDetails`: nullable, max 2000.
  - `salaryPercentage`: number > 0 and <= 1 (a fraction, e.g. 0.1).
  - `maxDependents`: integer >= 1, optional, default 4.
- Duplicate plan name in tenant (case-sensitive) → 409 `plan_name_exists`.
- Update:
  - Optional `name`, `type`, `coverageDetails`, `salaryPercentage`, `maxDependents`.
  - Not found → 404.
  - Name conflict when changed → duplicate error.
  - If reducing `maxDependents`, counts existing dependents per enrollment for plan; if maximum existing > new value → 400 `max_dependents_too_low`.
  - Repository update by `id` also sets `tenantId` (harmless but noteworthy).
- Delete: deactivates by setting `isActive = false`; no reactivation endpoint.

### Enrollment

`POST /insurance-plans/:id/enroll`

- Validation:
  - `userId`: UUID.
  - `startDate`: ISO date.
  - `endDate`: ISO date, nullable, minimum `startDate`.
- Transaction logic:
  - User exists in tenant → else 404.
  - Plan exists → else 404.
  - Plan must be active → else 409 `plan_inactive`.
  - User must not have any active enrollment (any plan) → else 409 `active_enrollment_exists`.
  - Salary must be finite and > 0 → else 400 `salary_invalid`.
  - `endDate < startDate` → 400.
  - `monthlyCost = round2(salary * salaryPercentage)` (fraction multiplication).
  - `salaryAtEnrollment = salary`.
  - Creates enrollment.
  - Notifications:
    - Employee: insurance activated, priority `MEDIUM`, metadata `{ planName }`.
    - All `HR_ADMIN` users: new enrollment, priority `MEDIUM`, metadata `{ userId, planName }`.
- DB unique constraint `(tenant, user, plan)` prevents re-enrolling same plan even if prior enrollment inactive.

### My Enrollment

- `GET /insurance-enrollments/me`:
  - Returns latest active enrollment for caller including plan and dependents.
  - If none → 404 `no_active_enrollment`.

### Cost Preview

- `GET /insurance-enrollments/:id/cost-preview`:
  - Controller expects `userId` query for non-employees.
  - **Security bug:** an `EMPLOYEE` can pass an arbitrary `userId` query and preview another employee's salary/cost.
  - Service validates user, plan, plan active, salary.
  - Returns `{ planId, userId, salary, salaryPercentage, monthlyCost }`.

### Dependents

Add `POST /insurance-enrollments/:id/dependents`:

- Enrollment must exist in tenant and belong to caller; otherwise 404 `enrollment_not_found`.
- Enrollment must be active; else 409.
- Count must be below `plan.maxDependents`; else 409 `dependent_limit_reached`.
- Duplicate `nationalId` within enrollment → 409 `duplicate_national_id`.
- Validation:
  - `name`: 1–120.
  - `relation`: `SPOUSE|CHILD|PARENT`.
  - `dateOfBirth`: ISO, before now, and max = now minus 22 years (end of day). This unusual rule effectively requires dependents to be at least 22 years old and rejects children under 22.
  - `nationalId`: max 14, nullable/empty allowed.
- Remove `DELETE /insurance-enrollments/:id/dependents/:depId`:
  - Checks enrollment ownership.
  - Finds dependent by id/enrollment/tenant; else 404.
  - No active-enrollment check.
  - Hard deletes dependent.

### Coverage Report

- Active enrollments grouped by plan: sum monthly cost and count.
- Calls plan list with default pagination (page 1, limit 10), so only first 10 plans are resolved; other plans have `planName/type/isActive` null.
- Returns array:
  ```json
  {
    "planId": "...",
    "planName": "...",
    "type": "...",
    "isActive": true,
    "activeEnrollments": 0,
    "totalMonthlyCost": 0
  }
  ```

### Important Payroll Interaction

Enrollment uses `monthlyCost = salary * salaryPercentage` (fraction). Payroll uses `salaryAtEnrollment * plan.salaryPercentage / 100`, which is inconsistent and effectively reduces insurance deduction by 100× for fraction values. See Payroll.

---

## 8.11 Projects and Tasks

**Base path:** `/api/v1/project`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| GET | `/` | Owner/HR/Manager | List projects |
| POST | `/` | Owner/HR/Manager | Create project |
| GET | `/:id` | Owner/HR/Manager | Get project |
| PATCH | `/:id` | Owner/HR/Manager | Update project |
| GET | `/:id/progress` | Owner/HR/Manager | Project progress |
| GET | `/:id/tasks` | Owner/HR/Manager | List project top-level tasks |
| GET | `/tasks/me` | Any tenant user | My assigned top-level tasks |
| GET | `/tasks/overdue-report` | Owner/HR/Manager | Overdue tasks grouped by assignee |
| POST | `/tasks` | Owner/HR/Manager | Create task |
| GET | `/tasks/:id` | Any tenant user | Get task |
| PATCH | `/tasks/:id` | Owner/HR/Manager | Update task |
| PATCH | `/tasks/:id/status` | Any tenant user | Update task status |
| POST | `/tasks/:id/subtasks` | Owner/HR/Manager | Create sub-task |

No delete endpoints for projects or tasks.

### Shared Pagination Helpers

- `page = max(1, parsed page)`.
- `limit` clamped to <= 100, default 10.
- Invalid `status`/`priority` filters are ignored rather than rejected.

### Project Rules

Create:

- Validation:
  - `name`: 2–100.
  - `description`: max 1000, nullable.
  - `status`: ProjectStatus.
  - `ownerId`: optional string (not UUID-validated).
  - `startDate`, `dueDate`: ISO dates; `dueDate` must be on/after `startDate` when both provided.
- Controller defaults `ownerId` to caller ID if falsy.
- Duplicate name in tenant (trimmed exact) → 409 `name_already_exists`.
- If `ownerId` provided, verify user exists in tenant → else 400 `invalid_owner`.
- Prisma default status `PLANNING`.

List:

- Tenant-scoped.
- Filters: status, ownerId, search on name/description (case-insensitive).
- Includes owner and `_count` of top-level tasks (`parentTaskId: null`).
- Order `createdAt` desc.
- Pagination.

Get by ID: tenant-scoped, 404 if absent.

Update:

- Verifies existence.
- If incoming `ownerId` truthy, verifies user in tenant.
- If incoming status is `CANCELLED`:
  - Transaction: `updateMany` project tasks in tenant where status not in `DONE`,`BLOCKED` → sets `BLOCKED`.
  - Then updates project status to `CANCELLED`.
  - Other input fields are ignored in this branch.
- Otherwise updates supplied fields.
- No duplicate name check on update.
- Null `ownerId` can violate non-null ownerId and cause DB 500.

Progress:

- Top-level tasks only.
- `completionPercentage = round(DONE_count / total * 100)` or 0.
- `overdueCount`: tasks with dueDate < now and status not in `DONE`,`BLOCKED`.
- Sums estimated/actual hours.
- `hoursVariance = actual - estimated`.

### Task Rules

Create task:

- Validation:
  - `projectId`: string, nullable.
  - `title`: 2–200.
  - `description`: max 2000, nullable.
  - `status`, `priority`: enums.
  - `assigneeId`: nullable; if provided verify user in tenant → 400 `invalid_assignee`.
  - `dueDate`: ISO date.
  - `estimatedHours`: positive, nullable.
- Requires project exists in tenant if `projectId` set → 404.
- Injects `createdById = caller`.
- Notification to assignee: task assigned, priority `MEDIUM`, metadata `{ taskId }`.

List tasks by project:

- Requires project exists in tenant → 404.
- Top-level tasks (`parentTaskId: null`).
- Filters: status, priority, assigneeId, search.
- Includes subTasks ordered by priority desc.
- Order: priority desc, dueDate asc.
- Pagination.

Get task by ID:

- Any authenticated tenant user; tenant-scoped, no ownership/assignee check.

Update task:

- Owner/HR/Manager only.
- Existence check.
- Verifies new assignee if present.
- Updates allowed fields; cannot change projectId/parentTaskId through schema.
- If assignee changed, notifies new assignee.
- No `completedAt` handling; actualHours editable; does not enforce status/subtask completion rule.

Update task status (`PATCH /tasks/:id/status`):

- Any authenticated tenant user.
- Tenant-scoped lookup; 404 if absent.
- Comment says only assignee/manager, but `isManager` is computed and never used. **Any tenant user can change any task's status.**
- Validation presumably status and optional actualHours.
- Transaction:
  - If new status is `DONE`, count subtasks with `parentTaskId = task.id` and status not `DONE`.
  - If any open, throws repository `Error("Cannot complete task: N sub-task(s) are not done yet.")`.
  - Service catches message containing `"sub-task"` → 400 `open_subtasks_exist`.
  - Updates status, optional actualHours.
  - If status is `DONE`, sets `completedAt = now`; otherwise sets `completedAt = null`.
- Notifications:
  - Creator.
  - Assignee if different from creator.
  - All active `MANAGER` users excluding assignee and creator (does not exclude the updater).
  - Title/message contain status, new status, and updater name (`firstName + lastName` or email or `"Someone"`).
  - Metadata `{ oldStatus, newStatus, taskId }`.

Create sub-task (`POST /tasks/:id/subtasks`):

- Fetch parent task.
- Verify assignee if present.
- Repository fetches parent; if parent itself has `parentTaskId` → error `"one level"`.
- Service catches `"one level"` → 400 `subtask_nesting_not_allowed`.
- Creates with inherited `projectId`, `parentTaskId = parent.id`, `createdById = caller`, default status `TODO`.
- Notifies assignee.

My tasks (`GET /tasks/me`):

- Assignee = caller.
- `parentTaskId: null`.
- Optional status/priority filters.
- Includes subtasks ordered by priority desc.
- Order: priority desc, dueDate asc.
- Pagination.

Overdue report:

- Tasks tenant-scoped with `dueDate < now` and status not in `DONE`,`BLOCKED`.
- Selects assignee/project.
- Order `assigneeId` asc, `dueDate` asc.
- Groups by `assigneeId ?? "unassigned"`, preserving assignee name.
- Returns:
  ```json
  {
    "assigneeId": "...",
    "assigneeName": "...",
    "tasks": [
      {
        "id": "...",
        "title": "...",
        "priority": "...",
        "dueDate": "...",
        "status": "...",
        "projectId": "...",
        "projectName": "..."
      }
    ]
  }
  ```
- Selected task fields exclude `tenantId`, `parentTaskId`, `assigneeId`, `createdById`.

### Edge Cases

- Generic task update can set status `DONE` without subtask check and without setting `completedAt`.
- Status route can be used by any tenant user despite intent.
- No delete endpoints.
- Cancelling project blocks unfinished tasks, but no other project status change touches tasks.
- `ownerId` accepts a non-UUID string in validation; repository/Prisma will handle invalid input.
- Due date ordering with null due dates depends on database behavior.

---

## 8.12 Payroll

**Base path:** `/api/v1/payrolls`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| GET | `/runs` | Owner/HR | List payroll runs (`validate(listRunsQuerySchema)` on GET) |
| POST | `/runs` | Owner/HR | Create payroll run |
| PATCH | `/runs/approve/:id` | Owner/HR | Approve DRAFT run |
| PATCH | `/runs/mark-paid/:id` | Owner/HR | Mark APPROVED run as paid |
| GET | `/runs/entries/:id/:userId` | Any auth at route; service self or Owner/HR/Manager | Get payslip entry |
| GET | `/runs/:id` | Owner/HR | Get run with entries |
| GET | `/incentives` | Owner/HR | List incentives |
| POST | `/incentives` | Owner/HR | Create incentive |
| DELETE | `/incentives/:id` | Owner/HR | Delete incentive |
| GET | `/report/summary` | Owner/HR | Department payroll summary |

### Route/Validation Issue

- `GET` routes use `validate(...)` with query-oriented schemas, but validation only inspects `req.body`.
- `GET /report/summary` has required month/year in its schema; because the middleware validates the body, it can fail when called as a normal GET. In practice query parameters are not validated/parsed by this middleware.

### Create Payroll Run

- Validation: `month` 1–12, `year` 2000–2100.
- Duplicate tenant/month/year → 409 `run_already_exists`.
- Status created as `DRAFT`.
- After run creation, notifications are sent to all `TENANT_OWNER` users requesting approval, priority `HIGH`, metadata `{ month, year }`.
- Calculation:
  - Period:
    - Start = local `new Date(year, month - 1, 1)`.
    - End = local `new Date(year, month, 1)` (exclusive).
  - `hoursPerDay` from attendance settings `workDayStart`/`workDayEnd`, else `8`.
  - `workingDaysPerMonth` = `settings.workingDays.length * 4`, else `22`.
  - Eligible employees:
    - Tenant users with `isActive: true` and `salary not null`.
    - No role/status filter, so all roles including non-employees and terminated status users (if isActive true) can be included.
  - For each employee:
    - Find first active insurance enrollment (take 1) with plan.
    - Sum approved timesheets in period with `overtimeHours > 0`.
    - Unlinked incentives (`payrollEntryId: null`) effective within period:
      - `DEDUCTION` → deductions.
      - `BONUS`, `COMMISSION`, `OVERTIME`, `OTHER` → bonuses.
    - `hourlyRate = baseSalary / (workingDaysPerMonth * hoursPerDay)`.
    - `overtimePay = overtimeHours * hourlyRate * 1.5`.
    - `insuranceAmount = salaryAtEnrollment * plan.salaryPercentage / 100`.
      - **Inconsistency:** plan `salaryPercentage` is validated as a fraction 0–1 and enrollment uses `salary * salaryPercentage`; dividing by 100 here makes payroll deduction 100× smaller.
    - `netSalary = baseSalary + overtimePay + totalIncentives - totalDeductions - insuranceAmount`.
    - Creates `PayrollEntry`.
  - Links included unlinked incentives by `updateMany` setting `payrollEntryId`.
- Returns run with selected fields.

### Get / List Runs

- List runs (tenant-scoped and pagination/filter behavior via service/repo).
- `GET /runs/:id` includes entries, users, departments and incentives.
- Approve:
  - Must be `DRAFT`; otherwise 400 `run_not_draft`.
  - Update by `id`: status `APPROVED`, `approvedBy`, `approvedAt`.
  - Notify every entry user: payroll approved, priority `HIGH`, metadata `{ payrollRunId, month, year }`.
- Mark paid:
  - Must be `APPROVED`; otherwise 400 `run_not_approved`.
  - Sets status `PAID`, `paidAt`.
  - Update filter is by `id` (after scoped fetch), no tenant in write.

### Payslip

`GET /runs/entries/:id/:userId`

- Run must exist in tenant; otherwise 404.
- Access:
  - Requester self, OR
  - Requester role in `TENANT_OWNER`, `HR_ADMIN`, `MANAGER`.
  - Otherwise 403 `payslip_forbidden`.
- Entry must exist for tenant/run/user; otherwise 404.
- Returns entry JSON.
- README claims a PDF payslip, but the implementation returns JSON.

### Incentives

- List:
  - Query filters: `userId`, `type`, `month`, `year`, `page`, `limit`.
  - Date filtering applies only when both `month` and `year` are provided.
  - Ordered by `effectiveDate` desc.
  - Includes user, creator, payrollEntry.
  - Pagination.
- Create:
  - Validation:
    - `userId`: string, required, **not UUID-validated** (recent commit).
    - `type`: IncentiveType.
    - `amount`: positive.
    - `description`: trimmed, max 500, nullable/empty allowed.
    - `effectiveDate`: ISO date.
  - Injects `createdBy`.
  - No verification that user exists in tenant.
  - No notification.
- Delete:
  - Find tenant-scoped incentive; 404 if absent.
  - If linked to a `PAID` payroll run → 400 `incentive_linked_to_paid`.
  - Otherwise hard delete.
  - If linked to DRAFT/APPROVED entry, entry totals are **not** recalculated.

### Summary Report

`GET /report/summary`

- If no run for requested month/year → 404.
- Groups entries by department ID/name, fallback `"no_department"` / `"No Department"`.
- Sums per department:
  - base salary
  - overtime
  - incentives
  - deductions
  - net
  - headCount
- Returns `grandTotal`.
- Response shape:
  ```json
  {
    "runId": "...",
    "status": "...",
    "month": 1,
    "year": 2026,
    "departments": [ ... ],
    "grandTotal": 0
  }
  ```
- Query validation caveat as above.

### Edge Cases / Bugs

- Insurance `/100` mismatch with enrollment.
- Zero working days or start=end can make `hourlyRate` infinite/NaN.
- Working days per month fixed at weeks × 4, not actual month.
- Includes all roles with salary.
- Incentive delete does not update linked entry totals for DRAFT/APPROVED runs.
- Payslip route relies on service for role check; no PDF.
- `GET` query validation ineffective.

---

## 8.13 Reports

**Base path:** `/api/v1/reports`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| GET | `/types` | Owner/HR/Manager | List report types |
| GET | `/history` | Owner/HR | Cloudinary export history |
| GET | `/:type/preview` | Owner/HR/Manager | Paginated preview |
| GET | `/:type/export/pdf` | Owner/HR/Manager | PDF export |
| GET | `/:type/export` | Owner/HR/Manager | CSV export |
| GET | `/:type` | Owner/HR/Manager | Full report |

README claims POST endpoints, but implementation uses GET.

### Report Types and Logic

All report filters parse dates; invalid produces 400:
- `validation.reports.startDate.invalid`
- `validation.reports.endDate.invalid`
- `startDate > endDate` → 400 `validation.reports.dateRange.invalid`

Preview pagination:
- `page` and `limit` must be positive integers; otherwise 400 `validation.reports.page.invalid` / `validation.reports.limit.invalid`.
- Preview generates **all rows first** and then slices in memory.
- Meta: `total`, `page`, `limit`, `totalPages = max(1, ceil(total / limit))`.

#### `headcount`

- Roles: Owner/HR/Manager.
- Filters: department, user.
- Data:
  - Active users with role `EMPLOYEE` and status `ACTIVE`.
  - Grouped by department; fallback unassigned.
  - Sorted by department name.

#### `leave-summary`

- Roles: Owner/HR/Manager.
- Filters: date range, department, user.
- Data:
  - `LeaveRequest.startDate` between start and end only.
  - Grouped per employee.
  - Counts per status: approved, rejected, pending, cancelled, total.
  - Sorted by employee name.

#### `overtime`

- Route allows Owner/HR/Manager, but **service restricts to Owner/HR**; others get 403 `reports.forbidden_for_type`.
- Threshold from attendance settings or default 8; >24 interpreted as minutes.
- Data:
  - Tenant timesheets with `totalHours > threshold`, status `SUBMITTED` or `APPROVED`, date range, department/user filters.
  - `overtime = sum(max(0, totalHours - threshold))`.
  - Entry count.
  - Sorted by overtime desc.
- Does not use stored `overtimeHours` or late/early fields; derives overtime from `totalHours - threshold`.

#### `asset-custody`

- Roles: Owner/HR/Manager.
- Filters: department, user; **date filters ignored**.
- Data:
  - Active custodies (`returnedAt: null`).
  - Flattened fields:
    - `custodyId`, `assetId`, `assetName`, `category`, `serialNumber`, `assetStatus`, `assignedAt`, `conditionOut`, `userId`, `employeeName`, `employeeEmail`, `employeeCode`, `departmentId`, `departmentName`.

#### `task-completion`

- Roles: Owner/HR/Manager.
- Filters: date range (on `createdAt`), userId (assignee), department (assignee department).
- Data:
  - Grouped by `projectId + assigneeId`.
  - Counts total and per status: `TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`, `BLOCKED`.
  - Sorted by project name, assignee name.

### Full Report (`GET /:type`)

- Validates type.
- Returns `{ data: { type, filters, rows } }` (no pagination).

### Export (`GET /:type/export` CSV and `GET /:type/export/pdf`)

- Validates type and format (`csv` or `pdf`).
- Generates full report rows.
- Timestamp UTC `YYYYMMDD-HHmmss`.
- Filename: `${type}-${stamp}.${format}`.
- CSV:
  - All columns via custom serializer.
  - Potential CSV formula injection because values are not sanitized against leading `=`, `+`, `-`, `@`.
- PDF:
  - PDFKit landscape A4, margin 32.
  - Header: report label, generated date, read-only notice.
  - Filters box.
  - Table uses **first 6 keys** flattened from rows.
  - Weighted column widths based on key names.
  - Alternate row stripes, page-break with repeated header.
  - Empty message when no rows.
- Cloudinary upload:
  - Folder `reports/{tenantId}`.
  - Public ID: safe base filename.
  - `resource_type`: `image` for PDF, `raw` for CSV.
  - Format extension, overwrite true.
  - Context metadata: `reportType`, `generatedBy`, and base64-encoded JSON filters.
- Response:
  - `Content-Type`
  - `Content-Disposition: attachment; filename=...`
  - `X-Cloudinary-Url`

### Export History (`GET /history`)

- Owner/HR only.
- Cloudinary search query: `folder=reports/{tenantId}`.
- Sorted by `created_at` desc, max 100 results.
- Maps:
  - `reportType`: custom context or filename prefix.
  - `generatedBy`: null unless present.
  - `generatedAt` from Cloudinary timestamp.
  - `format`, `fileName` (`public_id + extension`), `downloadUrl` (`secure_url`).
  - `filters` parsed from base64 context or `{}`.
- Optional `page`/`limit` query, default 20, max 100.

### Edge Cases

- Query validation is ineffective globally; reports service validates parsed dates itself.
- CSV injection risk.
- PDF truncates to first 6 columns.
- `asset-custody` and `headcount` ignore date filters; `leave-summary` uses only `startDate` for range.
- Preview loads all rows before slicing.
- History hard-capped at 100.
- Export stores every export in Cloudinary without retention policy.

---

## 8.14 Dashboard

**Base path:** `/api/v1/dashboard`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| GET | `/overview` | Owner/HR/Manager | Dashboard overview |

Only this endpoint exists; README lists more routes that are not implemented.

### Service Behavior

Runs 28 repository queries concurrently (`Promise.all`) and returns:

```json
{
  "status": "success",
  "data": {
    "keyMetrics": { ... },
    "charts": { ... },
    "insights": { ... },
    "rawData": { ... }
  }
}
```

### `keyMetrics`

- `totalEmployees`: users in tenant with `status: ACTIVE` (counts all roles, no `isActive` filter).
- `totalDepartments`: count.
- `totalProjects`: count.
- `totalTasks`: count.
- `pendingLeaves`: count status `PENDING`.
- `activeAssets`: count assets status `ASSIGNED` (not `AVAILABLE`).
- `averageSalary`: average salary among `status: ACTIVE` users with salary, fixed 2.

### Charts

Pie charts:

- `employeesByDepartment` — all users, count, order count desc.
- `employeesByStatus`.
- `employeesByGender` — null mapped to `"Not Specified"`.
- `projectStatus`.
- `assetStatus`.
- `assetCondition`.
- `leaveRequestStatus`.

Histograms:

- `employeesByJobTitle` — active (`status: ACTIVE`) users with jobTitle, fallback `"Unassigned"`.
- `attendanceByDepartment` — last 30 days timesheets with checkIn present; present/absent percentages.
- `salaryByDepartment` — users with salary; avg/total/count sorted avg desc.
- `leaveRequestsByDepartment`.
- `overtimeByDepartment` — last 3 months with `overtimeHours > 0`; total/avg/records sorted total.
- `taskStatus`.
- `taskPriority`.
- `assetsByCategory` — order count desc.
- `insuranceEnrollmentByPlan` — active enrollments grouped by plan name.

Line charts:

- `hiringTrend` — `hireDate` >= now minus 12 months, grouped by date `YYYY-MM-DD`, count.
- `leaveRequestsTrend` — raw `groupBy` leave status `{status, count}` (not actually temporal).

### Insights

- `topDepartments`: users count desc, take 5.
- `topJobPositions`: active jobTitle not null, take 10.
- `recentHires`: `createdAt` >= now minus 30 days, take 10; returned `count` equals list length (max 10).
- `employeeTurnover`:
  - `employeesAtYearStart`: users with `createdAt <= now - 1 year`.
  - `terminatedLastYear`: users with status `TERMINATED` and `updatedAt` within the last year.
  - `rate = terminatedLastYear / employeesAtYearStart * 100`, fixed 2.
- `attendanceOverview`: presentPercentage, absentPercentage, totalRecords; present means `checkIn` not null.
- `insuranceOverview`: active users (`status: ACTIVE`) vs distinct users with active enrollment; rate fixed 2.
- `projectsOverview`: totalProjects, totalTasks, overdueTasksCount (`dueDate < now` and status not in `DONE`; includes `BLOCKED`).
- `payrollOverview`: totalMonthlyPayroll = sum salary of `status: ACTIVE` fixed 2, averageSalary, payrollRunsThisYear (current year, any status).

### `rawData`

- `salaryByDepartment`
- `attendanceByDepartment`
- `overtimeByDepartment`
- `leaveByDepartment`
- `insuranceStats`

### Edge Cases

- "Employees" metrics count all roles because no role filter.
- `activeAssets` means `ASSIGNED`.
- Attendance based on existing timesheet rows, not expected working days.
- Turnover proxy uses `createdAt` and `updatedAt`, not termination date.
- `recentHires.count` capped at 10.
- `leaveRequestsTrend` is a status distribution, not a time series.

---

## 8.15 Chatbot

**Base path:** `/api/v1/chatbot`

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| POST | `/message` | All four tenant roles, chatbot limiter (30/min), `validate(sendMessageSchema)` | Send message |
| GET | `/sessions` | All four tenant roles | List sessions |
| GET | `/sessions/:sessionId/messages` | All four tenant roles | Get session messages |
| GET | `/config` | All four tenant roles | Return model and system prompt |

All routes require `requireAuth` + `checkRole` including all tenant roles.

### Message Validation

- `message`: trimmed, 1–4000, required. Validation messages are English rather than i18n.
- `sessionId`: UUID optional.

### Config Endpoint

`GET /config` returns:

```json
{
  "success": true,
  "data": {
    "model": "gemini-3.1-flash-lite",
    "systemPrompt": "<full system prompt>"
  }
}
```

- It is called with no parameters, so the system prompt is built with defaults: role `EMPLOYEE`, employee/tenant `"UNKNOWN"`.
- Exposes the full system prompt to any authenticated tenant user.

### System Prompt Summary

- Nezuko is an internal HR assistant.
- Security/role rules.
- Treats elevated roles as `"HR"` or `"MANAGER"`.
  - Note: actual role enum is `HR_ADMIN`, so the prompt's role check does not match the real role value.
- Prompt-injection/secret protection.
- Tool-only data access.
- No writes.
- Scope and response style.
- Escalation instructions.

### Gemini Configuration

- Generation config:
  - `maxOutputTokens`: 2048
  - `temperature`: 0.7
  - `topP`: 0.95
  - `topK`: 40
- `getModel()` returns `null` if no API key/client.

### Session and Message Flow

- `findOrCreateSession`:
  - If `sessionId` provided, finds first session by `id`, tenant, user, including messages ordered `createdAt asc` with `take 20` (technically the **oldest** 20 messages, not the latest).
  - If not found/foreign/invalid, silently creates a new session.
- `sendMessage`:
  1. Store USER message before calling Gemini.
  2. Start chat with:
     - system instruction: role `user`, parts prompt.
     - history: USER → `user`, else `model` with text.
     - function declaration tools.
  3. `sendMessage`.
  4. If function calls exist:
     - Execute all via `Promise.all`.
     - Each tool result becomes `{ result: ... }` or `{ error: ... }`.
     - Send tool responses as one message: `{ name, response: result }`.
     - Read final text.
  5. Otherwise read `response.text()`.
  6. Save ASSISTANT message.
  7. Return:
     ```json
     { "success": true, "data": { "sessionId": "...", "reply": "..." } }
     ```
- Failure behavior:
  - Model `null` → generic `Error` → 500.
  - Other Gemini errors mapped to 502:
    - API key / not found / quota / safety / exceeded → `"AI service error"`.
    - Otherwise → `"Chatbot service is temporarily unavailable"`.
  - Failed sends leave the stored USER message in history.

### Tool Functions

All tool functions execute Prisma queries with **no tenant scoping and no authorization checks**; safety relies entirely on the prompt.

- `getEmployeeProfile(employeeId)`:
  - `findUnique` by user ID, include department/tenant.
  - Returns name, email, jobTitle, department, employeeCode, hireDate, salary, status, company, or `"Employee not found"`.
- `getLeaveBalance(employeeId)`:
  - User lookup by ID/tenant.
  - Approved leaves across all time.
  - Sum `ceil((end - start) / day) + 1` calendar days (includes weekends; same-day = 1).
  - `totalAllowed` hardcoded `30`.
  - `remaining = max(0, 30 - used)`.
- `getAttendanceRecords(employeeId, startDate, endDate)`:
  - Timesheets by userId/date range desc, global.
  - Maps date `YYYY-MM-DD`, checkIn/checkOut time parts, totalHours, overtimeHours, status.
  - Empty result returns a message.
- `getPayrollInfo(employeeId, month, year)`:
  - Payroll entries by userId + run month/year, include incentives.
  - Maps info.
- `getInsuranceDetails(employeeId)`:
  - Active enrollments including plan name/type/coverageDetails and dependents.
- `getCompanySettings(tenantId)`:
  - `findUnique` by tenantId; LLM can supply arbitrary tenant ID.
- Unknown tool → `{ error: "Unknown tool" }`.

### Sessions

- `getSessions`:
  - Lists sessions for tenant/user, include latest message (`order createdAt desc, take 1`).
  - `messageCount: s.messages.length` potentially max 1 due to included messages.
  - `lastMessage`.
  - Ordered by `updatedAt desc`, but messages do not update session `updatedAt`, so order may be stale.
- `getSessionMessages`:
  - Finds session by id/tenant/user.
  - Not found → `BadRequest("Session not found")` (HTTP 400, English).
  - Returns messages ascending mapped to `{ id, role, content, createdAt }`.

### Security/Functional Gaps

- Backend tool calls are not scoped to caller's tenant and not authorized per role.
- Prompt says role `"HR"` but actual role is `"HR_ADMIN"`.
- `/config` exposes system prompt.
- Invalid/foreign `sessionId` creates a new session rather than returning error.
- History takes oldest 20 messages.
- User message persists on AI failure.
- Leave balance uses hardcoded 30 and inclusive calendar days across all time.

---

## 8.16 Notifications

**Base path:** `/api/v1/notifications`

### Routes

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/` | Tenant user or super admin | List notifications |
| GET | `/unread-count` | Tenant user or super admin | Unread count |
| PATCH | `/mark-all-seen` | Tenant user or super admin | Mark all seen |
| PATCH | `/:id/seen` | Tenant user or super admin | Mark one seen |

All routes use `requireUserOrSuperAdminAuth`.

### Context

- If `req.superAdmin` exists → `{ superAdminId }`.
- Otherwise → `{ tenantId: req.user.tenantId, userId: req.user.id }`.
- Repository filters exact context fields including `null`, and `deletedAt: null`.

### Listing

- Query:
  - `page` default 1, min 1 (max behavior noted as default/max 1 in extraction; no upper cap).
  - `limit` default 10, clamped 1–100.
  - `filter`: `SEEN` / `UNSEEN`, otherwise `ALL`.
  - Optional `type` (unvalidated; invalid enum may cause Prisma error).
- Ordered by `createdAt` desc.
- Includes user select, tenant, superAdmin.
- Returns notifications + meta.
- Unread count returns `{ count }`.
- `PATCH /:id/seen`: `updateMany` matching id + context + `isSeen: false` + `deletedAt: null`, sets `isSeen = true`, `seenAt = now`; count 0 → 404 `notification.not_found`.
- Mark all seen: `updateMany` for context.
- Soft-delete service exists but no route exposes it.

### Trigger Helper

- Translates `titleKey`/`messageKey` with `i18n.__` and hardcoded locale `"en"`.
- Creates notification with:
  - `priority` default `MEDIUM`
  - `metadata`
  - `actionUrl`
- Errors are caught and logged, not propagated.

### Trigger Catalogue

| Trigger | Recipients | Type | Priority | Metadata/Notes |
|---|---|---|---|---|
| Task assigned | Assignee | TASK | MEDIUM | `{ taskId }` |
| Task status updated | Creator, assignee (if different from creator), all active MANAGERs excluding assignee & creator | TASK | default MEDIUM | Contains old/new status and updater name; metadata `{ taskId, oldStatus, newStatus }` |
| Leave requested | HR_ADMIN (new) and MANAGERs (pending) | LEAVE | HIGH | Applicant name/email; metadata `{ leaveRequestId }` |
| Leave reviewed | Applicant | LEAVE | APPROVED → HIGH, REJECTED → MEDIUM | Dates `en-US` numeric; metadata `{ leaveRequestId, status }` |
| Timesheet reviewed | Timesheet owner | TIMESHEET | MEDIUM | Date `en-US` numeric; metadata `{ timesheetId, status }` |
| Asset assigned | Assignee | ASSET | MEDIUM | Asset name/serial (empty if null); metadata `{ assetId }` |
| Insurance activated (employee) | Employee | INSURANCE | MEDIUM | `{ planName }` |
| Insurance activated (HR) | All HR_ADMINs | INSURANCE | MEDIUM | `{ userId, planName }` |
| Payroll created | All active TENANT_OWNERs | PAYROLL | HIGH | Approval request; `{ month, year }` |
| Payroll approved | Every entry user | PAYROLL | HIGH | `{ payrollRunId, month, year }` |
| Missing documents alert | HR_ADMIN users | SYSTEM | MEDIUM | Triggered immediately upon employee creation; `{ employeeUserId }` |
| New tenant notification | Active SuperAdmins | SYSTEM | HIGH | Name/slug; `{ tenantId }`; helper `triggerNewTenantNotification` is unused in the codebase |

### Deadline Checker (`checkTaskDeadlines`)

- Runs at startup and every 24 hours.
- Uses UTC `now`.
- **Due tomorrow:**
  - Tomorrow window: `[next day start UTC, day after start UTC)`.
  - Tasks with `dueDate` in window, status not `DONE`, `assigneeId` not null.
  - For each assignee, checks existing notification:
    - `userId`, type `TASK`, `deletedAt: null`, metadata path `["taskId"]` equal task ID.
    - If existing metadata `deadlineType` is `"DUE_TOMORROW"` or `"OVERDUE"` → skip; otherwise create due-tomorrow notification:
      - priority `HIGH`
      - metadata `{ taskId, deadlineType: "DUE_TOMORROW" }`.
- **Overdue:**
  - Tasks with `dueDate < todayStart UTC`, status not `DONE`, `assigneeId` not null.
  - Existing check skips only if existing metadata `deadlineType === "OVERDUE"`.
  - Creates overdue notification with priority `URGENT`, metadata `{ taskId, deadlineType: "OVERDUE" }`.
- Bugs:
  - `findFirst` has no ordering/relevance filter.
  - Status-update notifications share the same `taskId` but have no `deadlineType`, so they may be treated as existing and suppress deadline notifications.
  - Dedup logic can also generate duplicates depending on which notification is returned first.

---

## 8.17 Booking Demo Requests

**Base path:** `/api/v1/booking-demo-request`

### Routes

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/` | Public, `validate(createBookingDemoRequestSchema)` | Submit demo request |
| GET | `/` | Super admin (`requireSuperAdmin`, cookie JWT only) | List demo requests |

### Create

Validation:

- `fullName`: 2–100, trimmed.
- `email`: valid email, trimmed and lowercased.
- `companyName`: 2–120.
- `jobTitle`: 2–80.
- `phone`: international phone schema, E.164 validity.
- `employeeCount`: one of the EmployeeCount enum values.
- `interests`: array minimum 1, values `CORE_HR`, `TALENT`, `SPEND` (uppercase). `Interest.ALL` exists in DB enum but is rejected by validation.

Duplicate detection:

- Same normalized email (case-insensitive) **or**
- Same `companyName` (case-insensitive) **or**
- Same `phone` exact
→ 409 `booking_demo_request.duplicate_request`.

Normalization:

- Lowercases/trims email.
- Trims and deduplicates interests.
- `converted` defaults `false`.

No email notification is sent despite README.

### List

- Query behavior:
  - `page` parsed with `parseInt(page, 10)`, min 1 (NaN risk if malformed).
  - `limit = Math.min(100, parseInt(limit ?? 20))` (NaN risk).
  - `converted` filter true/false.
  - `fromDate`, `toDate` parsed with `new Date` (invalid values passed to Prisma).
  - `interests` comma-separated split.
  - `sortBy`: `createdAt` | `fullName` | `companyName`, else `createdAt`.
  - `sortOrder`: only `"asc"` ascends, anything else descends.
  - `search`: fullName/email/companyName case-insensitive plus phone contains.
  - `employeeCount` exact.
  - `interests` uses `hasEvery`.
  - Date range on `createdAt`.
- Response:
  ```json
  {
    "status": "success",
    "items": [ ... ],
    "meta": {
      "total": 0,
      "page": 1,
      "limit": 20,
      "totalPages": 0
    }
  }
  ```

### Edge Cases

- No rate limiting.
- No email sending/conversion workflow.
- NaN pagination values can be forwarded to repository.

---

## 9. State Machines and Lifecycle Rules

### Leave Request

```
PENDING ──approve──> APPROVED (terminal)
   ├──reject───────> REJECTED (terminal)
   └──cancel───────> CANCELLED (terminal)
```

- Only `PENDING` requests can be reviewed or cancelled.
- Exact duplicate dates are blocked across all statuses, including cancelled.
- Reason duplicate check only considers `PENDING`.

### Timesheet

```
DRAFT ──edit/submit──> SUBMITTED ──review──> APPROVED (terminal)
  ^                        │
  │                        └──reject──> REJECTED
  │                                      │
  └──────────── edit/submit ─────────────┘
```

- Creation can start in any status, including `APPROVED`/`REJECTED`, with missing times for non-SUBMITTED statuses (bypass).
- Editable only in `DRAFT` or `REJECTED`.
- Edits can set `DRAFT` or `SUBMITTED`.
- Review requires `SUBMITTED`.
- `REJECTED` can be edited back to `SUBMITTED` and re-reviewed.
- `APPROVED` is effectively terminal (no route changes it).

### Asset

```
AVAILABLE ──assign──> ASSIGNED ──return──> AVAILABLE
                         │
                         ├──transfer──> ASSIGNED (new custody holder)
                         └──generic PATCH can set any status
ANY ──retire (no active custody)──> RETIRED
```

- Assign requires `AVAILABLE`.
- Return requires active custody.
- Transfer requires active custody and a different target user; transfer remains `ASSIGNED`.
- Retire blocked if active custody exists.
- Generic `PATCH` can set arbitrary statuses.
- Delete blocked if `ASSIGNED`; deleting removes custody history.

### Payroll Run

```
DRAFT ──approve──> APPROVED ──mark-paid──> PAID
```

- One run per tenant/month/year.
- No reverse, delete, or re-open endpoint.
- Unlinked incentives are attached at run creation if effective within period.

### Payroll Incentive

- Linked to entry at run creation.
- Can be hard-deleted unless linked to a `PAID` run.
- Deleting from DRAFT/APPROVED run does not adjust entry totals.

### Insurance Plan

- Created active; deletion only sets `isActive = false`.
- No reactivation endpoint.

### Insurance Enrollment

- Created active.
- Only one active enrollment per user across all plans.
- No endpoint to deactivate/end enrollment.
- DB uniqueness prevents re-enrolling same plan even if inactive.

### Insurance Dependent

- Added to active enrollment while under maxDependents and unique nationalId.
- Can be hard-deleted with no active-enrollment check.

### Project

- Status can be changed arbitrarily by update.
- Setting `CANCELLED` blocks non-`DONE`/`BLOCKED` tasks in a transaction.
- No other status transition side effects.

### Task

- Status changes arbitrary via generic update or status endpoint.
- Status endpoint blocks `DONE` while any subtask is not `DONE`.
- Status endpoint sets `completedAt` for `DONE` and clears it otherwise.
- Generic update can set `DONE` bypassing both checks.

### Employee

```
ACTIVE / INACTIVE ──delete──> TERMINATED
```

- Delete is soft status change to `TERMINATED`.
- `isActive` remains true.
- No restore.
- Login rejects terminated users.

### Notification

- Created unseen (`isSeen = false`).
- Can be marked seen individually or all at once.
- Soft-delete supported at service/repository layer but not exposed via route.

---

## 10. Background Jobs and Scheduled Logic

- `notificationService.checkTaskDeadlines()`:
  - Invoked once at server startup and every 24 hours via `setInterval` in `src/server.ts`.
  - Creates due-tomorrow (`HIGH`) and overdue (`URGENT`) task notifications for assignees.
  - Dedup based on existing notifications by `taskId` metadata and deadlineType.
  - Has ordering/dedup bugs described in section 8.16.
- No other cron, queue, retry or scheduled jobs exist.
- No email/SMS dispatch pipeline.

---

## 11. Invariants and Business Rule Catalogue

### Tenant and User

- Email is unique per tenant.
- Employee code is globally checked.
- Employee deletion is soft termination, not deletion.
- Employee list includes all tenant roles, not just employees.
- Login requires active tenant and active user in lookup, but password and terminated checks happen after.
- Auth middleware trusts token claims and does not re-check current user/tenant state.
- Super-admin routes use cookie-only token and separate token type.

### Company

- One `CompanySettings` and one `AttendanceSettings` per tenant.
- Working days must have at least one day and no duplicates.
- Work day start must be before end.
- Rounding requires allowed minute increment; geofence requires lat/lng/radius.
- Disabling rounding/geofence explicitly clears related fields.
- Company slug is generated from name, not client-supplied.

### Departments

- Department name unique per tenant.
- No circular parent chain and parent cannot be self.
- Cannot delete department with assigned users.
- Direct children only returned from getOne.

### Leave

- Only `EMPLOYEE` role can create and cancel.
- Only `HR_ADMIN`/`MANAGER` can list and review (tenant owner omitted).
- Leave duration counts weekdays (Mon–Fri) inclusive, max 30, min 1.
- Pending duplicate reason blocked; exact date duplicate blocked for all statuses.
- Reviewer cannot review own request.
- Reject requires note.
- Review and cancel use conditional updates for concurrency.

### Attendance/Timesheets

- Timesheet unique per tenant/user/date.
- Attendance location marking only for `EMPLOYEE`.
- Feature must be enabled; location required if configured.
- Geofence radius comparison uses Haversine in metres.
- First mark creates check-in; second completes check-out; third blocked.
- Timesheet total hours deduct late/early minutes beyond grace, then floor.
- Overtime derived from total hours minus threshold.
- Threshold <= 24 is hours, > 24 is minutes.
- Only DRAFT/REJECTED editable; review only SUBMITTED.
- Future dates blocked.
- submittedBy recorded.
- Approved timesheets feed payroll overtime.

### Assets

- Serial number unique per tenant when present.
- Assign only from AVAILABLE; return only with active custody; transfer only with active custody and different user; retire only with no active custody.
- Custody is closed on return/transfer; history retained unless asset deleted.
- Depreciation is straight-line over 5 years using elapsed years, clamped at 0 book value.
- Worse-condition return produces warning.

### Insurance

- Plan name unique per tenant.
- `salaryPercentage` is a fraction between 0 exclusive and 1 inclusive.
- Plan deactivation only, no reactivation.
- Only one active enrollment per user.
- Plan must be active to enroll.
- Salary must be > 0.
- Enrollment start/end order enforced.
- Dependents limited by plan `maxDependents`, unique nationalId per enrollment.
- Dependent age rule requires DOB at least 22 years in the past.
- Coverage report only resolves first 10 plans due to default pagination.
- Payroll insurance deduction has `/100` inconsistency.

### Projects/Tasks

- Project names unique per tenant (create only, not update).
- Project owner required and defaults to creator.
- Due date >= start date when both provided.
- Sub-tasks limited to one level.
- Task/DONE blocked by open subtasks only through status route.
- Project cancellation blocks unfinished tasks.
- Task notifications go to creator, assignee, and managers (with exclusions).
- Any tenant user can read a task and change its status.
- No delete endpoints.

### Payroll

- One run per tenant/month/year.
- Run must be DRAFT to approve; APPROVED to mark paid.
- Base eligibility: active users with salary, all roles.
- Incentives effective within period and unlinked are attached and included.
- Overtime only from approved timesheets with overtimeHours > 0.
- Overtime multiplier is 1.5.
- Insurance uses enrollment plan salary fraction divided by 100 (inconsistent).
- Net salary = base + overtime + incentives - deductions - insurance.
- Payslip access limited to self or Owner/HR/Manager.
- Incentives linked to paid runs cannot be deleted.
- Summary groups by department with fallback.

### Reports/Dashboard/Chatbot/Notifications

- Reports generate on demand and export to Cloudinary; history capped at 100.
- Overtime report type restricted to Owner/HR despite route role including Manager.
- Dashboard metrics include all roles in employee counts.
- Chatbot tools are global and prompt-trusted, not tenant-enforced.
- Notifications are context-scoped by exact tenant/user/superAdmin fields.
- Notification template locale is hardcoded English.
- Deadline checker runs every 24 hours.

---

## 12. Known Gaps, Bugs, Security Observations and README Discrepancies

### Authentication and Security

- No rate limiting on login or demo booking; global rate limiter unused.
- No account lockout, password reset, email verification or refresh tokens.
- JWT revocation absent; user/tenant active state is not re-checked on every request.
- Terminated users with existing tokens remain authenticated until token expiry.
- Production cookies use `sameSite: "none"` without CSRF token protection.
- `JWT_COOKIE_EXPIRES_IN` has no default → invalid cookie expiry if unset.
- `clearCookie` options differ from `setCookie` options.
- User and super-admin share the same `jwt` cookie, so switching roles can overwrite the other session.
- Super-admin login lacks `validate` middleware despite a schema existing.
- Super-admin middleware accepts only cookie, not Bearer.
- `requireSuperAdmin` converts all failures (including wrong role) to HTTP 401.
- Login email is exact-match while validation does not normalize case/trim.
- Inactive tenant/user branches are mostly unreachable because lookups filter active records.
- `GET /auth/me` lacks tenant filter.
- Chatbot tools are not tenant-scoped or authorization-checked; the model can query arbitrary employee/tenant data if it supplies IDs.
- Chatbot `/config` exposes the full system prompt.
- Chatbot prompt checks role `"HR"` instead of actual `"HR_ADMIN"`.
- Insurance cost preview lets an `EMPLOYEE` supply an arbitrary `userId` query and see another employee's salary/cost.
- Reports CSV output does not sanitize spreadsheet formula injection prefixes.
- Generic task status update by any tenant user is allowed; `isManager` computed but unused.
- Asset routes lack validation and use undefined `req.t`, so translated errors are unavailable.
- No request-level audit log; Morgan request logging only.

### Business Logic Bugs / Inconsistencies

- **Asset transfer notification crashes after commit:** `activeCustodyAny.asset.id` is accessed but repository active-custody query does not include `asset`; transaction commits, then API returns 500.
- **Asset assign/return race condition:** service compares `error.message === "RACE_CONDITION"` while repository throws a different message, yielding 500 instead of handled conflict.
- **Department errors become 500:** `DEPARTMENT_NAME_ALREADY_EXISTS`, `CIRCULAR_REFERENCE_ERROR`, `DEPARTMENT_HAS_EMPLOYEES`, `DEPARTMENT_NOT_FOUND` are plain `Error`s.
- **Timesheet creation bypass:** create schema accepts `APPROVED`/`REJECTED`/`DRAFT` with missing times; only `SUBMITTED` enforces both times.
- **Timesheet update bypass:** update route can move `DRAFT` to `SUBMITTED` and only allows DRAFT/SUBMITTED, but creation can start terminal.
- **Timesheet threshold interpretation:** threshold > 24 treated as minutes, otherwise hours, without explicit unit.
- **Timesheet total hours floor/subtraction:** late/early minutes are subtracted then floored, possibly producing 0/odd results.
- **Overnight shifts** fail `checkOut <= checkIn`.
- **Payroll insurance `/100` mismatch:** enrollment cost uses fraction multiplication; payroll divides by 100, making deduction 100× smaller.
- **Payroll zero working days / equal work start-end** can produce infinite/NaN hourly rate.
- **Payroll working days/month** fixed to settings days × 4, not actual month.
- **Payroll includes all roles** with salary, not only employees.
- **Payroll deleted incentive** does not recalculate entry totals for DRAFT/APPROVED runs.
- **Payroll GET summary validates body:** required query params can cause failure on normal GET.
- **Global GET validation ineffective:** `validate` inspects only `req.body`, not `req.query`.
- **Insurance coverage report** only resolves first 10 plans due to default pagination.
- **Insurance dependent age rule** rejects dependents under 22 (unusual/opposite of typical child rules).
- **Insurance plan update repo** writes `tenantId` as part of update payload.
- **Insurance enrollment monthlyCost vs payroll insuranceAmount** inconsistent.
- **Leave exact duplicate rule** blocks dates even when previous request is cancelled/rejected.
- **Leave review/cancel writes** use conditional `updateMany` by `id`/status without tenant after scoped fetch.
- **Employee document delete public ID** likely misses folder prefix, so Cloudinary destroy may fail while DB row is removed.
- **Employee document upload Multer errors** become 500.
- **Employee list includes all roles and terminated users.**
- **Employee update** does not check duplicate email; department FK existence not checked.
- **Employee creation** immediately sends missing-documents alert and returns temp password plaintext; no welcome email.
- **Asset depreciation** uses fixed 5-year life, includes retired assets, no residual value.
- **Asset generic update** bypasses state machine and validation.
- **Asset assign** does not verify target user belongs to tenant.
- **Asset custody active query** missing `asset` include causing transfer bug.
- **Chatbot session history** takes oldest 20 messages (`asc` + `take 20`) instead of latest.
- **Chatbot failed send** still persists USER message.
- **Chatbot session listing** `messageCount` is derived from latest-message include (max 1), and session `updatedAt` is not refreshed on messages.
- **Chatbot invalid/foreign sessionId** silently creates a new session.
- **Chatbot leave balance** hardcoded 30, includes weekends, counts all time.
- **Notification trigger locale** hardcoded `"en"`.
- **Notification deadline dedup** may suppress legitimate notifications or create duplicates because `findFirst` has no ordering and status-update notifications share `taskId` without deadlineType.
- **Notification type filter** unvalidated; invalid enum can cause Prisma error.
- **Notification soft delete** exists only in service/repo, no route.
- **Dashboard** employee counts include all roles; `activeAssets` means `ASSIGNED`; attendance uses timesheet rows not expected days; turnover uses `createdAt`/`updatedAt`; `recentHires.count` capped at 10; `leaveRequestsTrend` is status distribution not temporal.
- **Reports** only GET (README says POST); `headcount` and `asset-custody` ignore date filters; `leave-summary` uses only startDate for range; `overtime` ignores stored overtimeHours and late/early; preview loads all rows before slicing; PDF first 6 columns; CSV injection; history max 100.
- **Booking demo** no email despite README; NaN pagination risk; invalid dates passed to Prisma; no rate limit.
- **Department getOne** returns direct children only (not recursive hierarchy); update accepts empty object; manager role not validated.
- **Company settings** `requireLocation` schema default true vs repo upsert false; slug conflicts unhandled; logo delete public ID parsing fragile; company email/domain not editable.
- **Attendance location marking** does not enforce working days, late/early grace or rounding; location not persisted; can compute negative standard hours if work day end < start.
- **Asset/company/employee** error localization inconsistencies (`req.t` vs `req._t`).
- **Global error handler** exposes raw Prisma/Multer messages on 500.

### Data/Modeling Concerns

- `Plan` enum unused.
- Entity `Float` used for money and hours; potential precision issues.
- Mixed UTC vs local time in date calculations.
- No soft-delete for many entities; hard deletes used for dependent/incentive/asset custody.
- Department hierarchy has no cascade; user/department integrity relies on service checks.
- No DB-level check constraints enforcing state transitions or ranges (validation/service only).

### README Discrepancies

- README states 18 models / 15 enums; actual code has 23 models / 20 enums.
- README states 15 modules; actual module inventory is 17.
- README states 14 migrations; repository has 16.
- README cookie `sameSite: "strict"`; code uses `"none"` in production and `"lax"` otherwise.
- README reports endpoints as POST; implementation uses GET.
- README claims payroll PDF payslip; implementation returns JSON.
- README claims demo booking email notification; email service is commented out and no email is sent.
- README lists dashboard routes that do not exist; only `GET /overview` exists.
- README uses `/chatbot/sessions/:id/messages`; actual route parameter is `:sessionId`.
- README lists error classes count differently from actual 17.
- README lists script names that differ from actual package scripts.
- README lists environment variables (`SESSION_SECRET`, `SMTP_*`, `BOOKING_NOTIFICATION_EMAIL`) that are unused.
- `public/index.html` static page is not served by the API process.

---

*End of business logic reference.*

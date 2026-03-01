# Phase 1 — Architecture Review & Refactoring

## Overview

This document records all architectural changes made during Phase 1 of the Money Manager to Personal Finance Tracking Portal conversion. Every change prioritizes backward compatibility with existing API contracts while improving code quality, security, and maintainability.

---

## 1. Issues Identified

### Backend

| # | Issue | Severity | Category |
|---|-------|----------|----------|
| 1 | No `spring-boot-starter-validation` — zero Bean Validation on DTOs | High | Validation |
| 2 | Same DTO used for request and response (e.g. `ProfileDTO` had `password` field exposed) | High | Security |
| 3 | Mapping logic (entity <-> DTO) embedded in service classes (violates SRP) | Medium | Architecture |
| 4 | Services throw `RuntimeException` instead of domain exceptions (`IncomeService`, `ExpenseService`, `CategoryService`) | High | Exception Handling |
| 5 | CORS allows all origins (`*`) — production security risk | High | Security |
| 6 | No structured logging configuration (no `logback.xml`) | Medium | Observability |
| 7 | No correlation ID propagation across request lifecycle | Medium | Observability |
| 8 | Commented-out code littered throughout (`ProfileService`, `ProfileController`) | Low | Code Quality |
| 9 | `ExcelController` and `EmailController` inject 3-5 services each — controller doing orchestration | Medium | SRP Violation |
| 10 | `DashboardService` returns `Map<String, Object>` instead of typed DTO | Medium | Type Safety |
| 11 | `JwtRequestFilter` doesn't handle JWT parsing exceptions (expired, malformed, signature) | High | Security |
| 12 | Entities lack proper column constraints (`nullable`, `length`, `precision`) | Medium | Data Integrity |
| 13 | BCrypt uses default strength (10) — should be 12 for production | Low | Security |
| 14 | No `@Transactional` annotations on most service methods | Medium | Data Integrity |
| 15 | `LocalDate.MIN` used as default filter start date — can cause DB issues | Low | Bug |

### Frontend

| # | Issue | Severity | Category |
|---|-------|----------|----------|
| 1 | No `ProtectedRoute` — relies on `useUser` hook in each page (fragile) | High | Security |
| 2 | `BASE_URL` and Cloudinary cloud name hardcoded in source | High | Configuration |
| 3 | No `ErrorBoundary` — unhandled JS errors crash the entire app | Medium | Resilience |
| 4 | Minimal validation utilities (only `validateEmail`) | Medium | UX |
| 5 | `.env` file not in `.gitignore` | Medium | Security |

---

## 2. Changes Made

### 2.1 Bean Validation (Backend)

**What:** Added `spring-boot-starter-validation` dependency and created dedicated Request DTOs with Jakarta Validation constraints.

**Files changed:**
- `pom.xml` — added `spring-boot-starter-validation`
- Created `dto/request/` package with 8 request DTOs:
  - `RegisterRequest` — `@NotBlank`, `@Email`, `@Size(min=8)` on password
  - `LoginRequest` — `@NotBlank`, `@Email`
  - `IncomeRequest` — `@NotBlank`, `@NotNull`, `@DecimalMin("0.01")`, `@PastOrPresent`
  - `ExpenseRequest` — same constraints as IncomeRequest
  - `CategoryRequest` — `@NotBlank`, `@Pattern` for type validation
  - `LendBorrowRequest` — `@NotBlank`, `@NotNull`, `@DecimalMin`
  - `ContactRequest` — `@NotBlank`, `@Email`, `@Size(min=10)` on message
  - `FilterRequest` — `@NotBlank`, `@Pattern` for type

**Why:** Bean Validation at the framework level provides consistent, declarative validation before any business logic runs. The existing manual validation in `LendBorrowService` and `ContactService` was inconsistent and verbose.

### 2.2 Request/Response DTO Separation (Backend)

**What:** Split DTOs into request (input) and response (output) objects.

**Key changes:**
- `ProfileDTO` — removed `password` field (was a security exposure)
- `AuthDTO` — replaced by `LoginRequest`
- `FilterDTO` — replaced by `FilterRequest`
- Created `DashboardResponse` — typed DTO replacing `Map<String, Object>`
- Existing DTOs (`IncomeDTO`, `ExpenseDTO`, etc.) kept as response-only DTOs

**Why:** Using the same DTO for input and output violates the Principle of Least Privilege. The `password` field on `ProfileDTO` could accidentally be serialized in responses.

### 2.3 Mapper Layer (Backend)

**What:** Created `mapper/` package with 6 mapper components extracting all entity-DTO conversion logic from services.

**Files created:**
- `mapper/ProfileMapper.java`
- `mapper/IncomeMapper.java`
- `mapper/ExpenseMapper.java`
- `mapper/CategoryMapper.java`
- `mapper/LendBorrowMapper.java`
- `mapper/ContactMapper.java`

**Why:** Mapping logic was duplicated across services and mixed with business logic (violates SRP). Dedicated mappers are single-purpose, testable, and reusable.

### 2.4 Exception Handling Improvements (Backend)

**What:** Replaced all `RuntimeException` throws with domain-specific exceptions.

| Before | After |
|--------|-------|
| `throw new RuntimeException("Category not found")` | `throw new ResourceNotFoundException("Category", id)` |
| `throw new RuntimeException("Income not found")` | `throw new ResourceNotFoundException("Income", id)` |
| `throw new RuntimeException("Unauthorized to delete...")` | `throw new UnauthorizedActionException(...)` |
| `throw new RuntimeException("Category with this name...")` | `throw new IllegalArgumentException(...)` |
| `throw new BadRequestException("Invalid activation token")` | `throw new InvalidTokenException(...)` |

**Why:** Generic `RuntimeException` bypasses the `GlobalExceptionHandler`'s `BaseAppException` handler, resulting in 500 Internal Server Error for what should be 404/403 responses.

### 2.5 Correlation ID & Structured Logging (Backend)

**What:**
- Created `CorrelationIdFilter` — a `OncePerRequestFilter` at highest precedence that:
  - Reads `X-Correlation-ID` from request header (or generates UUID)
  - Puts it in MDC as `correlationId`
  - Adds it to response headers
- Created `logback-spring.xml` with:
  - Log pattern including `[%X{correlationId}]`
  - Console appender for all profiles
  - Rolling file appender for production (30-day retention, 1GB cap)
  - Profile-specific root logger configuration
- Updated `GlobalExceptionHandler` to read correlation ID from MDC

**Why:** Correlation IDs enable end-to-end request tracing across microservices. MDC-based logging ensures every log line includes the trace context.

### 2.6 Security Hardening (Backend)

**Changes:**
1. **CORS** — Changed from `setAllowedOriginPatterns(List.of("*"))` to `setAllowedOrigins(List.of(frontendUrl))` using the configured `money.manager.frontend.url` property
2. **CORS headers** — Added `X-Correlation-ID` to allowed and exposed headers; added `PATCH` to allowed methods; set `maxAge` to 3600s
3. **BCrypt** — Increased from default strength 10 to 12: `new BCryptPasswordEncoder(12)`
4. **JWT filter** — Added try-catch for `ExpiredJwtException`, `MalformedJwtException`, and `SignatureException` with proper logging (previously would throw unhandled exceptions)
5. **Public endpoints** — Extracted to `PUBLIC_ENDPOINTS` constant array for maintainability
6. **Token activation** — Now checks `activationExpiry` before activating (previously ignored expiry)

### 2.7 Controller SRP Fix (Backend)

**What:** Created `ReportService` to orchestrate Excel generation and email sending. Controllers (`ExcelController`, `EmailController`) now depend on a single service instead of 3-5.

| Before | After |
|--------|-------|
| `ExcelController` injected `ExcelService`, `IncomeService`, `ExpenseService` | `ExcelController` injects only `ReportService` |
| `EmailController` injected `ExcelService`, `IncomeService`, `ExpenseService`, `EmailService`, `ProfileService` | `EmailController` injects only `ReportService` |

**Why:** Controllers should be thin routing layers. Orchestration logic belongs in the service layer.

### 2.8 Transaction Management (Backend)

**What:** Added `@Transactional` and `@Transactional(readOnly = true)` to all service methods.

**Why:** Read-only transactions enable Hibernate optimizations (no dirty checking). Write transactions ensure atomicity.

### 2.9 Entity Column Constraints (Backend)

**What:** Added `nullable`, `length`, and `precision`/`scale` annotations to all entity fields.

**Examples:**
- `ProfileEntity.fullName` — `@Column(nullable = false, length = 100)`
- `ProfileEntity.email` — `@Column(unique = true, nullable = false, length = 255)`
- `IncomeEntity.amount` — `@Column(nullable = false, precision = 15, scale = 2)`
- `CategoryEntity.type` — `@Column(nullable = false, length = 20)`

**Why:** Column constraints at the JPA level provide a defense-in-depth layer alongside Bean Validation. They also generate proper DDL for production migrations.

### 2.10 Code Cleanup (Backend)

**What:** Removed all commented-out code blocks from `ProfileService` and `ProfileController` (approximately 80 lines of dead code).

### 2.11 ProtectedRoute (Frontend)

**What:** Created `components/guards/ProtectedRoute.jsx` — a route guard component that:
1. Checks for JWT token in localStorage
2. Redirects to `/login` if no token (preserving intended destination in `state.from`)
3. Shows loading spinner while `useUser` fetches profile
4. Renders children only when user is authenticated and loaded

**Usage in `App.jsx`:**
```jsx
<Route path="/dashboard" element={<ProtectedRoute><Home /></ProtectedRoute>} />
```

**Why:** Previously, each page individually called `useUser()` and had no route-level protection. A user could briefly see protected content before being redirected.

### 2.12 Environment Configuration (Frontend)

**What:**
- Created `.env` and `.env.example` with `VITE_API_BASE_URL` and `VITE_CLOUDINARY_CLOUD_NAME`
- Updated `apiEndpoints.js` to use `import.meta.env`
- Added `.env` to `.gitignore`

**Why:** Hardcoded URLs prevent deployment to different environments and risk leaking API keys to source control.

### 2.13 ErrorBoundary (Frontend)

**What:** Created `components/ui/ErrorBoundary.jsx` — a React error boundary that catches unhandled rendering errors and shows a recovery UI.

**Why:** Without an error boundary, any unhandled JS error crashes the entire React tree, showing a blank white page.

### 2.14 Validation Utilities (Frontend)

**What:** Expanded `util/validation.js` from 1 function (`validateEmail`) to 7 functions:
- `validateEmail` — email format
- `validateRequired` — non-empty check
- `validateMinLength` — minimum string length
- `validateAmount` — positive number
- `validateDate` — valid date, optional future check
- `validatePassword` — minimum 8 chars
- `validateForm` — batch validate multiple fields

**Why:** Consistent, reusable validation utilities prevent ad-hoc validation patterns across components.

---

## 3. Architecture After Phase 1

### Backend Package Structure

```
in.utkarshsingh.money.manager/
├── config/              # SecurityConfig, RabbitMQConfig, CorrelationIdFilter
├── controller/          # Thin REST controllers with @Valid
├── dto/
│   ├── request/         # Input DTOs with Bean Validation
│   └── response/        # Typed response DTOs
│   └── *.java           # Shared DTOs (IncomeDTO, ExpenseDTO, etc.)
├── entity/              # JPA entities with column constraints
├── enums/               # ErrorCode, LendBorrowType, LendBorrowStatus, EventStatus
├── exceptions/          # BaseAppException hierarchy + GlobalExceptionHandler
├── mapper/              # Entity <-> DTO mappers
├── repository/          # Spring Data JPA repositories
├── security/            # JwtRequestFilter
├── service/             # Business logic + ReportService
├── domain/              # OutboxEventFactory
├── port/                # Hexagonal port interfaces
├── adapter/             # Hexagonal adapters
├── publisher/           # OutboxPublisher
├── usecase/             # PublishPendingOutboxEventsUseCase
├── event/               # Domain events
└── util/                # JwtUtil
```

### Frontend Structure

```
src/
├── components/
│   ├── guards/          # ProtectedRoute (NEW)
│   ├── layouts/         # AuthLayout
│   ├── ui/              # Button, ErrorAlert, EmptyState, Skeleton, ErrorBoundary (NEW)
│   ├── lend-borrow/     # LendBorrowForm, LendBorrowList, LendBorrowOverview
│   └── *.jsx            # Feature components
├── context/             # AppContext
├── hooks/               # useUser
├── pages/               # Route pages
└── util/                # apiEndpoints, axiosConfig, errorUtils, validation (ENHANCED)
```

### Design Patterns Applied

| Pattern | Where | Purpose |
|---------|-------|---------|
| **Repository** | Spring Data JPA interfaces | Data access abstraction |
| **Mapper** | `mapper/` package | Entity-DTO conversion (SRP) |
| **Builder** | DTOs and entities via Lombok `@Builder` | Immutable object construction |
| **Factory** | `OutboxEventFactory` | Outbox event creation |
| **Strategy** | `FilterController` type-based delegation | Income vs Expense filtering |
| **Template Method** | `BaseAppException` hierarchy | Consistent exception structure |
| **Hexagonal/Ports-Adapters** | `port/`, `adapter/` | Decoupled event publishing |
| **Facade** | `ReportService` | Simplified report orchestration |
| **Guard** | `ProtectedRoute` | Route-level access control |
| **Error Boundary** | `ErrorBoundary` | Graceful error recovery |
| **Interceptor** | `CorrelationIdFilter`, Axios interceptors | Cross-cutting concerns |

### SOLID Principles Applied

| Principle | Application |
|-----------|-------------|
| **S** — Single Responsibility | Mappers extracted from services; ReportService extracted from controllers |
| **O** — Open/Closed | `BaseAppException` hierarchy extensible without modifying handler |
| **L** — Liskov Substitution | All custom exceptions substitute `BaseAppException` in handler |
| **I** — Interface Segregation | Separate Request/Response DTOs for different use cases |
| **D** — Dependency Inversion | Controllers depend on service abstractions; ports/adapters for messaging |

---

## 4. API Contract Compatibility

All existing API endpoints remain unchanged. The request body field names are identical. The only response change is:
- `ProfileDTO` no longer includes `password` field in responses (security fix — this field was never needed by the frontend)

---

## 5. Files Changed Summary

### Backend — New Files (17)
- `dto/request/RegisterRequest.java`
- `dto/request/LoginRequest.java`
- `dto/request/IncomeRequest.java`
- `dto/request/ExpenseRequest.java`
- `dto/request/CategoryRequest.java`
- `dto/request/LendBorrowRequest.java`
- `dto/request/ContactRequest.java`
- `dto/request/FilterRequest.java`
- `dto/response/DashboardResponse.java`
- `mapper/ProfileMapper.java`
- `mapper/IncomeMapper.java`
- `mapper/ExpenseMapper.java`
- `mapper/CategoryMapper.java`
- `mapper/LendBorrowMapper.java`
- `mapper/ContactMapper.java`
- `config/CorrelationIdFilter.java`
- `service/ReportService.java`

### Backend — Modified Files (20)
- `pom.xml`
- `logback-spring.xml` (new)
- All 11 controllers
- All 7 services (ProfileService, IncomeService, ExpenseService, CategoryService, LendBorrowService, ContactService, DashboardService)
- `SecurityConfig.java`
- `JwtRequestFilter.java`
- `GlobalExceptionHandler.java`
- All 5 entities
- `ProfileDTO.java` (removed password field)

### Backend — Deleted Files (2)
- `AuthDTO.java` (replaced by `LoginRequest`)
- `FilterDTO.java` (replaced by `FilterRequest`)

### Frontend — New Files (4)
- `.env`
- `.env.example`
- `components/guards/ProtectedRoute.jsx`
- `components/ui/ErrorBoundary.jsx`

### Frontend — Modified Files (4)
- `App.jsx` (added ProtectedRoute, ErrorBoundary)
- `util/apiEndpoints.js` (env variables)
- `util/validation.js` (expanded utilities)
- `.gitignore` (added .env)

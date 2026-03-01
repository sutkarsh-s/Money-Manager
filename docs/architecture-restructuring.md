# Phase 7 — Architecture Restructuring Documentation

## Overview

The Money Manager project has been restructured from a monolithic architecture into a microservice/microfrontend architecture. 
This document describes the service boundaries, database strategy, gateway routing, frontend MFE mapping, local development instructions,
and guidelines for adding new services.

---

## Architecture Diagram

```
┌──────────────────────────────────────────────────────┐
│                   Frontend (MFEs)                      │
│  shell-app → mfe-auth, mfe-transactions, mfe-planning │
│              mfe-investments, mfe-analytics, mfe-profile│
│              mfe-lending, mfe-banking                  │
└──────────────────────┬───────────────────────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  API Gateway    │
              │  (port 8080)    │
              └────────┬────────┘
                       │
         ┌─────────────┼─────────────────────────┐
         │             │             │             │
    ┌────▼───┐   ┌────▼────┐  ┌────▼────┐  ┌────▼────┐
    │  auth  │   │  txn    │  │ planning│  │ invest  │
    │ :8081  │   │  :8082  │  │  :8083  │  │  :8084  │
    └────┬───┘   └────┬────┘  └────┬────┘  └────┬────┘
         │             │             │             │
         └─────────────┼─────────────┘             │
                       │                           │
    ┌─────────┐   ┌────▼────┐  ┌──────────┐  ┌────▼────┐
    │ banking │   │analytics│  │   AI     │  │ notif   │
    │  :8085  │   │  :8086  │  │  :8087   │  │  :8088  │
    └─────────┘   └────┬────┘  └──────────┘  └─────────┘
                       │
                  ┌────▼────┐
                  │  email  │
                  │  :8089  │
                  └─────────┘

              ┌─────────────────┐  ┌──────────┐
              │  MySQL (shared) │  │ RabbitMQ │
              └─────────────────┘  └──────────┘
```

---

## Service Boundaries and Ownership

| Service | Port | Owns (write) | Reads from | Tech Stack |
|---------|------|-------------|------------|------------|
| **api-gateway** | 8080 | — | — | Spring Cloud Gateway (reactive) |
| **auth-service** | 8081 | `tbl_profiles`, `outbox_events` | — | Spring Boot + Spring Security |
| **transaction-service** | 8082 | `tbl_incomes`, `tbl_expenses`, `tbl_categories`, `tbl_recurring_transactions`, `tbl_lend_borrow`, `tbl_contact_messages` | `tbl_profiles`, `tbl_categories` | Spring Boot |
| **planning-service** | 8083 | `tbl_budgets`, `tbl_savings_goals`, `tbl_debts` | `tbl_profiles`, `tbl_categories`, `tbl_expenses` | Spring Boot |
| **investment-service** | 8084 | `tbl_investments` | `tbl_profiles` | Spring Boot |
| **banking-service** | 8085 | (future tables) | `tbl_profiles` | Spring Boot (scaffold) |
| **analytics-service** | 8086 | — (read-only) | All tables | Spring Boot + POI + OpenPDF |
| **ai-service** | 8087 | — (stub) | — (future: read DB) | Python FastAPI |
| **notification-service** | 8088 | (future tables) | `tbl_profiles` | Spring Boot (scaffold) |
| **email-service** | 8089 | — | — | Spring Boot + RabbitMQ consumer |

---

## Database Strategy

All Java services connect to the **same MySQL instance** (`money_manager` database). Each service owns specific tables (only it writes) but can read any table via JPA entities marked as read-only.

Benefits:
- No data migration complexity
- No distributed transactions needed
- No cross-service REST calls for data lookups
- Simple deployment

Discipline required:
- Only the owning service should write to its tables
- Read-only access is enforced by convention, not by DB permissions
- Each service has its own `ProfileEntity` (read-only copy) to resolve users

---

## Gateway Routing Table

| Route Pattern | Target Service | Port |
|--------------|---------------|------|
| `/api/v1/register` | auth-service | 8081 |
| `/api/v1/login` | auth-service | 8081 |
| `/api/v1/activate` | auth-service | 8081 |
| `/api/v1/profile/**` | auth-service | 8081 |
| `/api/v1/incomes/**` | transaction-service | 8082 |
| `/api/v1/expenses/**` | transaction-service | 8082 |
| `/api/v1/categories/**` | transaction-service | 8082 |
| `/api/v1/filter/**` | transaction-service | 8082 |
| `/api/v1/recurring-transactions/**` | transaction-service | 8082 |
| `/api/v1/lend-borrow/**` | transaction-service | 8082 |
| `/api/v1/contact` | transaction-service | 8082 |
| `/api/v1/budgets/**` | planning-service | 8083 |
| `/api/v1/savings-goals/**` | planning-service | 8083 |
| `/api/v1/debts/**` | planning-service | 8083 |
| `/api/v1/investments/**` | investment-service | 8084 |
| `/api/v1/dashboard/**` | analytics-service | 8086 |
| `/api/v1/analytics/**` | analytics-service | 8086 |
| `/api/v1/reports/**` | analytics-service | 8086 |
| `/api/v1/email/**` | analytics-service | 8086 |
| `/api/v1/ai/**` | ai-service | 8087 |

### Authentication Flow

1. Frontend sends requests to API Gateway (`:8080`) with `Authorization: Bearer <JWT>` header
2. Gateway's `JwtAuthFilter` validates the token, extracts the email from claims
3. Gateway adds `X-User-Email` header to downstream requests
4. Downstream services read `X-User-Email` via `UserContextFilter` → `UserContext` ThreadLocal
5. Services resolve the user from email via `ProfileRepository.findByEmail()`
6. Public endpoints (`/register`, `/login`, `/activate`, `/contact`) bypass JWT validation

---

## Frontend MFE Mapping

The frontend is structured as an npm workspaces monorepo:

```
Money-Manager-Frontend/
├── package.json              (workspace root)
├── packages/
│   ├── shared/               (@mm/shared — components, hooks, utils, contexts)
│   ├── shell-app/            (layout, routing, loads MFEs)
│   ├── mfe-auth/             (login, signup, landing, about, contact)
│   ├── mfe-transactions/     (income, expense, category, filter, recurring)
│   ├── mfe-planning/         (budgets, savings, debts)
│   ├── mfe-investments/      (investments)
│   ├── mfe-banking/          (empty placeholder)
│   ├── mfe-analytics/        (dashboard/home, analytics)
│   ├── mfe-profile/          (profile settings)
│   └── mfe-lending/          (lend, borrow)
```

| MFE Package | Routes | Exports |
|------------|--------|---------|
| @mm/mfe-auth | `/home`, `/login`, `/signup`, `/about`, `/contact` | LandingPage, Login, Signup, About, Contact |
| @mm/mfe-transactions | `/income`, `/expense`, `/category`, `/filter`, `/recurring` | Income, Expense, Category, Filter, Recurring |
| @mm/mfe-planning | `/budgets`, `/savings`, `/debts` | Budgets, Savings, Debts |
| @mm/mfe-investments | `/investments` | Investments |
| @mm/mfe-analytics | `/dashboard`, `/analytics` | Home, Analytics |
| @mm/mfe-profile | `/profile` | Profile |
| @mm/mfe-lending | `/lend`, `/borrow` | Lend, Borrow |
| @mm/mfe-banking | (none yet) | BankingPlaceholder |

### @mm/shared Contents

- **UI Components**: Badge, Button, EmptyState, ErrorAlert, ErrorBoundary, Greeting, PageHeader, ProgressBar, Skeleton, ThemeToggle
- **Layout Components**: Dashboard, Sidebar, Menubar, Header, Footer, BrandLogo, Input, Modal, InfoCard, DeleteAlert, AuthLayout, ProtectedRoute
- **Dashboard Charts**: MonthlyTrendChart, IncomeVsExpenseChart, ExpenseBreakdownChart, BudgetVsActualChart, FinancialHealthIndicator, SummaryCards, DashboardSkeleton
- **Contexts**: AppContext, ThemeContext
- **Hooks**: useDashboardData, useUser
- **Utils**: apiEndpoints, axiosConfig, errorUtils, validation, util, uploadProfileImage
- **Assets**: Sidebar navigation data, images

---

## How to Run Locally

### Prerequisites

- Java 21
- Maven
- Node.js 18+
- Python 3.12+
- Docker & Docker Compose
- MySQL 8+ (or use Docker)
- RabbitMQ (or use Docker)

### Infrastructure (Docker)

```bash
cd Money-Manager-Backend
docker compose up -d mysql rabbitmq
```

### Backend Services

Build common-lib first (all services depend on it):

```bash
cd Money-Manager-Backend
mvn clean install -pl common-lib -am
```

Then build and run each service:

```bash
# Terminal 1: API Gateway
cd api-gateway && mvn spring-boot:run

# Terminal 2: Auth Service
cd auth-service && mvn spring-boot:run

# Terminal 3: Transaction Service
cd transaction-service && mvn spring-boot:run

# Terminal 4: Planning Service
cd planning-service && mvn spring-boot:run

# Terminal 5: Investment Service
cd investment-service && mvn spring-boot:run

# Terminal 6: Analytics Service
cd analytics-service && mvn spring-boot:run

# Terminal 7: Email Service
cd email-service && mvn spring-boot:run

# Terminal 8: AI Service
cd ai-service && pip install -r requirements.txt && uvicorn app.main:app --port 8087
```

### Frontend

```bash
cd Money-Manager-Frontend
npm install
npm run dev
```

Or run from the shell-app directly:

```bash
cd Money-Manager-Frontend/packages/shell-app
npm run dev
```

### Docker Compose (all services)

```bash
cd Money-Manager-Backend
docker compose up --build
```

### Environment Variables

Create a `.env` file in `Money-Manager-Backend/`:

```env
MYSQL_ROOT_PASSWORD=rootpassword
MYSQL_DB_NAME=money_manager
MYSQL_DB_USERNAME=appuser
MYSQL_DB_PASSWORD=apppassword
MYSQL_HOST=localhost
MYSQL_PORT=3306

JWT_SECRET=your-256-bit-secret-key-at-least-32-characters

RABBITMQ_USERNAME=guest
RABBITMQ_PASSWORD=guest
RABBITMQ_HOST=localhost

SMTP_USERNAME=your-smtp-username
SMTP_PASSWORD=your-smtp-password
SMTP_FROM=noreply@moneymanager.app

FRONTEND_URL=http://localhost:5173
ACTIVATION_URL=http://localhost:8080
```

---

## How to Add a New Service

### Backend (Java)

1. Create a new directory: `Money-Manager-Backend/<service-name>/`
2. Create `pom.xml` with `spring-boot-starter-parent` 3.5.3 and dependency on `common-lib`
3. Create the Spring Boot application class
4. Create `application.properties` with unique port and context-path `/api`
5. Add `SecurityConfig` with `UserContextFilter` for downstream services (or full JWT for auth-like services)
6. Add `UserResolverService` to resolve the current user from `X-User-Email` header
7. Create `Dockerfile`
8. Add route(s) to `api-gateway/src/main/resources/application.yml`
9. Add service to `docker-compose.yml`
10. Add module to `Money-Manager-Backend/pom.xml` aggregator

### Backend (Python)

1. Create a new directory: `Money-Manager-Backend/<service-name>/`
2. Create `requirements.txt`, `Dockerfile`, `pyproject.toml`
3. Create FastAPI app with CORS and health endpoint
4. Add route to api-gateway's `application.yml`
5. Add service to `docker-compose.yml`

### Frontend (MFE)

1. Create `packages/mfe-<name>/` with `package.json` (name: `@mm/mfe-<name>`, dependency on `@mm/shared`)
2. Create page components under `src/`
3. Create `src/index.js` barrel file exporting all components
4. Import and register routes in `packages/shell-app/src/App.jsx`
5. Add dependency to shell-app's `package.json`

---

## Key Design Decisions

### Shared Database (not database-per-service)

We use a shared MySQL instance because:
- The domain is tightly coupled (transactions, budgets, analytics all need the same data)
- Avoids distributed transaction complexity
- Simpler deployment and operations
- Table ownership enforced by convention

### Gateway-Level JWT Validation

JWT is validated once at the gateway. Downstream services trust the `X-User-Email` header, avoiding redundant token validation and UserDetailsService lookups in every service.

### common-lib Shared Module

Shared DTOs, exceptions, security filters, and utilities live in `common-lib` to avoid code duplication across services. All services depend on it as a Maven module.

### Read-Only Entity Copies

Each downstream service has a copy of `ProfileEntity` (and other entities it needs to read). This is a trade-off: some entity duplication in exchange for service independence. Only the owning service's entity should be updated.

### Frontend Monorepo with npm Workspaces

Rather than full runtime Module Federation (which adds complexity), the MFEs are structured as npm workspace packages that are imported at build time. This provides:
- Clear ownership boundaries
- Independent development
- Shared dependencies via workspace symlinks
- Easy migration to runtime federation later

---

## Service Ports Summary

| Service | Port |
|---------|------|
| API Gateway | 8080 |
| Auth Service | 8081 |
| Transaction Service | 8082 |
| Planning Service | 8083 |
| Investment Service | 8084 |
| Banking Service | 8085 |
| Analytics Service | 8086 |
| AI Service (Python) | 8087 |
| Notification Service | 8088 |
| Email Service | 8089 |
| MySQL | 3306 (3307 external) |
| RabbitMQ | 5672, 15672 (management) |
| Frontend (shell-app) | 5173 |

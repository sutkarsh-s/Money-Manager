# Architecture Evaluation — Microservice & Microfrontend Split Analysis

## Current State

| Metric | Backend (core-service) | Frontend |
|---|---|---|
| Total files | 144 Java files | 90 JSX/JS files |
| Controllers/Pages | 18 controllers | 20 pages |
| Services/Components | 18 services | 57 components |
| Entities | 12 entities | — |
| Existing split | core-service + email-service | Single SPA |

## Recommendation: Do NOT Split Further

### Backend — Why NOT Split the Core Service

**1. Single Bounded Context**
All 12 entities belong to one user's personal finance data. Every entity has a `profileId` foreign key. Splitting into "transaction-service", "planning-service", "portfolio-service" would break this natural boundary. Cross-service queries (e.g., dashboard needing income + expense + savings + investments + debts) would require service-to-service HTTP calls or event-driven aggregation — adding latency and complexity for zero user benefit.

**2. Shared Authentication**
Every endpoint shares the same JWT authentication flow. Splitting services means each service needs its own JWT validation, or you need an API Gateway with token verification. This is pure overhead for a single-user-context application.

**3. Transactional Integrity**
Account deletion cascades across 9 entity types in a single `@Transactional`. In a microservice world, this becomes a distributed saga — significantly more complex and error-prone.

**4. Data Joins**
Analytics, dashboard, and reports aggregate data across multiple entities in single database queries. Splitting services means replacing efficient SQL joins with network calls.

**5. Operational Complexity**
Each microservice needs: its own database (or shared DB breaks the point), health checks, deployment pipeline, log aggregation, and monitoring. The current 2-service setup (core + email) is already the right split — email is a truly independent concern with no shared data access.

**When WOULD splitting make sense?**
- If the team grows to 5+ developers working on different features simultaneously
- If a specific module needs independent scaling (e.g., report generation under heavy load)
- If a module has a fundamentally different SLA or technology requirement

### Frontend — Why NOT Split into Microfrontends

**1. Shared State**
All 20 pages share `AppContext` (user), `ThemeContext` (theme), and the `Dashboard` layout wrapper. Microfrontends would need complex state sharing (e.g., Module Federation, custom events).

**2. Size is Appropriate**
90 files / 20 pages is well within the manageable range for a single React SPA. Microfrontends are designed for apps with 100+ pages across multiple teams.

**3. Single Team**
Microfrontends solve the problem of independent team deployments. With one developer/team, the coordination overhead outweighs any benefit.

**4. Build Complexity**
Module Federation or similar setups add significant Webpack/Vite configuration complexity, versioning challenges, and runtime loading issues.

## What the Architecture Already Does Well

| Pattern | Implementation |
|---|---|
| Microservice split | core-service + email-service (via RabbitMQ + Outbox pattern) |
| Layer separation | Controller → Service → Repository → Entity |
| DTO pattern | Request DTOs (validated) → Mappers → Entities → Response DTOs |
| Error handling | Centralized GlobalExceptionHandler with ErrorCode enum |
| Logging | SLF4J + MDC correlation IDs |
| Security | JWT + BCrypt + CORS + Spring Security |
| Frontend architecture | Context API, custom hooks, reusable UI components |
| Theme system | CSS variables + Tailwind dark mode |
| Data fetching | Axios interceptors, centralized error handling |

## Improvements Applied Instead

Rather than splitting, the following refactoring was done:

1. **Controller separation**: Split `ProfileController` into `AuthController` (public: register, login, activate) and `ProfileController` (authenticated: profile CRUD, password change, account deletion) with proper `@RequestMapping` scoping
2. **Sidebar grouping**: Reorganized 13 flat navigation items into 5 logical groups (Overview, Transactions, Planning, Portfolio, Lending) with section headers
3. **Component organization**: Dashboard components already grouped into `components/dashboard/`, UI components in `components/ui/`, lending in `components/lend-borrow/`

## Future Considerations

If the application grows significantly, consider:
- **Backend**: Extract report generation into a separate service (CPU-intensive, could benefit from independent scaling)
- **Backend**: Add a notification service if push notifications, SMS, or in-app notifications are needed
- **Frontend**: Lazy-load route chunks with `React.lazy()` + `Suspense` for better initial load performance
- **Both**: Add an API Gateway (e.g., Spring Cloud Gateway) if more services are introduced

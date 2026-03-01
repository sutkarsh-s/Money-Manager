# Money Manager — AI-Powered Full-Stack Financial Intelligence Platform (India-Focused)

## Context

You are working on an existing Personal Finance Tracking Portal built with:
- **Backend:** Spring Boot 3.5.3, Java 21, Maven, Spring Data JPA, Spring Security (JWT), RabbitMQ, MySQL, Hexagonal Architecture
- **Frontend:** React 18, Vite, Tailwind CSS v4, Recharts, React Router DOM, Axios
- **Architecture:** 2 microservices (core-service + email-service), Outbox pattern, SOLID principles, clean layered architecture (Controller → Service → Repository → Domain)
- **Existing Modules:** Dashboard (advanced with 6 cards, 4 chart types, health score), Income/Expense tracking, Categories, Budgets, Recurring Transactions, Savings Goals, Investments, Debts, Lend/Borrow, Analytics (monthly summary, category breakdown, net worth), Profile Management (edit, password change, account deletion), Report Export (Excel/CSV/PDF), Dark Mode, Responsive Design

Scan the entire codebase (frontend + backend) before starting. Do NOT break existing functionality.

---

## ⚠️ RULES (Follow Strictly)

1. Work in **controlled phases**. After each major phase → **STOP**, summarize changes, and **wait for my validation**.
2. Document every phase inside `/docs/` folder.
3. Follow **industry-standard practices**: Clean Architecture, SOLID, REST best practices, proper error handling, modular structure, design patterns (Strategy/Factory/Builder/Repository/Adapter).
4. **No unnecessary comments, no duplication, no console.log statements.**
5. If a major structural change is needed, **explain before implementing**.
6. Use **India-specific** standards: INR (₹) currency, Indian date formats, PAN/Aadhaar validation, Indian bank/broker integrations.
7. All new APIs must have proper **validation, error handling, DTOs, and mappers**.
8. All new UI must support **dark mode, responsive design, loading/error/empty states**.
9. Use existing component library (Button, Input, Modal, Badge, ProgressBar, PageHeader, Skeleton, EmptyState, ErrorAlert) — extend if needed, don't duplicate.
10. When the codebase grows beyond maintainability thresholds, **proactively restructure** into microservices/microfrontends following the guidelines in Phase 7.

---

## PHASE 7 — Microservice & Microfrontend Architecture Restructuring

Before adding any new feature modules, restructure the project to support long-term growth. The platform will grow to 15+ modules — a monolith will not scale.

### 7A — Backend Microservice Split

Split the current `money-manager-core-service` into domain-bounded microservices:

| Service | Port | Responsibility | Entities |
|---------|------|---------------|----------|
| `api-gateway` | 8080 | Routing, rate limiting, JWT validation, CORS | — |
| `auth-service` | 8081 | Registration, login, activation, JWT issuance | ProfileEntity |
| `transaction-service` | 8082 | Income, expense, categories, filters, recurring transactions | IncomeEntity, ExpenseEntity, CategoryEntity, RecurringTransactionEntity |
| `planning-service` | 8083 | Budgets, savings goals, debts, financial goals | BudgetEntity, SavingsGoalEntity, DebtEntity |
| `investment-service` | 8084 | Investments, stocks, mutual funds, FDs, gold | InvestmentEntity, StockHoldingEntity, MutualFundEntity, FDEntity, GoldEntity |
| `banking-service` | 8085 | Bank accounts, bank transactions, credit cards, UPI | BankAccountEntity, BankTransactionEntity, CreditCardEntity, UPITransactionEntity |
| `analytics-service` | 8086 | Dashboard aggregation, reports, net worth, tax planning | — (reads from other services via REST/events) |
| `ai-service` (Python) | 8087 | ML models, financial insights, anomaly detection, NLP | — (stateless, receives data via REST/RabbitMQ) |
| `notification-service` | 8088 | Email, push, in-app alerts, reminders, digests | AlertEntity, NotificationEntity |
| `email-service` (existing) | 8089 | Email delivery (already exists, keep as-is) | OutboxEvent |

**Implementation Details:**

- **API Gateway:** Use Spring Cloud Gateway. All frontend requests go through the gateway. The gateway validates JWT tokens and forwards requests with `X-User-Id` and `X-User-Email` headers to downstream services. Each service trusts these headers (internal network only).
- **Service Discovery:** Use Spring Cloud Netflix Eureka or Consul for service registration and discovery.
- **Inter-Service Communication:**
  - Synchronous: REST via `WebClient` (Spring WebFlux) for real-time reads (e.g., analytics aggregating from multiple services)
  - Asynchronous: RabbitMQ for events (e.g., "transaction created" → triggers analytics recalculation, AI insight generation, budget alert check)
  - Define event schemas: `TransactionCreatedEvent`, `BudgetExceededEvent`, `GoalProgressEvent`, `InvestmentPriceUpdatedEvent`
- **Shared Libraries:** Create a `common-lib` Maven module with:
  - Shared DTOs (UserContext, ApiError, PageResponse)
  - JWT validation utility
  - RabbitMQ event base classes
  - Exception hierarchy
  - Correlation ID filter
- **Database Strategy:** Each service owns its database/schema (Database-per-Service pattern). Use MySQL with separate schemas: `auth_db`, `transaction_db`, `planning_db`, `investment_db`, `banking_db`, `notification_db`. The AI service uses its own PostgreSQL (better for analytical queries) or shares read-replicas.
- **Docker Compose:** Update `docker-compose.yml` with all services, databases, RabbitMQ, and networking.
- **Data Migration:** Write scripts to migrate existing data from the monolith's single database into the new per-service schemas. Ensure zero data loss.

### 7B — Frontend Microfrontend Architecture

Split the React monolith into independently deployable microfrontends using **Module Federation (Vite Federation Plugin)**:

| Microfrontend | Route Prefix | Responsibility |
|---------------|-------------|---------------|
| `shell-app` | `/` | Layout (sidebar, menubar), routing, auth context, theme context, shared UI components |
| `mfe-auth` | `/login`, `/signup`, `/home`, `/about`, `/contact` | Authentication, landing page, public pages |
| `mfe-transactions` | `/income`, `/expense`, `/category`, `/filter`, `/recurring` | Transaction management |
| `mfe-planning` | `/budgets`, `/savings`, `/debts`, `/goals` | Financial planning |
| `mfe-investments` | `/investments`, `/portfolio`, `/stocks`, `/mutual-funds` | Investment portfolio |
| `mfe-banking` | `/bank-accounts`, `/credit-cards`, `/upi` | Banking integration |
| `mfe-analytics` | `/dashboard`, `/analytics`, `/tax`, `/reports` | Dashboard, analytics, reports |
| `mfe-profile` | `/profile` | Profile settings |
| `mfe-lending` | `/lend`, `/borrow` | Lend/borrow tracking |

**Implementation Details:**

- **Shell App:** Owns the `<Sidebar>`, `<Menubar>`, `<ThemeProvider>`, `<AppContextProvider>`. Loads microfrontends dynamically via Module Federation.
- **Shared Package (`@mm/shared`):** Published as npm workspace package containing:
  - UI components (Button, Input, Modal, Badge, ProgressBar, PageHeader, Skeleton, EmptyState, ErrorAlert, ThemeToggle)
  - Hooks (useUser, useTheme)
  - Contexts (AppContext, ThemeContext)
  - Utils (apiEndpoints, axiosConfig, validation, errorUtils, util)
  - CSS design tokens and Tailwind config
- **Independent Development:** Each MFE has its own `package.json`, `vite.config.js`, and can run standalone for development.
- **Routing:** Shell app uses `React.lazy()` + `Suspense` to load MFE chunks. Each MFE exports its route configuration.
- **State Sharing:** Use custom events or a shared state bus for cross-MFE communication (e.g., transaction created → dashboard refresh).
- **Build & Deploy:** Each MFE builds independently. Shell app references remotes via Module Federation plugin config.

### 7C — Python AI/ML Service Setup

Create a new Python microservice at `Money-Manager-Backend/ai-service/`:

```text
ai-service/
├── Dockerfile
├── requirements.txt
├── pyproject.toml
├── app/
│   ├── main.py                 # FastAPI application
│   ├── config.py               # Settings (pydantic-settings)
│   ├── api/
│   │   ├── routes/
│   │   │   ├── insights.py     # Financial insights endpoints
│   │   │   ├── anomaly.py      # Anomaly detection endpoints
│   │   │   ├── forecast.py     # Forecasting endpoints
│   │   │   ├── advisor.py      # AI advisor endpoints
│   │   │   └── health.py       # Health check
│   │   └── deps.py             # Dependencies (auth, DB)
│   ├── models/                 # ML model definitions
│   │   ├── spending_forecast.py
│   │   ├── anomaly_detector.py
│   │   ├── category_classifier.py
│   │   └── risk_scorer.py
│   ├── services/
│   │   ├── insight_engine.py
│   │   ├── forecast_service.py
│   │   ├── advisor_service.py
│   │   └── nlp_service.py
│   ├── consumers/              # RabbitMQ consumers
│   │   ├── transaction_consumer.py
│   │   └── portfolio_consumer.py
│   ├── schemas/                # Pydantic models
│   └── utils/
├── ml_models/                  # Serialized model files (.pkl, .joblib)
├── notebooks/                  # Jupyter notebooks for model development
└── tests/
```

**Tech Stack:**
- **Framework:** FastAPI (async, auto-docs, Pydantic validation)
- **ML Libraries:** scikit-learn, pandas, numpy, prophet (time series forecasting)
- **NLP:** For transaction description parsing and categorization
- **Message Queue:** aio-pika (async RabbitMQ client)
- **Database:** SQLAlchemy + PostgreSQL (for analytical data, model metadata, insight cache)
- **Containerization:** Python 3.12 slim Docker image

### Documentation: `/docs/architecture-restructuring.md`
**STOP and wait for validation.**

---

## PHASE 8 — AI Financial Advisor & Smart Insights Engine

### Python AI Service — Core Intelligence

**8A — Spending Anomaly Detection**
- Train an Isolation Forest model on user's historical transaction data
- Detect: Unusually large transactions, unexpected merchants, off-pattern spending times
- Real-time scoring: Each new transaction is scored for anomaly probability
- API: `POST /api/v1/anomaly/score` (single transaction), `GET /api/v1/anomaly/report/{userId}` (monthly anomaly report)

**8B — Spending Forecast & Prediction**
- Use Facebook Prophet for time-series forecasting of:
  - Next month's total spending (with confidence interval)
  - Category-wise spending prediction
  - Income prediction (for variable income users)
- Cash flow forecast: Predict when balance might go negative based on recurring expenses and income patterns
- API: `GET /api/v1/forecast/spending/{userId}?months=3`, `GET /api/v1/forecast/cashflow/{userId}`

**8C — AI Financial Health Assessment**
- Score user's financial health on 10 dimensions (0-100 each):
  1. **Emergency Fund Adequacy** — Do they have 6 months of expenses saved?
  2. **Savings Rate** — What % of income is being saved?
  3. **Debt Management** — Debt-to-income ratio, are debts reducing over time?
  4. **Investment Diversification** — Is the portfolio spread across asset classes?
  5. **Budget Adherence** — How often do they exceed budgets?
  6. **Expense Volatility** — How predictable are their expenses?
  7. **Income Stability** — Is income consistent or volatile?
  8. **Insurance Coverage** — Do they have adequate health/life insurance?
  9. **Tax Efficiency** — Are they utilizing all deduction sections?
  10. **Goal Progress** — Are they on track for their financial goals?
- Generate an overall composite score with letter grade (A+ to F)
- API: `GET /api/v1/health/score/{userId}`, `GET /api/v1/health/dimensions/{userId}`

**8D — Personalized Financial Advice Engine**
- Rule-based + ML-driven advice system that generates actionable recommendations:
  - "Your food spending increased 35% this month. Consider meal planning to save ~₹3,200/month"
  - "You have ₹2.5L idle in savings account. Moving ₹2L to a liquid fund could earn ₹8,000 more annually"
  - "Your emergency fund covers only 2.1 months of expenses. Target: 6 months (₹1.8L more needed)"
  - "You're paying ₹4,500/month in subscriptions. 3 are unused in the last 60 days"
  - "Based on your spending pattern, you'll exceed your ₹15,000 dining budget by March 15th"
  - "Your credit utilization is 72%. Keeping it below 30% improves your credit profile"
  - "You haven't invested in ELSS this year. Investing ₹1.5L before March 31 saves ₹46,800 in tax (old regime)"
- Advice priority scoring: Each advice has urgency (critical/high/medium/low) and impact (₹ value of acting on it)
- API: `GET /api/v1/advisor/recommendations/{userId}?limit=10`

**8E — Smart Transaction Categorization (NLP)**
- Train a text classifier on Indian transaction descriptions:
  - Input: "UPI-ZOMATO-PAYMENT-REF123" → Category: Food & Dining
  - Input: "NEFT-HDFC-EMI-LOAN123" → Category: Loan EMI
  - Input: "POS-RELIANCE FRESH-MUM" → Category: Groceries
- Use TF-IDF + Random Forest (lightweight, fast inference) with fallback to keyword rules
- Continuously improve: When user manually re-categorizes, feed it back as training data
- API: `POST /api/v1/categorize` (batch categorization), `POST /api/v1/categorize/feedback` (correction feedback)

**8F — Investment Risk Profiling**
- Risk assessment questionnaire scorer (Conservative/Moderate/Aggressive)
- Portfolio risk analysis: Calculate portfolio beta, Sharpe ratio, max drawdown
- Asset allocation recommendation based on risk profile, age, and goals
- "What-if" scenario analysis: How would your portfolio perform in 2008-like crash, 2020 COVID crash, etc.
- API: `GET /api/v1/risk/profile/{userId}`, `POST /api/v1/risk/scenario`

### Java Backend — Integration Layer

- New `ai-service` client in each relevant microservice using `WebClient`
- Event-driven: When a transaction is created, publish `TransactionCreatedEvent` to RabbitMQ → AI service consumes, scores anomaly, updates insights cache
- Insight caching: Store generated insights in the analytics service DB with TTL (refresh daily or on significant data change)
- API passthrough: Analytics service exposes `/insights/*`, `/forecast/*`, `/advisor/*` endpoints that proxy to AI service (adding auth context)

### Frontend — AI Features UI

- **Insights Feed** (on Dashboard): Card-based feed showing top 5 personalized insights with icons, descriptions, and action buttons
- **AI Advisor Page**: Full list of recommendations, filterable by category (Spending/Saving/Investing/Tax/Debt), sortable by impact/urgency
- **Financial Health Score Page**: Radar chart showing 10 dimensions, overall grade, comparison with benchmarks, historical trend
- **Spending Forecast Widget**: On dashboard — "Predicted spending next month: ₹42,300 (±₹3,500)" with trend chart
- **Anomaly Alerts**: Notification badges for flagged transactions, inline warning on transaction list items
- **Smart Categorization**: During bank statement import, show AI-suggested categories with confidence %, allow bulk approve/edit

### Documentation: `/docs/ai-insights-engine.md`
**STOP and wait for validation.**

---

## PHASE 9 — Bank Account Integration & Transaction Sync

### Backend (banking-service)
- New entities: `BankAccountEntity` (accountNumber masked, IFSC, bankName, accountType: SAVINGS/CURRENT/SALARY, balance, isPrimary, linkedAt)
- New entity: `BankTransactionEntity` (txnId, bankAccountId, amount, type: DEBIT/CREDIT, categoryId auto-mapped, description, txnDate, balanceAfterTxn, merchantName, mode: UPI/NEFT/IMPS/CARD/CASH, aiCategoryConfidence)
- **Account Aggregator Integration**: Build adapter layer (Port + Adapter pattern) for India's AA framework:
  - Interface: `AccountAggregatorPort` → Pluggable adapters for Setu AA, Finvu, OneMoney
  - Implement **mock adapter** that simulates consent flow and returns sample bank data
  - Real adapter interface ready for production plug-in
- **Manual Statement Upload**: Strategy pattern — one parser per bank format:
  - `SBIStatementParser`, `HDFCStatementParser`, `ICICIStatementParser`, `AxisStatementParser`, `KotakStatementParser`
  - Support CSV and PDF parsing (Apache PDFBox for PDF extraction)
  - Auto-detect bank from file header/structure
- **Auto-categorization pipeline**: On import → Send descriptions to AI service for categorization → Store with confidence score → Flag low-confidence for user review
- Publish `BankTransactionsImportedEvent` to RabbitMQ for AI processing and analytics recalculation

### Frontend (mfe-banking)
- Bank Accounts page: Add/manage linked bank accounts (manual entry or mock AA consent flow)
- Statement Import Wizard: Select bank → Upload file → Preview parsed transactions with AI categories → Edit categories → Confirm import
- Bank Dashboard: Per-bank summary cards, monthly inflow/outflow chart, spending category breakdown, balance trend
- Transaction List: Filterable, searchable, with AI category confidence indicators

### Documentation: `/docs/bank-integration.md`
**STOP and wait for validation.**

---

## PHASE 10 — Credit Card Tracking & Analysis

### Backend (banking-service — extend)
- New entities: `CreditCardEntity`, `CreditCardTransactionEntity`
- Statement parsers: HDFC Card, SBI Card, ICICI Card, Axis Card, Amex (Strategy pattern, same as bank parsers)
- Credit utilization tracking over time
- Bill payment reminders: Calculate days to due date
- EMI tracking: Card EMI conversions with tenure tracking
- Publish events for AI consumption (spending pattern analysis, anomaly detection on card transactions)

### Frontend (mfe-banking — extend)
- Credit Cards page: Add/manage cards, utilization gauge per card, outstanding tracker
- Card Dashboard: Category breakdown (donut), monthly trend (line), merchant leaderboard (bar), utilization over time (area)
- Statement Import: Reuse import wizard pattern
- EMI Tracker: Active EMIs with remaining installments and amounts
- Payment Reminder Widget: On main dashboard

### Documentation: `/docs/credit-card-tracking.md`
**STOP and wait for validation.**

---

## PHASE 11 — Investment Portfolio (Stocks, Mutual Funds, FDs, Gold)

### Backend (investment-service — extend)
- Specialized entities: `StockHoldingEntity`, `MutualFundHoldingEntity`, `FixedDepositEntity`, `GoldHoldingEntity`
- **Market Data Adapter (Port + Adapter):**
  - `MarketDataPort`: `getStockPrice(symbol)`, `getMutualFundNav(schemeCode)`, `getGoldPrice()`
  - Mock adapter for development
  - Ready adapters: BSE India API (free), AMFI NAV API (free daily NAV at amfiindia.com), Yahoo Finance
  - Cache prices with TTL (stocks: 15 min, MF NAV: daily, gold: hourly)
- **CAS Import**: Parse NSDL/CDSL Consolidated Account Statement PDFs for stocks and MF holdings
- Portfolio analytics: Asset allocation, sector breakdown, XIRR per investment, portfolio CAGR
- Dividend tracking and corporate action tracking
- Publish `PortfolioUpdatedEvent` → AI service recalculates risk score and generates investment insights

### Frontend (mfe-investments)
- Portfolio Dashboard: Total value, asset allocation pie, top gainers/losers, sector breakdown
- Stock Holdings: Table with P&L, day change, average cost
- Mutual Fund Holdings: Fund-wise with SIP tracker, category returns comparison
- FD Tracker: Maturity calendar, projected interest
- Gold Tracker: Holdings with live price
- CAS Import Wizard: Upload → Parse → Review → Import
- AI Investment Insights: Risk profile, rebalancing suggestions, goal-based recommendations

### Documentation: `/docs/investment-portfolio.md`
**STOP and wait for validation.**

---

## PHASE 12 — UPI & Digital Payment Tracking

### Backend (banking-service — extend)
- `UPITransactionEntity`: upiId, amount, type, peerName, peerUPI, txnRefId, app (GPay/PhonePe/Paytm/BHIM)
- Parsers: Google Pay and PhonePe CSV export parsers
- Peer-to-peer analysis: Top payees, top payers
- Monthly UPI spending with auto-categorization via AI service
- Split expense tracking: Mark transactions as split, track settlements

### Frontend (mfe-banking — extend)
- UPI Dashboard: Monthly spend, top merchants, peer analysis charts
- UPI Import: Upload → Parse → Preview → Import
- Split Expenses: Track shared expenses, see who owes what, mark settled

### Documentation: `/docs/upi-tracking.md`
**STOP and wait for validation.**

---

## PHASE 13 — Tax Planning & Compliance (Indian Tax)

### Backend (planning-service — extend + AI service)
- Tax regime comparison engine: Old vs New regime calculator (FY 2025-26 slabs)
- Section-wise deduction tracker: 80C, 80D, 80E, 80G, HRA, standard deduction, NPS (80CCD)
- Tax liability estimator with advance tax schedule
- Capital gains calculator: STCG/LTCG for equity (with grandfathering), debt, gold, real estate — Indian tax rules
- TDS tracking on salary, FD interest, dividends
- **AI-powered tax optimization**: AI service analyzes user's income and investments to suggest optimal tax-saving actions before March 31

### Frontend (mfe-analytics — extend)
- Tax Planning Dashboard: Liability estimate, regime comparison (side-by-side table), deduction utilization meters
- Deduction Tracker: Section-wise input with remaining limit progress bars
- Capital Gains Calculator: Interactive input → auto STCG/LTCG calculation
- Tax Calendar: Advance tax dates, ITR filing dates
- AI Tax Suggestions: "Invest ₹50,000 more in ELSS to save ₹15,600 in tax"

### Documentation: `/docs/tax-planning.md`
**STOP and wait for validation.**

---

## PHASE 14 — Financial Goals & Projections

### Backend (planning-service — extend + AI service)
- Enhanced goal engine with reverse-calculation (monthly SIP needed to reach target by date)
- Goal categories: Emergency Fund (auto-calculated from 6× monthly expenses), Retirement, House, Car, Education, Travel, Wedding, Custom
- **AI Retirement Calculator**: Based on age, monthly expenses, inflation (6-7% India average), expected returns, life expectancy
- Net worth projection: 1/5/10/20 year projections with Monte Carlo simulation (AI service)
- SIP calculator with step-up and inflation adjustment
- Financial milestone tracking: Auto-detect milestones ("First ₹1L invested", "Debt-free", "Emergency fund complete")

### Frontend (mfe-planning — extend)
- Goals Dashboard: Visual progress rings per goal, projected completion dates
- Retirement Planner: Interactive calculator with sliders, projected corpus chart
- Net Worth Projection: Multi-scenario line chart (conservative/moderate/aggressive)
- SIP Calculator: Monthly amount → Future value with step-up option and chart
- Milestone Timeline: Achieved + projected milestones on a visual timeline

### Documentation: `/docs/financial-goals.md`
**STOP and wait for validation.**

---

## PHASE 15 — Smart Alerts & Notification System

### Backend (notification-service — new)
- `AlertEntity`: userId, type, severity (critical/warning/info), title, message, isRead, actionUrl, createdAt
- `NotificationPreferenceEntity`: userId, channel (in-app/email/push), category toggles
- Alert generators (triggered by events from RabbitMQ):
  - Budget threshold alerts (80%, 100% exceeded)
  - Bill payment reminders (credit card due, EMI, SIP)
  - AI anomaly alerts (unusual transaction)
  - Goal milestone celebrations
  - Recurring transaction failures
  - Market alerts (stock price drop > 5%, MF NAV significant change)
- Weekly/monthly financial digest generation (summary → email-service)
- Notification preferences: User can toggle which alerts they receive and via which channel

### Frontend (shell-app + relevant MFEs)
- Notification Bell: In menubar with unread count badge
- Notification Center: Dropdown/page with categorized alerts, mark as read, action links
- Alert preferences page in profile settings
- Toast notifications for real-time alerts

### Documentation: `/docs/notification-system.md`
**STOP and wait for validation.**

---

## PHASE 16 — Enhanced Existing Modules

### Income & Expense (transaction-service)
- Bulk transaction entry (paste CSV or spreadsheet data)
- Receipt/bill photo attachment (Cloudinary, linked to transaction)
- Multi-currency support with live INR conversion (Exchange Rate API adapter)
- Improved recurring transaction engine: Handle missed executions, retry logic, status tracking

### Dashboard (analytics-service + mfe-analytics)
- Date range selector for all dashboard data (this week/month/quarter/year/custom)
- Comparison mode: This period vs previous period (side-by-side or overlay)
- Customizable layout: User can reorder/show/hide dashboard widgets (save preference in profile)
- Quick-add floating action button for new transaction
- AI insights feed widget

### Lend/Borrow (transaction-service)
- Simple interest / compound interest calculator on lent/borrowed amounts
- Partial payment history tracking
- Settlement summary and export
- Reminder event → notification-service

### Categories (transaction-service)
- Subcategories support (Food → Dining Out, Groceries, Delivery)
- AI auto-suggestion of category based on transaction description
- Category budget trend: Historical budget vs actual per category over months

### Reports (analytics-service)
- Scheduled report generation: Weekly/monthly email digest (→ notification-service → email-service)
- Custom date range for all reports
- Year-over-year comparison reports
- Tax-ready formatted reports (suitable for CA submission)
- Net worth report with full asset/liability breakdown

### Documentation: `/docs/module-enhancements.md`
**STOP and wait for validation.**

---

## Technical Expectations (Apply Throughout All Phases)

### Architecture
- **Clean Architecture**: Hexagonal / Ports & Adapters for ALL external integrations (banks, market data, AA, payment APIs)
- **SOLID Principles**: Single Responsibility for services, Interface Segregation for ports, Dependency Inversion everywhere
- **Design Patterns**: Strategy (bank/card parsers), Factory (report generators), Builder (complex DTOs), Adapter (external APIs), Observer (event-driven alerts), Chain of Responsibility (categorization pipeline)
- **Event-Driven**: RabbitMQ for inter-service communication. Define clear event contracts. Use dead-letter queues for failed messages.

### API Design
- RESTful, versioned (`/api/v1/`), paginated where needed
- Consistent error responses (ApiError DTO with traceId, errorCode, message, timestamp)
- Rate limiting on public endpoints
- API documentation: OpenAPI/Swagger on each service

### Security
- JWT validation at API Gateway level, user context propagated via headers
- PAN/Aadhaar: Masked storage (show only last 4 digits), encrypted at rest
- Bank account numbers: Masked in all APIs and UI (show last 4 only)
- HTTPS only in production
- No sensitive data in logs

### Performance
- Database indexing on profileId, date fields, frequently queried columns
- Pagination for all list endpoints (default: 20, max: 100)
- Redis caching for: Market data (prices/NAV), AI insights (TTL: 24h), user preferences
- Lazy loading of MFE chunks in frontend

### Data & Compliance
- RBI data localization awareness (all financial data stored in India)
- SEBI guidelines for market data display (delayed quotes acceptable)
- NPCI guidelines for UPI data handling
- GDPR/DPDP-style data deletion support (already implemented via account deletion cascade)

### Python AI Service Specifics
- FastAPI with async handlers
- Pydantic v2 for all request/response models
- scikit-learn for classification/anomaly detection
- Facebook Prophet for time-series forecasting
- Model versioning: Store model artifacts with version metadata
- Health check endpoint: `/health` returning model versions and last training time
- Graceful degradation: If AI service is down, Java services return data without AI enrichment (no hard dependency)

### Testing Structure
- Structure all code to be testable (dependency injection, interfaces for external services)
- Mock adapters for all external integrations (use in development and testing)
- Integration test support: Docker Compose test profile with all services

### DevOps
- Each service has its own `Dockerfile`
- Root `docker-compose.yml` orchestrates all services + infrastructure (MySQL, PostgreSQL, RabbitMQ, Redis)
- Environment-specific configs: `application-local.properties`, `application-prod.properties`
- Health check endpoints on every service: `/actuator/health` (Java), `/health` (Python)

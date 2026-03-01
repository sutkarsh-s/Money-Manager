# Phase 2 — Core Finance Features

## Overview

Phase 2 transforms the Money Manager from a basic income/expense tracker into a comprehensive Personal Finance Tracking Portal. Five major feature modules were added along with analytics, multi-format report export, and enhanced dashboard data.

---

## 1. New Feature Modules

### 1.1 Budget Planning

Allows users to set monthly budgets per expense category and track spending against them.

**Endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| POST | `/budgets` | Create a budget for a category/month |
| GET | `/budgets/summary?month=YYYY-MM` | Get budget summary with actual vs. spent |
| PUT | `/budgets/{id}` | Update budget amount |
| DELETE | `/budgets/{id}` | Delete a budget |

**Key features:**
- Budget per category per month (unique constraint)
- Real-time spent calculation from expense data
- Remaining balance and overspend tracking
- Summary with totalBudgeted, totalSpent, totalRemaining

**Entity:** `BudgetEntity` — `tbl_budgets` (id, amount, budgetMonth, categoryId, profileId)

---

### 1.2 Recurring Transactions

Templates for automatic income/expense entries with configurable frequency.

**Endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| POST | `/recurring-transactions` | Create recurring transaction |
| GET | `/recurring-transactions` | List all for current user |
| PUT | `/recurring-transactions/{id}` | Update |
| PATCH | `/recurring-transactions/{id}/toggle` | Activate/deactivate |
| DELETE | `/recurring-transactions/{id}` | Delete |

**Key features:**
- Supports DAILY, WEEKLY, MONTHLY, YEARLY frequencies
- Both INCOME and EXPENSE types
- Active/inactive toggle
- Scheduled job (`@Scheduled cron`) processes due transactions daily at 1 AM
- Automatic next execution date calculation

**Entity:** `RecurringTransactionEntity` — `tbl_recurring_transactions`

---

### 1.3 Savings Goals

Set financial targets and track progress through contributions.

**Endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| POST | `/savings-goals` | Create goal |
| GET | `/savings-goals` | List all goals |
| PUT | `/savings-goals/{id}` | Update goal |
| PATCH | `/savings-goals/{id}/contribute` | Add contribution (`{ "amount": 500 }`) |
| DELETE | `/savings-goals/{id}` | Delete goal |

**Key features:**
- Target amount and optional target date
- Progress percentage calculated in mapper
- Auto-completes when currentAmount >= targetAmount
- Status: ACTIVE, COMPLETED, CANCELLED

**Entity:** `SavingsGoalEntity` — `tbl_savings_goals`

---

### 1.4 Investment Tracking

Track investment portfolio with gain/loss calculations.

**Endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| POST | `/investments` | Add investment |
| GET | `/investments` | List all investments |
| PUT | `/investments/{id}` | Update investment |
| DELETE | `/investments/{id}` | Delete |

**Key features:**
- Types: STOCKS, MUTUAL_FUND, FIXED_DEPOSIT, CRYPTO, REAL_ESTATE, GOLD, BONDS, OTHER
- Gain/loss and gain/loss percentage calculated in mapper
- Portfolio summary (total invested, current value, returns)

**Entity:** `InvestmentEntity` — `tbl_investments`

---

### 1.5 Debt Tracking

Track loans, mortgages, credit cards with payment tracking.

**Endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| POST | `/debts` | Add debt |
| GET | `/debts` | List all debts |
| PUT | `/debts/{id}` | Update debt |
| PATCH | `/debts/{id}/payment` | Record payment (`{ "amount": 1000 }`) |
| DELETE | `/debts/{id}` | Delete |

**Key features:**
- Types: MORTGAGE, CAR_LOAN, STUDENT_LOAN, CREDIT_CARD, PERSONAL_LOAN, OTHER
- Remaining amount auto-decremented on payment
- Auto-marks as PAID_OFF when remaining <= 0
- Interest rate and EMI tracking
- Progress percentage (paid vs. original)

**Entity:** `DebtEntity` — `tbl_debts`

---

## 2. Financial Analytics

New `AnalyticsController` and `AnalyticsService` providing three analytics endpoints:

### 2.1 Net Worth Calculation
`GET /analytics/net-worth`

Returns: totalIncome, totalExpense, cashBalance, totalSavings, totalInvestments, totalDebt, netWorth

**Formula:** `netWorth = cashBalance + totalSavings + totalInvestments - totalDebt`

### 2.2 Monthly Summary
`GET /analytics/monthly-summary?year=2026`

Returns: 12 months of income, expense, and savings data for charting.

### 2.3 Category Breakdown
`GET /analytics/category-breakdown?month=2026-02&type=expense`

Returns: Category-wise breakdown with amounts and percentages, sorted by amount descending.

---

## 3. Report Export (CSV/PDF)

Enhanced `ReportService` and updated `ExcelController` (now also serves as report controller):

| Method | Path | Formats |
|--------|------|---------|
| GET | `/reports/download/income?format=xlsx` | xlsx, csv, pdf |
| GET | `/reports/download/expense?format=csv` | xlsx, csv, pdf |

**Legacy endpoints preserved for backward compatibility:**
- `GET /reports/excel/download/income`
- `GET /reports/excel/download/expense`

**Dependencies added:**
- `com.github.librepdf:openpdf:2.0.3` — PDF generation
- `com.opencsv:opencsv:5.9` — CSV export

**PDF features:**
- Branded header with purple theme color
- Styled table with headers
- Auto-generated serial numbers

---

## 4. Enhanced Dashboard

The `DashboardResponse` now includes additional fields:

| Field | Type | Description |
|-------|------|-------------|
| totalSavings | BigDecimal | Sum of all active savings goal contributions |
| totalInvestments | BigDecimal | Current value of all investments |
| totalDebt | BigDecimal | Remaining balance of all active debts |
| netWorth | BigDecimal | Computed net worth |

Existing fields (totalBalance, totalIncome, totalExpense, recent transactions) remain unchanged.

---

## 5. Frontend Pages

Six new pages added with full CRUD operations:

| Route | Page | Features |
|-------|------|----------|
| `/budgets` | Budgets | Summary cards, progress bars, add/delete |
| `/recurring` | Recurring | List with toggle, type badges, add/delete |
| `/savings` | Savings | Goal cards with progress, contribute modal |
| `/investments` | Investments | Portfolio summary, gain/loss display |
| `/debts` | Debts | Payment tracking, progress bars |
| `/analytics` | Analytics | Net worth, monthly table, category breakdown |

**Sidebar updated** with 6 new navigation items using lucide-react icons:
Target (Budgets), Repeat (Recurring), PiggyBank (Savings), TrendingUp (Investments), CreditCard (Debts), BarChart3 (Analytics)

---

## 6. New Enums

| Enum | Values |
|------|--------|
| TransactionType | INCOME, EXPENSE |
| TransactionFrequency | DAILY, WEEKLY, MONTHLY, YEARLY |
| InvestmentType | STOCKS, MUTUAL_FUND, FIXED_DEPOSIT, CRYPTO, REAL_ESTATE, GOLD, BONDS, OTHER |
| DebtType | MORTGAGE, CAR_LOAN, STUDENT_LOAN, CREDIT_CARD, PERSONAL_LOAN, OTHER |
| GoalStatus | ACTIVE, COMPLETED, CANCELLED |
| DebtStatus | ACTIVE, PAID_OFF |

---

## 7. Files Created/Modified Summary

### Backend — New Files (46)

**Enums (6):** TransactionType, TransactionFrequency, InvestmentType, DebtType, GoalStatus, DebtStatus

**Entities (5):** BudgetEntity, RecurringTransactionEntity, SavingsGoalEntity, InvestmentEntity, DebtEntity

**Repositories (5):** BudgetRepository, RecurringTransactionRepository, SavingsGoalRepository, InvestmentRepository, DebtRepository

**Request DTOs (5):** BudgetRequest, RecurringTransactionRequest, SavingsGoalRequest, InvestmentRequest, DebtRequest

**Response DTOs (5):** BudgetDTO, RecurringTransactionDTO, SavingsGoalDTO, InvestmentDTO, DebtDTO, plus NetWorthResponse, MonthlySummaryResponse, CategoryBreakdownResponse, BudgetSummaryResponse

**Mappers (5):** BudgetMapper, RecurringTransactionMapper, SavingsGoalMapper, InvestmentMapper, DebtMapper

**Services (6):** BudgetService, RecurringTransactionService, SavingsGoalService, InvestmentService, DebtService, AnalyticsService

**Controllers (6):** BudgetController, RecurringTransactionController, SavingsGoalController, InvestmentController, DebtController, AnalyticsController

### Backend — Modified Files (4)
- `pom.xml` (added OpenPDF, OpenCSV)
- `ReportService.java` (CSV/PDF export)
- `DashboardService.java` (new feature data)
- `DashboardResponse.java` (new fields)
- `ExcelController.java` (multi-format + legacy compat)

### Frontend — New Files (6)
- `pages/Budgets.jsx`
- `pages/Recurring.jsx`
- `pages/Savings.jsx`
- `pages/Investments.jsx`
- `pages/Debts.jsx`
- `pages/Analytics.jsx`

### Frontend — Modified Files (3)
- `App.jsx` (6 new routes)
- `assets/assets.js` (6 new sidebar items)
- `util/apiEndpoints.js` (all new API endpoints)

---

## 8. API Backward Compatibility

- All existing endpoints remain unchanged
- Dashboard response adds new fields (additive, non-breaking)
- Legacy Excel download endpoints preserved at `/reports/excel/download/*`
- New multi-format endpoints available at `/reports/download/*`

# Changelog

All notable changes to this project are documented in this file.

The format follows a structured release log with grouped sections:
- `Added` for new features or modules
- `Changed` for behavior or architecture updates
- `Fixed` for bug fixes and regressions
- `Testing` for verification, scripts, and quality checks

## Unreleased - 2026-03-01

### Added
- Added full transaction update APIs in `transaction-service`:
  - `PUT /v1/incomes/{id}`
  - `PUT /v1/expenses/{id}`
  - `PUT /v1/lend-borrow/{id}`
- Added lend/borrow settlement backend with new payment model and endpoints:
  - `POST /v1/lend-borrow/{id}/settlements`
  - `GET /v1/lend-borrow/{id}/settlements`
  - `DELETE /v1/lend-borrow/{id}/settlements/{paymentId}`
- Added new settlement persistence components:
  - `LendBorrowPaymentEntity`
  - `LendBorrowPaymentRepository`
  - `LendBorrowPaymentDTO`
  - `LendBorrowPaymentRequest`
- Added edit/update UI flows across modules:
  - Income, Expense, Recurring, Budgets, Savings, Debts, Investments, Lend/Borrow
- Added comprehensive API regression script `Money-Manager-Backend/scripts/api-test.sh` for scheduled/daily and on-demand endpoint validation.
- Added project-level Cursor rule to enforce changelog maintenance for future changes.

### Changed
- Enriched lend/borrow DTO mapping to include computed settlement data:
  - `paidAmount`
  - `settlements`
- Updated shared frontend API endpoint constants in both:
  - `Money-Manager-Frontend/packages/shared/src/util/apiEndpoints.js`
  - `Money-Manager-Frontend/src/util/apiEndpoints.js`
- Enhanced responsive behavior across shared layout/navigation components:
  - Unified desktop/mobile breakpoint behavior
  - Added mobile sidebar backdrop and close-on-navigate behavior
  - Improved touch interaction visibility for card actions
- Improved mobile and animation utilities in `packages/shared/src/index.css`.

### Fixed
- Fixed lending "mark as paid" reliability by validating full request/update flow and ensuring related service updates persist correctly.
- Fixed expense form icon selection handler (`handleChange` usage).
- Fixed breakpoint mismatch causing navigation gap between desktop sidebar hide and mobile menu show.
- Fixed touch-device interaction issue where action buttons were hidden due to hover-only visibility.

### Testing
- Expanded `Money-Manager-Backend/scripts/smoke-test.sh` to include CRUD-cycle checks for key domains (including settlement and status transitions).
- Rebuilt and verified backend services:
  - `common-lib`, `api-gateway`, `auth-service`, `transaction-service`, `planning-service`, `investment-service`, `analytics-service`
- Rebuilt frontend successfully with `npm run build`.


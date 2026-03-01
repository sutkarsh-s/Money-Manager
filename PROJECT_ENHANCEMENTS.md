# Money Manager Enhancements (Frontend + Backend)

This document explains all changes made in simple terms.

## 1) Lend & Borrow Feature (Full Stack)

### Backend changes
- Added a new `lend-borrow` module using clean layering:
  - `LendBorrowController`
  - `LendBorrowService`
  - `LendBorrowRepository`
  - `LendBorrowEntity`
  - `LendBorrowDTO`
- Added enums:
  - `LendBorrowType` (`LEND`, `BORROW`)
  - `LendBorrowStatus` (`PENDING`, `PAID`, `OVERDUE`)
- Added pagination response model: `PageResponseDTO<T>`
- Added API endpoints:
  - `POST /lend-borrow` (create entry)
  - `GET /lend-borrow?type=...&page=...&size=...&search=...&status=...`
  - `PATCH /lend-borrow/{id}/status?status=PAID|PENDING`
  - `DELETE /lend-borrow/{id}`
- Added filter/search logic in repository with pageable query.
- Added overdue logic:
  - If status is pending and due date has passed, response status becomes `OVERDUE`.

### Frontend changes
- Added new pages:
  - `Lend`
  - `Borrow`
- Added new dashboard sidebar items for both pages.
- Added reusable lend/borrow components:
  - `LendBorrowForm`
  - `LendBorrowList`
  - `LendBorrowOverview`
  - shared page wrapper `LendBorrowPage`
- Added features:
  - Add entry form
  - List view
  - Pagination (next/previous)
  - Search
  - Status filter (`Pending`, `Paid`, `Overdue`)
  - Status update (mark paid/pending)
  - Delete flow
  - Loading and empty states
  - Validation and toast-based error handling

## 2) UI Improvements

- Replaced logo usage in key UI areas with a cleaner minimal brand component:
  - New reusable component: `BrandLogo`
  - Used in header, menubar, and footer
- Improved profile dropdown:
  - Better spacing and alignment
  - Cleaner avatar presence
  - Existing logout behavior preserved
- Added fully functional `About` page.
- Added fully functional `Contact` page with:
  - Validated form
  - Backend API integration
  - Success and error feedback

## 3) Homepage Enhancements

- Enhanced landing experience using SaaS-style sections:
  - Improved hero with dynamic greeting (shows user name when available)
  - Added new `SaaSHighlights` section with feature cards
  - Kept product showcase and features area aligned with theme
- Improved typography hierarchy and spacing.
- Maintained responsive behavior and animation utilities from existing theme.

## 4) Footer Restructure

- Reworked footer to professional SaaS-style layout:
  - About block
  - Contact block
  - Quick links
  - Social icons
  - Final line: `© 2026 All rights reserved.`
- Removed old login/signup/logo-only footer behavior.

## 5) Contact Backend Support

- Added backend contact flow:
  - `ContactController`
  - `ContactService`
  - `ContactMessageRepository`
  - `ContactMessageEntity`
  - `ContactMessageDTO`
- Added public endpoint:
  - `POST /contact`
- Added security allowance for `/contact` in security config.

## 6) Error Handling and Safety

- Added new error codes:
  - `RESOURCE_NOT_FOUND`
  - `UNAUTHORIZED_ACTION`
- Added reusable exceptions:
  - `ResourceNotFoundException`
  - `UnauthorizedActionException`
- Extended global exception handler to return proper validation-style error for `IllegalArgumentException`.

## 7) Notes About Compatibility

- Existing auth flow and current API contracts were not removed or changed.
- Existing income/expense/category/filter/dashboard routes remain untouched.
- New functionality is additive.

## 8) Validation / Verification

- Frontend build passed successfully using `npm run build`.
- Backend local compile could not be executed due missing Maven setup/wrapper metadata in this environment (`.mvn/wrapper/maven-wrapper.properties` not present).

# Phase 5 — Profile Enhancements

## Overview

Added a comprehensive Profile Settings page with three functional tabs: Edit Profile, Change Password, and Account Management (including account deletion). This required both new backend endpoints and a new frontend page.

## Backend Changes

### New Request DTOs

| File | Purpose |
|---|---|
| `dto/request/UpdateProfileRequest.java` | Validated DTO for updating fullName and profileImageUrl |
| `dto/request/ChangePasswordRequest.java` | Validated DTO with currentPassword and newPassword (min 8 chars) |

### New Exception

| File | Purpose |
|---|---|
| `exceptions/InvalidPasswordException.java` | Thrown when current password doesn't match during password change |
| `enums/ErrorCode.java` | Added `INVALID_PASSWORD(HttpStatus.BAD_REQUEST)` |

### New API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `PUT /profile` | Update profile | Updates fullName and profileImageUrl for the authenticated user |
| `PUT /profile/password` | Change password | Validates current password, then updates to new password (BCrypt encoded) |
| `DELETE /profile` | Delete account | Cascading delete of all user data then the profile itself |

### Repository Updates

Added `@Modifying void deleteAllByProfileId(Long profileId)` to 9 repositories to support account deletion:
- IncomeRepository
- ExpenseRepository
- CategoryRepository
- BudgetRepository
- RecurringTransactionRepository
- SavingsGoalRepository
- InvestmentRepository
- DebtRepository
- LendBorrowRepository

### Service Changes

`ProfileService.java` — Added three new methods:

1. **`updateProfile(UpdateProfileRequest)`** — Updates profile name and image, returns updated ProfileDTO
2. **`changePassword(ChangePasswordRequest)`** — Verifies current password with `passwordEncoder.matches()`, then encodes and saves new password
3. **`deleteAccount()`** — Transactional cascading delete in dependency-safe order: incomes → expenses → lend/borrow → budgets → recurring → savings → investments → debts → categories → profile

### Controller Changes

`ProfileController.java` — Added three new endpoint handlers mapping to the service methods above.

## Frontend Changes

### New Page

**`src/pages/Profile.jsx`** — Full-featured profile settings page with three tabs:

1. **Edit Profile Tab**
   - Avatar display with camera overlay for photo upload
   - Full name input field (editable)
   - Email display (read-only with explanation)
   - "Remove new photo" option after selecting a new image
   - Cloudinary image upload integration (reuses existing `uploadProfileImage` utility)
   - Saves via `PUT /profile`

2. **Change Password Tab**
   - Current password, new password, and confirm password fields
   - Client-side validation (minimum 8 chars, passwords must match)
   - Server-side validation (current password verification)
   - Saves via `PUT /profile/password`

3. **Account Tab**
   - Account information cards (Member Since date, Account Status)
   - Danger zone with account deletion
   - Confirmation modal before deletion
   - On deletion: clears localStorage, resets user context, redirects to `/home`

### Modified Files

| File | Change |
|---|---|
| `src/util/apiEndpoints.js` | Added `UPDATE_PROFILE`, `CHANGE_PASSWORD`, `DELETE_ACCOUNT` endpoints |
| `src/components/Menubar.jsx` | Added "Profile Settings" link in user dropdown (navigates to `/profile`) |
| `src/App.jsx` | Added `/profile` route with `ProtectedRoute` guard |

## Security Considerations

- Password change requires current password verification (not just authenticated session)
- New password is BCrypt-encoded with strength 12
- Account deletion is wrapped in `@Transactional` for atomicity
- Email cannot be changed (enforced on both frontend and backend)
- All endpoints require JWT authentication

## File Change Summary

### New Files (4 backend + 1 frontend)
| File | Description |
|---|---|
| `dto/request/UpdateProfileRequest.java` | Profile update DTO |
| `dto/request/ChangePasswordRequest.java` | Password change DTO |
| `exceptions/InvalidPasswordException.java` | Wrong password exception |
| `src/pages/Profile.jsx` | Profile settings page |

### Modified Files (13)
| File | Change |
|---|---|
| `enums/ErrorCode.java` | Added INVALID_PASSWORD |
| `service/ProfileService.java` | Added updateProfile, changePassword, deleteAccount methods |
| `controller/ProfileController.java` | Added PUT /profile, PUT /profile/password, DELETE /profile |
| 9 repositories | Added deleteAllByProfileId |
| `src/util/apiEndpoints.js` | New profile endpoints |
| `src/components/Menubar.jsx` | Profile Settings dropdown link |
| `src/App.jsx` | /profile route |

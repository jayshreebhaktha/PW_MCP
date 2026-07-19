# Test Plan: Saucedemo Login

**Target:** https://www.saucedemo.com/
**Seed:** tests/seed.spec.ts
**Date:** 2026-07-18

## Overview
The Saucedemo login flow handles five distinct user scenarios: successful authentication with standard_user, account lockout error for locked_out_user, and three validation failures (empty username, empty password, and invalid credentials). All tests interact with the login form containing username and password textboxes and a Login button.

## Preconditions
- Application is at https://www.saucedemo.com/ (login page)
- Login form is visible with Username and Password input fields
- Login button is present and clickable
- All users share the same password: `secret_sauce`

## Scenarios

### Scenario 1.1 — Successful login with standard_user
- **Priority:** P0
- **Tags:** @smoke, @critical
- **Preconditions:** User is on the login page; form is empty
- **Steps:**
  1. Fill Username field with "standard_user" — expected: username text is entered
  2. Fill Password field with "secret_sauce" — expected: password is masked
  3. Click Login button — expected: form submits, page navigates to inventory page
- **Assertions:**
  - User is redirected to inventory page (URL contains `/inventory.html`)
  - Page displays product list or dashboard content
- **Edge cases considered:** Network delays, case sensitivity validation

### Scenario 1.2 — Locked out user error
- **Priority:** P0
- **Tags:** @smoke, @regression
- **Preconditions:** User is on the login page; form is empty
- **Steps:**
  1. Fill Username field with "locked_out_user" — expected: username text is entered
  2. Fill Password field with "secret_sauce" — expected: password is masked
  3. Click Login button — expected: form submission triggers validation
- **Assertions:**
  - Error message appears: "Sorry, this user has been locked out"
  - User remains on login page (URL unchanged)
  - Username and password fields persist (not cleared)
- **Edge cases considered:** Error message timing, error message specificity

### Scenario 1.3 — Empty username submission
- **Priority:** P1
- **Tags:** @regression
- **Preconditions:** User is on the login page; form is empty
- **Steps:**
  1. Leave Username field empty — expected: field remains blank
  2. Fill Password field with "secret_sauce" — expected: password is masked
  3. Click Login button — expected: form validation triggers
- **Assertions:**
  - Error message appears: "Username is required" (or similar validation message)
  - User remains on login page (URL unchanged)
  - Form does not submit
- **Edge cases considered:** Error message appearance timing, field focus state

### Scenario 1.4 — Empty password submission
- **Priority:** P1
- **Tags:** @regression
- **Preconditions:** User is on the login page; form is empty
- **Steps:**
  1. Fill Username field with "standard_user" — expected: username text is entered
  2. Leave Password field empty — expected: field remains blank
  3. Click Login button — expected: form validation triggers
- **Assertions:**
  - Error message appears: "Password is required" (or similar validation message)
  - User remains on login page (URL unchanged)
  - Username field retains entered value
- **Edge cases considered:** Error message appearance timing, cross-field validation order

### Scenario 1.5 — Invalid credentials
- **Priority:** P1
- **Tags:** @regression
- **Preconditions:** User is on the login page; form is empty
- **Steps:**
  1. Fill Username field with "invalid_user" — expected: username text is entered
  2. Fill Password field with "wrong_password" — expected: password is masked
  3. Click Login button — expected: form submits, validation runs
- **Assertions:**
  - Error message appears: "Username and password do not match any user in this service" (or similar)
  - User remains on login page (URL unchanged)
  - Fields are cleared or retain values (behavior to verify)
- **Edge cases considered:** Case sensitivity, whitespace handling, SQL injection attempts

## Not covered (and why)
- **Browser back button after login** — covered in separate navigation flows
- **Password reset flow** — not present in basic login UI
- **Social login / SSO** — not implemented in Saucedemo
- **Rate limiting / brute force protection** — would require multiple rapid submissions
- **Remember me functionality** — not visible in current login form
- **Accessibility (WCAG compliance)** — covered separately in accessibility test suite
# YBMS Testing and Quality Standards

**Version:** 0.1 (Draft)
**Owner:** Subhadip
**Applies to:** every developer and every AI agent working on YBMS

**Core rule: never deploy untested financial logic.**

This document defines what must be tested, how, and when a feature is considered tested.

---

## 1. Test Levels

| Level | What it checks | Where it runs |
|-------|---------------|---------------|
| **Unit tests** | One function or service method in isolation (for example, a tax calculation) | Local and CI |
| **Integration tests** | A module working with the real database and its API (for example, create a quotation through the API) | Local and CI, against a temporary PostgreSQL database |
| **End-to-end (E2E) tests** | A full business flow through the screens (for example, lead to quotation to invoice) | CI and staging, built in Sprint 6 |
| **Security and permission tests** | Login, roles, business-unit isolation | Local and CI |
| **UAT (User Acceptance Testing)** | The business stakeholder confirms the system works for real use | Staging, Sprint 6 |

**Rules**
- Most tests are unit and integration tests. E2E tests cover only the key business flows.
- Tests run against a temporary database that is created fresh and discarded after each run.
- Tests never use real business data and never touch staging or production data.

---

## 2. Tools (To Confirm)

The plan does not name testing tools. The suggestion below fits the chosen stack. Confirm before Sprint 1.

| Purpose | Suggested tool |
|---------|----------------|
| Backend unit and integration tests | Vitest or Jest |
| API tests | Supertest |
| Frontend component tests | React Testing Library |
| End-to-end tests | Playwright |

One tool per purpose. Do not mix tools without approval.

---

## 3. What Must Always Be Tested

| Area | Must test |
|------|-----------|
| Authentication | Login success, wrong password, expired or invalid token, locked access |
| Permissions | Each role can do only what it should. Forbidden actions are rejected. |
| Business-unit isolation | A user in Business Unit A cannot read or change Business Unit B data |
| Input validation | Invalid, missing, and extreme values are rejected |
| Financial calculations | Every formula, with normal, boundary, and rounding cases |
| Status transitions | Allowed transitions work. Forbidden transitions are rejected. |
| Audit log | Important actions write the correct audit record |
| Error handling | Errors return safe messages and no internal details |

Every feature needs both **success tests** and **failure tests**. A feature with only success tests is not tested.

---

## 4. Financial Logic Standards (Strictest)

Financial logic covers quotations, sales orders, invoices, payments, and expenses.

**Must test**
- Line total, subtotal, discount, tax, and grand total calculations
- Rounding behavior, with a defined rounding rule used everywhere
- Zero, very large, and negative values
- Multiple tax rates and mixed line items
- Partial payments and the outstanding amount after each payment
- Duplicate payments and duplicate submissions
- Invoice cancellation and what happens to linked payments
- Transaction rollback: when one step fails, nothing is saved
- Two users acting on the same record at the same time

**Must do**
- Use a safe numeric type for money. Never floating point.
- Write the expected result by hand (or from the business rule) **before** checking the code's output. Do not copy expected values from the code under test.
- Keep a documented list of calculation examples with correct answers, approved by the business stakeholder.
- Treat any failing financial test as a release blocker.

**Must not do**
- Do not skip, delete, or loosen a financial test to make a build pass.
- Do not merge financial logic without tests in the same Pull Request.
- Do not deploy financial logic that has not passed on staging.

---

## 5. Quotation Testing (Core Priority)

| Test area | Cases |
|-----------|-------|
| Calculation | Line items, discount (per line and total), tax, rounding, grand total |
| Approval | A user without permission cannot approve. A quotation cannot be sent without approval. |
| Versioning | A new revision creates a new version. Old versions stay unchanged. History is complete. |
| Status | Only allowed status changes work (for example, Draft to Pending Approval to Approved to Sent to Accepted or Rejected) |
| Customer response | Accepted and rejected paths both work. Rejection requires a lost reason. |
| Duplicates | Submitting the same quotation twice does not create two records |
| Internal estimate | The internal estimate never appears on the customer quotation or its PDF |
| PDF | The PDF shows the correct numbers, customer, and version |
| Conversion | An accepted quotation creates a correct sales order |
| Isolation | Business-unit isolation holds for all of the above |

*The exact status list and approval conditions are finalized in Sprint 0.*

---

## 6. Test Requirements per Sprint

These come from the development plan. A sprint is not accepted until its tests pass.

| Sprint | Required tests |
|--------|----------------|
| 1 Foundation | Authentication, permissions (RBAC), database connection |
| 2 CRM | Duplicate lead handling, lead ownership, status transitions, access control |
| 3 Sales and Quotation | Quotation calculations, approval restrictions, version history, lost reason validation, duplicate submission protection |
| 4 Invoice and Payment | Invoice calculation, partial payments, duplicate payments, invoice cancellation, financial transaction integrity |
| 5 Dashboard and Reporting | Report calculation accuracy, role-based visibility, date filtering |
| 6 Hardening | End-to-end flows, security review, API validation, performance, UAT |

---

## 7. Test Writing Rules

**Naming**
- Test files sit next to the code: `invoices.service.test.ts`.
- Test names describe behavior: `rejects payment larger than outstanding amount`.

**Structure**
- Use Arrange, Act, Assert: set up the data, run the action, check the result.
- Each test checks one behavior.
- Tests do not depend on each other or on run order.

**Data**
- Create the data each test needs. Do not rely on leftover data.
- Use clearly fake names, emails, and numbers.

**Must do**
- Test the failure cases and the boundary values, not only the normal case.
- Add a test that reproduces every bug before fixing it (a regression test).

**Must not do**
- Do not write tests that always pass.
- Do not test only that "a function was called". Test the result.
- Do not leave `.skip`, `.only`, or commented-out tests in merged code.

---

## 8. Coverage Targets (Proposed)

Coverage is a warning signal, not the goal. These targets are proposals to confirm.

| Code area | Target |
|-----------|--------|
| Financial services (quotations, invoices, payments, expenses) | 90% or higher, and every calculation path tested |
| Authentication and permissions | 90% or higher |
| Other backend services | 70% or higher |
| Frontend | Key components and forms tested. No fixed percentage. |

High coverage with weak tests does not count. Reviewers check test quality, not only the number.

---

## 9. Security Testing

**Every sprint**
- Dependency audit runs in CI.
- Secret scan runs in CI.

**Sprint 6 security review checks**
- Every endpoint requires login and the correct permission
- Business-unit isolation cannot be bypassed by changing IDs in requests
- Inputs cannot cause injection or break validation
- Passwords are stored hashed and never logged
- Error messages show no internal details
- Rate limiting and login protection

---

## 10. Performance Testing (Sprint 6)

- Test list screens and reports with a realistic volume of data.
- Find slow database queries and fix them (for example, add indexes).
- Agree target response times with the business stakeholder before testing. No numbers are set yet.

---

## 11. User Acceptance Testing (UAT)

- Done on **staging** with the business stakeholder.
- Uses real business scenarios, such as: create a lead, send a quotation, receive acceptance, create an invoice, record a partial payment, and view the reports.
- Every scenario has written steps and an expected result.
- The stakeholder signs off. Open defects are listed with severity.
- Critical and high defects must be fixed before production release.

---

## 12. Bugs and Regression

- Every bug gets a regression test that fails before the fix and passes after.
- A critical bug (wrong financial data, security issue) is a release blocker.
- If a bug is found in production, the Tech Project Manager decides on a hotfix (see `DEVELOPMENT_PROCESS.md`).

---

## 13. Quality Gates Summary

A change can be merged only when:

- [ ] All CI checks pass (lint, type check, tests, build, secret scan, audit)
- [ ] New logic has tests, including failure cases
- [ ] Financial logic has full calculation tests
- [ ] Permission and business-unit isolation tests exist for new endpoints
- [ ] The Pull Request is reviewed and approved

A release goes to production only when:

- [ ] The sprint demo passed on staging
- [ ] All financial tests pass
- [ ] No open critical or high defects
- [ ] The Tech Project Manager approved the release
- [ ] A backup was taken first

---

## 14. Must Do / Must Not Do (Testing)

**Must do**
- Test success and failure cases for every feature.
- Test every financial calculation with hand-checked expected values.
- Run all tests before every Pull Request.
- Add a regression test for every bug.

**Must not do**
- Do not deploy untested financial logic.
- Do not merge code with failing tests.
- Do not skip or delete tests to pass a build.
- Do not use real business data in tests.
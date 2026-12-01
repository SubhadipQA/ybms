# YBMS Rules: Must Do / Must Not Do

**Version:** 0.1 (Draft)
**Owner:** Tech Project Manager
**Applies to:** every developer and every AI agent working on YBMS

These rules are mandatory. If a rule blocks you, do not work around it. Raise it with the Tech Project Manager.

---

## 1. Scope Rules

**Must do**
- Build only what is listed as in scope in `PROJECT_CHARTER.md`.
- Work on one sprint at a time, in the order defined in the plan.
- Write acceptance criteria before starting any feature.

**Must not do**
- Do not add features, modules, or "nice to have" extras that are not approved.
- Do not start a later sprint's work early.
- Do not build SaaS features (multi-organization, billing, subscriptions) in v1.0.

---

## 2. Architecture Rules

**Must do**
- Follow the modular monolith structure: one backend, one database, separate modules.
- Give every business module its own **service layer** for business logic.
- Keep each module's code inside its own folder under `backend/src/modules/`.
- Make every module support **business-unit isolation**: a user must only see data for business units they are allowed to access.

**Must not do**
- Do not put business logic in routes, controllers, or the frontend.
- Do not let one module read another module's database tables directly. Call that module's service instead.
- Do not create a second database or split the system into microservices.

---

## 3. Frontend Rules

**Must do**
- Call the backend only through its APIs.
- Show permission-based screens, but never rely on the frontend alone for security.
- Reuse shared components instead of copying them.

**Must not do**
- Do not manipulate the database directly from the frontend.
- Do not store secrets, keys, or passwords in frontend code.
- Do not calculate final financial values (totals, tax, discounts) only in the frontend. The backend is the source of truth.

---

## 4. API Rules

**Must do**
- Validate every API input with Zod.
- Check permissions on every sensitive operation.
- Return consistent error responses through the common error handler.
- Document every API in `docs/API_DOCUMENTATION.md`.

**Must not do**
- Do not trust any data sent by the client.
- Do not return internal error details, stack traces, or database messages to users.
- Do not create an endpoint without validation and a permission check.

---

## 5. Database Rules

**Must do**
- Make all database changes through Prisma migrations.
- Use **database transactions** for every financial record (quotations, sales orders, invoices, payments, expenses).
- Store money in a safe numeric type (never floating point).
- Add business-unit ownership to every business record.

**Must not do**
- Do not edit the database manually in any shared or production environment.
- Do not hard delete financial or business records. Cancel or archive them so history is kept.
- Do not change an existing migration after it has been merged. Create a new one.

---

## 6. Security Rules

**Must do**
- Verify the user's role and permissions before every sensitive action.
- Keep secrets in environment variables, never in code.
- Log important business actions with who did it, what, and when (audit trail).

**Must not do**
- Do not commit `.env` files, passwords, tokens, or keys to Git.
- Do not log passwords or sensitive personal data.
- Do not give any role more access than it needs.

---

## 7. Audit Rules

**Must do**
- Make every important business action auditable: create, edit, approve, send, cancel, accept, reject, payment, and status change.
- Record the user, time, old value, and new value for each audited action.

**Must not do**
- Do not allow audit records to be edited or deleted.

---

## 8. Quotation Rules (Core Priority)

**Must do**
- Test all quotation calculations (pricing, discount, tax, totals) before the sprint is accepted.
- Keep every quotation version. A new revision creates a new version.
- Require approval before a quotation can be sent to a customer.
- Protect against duplicate submissions.
- Require a lost reason when a quotation is rejected or lost.
- Convert an accepted quotation into a sales order through a defined workflow, not by copying data by hand.

**Must not do**
- Do not overwrite or delete a previous quotation version.
- Do not show the internal project estimate on the customer quotation.
- Do not allow a quotation to be sent without the required approval.
- Do not change a quotation's status outside the allowed status transitions.

*Open item: approval conditions (for example, approval depends on discount amount) are to be defined with the business stakeholder in Sprint 0.*

---

## 9. Finance Rules

**Must do**
- Use transactions so a financial change either fully succeeds or fully fails.
- Generate invoice numbers automatically and without gaps or duplicates.
- Recalculate outstanding amounts from recorded payments, not from manual entry.
- Test invoice calculations, partial payments, duplicate payments, and cancellations.

**Must not do**
- **Never deploy untested financial logic.**
- Do not edit an issued invoice. Cancel it and create a new one.
- Do not allow a payment larger than the outstanding amount unless explicitly approved.

---

## 10. Testing Rules

**Must do**
- Write tests for authentication, permissions, and all financial logic.
- Run all tests before merging.
- Fix failing tests instead of disabling them.

**Must not do**
- Do not merge code with failing tests.
- Do not skip or delete a test to make the build pass.

---

## 11. Delivery Rules

**Must do**
- End every sprint with a working demonstration.
- Get the Tech Project Manager's approval before merging changes to rules, scope, or documents.

**Must not do**
- Do not push directly to `main`.
- Do not deploy to production without passing tests and approval.

---

## 12. AI Agent Rules (for later conversion)

**Must do**
- Follow this document and `PROJECT_CHARTER.md` exactly.
- Ask the Tech Project Manager when a requirement is unclear or missing.
- State assumptions clearly in the pull request.

**Must not do**
- Do not invent business rules, field names, or workflows.
- Do not change files outside the assigned task.
- Do not install new libraries or change the tech stack without approval.

---

## Rule Changes

Any change to this document needs approval from the Tech Project Manager through a Pull Request.
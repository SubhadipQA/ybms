# YBMS Project Charter

**Project:** YBMS (Your Business Management System)
**Version:** 0.1 (Draft)
**Owner:** Tech Project Manager

---

## 1. Project Summary

YBMS is an independent, in-house business management system for one organization with multiple business units. It is not SaaS in v1.0. The MVP covers **Sales and Finance** only, with the **Quotation workflow as the core priority** of the Sales side.

## 2. Goal of MVP v1.0

One working system where a team can:

1. Manage customers and leads.
2. Create, approve, and track quotations.
3. Generate invoices and record payments.
4. Record expenses.
5. See management reports, filtered by business unit.

## 2A. Core Focus: Quotation

Quotation is the most important part of the Sales module. It gets the longest sprint (Weeks 3 to 4) and the strictest quality rules.

**What the Quotation workflow must cover (all from the approved plan):**

| Area | Included |
|------|----------|
| Creation | Quotation creation, line items, product/service catalog |
| Calculation | Pricing, discount, tax configuration |
| Control | Approval before sending, duplicate submission protection |
| Document | Quotation PDF for the customer |
| History | Versioning with full version history |
| Customer response | Response tracking, accepted and rejected workflows, lost reason validation |
| Internal | Internal project estimate (kept separate from the customer quotation) |

**Quotation rules:**

- Quotation calculations must be tested before the sprint is accepted.
- A quotation cannot be sent to a customer without the required approval.
- Every version of a quotation is kept and cannot be silently overwritten.
- The internal estimate is never shown on the external quotation.
- Every quotation action (create, edit, approve, send, accept, reject) is auditable.
- An accepted quotation flows into a Sales Order (Sprint 4).

**Success measure:** a sales user can take a lead, create a quotation, get it approved, send the PDF, record the customer response, and move an accepted quotation into a sales order with no manual workarounds.

## 3. In Scope (MVP v1.0)

| Area | Included |
|------|----------|
| Foundation | Authentication, users, roles (RBAC), business units, logging, error handling |
| CRM | Customers, contacts, leads, assignment, status, follow-ups, activity history, lost reasons |
| Sales | Quotations (versioning, approval, PDF, customer response), product/service catalog, pricing, discount, tax, internal project estimate |
| Finance | Sales orders, invoices (numbering, PDF), payments (partial, reconciliation), outstanding, expenses |
| Reporting | Sales dashboard, lead conversion, quotation performance, lost reasons, revenue, outstanding, expenses |
| Release | Testing, security review, backup, deployment, UAT |

## 4. Out of Scope (Not in v1.0)

- HR, attendance, leave management (Release 1.1)
- Assets, inventory, vendor management (Release 1.2)
- Projects, tasks, team management, performance tracking (Release 1.3)
- Advanced analytics, automated notifications, AI sales insights, business intelligence, marketplace integration (Release 2.0)
- Multi-tenant SaaS features (separate organizations, billing, subscriptions)

**Rule:** anything not listed in section 3 is out of scope until the Tech Project Manager approves it in writing.

## 5. Fixed Decisions

| Decision | Choice |
|----------|--------|
| Approach | Agile, 1-week sprints |
| Architecture | Modular monolith |
| Organization model | One organization, multiple business units |
| Database | One PostgreSQL database |
| Backend | Node.js, Express, TypeScript, Prisma, Zod |
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Sales documents | External quotation plus internal estimate |
| Finance | Central finance, reported per business unit |
| Timeline | 6 to 8 weeks (Sprint 0 to Sprint 6) |

## 6. Roles

| Role | Responsibility |
|------|----------------|
| Tech Project Manager | Scope, priorities, approvals, sprint demos, owner of `docs/` |
| Developers / AI agents | Build to the documented rules and acceptance criteria |
| Business stakeholder | Confirms business rules and signs off UAT |

## 7. Success Criteria for v1.0

- Every sprint ends with a working demo.
- All financial logic is tested before deployment.
- Business-unit isolation works in every module.
- Every important action is auditable.
- UAT is signed off by the business stakeholder.

## 8. Main Risks

| Risk | Control |
|------|---------|
| Scope creep | The out-of-scope list and the written approval rule |
| Wrong financial calculations | Mandatory tests and database transactions |
| Business rules unclear | Sprint 0 exit criteria: no development until rules are documented |

## 9. Sprint Overview

| Sprint | Duration | Focus |
|--------|----------|-------|
| 0 | 3 to 5 days | Discovery and system design |
| 1 | Week 1 | Project foundation (auth, users, RBAC, business units) |
| 2 | Week 2 | CRM module |
| 3 | Weeks 3 to 4 | Sales and quotation |
| 4 | Week 5 | Invoice and payment |
| 5 | Week 6 | Dashboard and reporting |
| 6 | Weeks 7 to 8 | Hardening and deployment |

## 10. Future Releases (Not Committed)

| Release | Content |
|---------|---------|
| 1.1 | HR, attendance, leave management, employee profiles |
| 1.2 | Asset management, inventory, vendor management |
| 1.3 | Projects, tasks, team management, performance tracking |
| 2.0 | Advanced analytics, notifications, AI sales insights, BI, marketplace integration |

SaaS conversion is a later goal and will be planned separately after v1.0.

---

## Approval

| Name | Role | Date | Signature |
|------|------|------|-----------|
| | Tech Project Manager | | |
| | Business Stakeholder | | |
# YBMS Folder Structure and Naming Rules

**Version:** 0.1 (Draft)
**Owner:** Subhadip
**Applies to:** every developer and every AI agent working on YBMS

Follow this structure exactly. Do not create new top-level folders or modules without Tech Project Manager approval.

---

## 1. Repository Structure

```
ybms/
├── README.md
├── docker-compose.yml
├── .gitignore
├── .env.example
├── .github/                      (added in Step 5: CI/CD)
│   └── workflows/
│
├── docs/
│   ├── PROJECT_CHARTER.md
│   ├── RULES.md
│   ├── FOLDER_STRUCTURE.md
│   ├── DEVELOPMENT_PROCESS.md    (Step 4)
│   ├── CI_CD.md                  (Step 5)
│   ├── TESTING_STANDARDS.md      (Step 6)
│   ├── BRD.md                    (Sprint 0)
│   ├── BUSINESS_WORKFLOWS.md     (Sprint 0)
│   ├── DATABASE_ERD.md           (Sprint 0)
│   └── API_DOCUMENTATION.md      (Sprint 0)
│
├── frontend/
│   └── src/
│       ├── app/
│       ├── components/
│       ├── modules/
│       │   ├── crm/
│       │   ├── sales/
│       │   ├── finance/
│       │   └── dashboard/
│       ├── hooks/
│       ├── lib/
│       └── types/
│
└── backend/
    ├── prisma/
    │   └── schema.prisma
    └── src/
        ├── app.ts
        ├── config/
        ├── middleware/
        ├── utils/
        └── modules/
            ├── auth/
            ├── users/
            ├── business-units/
            ├── customers/
            ├── leads/
            ├── quotations/
            ├── sales-orders/
            ├── invoices/
            ├── payments/
            └── expenses/
```

---

## 2. What Goes Where

### Root

| Item | Purpose |
|------|---------|
| `README.md` | Project name, document list, owner |
| `docker-compose.yml` | Local development setup (database and services) |
| `.env.example` | List of required environment variables with **fake** values |
| `.gitignore` | Files Git must ignore (`.env`, `node_modules`, build output) |

### Backend

| Folder | Purpose | Must not contain |
|--------|---------|------------------|
| `modules/` | One folder per business module | Code shared by all modules |
| `middleware/` | Authentication, permission check, error handler, request logging | Business logic |
| `config/` | Reading and checking environment settings | Secrets written in code |
| `utils/` | Small shared helpers (date, money, number formatting) | Business rules |
| `prisma/` | Database schema and migrations | Hand-edited migration files after merge |

### Frontend

| Folder | Purpose | Must not contain |
|--------|---------|------------------|
| `app/` | Pages and routing | Business logic |
| `components/` | Shared, reusable UI components | Module-specific screens |
| `modules/` | Screens, forms, and tables for each business area | Direct database access |
| `hooks/` | Shared React hooks | API secrets |
| `lib/` | API client, helpers, configuration | Business calculations |
| `types/` | Shared TypeScript types | Runtime code |

---

## 3. Backend Module Layout

Every backend module uses the same layout. Example for `quotations`:

```
modules/quotations/
├── quotations.routes.ts        URL routes only
├── quotations.controller.ts    Reads the request and sends the response
├── quotations.service.ts       ALL business logic lives here
├── quotations.schema.ts        Zod validation for inputs
├── quotations.types.ts         TypeScript types for this module
└── quotations.test.ts          Tests for this module
```

**Flow of a request:** routes, then validation (schema), then permission check, then controller, then service, then database.

**Rules**
- Business logic goes only in `*.service.ts`.
- Controllers stay thin. They do not calculate or decide business rules.
- A module never reads another module's tables directly. It calls the other module's service.
- If a module grows large, split inside its own folder (for example `quotations/pdf/`). Do not move its code into another module.

---

## 4. Frontend Module Layout

Each module under `frontend/src/modules/` uses this layout. Example for `sales`:

```
modules/sales/
├── components/     Screens, forms, tables for this module only
├── hooks/          Data hooks for this module
├── api.ts          Calls to the backend for this module
└── types.ts        Types for this module
```

---

## 5. Naming Rules

### Files and folders

| Item | Rule | Example |
|------|------|---------|
| Folders | lowercase, hyphens | `business-units`, `sales-orders` |
| Backend files | `module.layer.ts` | `invoices.service.ts` |
| React component files | PascalCase | `QuotationForm.tsx` |
| Other frontend files | lowercase, hyphens | `use-quotations.ts` |
| Test files | same name plus `.test.ts` | `invoices.service.test.ts` |
| Documents in `docs/` | UPPERCASE, underscores | `API_DOCUMENTATION.md` |

### Code

| Item | Rule | Example |
|------|------|---------|
| Variables and functions | camelCase | `calculateTotal` |
| Types, interfaces, classes, React components | PascalCase | `QuotationLine` |
| Constants | UPPER_SNAKE_CASE | `MAX_DISCOUNT_PERCENT` |
| Boolean names | start with `is`, `has`, `can` | `isApproved` |

### Database (Prisma)

| Item | Rule | Example |
|------|------|---------|
| Model names | PascalCase, singular | `Quotation`, `SalesOrder` |
| Table names | snake_case, plural (set with `@@map`) | `quotations`, `sales_orders` |
| Field names | camelCase in Prisma, snake_case in database | `createdAt` and `created_at` |
| Every business table | includes `businessUnitId`, `createdAt`, `updatedAt`, `createdBy` | |

### API

| Item | Rule | Example |
|------|------|---------|
| URL path | lowercase, hyphens, plural, versioned | `/api/v1/sales-orders` |
| Methods | `GET` read, `POST` create, `PUT`/`PATCH` update | |
| Actions | use a sub-path | `POST /api/v1/quotations/:id/approve` |

### Environment variables

UPPER_SNAKE_CASE, for example `DATABASE_URL`, `JWT_SECRET`. Every variable must also appear in `.env.example` with a fake value.

---

## 6. Must Do / Must Not Do (Structure)

**Must do**
- Put every new file in the folder that matches its purpose in section 2.
- Use the same module layout for every backend module.
- Add a new module only after the Tech Project Manager approves it.
- Update this document when the structure changes, through a Pull Request.

**Must not do**
- Do not create new top-level folders.
- Do not put business logic in `utils/`, `middleware/`, controllers, or the frontend.
- Do not duplicate code across modules. Move shared helpers to `utils/` (backend) or `lib/` (frontend).
- Do not commit `.env`, `node_modules`, build output, or generated files.
- Do not use different naming styles in the same project.

---

## 7. Planned Modules by Sprint

| Sprint | Backend modules created |
|--------|------------------------|
| 1 | `auth`, `users`, `business-units` |
| 2 | `customers`, `leads` |
| 3 | `quotations` (including catalog, tax, approval, versions) |
| 4 | `sales-orders`, `invoices`, `payments`, `expenses` |
| 5 | Reporting (dashboard module added in frontend; backend reporting location decided in Sprint 0) |

Do not create a module's folder before its sprint starts.
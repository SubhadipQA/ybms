# YBMS CI/CD Pipeline

**Version:** 0.1 (Draft)
**Owner:** Tech Project Manager
**Applies to:** every developer and every AI agent working on YBMS

CI (Continuous Integration) runs automatic checks on every change. CD (Continuous Delivery) moves checked code to the servers. The goal is that broken or untested code never reaches `main` or production.

**Tool:** GitHub Actions. Workflow files live in `.github/workflows/`.

---

## 1. Environments

| Environment | Purpose | Data | Who can deploy |
|-------------|---------|------|----------------|
| **Local** | Developer's own machine, started with `docker-compose.yml` | Fake test data | Each developer |
| **Staging** | Test copy of production, used for sprint demos and UAT | Fake or copied-and-masked data | Automatic after merge to `main` |
| **Production** | The real system used by the business | Real data | Manual, after Tech Project Manager approval |

**Rules**
- Never use real business data in Local or in tests.
- Staging must be as close to production as possible (same database type, same settings structure).
- Each environment has its own database and its own secrets.

---

## 2. Pipeline Overview

```
Developer opens Pull Request
        |
        v
  CI checks run automatically  --->  Any failure = cannot merge
        |
        v
  Review and approval
        |
        v
  Merge to main
        |
        v
  Auto-deploy to STAGING
        |
        v
  Demo / UAT check
        |
        v
  Tech Project Manager approves
        |
        v
  Manual deploy to PRODUCTION
```

---

## 3. CI: Checks on Every Pull Request

These run automatically when a Pull Request is opened or updated. **All must pass.**

| # | Check | Applies to | What it catches |
|---|-------|-----------|-----------------|
| 1 | Install dependencies (from lock file) | Frontend, backend | Broken or changed dependencies |
| 2 | Lint | Frontend, backend | Style and common code mistakes |
| 3 | Type check (TypeScript) | Frontend, backend | Type errors |
| 4 | Prisma schema validation | Backend | Invalid database schema |
| 5 | Unit and integration tests | Frontend, backend | Broken logic (runs against a temporary test PostgreSQL database) |
| 6 | Build | Frontend, backend | Code that cannot be built |
| 7 | Secret scan | Whole repo | Passwords, tokens, or keys committed by mistake |
| 8 | Dependency audit | Frontend, backend | Known security problems in libraries |

**Rules**
- The test database is created fresh for each run and thrown away after.
- Financial logic tests are a **required** check. A failure blocks the merge with no exception.
- Do not disable, skip, or weaken a check to make a Pull Request pass.
- Keep the whole CI run under about 10 minutes. If it gets slower, tell the Tech Project Manager.

---

## 4. Branch Protection (Required Settings)

Set these on `main` in GitHub (Settings, then Branches):

- Require a Pull Request before merging
- Require at least 1 approval
- Require all CI checks to pass before merging
- Require the branch to be up to date with `main`
- Block direct pushes and force pushes
- Require review from the code owner for `docs/` (see `CODEOWNERS` below)

**Note:** on a free personal private repository, GitHub may not offer all of these. If an option is unavailable, the team follows it by agreement until the repo moves to a GitHub Organization.

**CODEOWNERS file** (`.github/CODEOWNERS`), so important areas always need the Tech Project Manager's review:

```
/docs/                       @SubhadipQA
/backend/prisma/             @SubhadipQA
/.github/                    @SubhadipQA
```

Financial and permission code paths are added to this file once those modules exist.

---

## 5. CD: Deployment

### 5.1 Staging (automatic)

1. A Pull Request is merged to `main`.
2. The pipeline builds the application.
3. Database migrations are applied to the staging database (`prisma migrate deploy`).
4. The new version is deployed to staging.
5. A basic health check confirms the app is running.

### 5.2 Production (manual, with approval)

1. The sprint is demonstrated on staging and passes UAT checks.
2. The Tech Project Manager approves the release.
3. A **database backup** is taken and its success is confirmed.
4. The pipeline applies migrations and deploys the same build that was tested on staging.
5. A health check and a short smoke test run (login, open a quotation, open an invoice).
6. The release is tagged in Git (example: `v1.0.0`).

**Production rules**
- Deploy only from `main`, only a build that passed all CI checks and was tested on staging.
- **Never deploy untested financial logic.**
- Never deploy on a Friday or outside agreed hours unless it is a critical fix approved by the Tech Project Manager.
- Never run database changes by hand on production. Migrations run only through the pipeline.

---

## 6. Database Migration Rules in the Pipeline

- Migrations are created with Prisma and committed to Git.
- A merged migration is never edited. Fix mistakes with a new migration.
- Migrations that delete or rename columns or tables need Tech Project Manager approval first.
- Every production migration is preceded by a backup.

---

## 7. Secrets and Configuration

- All secrets (database URL, JWT secret, API keys) are stored in **GitHub Secrets** or the hosting platform's secret store. Never in the code or in Git.
- `.env.example` lists every required variable with fake values.
- Staging and production use different secrets.
- If a secret is exposed, treat it as compromised: replace it immediately and tell the Tech Project Manager.

---

## 8. Rollback

If a production release causes a problem:

1. The Tech Project Manager decides to roll back.
2. Redeploy the previous tagged version.
3. If a migration was applied, use the pre-release backup or a prepared reverse migration. Decide this **before** every release that changes the database.
4. Write a short incident note: what happened, the cause, and the fix.

---

## 9. Monitoring and Backups (Sprint 6)

| Item | Requirement |
|------|-------------|
| Error monitoring | Application errors are captured and visible to the team |
| Logs | Application and audit logs are kept and searchable |
| Database backup | Automatic daily backup, with a **tested restore** |
| Health check | A simple endpoint that confirms the app and database are running |

A backup that has never been restored is not counted as a working backup.

---

## 10. Open Decisions (Needed Before Sprint 1 Ends)

These are not decided yet. Do not guess.

| Decision | Options to choose from |
|----------|------------------------|
| Where staging and production run | Company server, cloud VM, or managed platform |
| Where the production database runs | Same server, or a managed PostgreSQL service |
| Where backups are stored | A separate location from the database server |
| Error monitoring tool | To be chosen in Sprint 6 |

---

## 11. Must Do / Must Not Do (CI/CD)

**Must do**
- Let every change pass all CI checks before review.
- Deploy to staging first, then production.
- Take a backup before every production release.
- Tag every production release.

**Must not do**
- Do not bypass or disable CI checks.
- Do not deploy directly to production from a local machine.
- Do not commit secrets or `.env` files.
- Do not change a production database by hand.
- Do not deploy financial logic that has no passing tests.
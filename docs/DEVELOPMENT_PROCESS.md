# YBMS Development Process

**Version:** 0.1 (Draft)
**Owner:** Subhadip
**Applies to:** every developer and every AI agent working on YBMS

This document defines how work moves from an idea to a merged, working feature. Follow it for every task.

---

## 1. Sprint Flow

Sprints are **1 week**. Every sprint follows the same rhythm.

| Day | Activity | Output |
|-----|----------|--------|
| Start of week | Sprint planning | Task list with acceptance criteria |
| During week | Build, test, review | Merged Pull Requests |
| Mid-week | Short progress check | Blockers found early |
| End of week | Sprint demo | Working demonstration to the Tech Project Manager |
| End of week | Sprint review and retrospective | Accepted or rejected sprint, list of improvements |

**Sprint 0** is design only. No application code is written until its exit criteria are met: all critical business rules are documented.

Sprints 3 (Sales and Quotation) and 6 (Hardening) last two weeks. Each week of those still ends with a demo.

---

## 2. Task Lifecycle

Every task moves through these states in order.

| State | Meaning | Who moves it |
|-------|---------|--------------|
| **Backlog** | Idea or requirement, not yet planned | Tech Project Manager |
| **Ready** | Meets the Definition of Ready (section 3) | Tech Project Manager |
| **In Progress** | Someone is working on it | Developer / agent |
| **In Review** | Pull Request is open | Developer / agent |
| **Testing** | Review passed, being verified | Developer / reviewer |
| **Done** | Meets the Definition of Done (section 4) and is merged | Tech Project Manager |
| **Blocked** | Cannot continue, reason written on the task | Anyone |

**Rules**
- One person or agent owns one task at a time.
- A task never skips a state.
- A blocked task must say what it is waiting for and who can unblock it.

---

## 3. Definition of Ready

A task can start only when it has:

- A clear title and description
- **Acceptance criteria** written as testable statements
- The module and sprint it belongs to
- Any needed business rules documented
- Confirmation it is in scope (see `PROJECT_CHARTER.md`)

If any item is missing, the task stays in Backlog.

**Acceptance criteria example**

> Given a quotation in "Pending Approval" status, when a user without approval permission tries to approve it, then the system rejects the action and records the attempt in the audit log.

---

## 4. Definition of Done

A task is Done only when **all** of these are true:

- [ ] Every acceptance criterion is met
- [ ] Input is validated (Zod) and permissions are checked
- [ ] Business logic is in the service layer
- [ ] Business-unit isolation is respected
- [ ] Important actions are written to the audit log
- [ ] Tests are written and passing
- [ ] For financial logic: transactions are used and calculations are tested
- [ ] No lint or type errors
- [ ] The API is documented in `docs/API_DOCUMENTATION.md`
- [ ] The Pull Request is reviewed, approved, and merged
- [ ] The feature can be shown working in the sprint demo

A task that fails any item goes back to In Progress.

---

## 5. Branching

YBMS uses a simple branch model.

| Branch | Purpose | Rules |
|--------|---------|-------|
| `main` | Always stable and ready to deploy | No direct pushes. Merge only by Pull Request. |
| `feature/<short-name>` | New feature work | Created from `main` |
| `fix/<short-name>` | Bug fixes | Created from `main` |
| `docs/<short-name>` | Documentation changes | Created from `main` |
| `hotfix/<short-name>` | Urgent production fix | Created from `main`, needs Tech Project Manager approval |

**Branch naming:** lowercase with hyphens, and include the task number if you have one.
Examples: `feature/quotation-versioning`, `fix/invoice-rounding`, `docs/update-rules`.

**Rules**
- One branch per task.
- Keep branches short-lived. Merge within a few days.
- Delete the branch after merging.
- Update your branch from `main` before opening a Pull Request.

---

## 6. Commit Messages

Format: `type: short description`

| Type | Use for |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `test` | Adding or changing tests |
| `refactor` | Code change with no behavior change |
| `chore` | Setup, tooling, dependencies |

Examples:
- `feat: add quotation version history`
- `fix: correct tax rounding on invoice total`

**Rules**
- Keep commits small and focused on one thing.
- Never commit secrets, `.env` files, or unrelated changes.

---

## 7. Pull Requests

Every change reaches `main` only through a Pull Request.

**A Pull Request must include**
1. What changed and why
2. The task or sprint it belongs to
3. How to test it
4. Any assumptions made (required for AI agents)
5. Screenshots for visible UI changes
6. The Definition of Done checklist, completed

**Rules**
- One Pull Request per task. Keep it small enough to review in one sitting.
- Automated checks (Step 5) must pass before review starts.
- A Pull Request with failing tests is not reviewed.
- Merging needs at least **1 approval**. Changes to financial logic, permissions, or `docs/` need approval from the **Tech Project Manager**.
- The author does not approve their own Pull Request.

---

## 8. Code Review

**The reviewer checks**
- Does it meet the acceptance criteria?
- Does it follow `RULES.md` and `FOLDER_STRUCTURE.md`?
- Is business logic in the service layer only?
- Is input validated and are permissions checked?
- Are financial operations inside transactions?
- Are tests meaningful, including failure cases?
- Is anything added that was not requested?

**Rules**
- Review within 1 working day.
- Comments must be specific and actionable.
- The reviewer marks the Pull Request as Approved or Changes Requested. No silent merges.

---

## 9. Handling Changes and New Requests

When someone asks for something new during a sprint:

1. Write it as a request. Do not start work.
2. The Tech Project Manager checks it against `PROJECT_CHARTER.md`.
3. If it is out of scope, it goes to the backlog for a future release, or the Charter is updated in writing.
4. If it is in scope, it is planned into the next sprint, not the current one.
5. If it is urgent and replaces other work, the Tech Project Manager decides what moves out.

**Scope rule:** nothing outside the Charter is built until approved in writing.

---

## 10. Bug Handling

| Severity | Meaning | Response |
|----------|---------|----------|
| **Critical** | Wrong financial data, security hole, system down | Stop other work, fix immediately with `hotfix/` branch |
| **High** | A main workflow is broken | Fix in the current sprint |
| **Medium** | Feature works but with a problem | Plan into the next sprint |
| **Low** | Cosmetic or minor | Backlog |

Every bug report includes: what happened, what was expected, steps to repeat, and the environment.

---

## 11. Sprint Demo and Acceptance

- Every sprint ends with a **working demonstration**, not slides.
- The demo runs on the real application, using real flows.
- The Tech Project Manager marks the sprint **Accepted** or **Not Accepted** against the sprint deliverable in the plan.
- A sprint with untested financial logic is **Not Accepted**.
- Unfinished work returns to the backlog and is replanned. It is not silently carried over.

---

## 12. Roles in the Process

| Role | Responsibility |
|------|----------------|
| Tech Project Manager | Prioritizes, approves scope, approves critical Pull Requests, accepts sprints |
| Developer / AI agent | Builds tasks, writes tests, opens Pull Requests, states assumptions |
| Reviewer | Checks Pull Requests against the rules and acceptance criteria |
| Business stakeholder | Confirms business rules, joins demos, signs off UAT |

---

## 13. Must Do / Must Not Do (Process)

**Must do**
- Work only on tasks in Ready state.
- Write acceptance criteria before building.
- Open a Pull Request for every change.
- Show a working demo at the end of every sprint.

**Must not do**
- Do not push directly to `main`.
- Do not start work on a task without acceptance criteria.
- Do not merge your own Pull Request.
- Do not add unrequested features to a Pull Request.
- Do not mark a task Done when tests are missing or failing.
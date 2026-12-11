# Architecture of a multi-branch retail ERP

This is a description of a system I designed and built as the only developer, for a retailer with several branches. The source code is private. This page explains how it is put together and which rules it is built on.

Two small public repositories come out of the same project:

- **inventory-ledger**: the stock-receipt and adjustment logic, reduced to a standalone service with tests.
- **agent-workflow-template**: the plan, implement and audit workflow the system was built with.

## What it covers

Point of sale, orders and alterations, inventory across several warehouses, stock transfers and counts, purchasing from request to supplier payment, general ledger and treasury, HR, attendance and payroll, sales commissions, customer management and loyalty, pricing and discount approvals, and analytics. The interface is available in English and Arabic, including right-to-left layout.

## Size

Counted from the repository:

| | |
|---|---|
| Backend domains (one router module each) | 47 |
| REST endpoints | 526 |
| Database tables | 160 |
| Alembic migrations | 67 |
| Backend test functions | about 940, in 99 files |
| Frontend pages | 181 |
| Backend application code | about 68,000 lines of Python |
| Frontend code | about 37,000 lines of TypeScript |

## Stack

FastAPI on Python 3.12, async SQLAlchemy 2 with asyncpg, Alembic, PostgreSQL 16. Next.js 14 (App Router), TypeScript in strict mode, Tailwind. Docker Compose with Nginx in front. pytest with httpx, Ruff, strict Mypy, ESLint.

## Layers

```mermaid
flowchart LR
    UI["Next.js pages"] --> LIB["typed API client"]
    LIB --> ROUTER["FastAPI routers, one per domain"]
    ROUTER --> PERM["permission and branch-scope checks"]
    PERM --> SVC["domain services"]
    SVC --> DB[("PostgreSQL")]
    MIG["Alembic migrations"] --> DB
```

- **Routers** declare the endpoint, its permission and its schemas. They contain no business rules.
- **Services** hold the rules, queries and mutations for one domain.
- **Models and migrations** define the schema. Migrations are explicit and never import application models.

## Rules the system is built on

These are enforced in code review and, where possible, in the database.

1. **Authorisation on every endpoint.** Each endpoint declares a permission. Data that belongs to a branch is additionally filtered by the branches the user may access.
2. **Money is never a float.** `NUMERIC(14,2)` columns, `Decimal` in Python, strings in JSON.
3. **Stock changes only through the inventory service.** Every change writes a movement row with the balance after it. Available stock is on hand minus reserved and is never stored. Received stock is costed at a moving weighted average.
4. **Row locks around read-modify-write.** Stock positions, receipts and purchase orders are locked before they are changed, in a stable order to avoid deadlocks.
5. **Confirmed documents are immutable.** Corrections are new documents: returns, reversals and deltas. Payment and evidence tables are append-only.
6. **Operations that post money or stock are safe to retry.** They use an idempotency key or a state check.
7. **Tests never touch real data.** The test suite refuses to run against a database whose name does not end in `_test`.

## Deployment

- Docker Compose: PostgreSQL, the API, two background workers, the frontend and Nginx.
- Secrets are Docker secrets, mounted as files. They are not environment variables and not in the image.
- Two database roles. Migrations run as the owner role in a one-shot container. The running application connects as a runtime role that cannot change the schema.
- Database backups, with a script that restores a backup into a scratch database to prove it is usable.
- Release images are transferred as OCI archives whose contents are checked against their SHA-256 digests before use.

## How it was built

I worked with coding agents in three separate roles: a planner, an implementer and an independent auditor, each starting from a fresh context and handing over a small structured file. A change was accepted only when the lint, type and test gate passed and the audit returned a verdict. A code map generated from the source kept the agents' context small. The details are in the workflow template repository.

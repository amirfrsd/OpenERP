# Implementation Plan: OpenERP Distributor MVP

## Overview

Build a self-hostable Rust modular monolith for a small distributor, delivering the order-to-delivery and basic invoicing workflow. The full behavior and acceptance criteria are in `docs/specification.md`.

## Architecture decisions

- Rust stable with Axum, PostgreSQL, SQLx, and a single deployable application.
- Start with one company and one warehouse per installation; include company scoping in data and authorization.
- Use append-only inventory movements, transactional stock reservation/dispatch, and immutable order/invoice line snapshots.
- Keep core product features free; choose an OSI-approved license before first public release.
- Decide the UI approach and country-specific invoice requirements before implementing those surfaces.

## Task list

### Phase 0: Resolve product decisions
- [ ] Task 1: Confirm pilot country/currency and invoice requirements.
- [ ] Task 2: Confirm license, UI approach, and account onboarding model.

### Phase 1: Foundation
- [ ] Task 3: Create Rust workspace, local development setup, configuration, and health endpoint.
- [ ] Task 4: Add PostgreSQL schema migrations, company model, and safe database access layer.
- [ ] Task 5: Implement sign-in, sessions, users, roles, and company-scoped authorization.

### Checkpoint: Foundation
- [ ] Application starts from documented local setup.
- [ ] Authentication and company isolation are verified.

### Phase 2: Catalog and stock
- [ ] Task 6: Implement customer and product management.
- [ ] Task 7: Implement inventory movements, opening stock, and adjustment flow.
- [ ] Task 8: Add core navigation and list/detail/create/edit UI for setup records.

### Checkpoint: Setup
- [ ] Admin can configure a company, user, customer, product, and opening stock.
- [ ] Stock totals derive from recorded movements and are auditable.

### Phase 3: Sales vertical slice
- [ ] Task 9: Implement draft order creation and immutable line snapshots.
- [ ] Task 10: Implement submit, return, approval, and atomic reservations.
- [ ] Task 11: Implement partial dispatch, completion, cancellation, and stock movement linkage.
- [ ] Task 12: Add order queues and workflow screens for sales, manager, and warehouse roles.

### Checkpoint: Order to delivery
- [ ] Draft-to-delivered flow works end to end.
- [ ] Insufficient and competing stock requests cannot oversell.

### Phase 4: Invoicing and operational readiness
- [ ] Task 13: Implement invoice issue, manual payments, balance calculation, and void history.
- [ ] Task 14: Add audit history, dashboard queues, and search/filter behavior.
- [ ] Task 15: Add deployment, backup/restore, and operator documentation.

### Checkpoint: Pilot ready
- [ ] Acceptance criteria in `docs/specification.md` are met.
- [ ] Automated tests and manual smoke checks cover the primary workflows.
- [ ] Country-specific invoice limitations are clearly documented.

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Country-specific invoice requirements are unknown | Invoice output may not be legally suitable | Confirm country before invoice implementation; label MVP records as operational until validated. |
| Concurrent stock actions cause overselling | Inventory becomes untrustworthy | Use database transactions and row-level locking or equivalent atomic conditional updates; test contention. |
| UI choice is delayed | API/domain work may need adjustment | Keep domain services independent and settle UI approach in Phase 0. |
| Rust ERP ecosystem has fewer ready-made business components | More implementation work | Keep scope narrow and use conventional PostgreSQL-backed workflows. |
| Open-source license does not match intended reuse | Community adoption or contributions may be affected | Decide before public release; document license and third-party notices. |

## Open questions

See `docs/specification.md`, section 11. No implementation should begin until country/currency and UI approach are settled; licensing must be settled before publishing source.

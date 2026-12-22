# OpenERP

A planned, self-hostable, open-source ERP for small distributors. The MVP follows one business workflow end to end: **customer order → approval → stock reservation → dispatch → invoice → payment record**.

The product is intended to be free to use, with no paid feature tiers. Self-hosting the software is free; users may still have costs for hosting, a domain, backups, or optional support.

> **Project status:** Specification and MVP planning. The application has not been implemented yet.

## Project goals

- Help a small distributor maintain customers, products, prices, and stock.
- Make sales order approval and fulfillment traceable.
- Prevent overselling, including when orders compete for stock at the same time.
- Provide basic invoice and manually recorded payment status.
- Keep business data isolated by company and protect actions by user role.
- Make the complete core product available without subscriptions or paid feature gates.
- Support local development and self-hosted deployment without a required paid service.

## MVP users

| Role | Main responsibilities |
| --- | --- |
| Administrator | Company settings, users and roles, customers, products, opening stock, and stock adjustments. |
| Salesperson | Create and edit own draft orders, submit orders, and follow order/invoice status. |
| Manager | Review orders, approve or return them with a reason, handle stock exceptions, and see work queues. |
| Warehouse user | View approved orders and record partial or complete dispatches. |
| Finance user | Issue invoices from approved orders and record manual payments. |

A user can hold more than one role. MVP permissions are company-wide; salesperson ownership restrictions apply to draft order editing.

## MVP workflows

### Initial setup

1. An administrator creates the company and first administrator account.
2. The administrator sets company details, currency, and timezone.
3. The administrator creates users, customers, and products.
4. Opening quantities are entered as inventory movements so the stock history remains traceable.

### Order to delivery

1. A salesperson creates a draft order for an active customer and adds active products with positive quantities.
2. Each order line snapshots the product SKU, name, unit, and unit price. Later catalog edits do not rewrite order history.
3. The system calculates line and order totals using fixed-precision decimal arithmetic.
4. The salesperson submits the order. The order is locked for editing while awaiting a manager decision.
5. A manager approves only if all lines can be reserved. Reservation is atomic: if any line is short, the approval fails without partially reserving stock and shows the shortfall.
6. A manager may return an order with a reason. The salesperson edits and resubmits it.
7. A warehouse user records one or more dispatches, up to each approved line's remaining quantity. Each dispatch updates stock and creates movement history in one transaction.
8. The order becomes delivered when all approved quantities are dispatched.
9. An order may be cancelled before dispatch. Cancellation releases its reservations exactly once and is audited. Cancellation after dispatch is rejected.

### Invoice and payment

1. Finance issues one invoice per approved order; partial invoicing is out of MVP scope.
2. Invoice lines and totals snapshot the order at issue time.
3. Finance records manual payments with date, amount, and optional reference.
4. Invoice payment status is derived as unpaid, partially paid, or paid. Overpayment is rejected.
5. Invoices are not deleted. An authorized user can void an invoice with a reason and audit record.

## Functional scope

### Identity and company

- Secure sign-in and sign-out, user management, roles, and company membership.
- Every business record is associated with a company. Every protected read and write checks authentication, company scope, and permission on the server.
- MVP deployment is for one company per installation. The schema includes company scope; company switching is not part of MVP.
- Administrator-created accounts are the recommended pilot model; public registration is excluded unless later required.

### Customers

- Create, view, edit, activate, and deactivate customers.
- Fields: name, contact person, email, phone, billing address, optional tax identifier, and notes.
- Customers referenced by orders cannot be deleted; they can be deactivated.

### Products and inventory

- Create, view, edit, activate, and deactivate products.
- Fields: SKU (unique within company), name, description, unit label, and default sale price. Currency is inherited from the company.
- Show on-hand, reserved, and available stock; available stock is on-hand minus reserved.
- Record opening balance, reservation, dispatch, cancellation release, and adjustment as dated movements with actor and reason/reference.
- Stock adjustments require administrator permission and a reason.
- Negative on-hand and reserved quantities are not allowed.

### Sales orders

- Create and edit drafts, submit, approve, return for changes, cancel when eligible, dispatch, and inspect history.
- List and filter by status, customer, date range, and order number.
- Assign sequential human-readable order numbers per company; use opaque database identifiers internally.
- Require positive quantities and non-negative prices/totals.
- Detect conflicting concurrent edits rather than silently overwriting newer changes.

### Invoices

- Issue from an approved order, assign sequential invoice numbers per company, store issue/due dates, and show balances.
- Record manual payments with date and optional reference.
- Allow audited voiding with a reason; credit notes are excluded.
- Invoice numbering and required fields must be reviewed against the pilot country's rules. MVP does not claim tax or statutory invoice compliance.

### Audit and work queues

- Record role changes, customer/product changes, order state transitions, stock movements, invoice issue/void, and payments.
- Store actor, company, entity, action, timestamp, and useful before/after details. Never put passwords, tokens, or secrets in audit records.
- Show queues/counts for orders waiting for approval, orders waiting for dispatch, and unpaid or partially paid invoices.

## Domain rules

### Order states

`draft → submitted → approved → partially_dispatched → delivered`

A submitted order can be returned with a reason and then edited/resubmitted. Draft, submitted, or approved orders can be cancelled, but an approved order can only be cancelled before any dispatch. Delivered and cancelled are terminal states for MVP.

### Invoice states

`unissued → unpaid → partially_paid → paid`

An unpaid or partially paid invoice can transition to `void` through an authorized, audited action. Payment status is derived from invoice amount and recorded payments, not manually selected.

### Stock invariants

- `available = on_hand - reserved` and available must never be negative.
- Approval reserves every order line atomically; concurrent approvals cannot reserve the same stock twice.
- Dispatch quantity is positive and cannot exceed the approved undispatched quantity.
- Dispatch updates on-hand and reserved amounts and writes movement history atomically.
- Cancellation releases reservations atomically and only once.

### Money, quantity, and time

- Use PostgreSQL `NUMERIC` and explicit Rust decimal types. Never use binary floating point for money, prices, quantities, or tax values.
- Each company has one configured ISO currency code. Currency conversion is not in MVP.
- Define quantity/price scales and rounding rules before implementation; display and calculation behavior must agree.
- Store timestamps in UTC and display in the user's timezone, defaulting to company timezone.

## Recommended technical design

- **Application shape:** one deployable modular monolith, not a set of microservices.
- **Language/runtime:** Rust stable and Tokio.
- **HTTP layer:** Axum, JSON API under `/api/v1` with stable error codes and boundary validation.
- **Database:** PostgreSQL, accessed through SQLx; commit schema migrations with the source.
- **UI:** responsive browser application. Choose server-rendered Rust pages or a separate TypeScript frontend before implementation. Keep domain rules independent of the UI choice.
- **Modules:** identity/company, customers, catalog/inventory, sales, invoicing, and audit. Modules own their rules; cross-module writes use application services and database transactions where needed.
- **Deployment:** documented local development and self-hosted container deployment. Do not require paid managed services.
- **Repository structure:** start as a small Rust workspace or crate with clear module folders. Split into crates only when that makes boundaries easier to maintain.

## Security, privacy, and operations

- Store passwords as salted, slow password hashes; never as plaintext.
- Use secure, HttpOnly, SameSite session cookies and CSRF protection.
- Check authentication, company scope, and role permissions on every protected server operation.
- Use parameterized database queries, request size limits, secure headers, and rate limits on authentication endpoints.
- Load secrets from environment or deployment secret files; never commit them.
- Provide health/readiness endpoints and database backup/restore instructions.
- Collect only data needed by the workflow, document retention/deletion behavior, and avoid logging credentials or unnecessary personal data.

## Out of scope for MVP

Purchasing, suppliers, general ledger/accounting, tax calculations or filing, multiple warehouses, manufacturing, payroll, customer portal, payment gateway, multi-currency, mobile apps, custom fields, plugin marketplace, workflow builder, and broad BI/reporting.

## MVP acceptance criteria

1. An administrator can configure a company and create users, customers, products, and opening stock.
2. A salesperson can draft and submit an order; a manager can return it with a reason or approve it.
3. Approval reserves all requested quantities atomically and identifies any shortage without changing stock on failure.
4. Concurrent orders cannot reserve more stock than is available.
5. A warehouse user can dispatch an order in multiple deliveries and stock stays correct.
6. Cancellation before dispatch releases reservations exactly once; cancellation after dispatch is rejected.
7. Finance can issue an invoice from an approved order and record payments; totals and balances are correct and traceable.
8. Later customer/product edits do not alter historical order or invoice snapshots.
9. Unauthorized and cross-company requests are rejected on the server.
10. Important mutations create audit entries; records that matter to history cannot be silently deleted.
11. A new operator can run locally and self-host using the documentation without a required paid dependency.
12. Core flows have automated unit/integration coverage and a documented manual smoke-check path.

## MVP implementation plan

### Phase 0 — Resolve decisions

- Confirm pilot country/currency and invoice requirements.
- Confirm one warehouse for MVP (recommended).
- Choose license: MIT for broad permissive reuse, Apache-2.0 for permissive reuse with explicit patent grant, or AGPL-3.0-or-later if hosted modifications should remain shareable.
- Choose server-rendered Rust UI or a separate TypeScript frontend.
- Confirm administrator-created accounts for pilot.

**Checkpoint:** Record decisions before building affected product surfaces. Licensing must be settled before publishing source; country requirements before invoice implementation.

### Phase 1 — Foundation

1. Create Rust app/workspace, configuration loading, structured logging, local development setup, and health/readiness endpoint.
2. Add PostgreSQL connection, schema migrations, company-scoped data model, and transaction helpers.
3. Implement password hashing, secure sessions, users, roles, and company-scoped authorization.

**Checkpoint:** App starts from documented setup; authentication and company isolation are verified.

### Phase 2 — Catalog and stock

4. Implement customer and product create/list/view/edit/deactivate workflows.
5. Implement opening stock, inventory movements, stock adjustments with reasons, and derived stock balances.
6. Build setup screens so administrators can configure records without direct database access.

**Checkpoint:** Admin can set up company records and stock; every quantity change has a traceable movement.

### Phase 3 — Sales and fulfillment

7. Implement draft orders, line validation, numbering, decimal totals, and immutable snapshots.
8. Implement submit, return, approval, and atomic reservations.
9. Implement partial dispatch, completion, cancellation, and stock movement linkage.
10. Build salesperson, manager, and warehouse workflow screens and queues.

**Checkpoint:** Draft-to-delivered flow works end to end; insufficient and competing requests cannot oversell.

### Phase 4 — Invoicing and pilot readiness

11. Implement invoice issue, manual payments, balance calculation, and audited void history.
12. Add audit history, approval/dispatch/payment queues, and search/filter behavior.
13. Document deployment, backup/restore, upgrades, security configuration, and known country-specific invoice limitations.

**Checkpoint:** Specification acceptance criteria are met; automated tests, manual smoke checks, and operational instructions cover the core workflow.

Detailed acceptance checks and task checklist: [`docs/specification.md`](docs/specification.md), [`tasks/plan.md`](tasks/plan.md), [`tasks/todo.md`](tasks/todo.md).

## Open decisions

- Pilot country and currency; required local invoice fields, tax behavior, and numbering.
- UI approach: server-rendered Rust or separate TypeScript frontend.
- License choice.
- Final quantity/price precision and rounding policy.
- Confirm one warehouse per installation for the MVP.

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Unknown country invoice rules | Confirm pilot country before invoice work; make no compliance claim before review. |
| Concurrent stock actions | Use database transactions and row-level locking or equivalent conditional updates; verify under contention. |
| UI choice changes | Keep domain services independent and settle the UI choice during Phase 0. |
| Fewer ready-made ERP components in Rust | Keep MVP narrow and use conventional PostgreSQL workflows. |
| License does not match intended reuse | Decide before the first public source release and include third-party notices. |

## License

No project license has been selected yet. Until a license file is added, do not assume the project is licensed for reuse or redistribution. The intended product goal is open-source and free to use; choose and add an OSI-approved license before the first public implementation release.

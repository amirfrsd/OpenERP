# OpenERP MVP Specification

## 1. Product summary

Build a self-hostable, open-source ERP for small distributors. The MVP supports one complete business path: a customer order is drafted, approved, reserved against stock, dispatched, and recorded as an invoice.

The application has no paid feature tiers. Users can run the software themselves; infrastructure, domain, backups, and optional support may have costs. The project license remains undecided. MIT and Apache-2.0 maximize permissive reuse; AGPL-3.0-or-later adds source-sharing obligations for modified network services.

## 2. MVP outcomes

A pilot business can:

- Maintain customers, products, prices, and opening stock.
- Create and approve sales orders with clear stock availability.
- Record partial and complete dispatches without overselling stock.
- Create an invoice record from an approved order and record manual payments.
- Restrict actions by role and keep a trace of important changes.

Success means a real order can be followed from draft to paid, with correct stock and a traceable history, by the intended business users.

## 3. Users and permissions

| Role | Allowed actions |
|---|---|
| Administrator | Manage company settings, users/roles, customers, products, and opening stock; view all records. |
| Salesperson | View customers/products; create and edit own draft orders; submit orders; view order and invoice status. |
| Manager | View all orders; approve or return submitted orders; handle stock exceptions; view reports/lists. |
| Warehouse user | View approved orders; record dispatch quantities; view stock and movement history. |
| Finance user | View approved orders and invoices; issue invoices; record manual payments. |

A user may have multiple roles. MVP permissions are company-wide; per-record ownership rules beyond salesperson draft editing are out of scope.

## 4. Core workflows

### 4.1 Setup

1. Administrator creates a company and its first admin user.
2. Administrator sets the company currency and basic details.
3. Administrator adds users, customers, products, and opening stock.
4. The system records opening stock as an inventory movement, never as an untraceable quantity edit.

### 4.2 Order and fulfillment

1. Salesperson creates a draft order for an active customer and adds one or more active products with positive quantities.
2. Product descriptions, SKU, unit, and unit price are copied onto order lines so later catalog changes do not rewrite history.
3. The application calculates line totals and order total using fixed-precision decimal arithmetic and the company currency.
4. Salesperson submits the order. The order becomes read-only except for manager return/approval actions.
5. Manager approves only if each line can be reserved. Approval and reservation happen atomically. If stock is insufficient, approval fails with a clear per-product shortfall and no partial reservation.
6. Manager can return an order to the salesperson with a reason; the salesperson edits and resubmits it.
7. Warehouse records one or more dispatches up to the remaining approved quantities. Each dispatch reduces on-hand and reserved stock in one transaction and creates inventory movement records.
8. The order becomes delivered when all approved quantities have been dispatched. An approved order can be cancelled only before any dispatch; cancellation releases reservations and is audited.

### 4.3 Invoicing and payment

1. Finance user creates one invoice from an approved order. MVP supports one invoice per order; partial invoicing is excluded.
2. Invoice line details and totals are snapshots of the order at issue time.
3. Finance user records zero or more manual payments with date, amount, and optional reference.
4. Invoice status is derived as unpaid, partially paid, or paid from issued amount and recorded payments. Payments cannot exceed the remaining balance.
5. Invoice records are not deleted. Corrections are made by an audited void action; credit notes are out of scope.

## 5. Functional requirements

### Identity and company

- Sign in and sign out securely.
- Create and manage users and role assignments within one company.
- Every business record is associated with a company. Every server-side read/write checks company membership and permission.
- MVP deployment supports one company per installation. Schema and authorization include `company_id` to support future multiple companies safely, but cross-company switching is out of scope.

### Customers

- Create, view, edit, activate/deactivate customers.
- Store name, contact person, email, phone, billing address, optional tax identifier, and notes.
- Do not delete customers referenced by orders; allow deactivation.

### Products and inventory

- Create, view, edit, activate/deactivate products.
- Store SKU (unique within company), name, description, unit label, default sale price, and currency inherited from company.
- Show on-hand, reserved, and available stock. Available = on-hand minus reserved.
- Record opening balance, reservation, dispatch, cancellation release, and adjustment as append-only movements with actor, timestamp, quantity, and reason/reference.
- Stock adjustments require administrator permission and a reason.
- No negative on-hand or reserved quantities.

### Sales orders

- List/filter by status, customer, date range, and order number.
- Create/edit draft, submit, approve, return for changes, cancel (when eligible), dispatch, and inspect history.
- Assign sequential human-readable order numbers per company. Database IDs remain opaque identifiers.
- Quantities must be positive and within supported decimal precision; prices and totals cannot be negative.
- Use optimistic version checking or equivalent conflict handling for edits; return a conflict rather than silently overwrite concurrent changes.

### Invoices

- Issue from an approved order, assign sequential invoice number per company, record issue and due dates, and show balances.
- Record manual payments with amount, payment date, and optional reference.
- Void with reason and permission; preserve history.
- Invoice numbering and required fields must be reviewed against the pilot country before production use. MVP does not claim tax or statutory invoice compliance.

### Audit and lists

- Audit sign-in-relevant administrative events, role changes, customer/product changes, order transitions, stock movements, invoice issue/void, and payments.
- Store actor, company, entity, action, timestamp, and concise before/after details where useful. Never store passwords, tokens, or secrets in the audit log.
- Provide dashboard counts/queues for orders awaiting approval, orders awaiting dispatch, and unpaid/partially paid invoices.

## 6. Domain states and invariants

### Order states

`draft -> submitted -> approved -> partially_dispatched -> delivered`

Other transitions: `submitted -> returned -> submitted`; `draft|submitted|approved -> cancelled` with approval cancellation permitted only before any dispatch. Returned orders can be edited and resubmitted. Delivered and cancelled orders are terminal in MVP.

### Invoice states

`unissued -> unpaid -> partially_paid -> paid`, with `unpaid|partially_paid -> void` through an audited action. Payment status is derived, not manually selected.

### Stock invariants

- `available = on_hand - reserved` and must be non-negative.
- Approval reserves all lines atomically; concurrent approvals cannot reserve the same units twice.
- Dispatch quantity is positive and cannot exceed the line's undispatched quantity.
- Dispatch updates on-hand and reserved quantities atomically and writes movements in the same database transaction.
- Reservation release on cancellation is atomic and only happens once.

### Money and quantities

- Use PostgreSQL `NUMERIC` and explicit Rust decimal types; never binary floating point for quantities, prices, taxes, or money.
- Store one configured ISO currency code per company. No currency conversion in MVP.
- Define quantity and price scale/rounding policy before implementation; display and calculation behavior must be consistent and tested.
- Store timestamps in UTC and display in the user's configured timezone (default company timezone).

## 7. Recommended architecture

- **Shape:** single deployable modular monolith, with clear domain modules and shared database.
- **Backend:** Rust stable, Axum HTTP layer, SQLx for PostgreSQL, Tokio runtime.
- **Database:** PostgreSQL; schema migrations committed with source.
- **UI:** browser-based responsive application. Choose server-rendered Rust templates or a separate frontend before implementation; keep the API and domain boundary independent of this choice.
- **API:** JSON HTTP endpoints under `/api/v1`; validate input at the boundary, enforce authorization in the server, and return stable error codes.
- **Module boundaries:** identity/company, customers, catalog/inventory, sales, invoicing, audit. Modules own their rules; cross-module writes use application services and one database transaction where invariants span modules.
- **Deployment:** documented local development setup and a self-hosted container deployment. Do not require a paid managed service.

Suggested repository shape: `crates/app`, `crates/domain`, `crates/db`, `crates/web`, with module folders for each business area. Keep the initial workspace smaller if a single crate is clearer; split crates only when boundaries help.

## 8. Security, privacy, and operations

- Passwords are stored only as salted, slow password hashes; sessions use secure, HttpOnly, SameSite cookies and CSRF protection.
- Enforce authentication, company scope, and role permission on every protected operation.
- Use parameterized database queries, request size limits, secure headers, and rate limits on authentication endpoints.
- Secrets come from environment or deployment secret files, never committed to source.
- Provide database backup/restore instructions and health/readiness endpoints.
- Collect only business data needed for the workflow. Provide user deactivation and documented retention/deletion behavior.
- Log operational errors without credentials or unnecessary personal data.

## 9. MVP exclusions

Purchasing, suppliers, general ledger/accounting, tax calculations/filing, multiple warehouses, manufacturing, payroll, customer portal, payment gateways, multi-currency, mobile apps, custom fields, plugin marketplace, workflow builder, and broad BI/reporting.

## 10. Acceptance criteria

1. A permitted admin can configure a company and create users, customers, products, and opening stock.
2. A salesperson can draft and submit an order; a manager can return it with a reason or approve it.
3. Approval reserves all requested quantities atomically and clearly identifies insufficient stock without changing stock on failure.
4. Concurrent orders cannot reserve more than available stock.
5. Warehouse can dispatch an order in multiple deliveries; each dispatch is recorded and stock remains correct.
6. Cancellation before dispatch releases reservations exactly once; cancellation after dispatch is rejected.
7. Finance can issue an invoice from an approved order and record payments; totals and balances are correct and traceable.
8. Product/customer edits do not change historical order or invoice snapshots.
9. Unauthorized and cross-company requests are rejected on the server.
10. Key mutations create audit entries, and records cannot be silently deleted where history matters.
11. A new operator can run the app locally and self-host it using documentation, without paid dependencies.
12. All core workflows have automated unit/integration coverage and a documented manual smoke-check path.

## 11. Decisions still needed

- Pilot country and currency; required local invoice fields and numbering rules.
- Confirm one warehouse only for MVP (recommended) or expand scope.
- License: MIT is recommended if broad user and business reuse is the priority; AGPL if hosted modifications should remain shareable. Apache-2.0 is another permissive option with an explicit patent grant.
- UI approach: server-rendered Rust pages or separate TypeScript frontend.
- User registration: administrator-created accounts is recommended for the pilot; no public signup.

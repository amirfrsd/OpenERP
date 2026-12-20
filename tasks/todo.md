# OpenERP MVP Task List

## Phase 0: Resolve product decisions

### Task 1: Confirm pilot country/currency and invoice requirements
- [ ] Identify pilot country and company currency.
- [ ] List required invoice fields, tax behavior, and numbering constraints from the pilot business.
- [ ] Acceptance: invoice scope is documented and no unsupported compliance claim is made.
- Dependencies: None.

### Task 2: Confirm license, UI approach, and account onboarding model
- [ ] Choose MIT, Apache-2.0, or AGPL-3.0-or-later.
- [ ] Choose server-rendered Rust UI or separate TypeScript frontend.
- [ ] Confirm administrator-created accounts for pilot or specify another onboarding flow.
- [ ] Acceptance: choices are recorded in the specification before implementation.
- Dependencies: None.

## Phase 1: Foundation

### Task 3: Create Rust workspace and local runtime
- [ ] Add Rust application structure, configuration loading, structured logging, and health/readiness endpoint.
- [ ] Add reproducible local run instructions and development database setup.
- [ ] Acceptance: clean checkout can start the app and report readiness.
- Dependencies: Task 2.

### Task 4: Add schema migrations and company model
- [ ] Add PostgreSQL connection and migration workflow.
- [ ] Add company-scoped base schema and transaction helpers.
- [ ] Acceptance: migrations apply cleanly and database operations are parameterized.
- Dependencies: Task 3.

### Task 5: Implement authentication and authorization
- [ ] Add password hashing, secure sessions, users, roles, and company membership.
- [ ] Enforce permissions and company scope for protected operations.
- [ ] Acceptance: role and cross-company access checks reject unauthorized requests.
- Dependencies: Task 4.

## Phase 2: Catalog and stock

### Task 6: Implement customers and products
- [ ] Add create/list/view/edit/deactivate workflows with company-scoped validation.
- [ ] Preserve referenced records through deactivation instead of deletion.
- [ ] Acceptance: duplicate SKU within a company and invalid values are rejected.
- Dependencies: Task 5.

### Task 7: Implement inventory movements
- [ ] Add opening balance and administrator adjustment with reasons.
- [ ] Derive on-hand, reserved, and available balances from consistent inventory state.
- [ ] Acceptance: every quantity change has actor, timestamp, movement type, and reference.
- Dependencies: Task 6.

### Task 8: Build setup screens
- [ ] Add navigation and customer/product/stock list, detail, and form screens.
- [ ] Acceptance: administrator can complete setup without direct database access.
- Dependencies: Task 2, Task 6, Task 7.

## Phase 3: Sales and fulfillment

### Task 9: Implement draft orders
- [ ] Add order and line creation, editing, validation, numbering, and historical snapshots.
- [ ] Acceptance: totals use decimal arithmetic and drafts retain the price/description snapshot.
- Dependencies: Task 7.

### Task 10: Implement approval and reservation
- [ ] Add submit, return, and approve transitions with reasons/history.
- [ ] Reserve all order stock atomically.
- [ ] Acceptance: insufficient or concurrent stock requests never partially reserve or oversell.
- Dependencies: Task 9.

### Task 11: Implement dispatch and cancellation
- [ ] Add partial dispatch records and delivered state.
- [ ] Add eligible cancellation and one-time reservation release.
- [ ] Acceptance: dispatch cannot exceed approved remaining quantities; cancellation after dispatch fails.
- Dependencies: Task 10.

### Task 12: Build order workflow screens
- [ ] Add salesperson draft/submission, manager decision, and warehouse dispatch screens.
- [ ] Add status, customer, and date filters.
- [ ] Acceptance: the order-to-delivery flow can be completed in the browser by role.
- Dependencies: Task 8, Task 9, Task 10, Task 11.

## Phase 4: Invoicing and pilot readiness

### Task 13: Implement invoices and payments
- [ ] Issue one invoice from an approved order using snapshotted values.
- [ ] Record manual payments, derive balance status, and support audited voiding.
- [ ] Acceptance: overpayment is rejected and invoice history remains traceable.
- Dependencies: Task 1, Task 10.

### Task 14: Add audit and dashboard queues
- [ ] Audit required administrative, stock, order, invoice, and payment changes.
- [ ] Add queues for approval, dispatch, and unpaid/partially paid invoices.
- [ ] Acceptance: users can locate their next work and inspect important history.
- Dependencies: Tasks 5-13.

### Task 15: Document self-hosting and operations
- [ ] Document container deployment, environment configuration, migrations, backup, restore, and upgrades.
- [ ] Document known invoice/country limitations and license/dependency notices.
- [ ] Acceptance: operator can deploy and restore the app without a paid dependency.
- Dependencies: Task 14.

## Checkpoints

### Foundation (after Task 5)
- [ ] App starts from documented setup.
- [ ] Authentication, role permissions, and company isolation work.

### Order to delivery (after Task 12)
- [ ] Core workflow works end to end.
- [ ] Stock invariants pass focused automated tests and manual smoke checks.

### Pilot ready (after Task 15)
- [ ] Specification acceptance criteria are met.
- [ ] Deployment and recovery instructions are followed successfully.

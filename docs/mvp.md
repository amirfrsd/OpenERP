# ERP MVP: Order to Delivery

## Goal

Help a small distributor turn a customer order into a delivered order with reliable stock counts and an invoice record. The product is open source and free to use, with no paid feature tiers. Self-hosting software is free; users still provide and pay for their own hosting, domain, backups, and support if needed.

## Open-source product constraints

- Publish the complete application source under a clearly stated open-source license.
- Keep the core workflow available to every user; do not gate core features behind a subscription.
- Prefer dependencies that permit commercial use and self-hosting.
- License is undecided. MIT or Apache-2.0 allow broad reuse, including proprietary forks; AGPL-3.0-or-later requires source availability for modified versions offered over a network. Choose based on whether reuse freedom or reciprocity matters more.

## First users

- **Salesperson:** manages customers and drafts orders.
- **Manager:** approves orders and handles exceptions.
- **Warehouse user:** allocates stock and records dispatch.
- **Administrator:** manages users, roles, products, and company settings.

One person may hold more than one role in a small business.

## Core workflow

1. Admin sets up products, units, opening stock, users, and roles.
2. Salesperson selects a customer and adds products and quantities to a draft order.
3. The system checks available stock and calculates line totals and order total.
4. Salesperson submits the order; manager approves it or returns it for changes.
5. Approval reserves the required stock. If stock is insufficient, the order is flagged for review and cannot be dispatched.
6. Warehouse records a partial or complete dispatch. Dispatch reduces on-hand stock and records who did it and when.
7. The order is marked delivered when all quantities are dispatched. An invoice record can be issued from the approved order and marked unpaid, partially paid, or paid.

## MVP modules

- **Identity and access:** sign-in, company membership, role-based permissions.
- **Customers:** contact and billing details, active/inactive status.
- **Products and inventory:** SKU, name, unit, price, on-hand quantity, reserved quantity, and stock movement history.
- **Sales:** order lines, approval, fulfillment status, and order history.
- **Invoices:** invoice number, amounts, due date, and payment status. Record payments manually; no payment gateway in MVP.
- **Audit trail:** record important changes to orders, stock, and invoices with actor and timestamp.

## Rules to keep data trustworthy

- Store money as fixed-precision decimal values, with an explicit currency per company.
- Never allow dispatch beyond the remaining approved quantity.
- Keep stock changes as dated movements; do not silently overwrite history.
- Derive available stock as on-hand less reserved stock.
- Preserve the order and invoice history when customer or product details later change.
- Enforce company boundaries on every read and write, and check permissions on the server.

## First release excludes

Purchasing, supplier management, accounting ledger, tax filing, multiple warehouses, manufacturing, payroll, customer portal, automated payment collection, and custom workflow builders. Add these only when the pilot requires them.

## Pilot acceptance checks

- A user without permission cannot approve orders, dispatch stock, or edit invoices.
- An order can be drafted, approved, dispatched in parts, and completed without losing its history.
- Two orders competing for stock cannot reserve more than is available.
- Invoice totals match their source order and remain traceable after product price changes.
- A manager can find orders waiting for approval, fulfillment, or payment.

## Decisions to confirm before implementation

- Pilot business and country/currency (affects invoice and tax requirements).
- Whether one company can have more than one warehouse in the pilot.
- Choose an open-source license based on the desired balance of reuse and reciprocity.
- Preferred technology and deployment environment.

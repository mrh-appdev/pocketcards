# Order-to-Cash (O2C) Audit Walkthrough

Project: 2026-AC-H2 — AC H2 Project

> **How to use this sample:** In PocketCards **Flows**, click **Import MD** (top-right or inside **Export**) and select this `.md` file to generate the complete multi-layer walkthrough diagram with element descriptions, controls/risks, follow-up actions, and connections.

---

## Layer: Sales & Order Entry

### event: Customer PO Received
- Order: 1
- Position: 60, 120
- Indicators: system:CRM

Sales team receives the signed customer purchase order via the **CRM Portal** and logs the order reference.

- Key check: Verify customer credit status before order release.

### step: Credit & Pricing Check
- Order: 2
- Position: 320, 120
- Indicators: control:CTL-O2C-01, risk:RSK-04
- Todos: [ ] Obtain Q4 credit limit override log | SM(IA) | 2026-12-20
- Todos: [x] Confirm pricing master table sign-off | Sales Ops | 2026-12-10

Automated and manual review of customer credit limit against `ERP_CREDIT_MASTER`:

- Orders exceeding **\$50,000** require *Finance Director* approval.
- Discount overrides > `10%` are flagged for quarterly review.

### system: ERP Sales Order Booking
- Order: 3
- Position: 580, 120
- Indicators: system:SAP-SD, control:CTL-O2C-02

Sales order is booked in **SAP SD** and generates a sequential `SO-Number` for fulfillment.

---

## Layer: Finance & Billing

### doc_tagged: Shipping & Delivery Note
- Order: 4
- Position: 320, 290
- Indicators: control:CTL-O2C-03

Warehouse confirms physical dispatch and attaches the signed **Bill of Lading** (`BOL`).

### manual_op: Three-Way Match & Invoicing
- Order: 5
- Position: 580, 290
- Indicators: control:CTL-O2C-04, weakness:GAP-02
- Todos: [ ] Sample 25 invoices for delivery date cut-off testing | Audit Lead | 2026-12-28

Billing clerk reconciles **PO**, **Delivery Note**, and **Sales Invoice** before posting to AR sub-ledger.

### database: General Ledger & AR Sub-Ledger
- Order: 6
- Position: 840, 290
- Indicators: system:SAP-FI

Posted invoices update Accounts Receivable and Revenue recognition accounts.

---

## Connections
- Customer PO Received -> Credit & Pricing Check : Submit PO
- Credit & Pricing Check -> ERP Sales Order Booking : Approved
- ERP Sales Order Booking -> Shipping & Delivery Note : Release to Warehouse
- Shipping & Delivery Note -> Three-Way Match & Invoicing : Goods Dispatched
- Three-Way Match & Invoicing -> General Ledger & AR Sub-Ledger : Post Invoice

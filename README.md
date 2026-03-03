# Invoice Approval Pro

Professional multi-level approval workflow for Customer Invoices and Vendor Bills in Odoo Community and Enterprise.

---

## Overview

Invoice Approval Pro adds a structured approval workflow to `account.move`, allowing businesses to control invoice posting through configurable approval rules.

This module works in both Odoo Community Edition (CE) and Enterprise Edition (EE), without any dependency on Enterprise Approvals.

The goal is simple:

> No invoice can be posted unless it has been properly approved.

---

## Supported Documents

- Customer Invoice
- Customer Credit Note
- Vendor Bill
- Vendor Credit Note

---

## Approval Workflow

Standard Odoo states:

```

draft → posted → cancel

```

This module introduces an approval layer:

```

draft
↓ Submit for Approval
to_approve
↓ All Approvers Approved
approved
↓ Post
posted

```

### Rejection Flow

```

to_approve
↓ Reject
draft

```

### Modification After Approval

If key fields are modified (amount, lines, taxes, journal, etc.):

```

approved → draft

```

Re-approval is required to ensure audit compliance.

---

## Main Features

- Multi-level approval
- Approval based on amount thresholds
- Sequential or parallel approval
- Required approvers
- Approval history tracking
- Block posting until approved
- Reset approval on modification
- Full chatter integration
- Works with CE and EE

---

## Approval Rules (Design Concept)

Approval levels can be configured based on:

- Amount threshold
- Company
- Journal
- Invoice type (customer/vendor)

Example:

| Amount | Required Approval |
|--------|------------------|
| < 10,000 | Accounting Manager |
| 10,000–100,000 | Manager + Finance |
| > 100,000 | Manager + Finance + Director |

---

## Security Model

- Only authorized users can approve.
- Only approved invoices can be posted.
- Approval reset is enforced when financial data changes.

---

## User Flow

### 1. Accountant creates invoice (Draft)

### 2. Click **Submit for Approval**
State becomes: `To Approve`

### 3. Approvers review and approve

When all required approvals are completed:
State becomes: `Approved`

### 4. Post Invoice

Posting is blocked until approval is completed.

---

## Technical Principles

- Extends `account.move`
- Does not depend on Enterprise Approvals
- Clean state machine design
- Compatible with CE and EE
- Upgrade-safe structure

---

## Why Not Use Enterprise Approvals?

Enterprise Approvals is a generic document approval engine.

This module is:

- Accounting-aware
- Journal-aware
- Posting-aware
- Designed specifically for financial control

---

## Version

Compatible with Odoo 19.0

---

## License

OPL-1

---

## Author

Lorddoor

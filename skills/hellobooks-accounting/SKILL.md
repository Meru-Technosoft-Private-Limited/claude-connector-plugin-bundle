---
name: hellobooks-accounting
description: Use when the user asks about their HelloBooks accounting books — invoices, bills, payments, customers, vendors, items, journals, bank transactions, or financial reports. Explains how the two HelloBooks connectors split the tool surface so you reach for the right one.
---

# HelloBooks accounting

The HelloBooks bundle installs two connectors that together cover one company's
books. Tools are split across them only for listing size — treat them as one
surface.

- **hellobooks** — everyday work: create and read invoices, bills and payments;
  customers, vendors and items; journals; and the summary financial reports
  (P&L, balance sheet, cash flow, trial balance, aged receivables/payables,
  general ledger).
- **hellobooks-advanced** — the long tail: line-level edits to existing
  documents, customer/vendor/document addresses, recurring invoice and bill
  templates, customer advances and vendor prepayments (with their refunds and
  schedules), archiving and restoring masters, and the detailed per-document
  statement reports.

If a tool you expect isn't listed, it is almost certainly on the other
connector — check both before telling the user something can't be done. A
connector's tools are unavailable until it shows **Connected**; if a write is
blocked, check the user signed in to both.

## How to work

- Each company has a country and currency shown on its records. Apply the right
  tax regime — GST (India), VAT (UK/EU), sales tax (US) — and never assume India.
- Resolve a named customer, vendor or item to its id with the matching read tool
  before passing it to a write tool; reuse ids you already fetched.
- Put all line items in the single create call; default a missing date to today.
- For returned or damaged goods, create a credit note — never delete or void the
  original document.
- For bank-transaction coding, preview with `propose_bank_coding`, then
  `apply_bank_coding` with `confirm=true`.
- Refer to records by name, number and date, not internal ids.

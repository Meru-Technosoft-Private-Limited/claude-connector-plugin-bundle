# HelloBooks for Claude

Connect Claude to your [HelloBooks](https://hellobooks.ai) accounting books. This
plugin bundles the HelloBooks connectors so you can create and read invoices,
bills, payments, customers, vendors, items and journals, and pull financial
reports — profit & loss, balance sheet, cash flow, trial balance, aged
receivables and payables, and the general ledger — all for your own company's
books.

Every action runs in your authenticated HelloBooks account. Reads are always
safe; writes require your sign-in and permission.

## What's in the bundle

This plugin installs two HelloBooks connectors in one step:

- **hellobooks** — everyday bookkeeping: invoicing, bills, payments, customers
  and vendors, items, journals, and the financial reports.
- **hellobooks-advanced** — the long-tail tools: line-level edits to existing
  documents, customer/vendor/document addresses, recurring templates, customer
  advances and vendor prepayments, archiving and restoring masters, and the
  detailed statement reports.

Together they expose the full HelloBooks tool surface. They are split into two
connectors only so each listing stays within the Claude directory's per-listing
size limit — you install both at once and use them as one.

## Setup

1. Add the plugin from the Claude directory.
2. When prompted, sign in to each HelloBooks connector and authorize access to
   your company.
3. Ask Claude about your books — for example: "Show me my unpaid invoices and the
   total outstanding."

## Privacy & support

- Privacy policy: https://hellobooks.ai/privacy-policy
- Support: https://hellobooks.ai/contact

HelloBooks only accesses the books of the companies in your own connected
account. It records accounting entries in your books; it does not move money or
file returns with any government portal.

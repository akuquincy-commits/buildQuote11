# BuildQuote

A quotation tool for building contractors in Ghana. Create a quote, organise it into work sections and line items, and get correct totals, tax and grand totals automatically.

## Features
- Create, edit, duplicate, reorder and delete work sections and line items
- Automatic line, section, subtotal, tax and grand totals
- Save drafts (even incomplete ones), reopen, duplicate and delete them
- Validation that explains what's missing before a quote is ready
- Dashboard of saved quotations, grouped by currency
- Change previews and revision history with restore
- Budget / Standard / Premium options for the same scope

## Tests
Calculation and validation logic lives in `src/quoteCalculations.js`, tested in `src/quoteCalculations.test.js`:
```bash
npm install
npm test
npm run dev
```

## Status
Working front-end prototype. Data is saved in the browser (localStorage) only; there is no server, login or database yet. Material prices are sample data, not live prices. PDF export currently uses the browser's print dialog.

The full development plan is in [docs/PLAN.md](docs/PLAN.md).

## Tech
React · Vite · Node test runner · localStorage

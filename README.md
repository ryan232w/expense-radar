# Expense Radar (Local Edition)

A local-first financial workspace preview built around `Expense_Radar_Official_Design_Local_2.html`, covering 18 sections (Dashboard, Income, Expenses, Transactions, Accounts, Invoices, Customers, Vendors, Bills, Budgets, Recurring, Cash Flow, Reports, Insights, Categories, Receipts, Settings, and Help).

## Project Structure
- `Expense_Radar_Official_Design_Local_2.html` — Standalone UI, visualizations, manual KPI editor, and `localStorage` persistence (`expenseRadarOfficialDesignData`).
- `README.md` — Setup and architecture overview.
- `SECURITY_CHECKLIST.md` — Pre-production security and RLS verification guide.
- `supabase/migrations/001_init_expense_radar.sql` — Starter schema and Row-Level Security (RLS) policies.
- `tests/smoke-check.mjs` — Basic structural checks for the HTML entry file.

## Local Run
1. Place all files in one folder.
2. Serve locally (for example: `npx serve .` or `python3 -m http.server 8080`).
3. Open `Expense_Radar_Official_Design_Local_2.html` in your browser.

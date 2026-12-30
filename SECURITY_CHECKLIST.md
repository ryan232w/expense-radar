# Security Checklist — Expense Radar

- [ ] **Authentication & Sessions:** Require Supabase Auth before exposing live financial tables; keep local-only mode clearly labeled.
- [ ] **Row-Level Security (RLS):** Enable RLS on all user-scoped tables (`workspaces`, `transactions`, `invoices`, `bills`, `receipts`) and enforce `auth.uid()` ownership checks.
- [ ] **Secrets Hygiene:** Never commit `service_role` keys or private API tokens into HTML/JS bundles or client repositories.
- [ ] **Input & Export Safety:** Sanitize manual KPI edits, CSV/JSON exports, and search inputs before rendering or persisting.
- [ ] **Storage & Transport:** Enforce HTTPS in production and validate file types/sizes for receipt uploads.

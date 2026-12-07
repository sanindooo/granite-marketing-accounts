# External systems and credentials

Concrete values that decide which adapters exist and how they authenticate. Credential values live in macOS Keychain, never in the repo.

## Keychain entries (namespace `granite-accounts`)

| What | Keychain service |
|---|---|
| MS365 client ID | `granite-accounts/ms365/client_id` |
| MS365 tenant ID | `granite-accounts/ms365/tenant_id` |
| Anthropic API key | `granite-accounts/anthropic/api_key` |

- MS365 app registration is named `ReadEmailsApp`. Auth is the device-code flow with MSAL `PublicClientApplication`: no client secret is needed. Azure client secrets are for confidential flows and are not used here.
- Checks: `granite ops smoke-claude` (Claude), `granite ingest email ms365 --initial` (MS365, after device auth).

## Email inboxes

- Primary (Phase 2): Microsoft 365 business inbox. Most invoices land here. Entra app registered, admin consent granted.
- Secondary (Phase 6): personal Gmail and iCloud/IMAP. Occasional invoices only.

## Banks

- Amex UK (highest volume): no public API for a UK individual. Route: monthly CSV drop folder plus transaction-email parsing (DMARC-authenticated). Email-only rows stay out of expense totals until a CSV confirms them.
- Wise Business: API token plus RSA SCA signing for the statement endpoint. The key pair lives in Keychain.
- Monzo personal: OAuth 2.0 confidential client. Hard 90-day SCA cliff: re-auth every 90 days, and data from before the cliff cannot be reached through the API (CSV export fallback is in `directives/reauth.md`).

## Fiscal year

UK Ltd, 1 March to 28/29 February. Label `FY-YYYY-YY`, start-year based (`FY-2026-27` runs 2026-03-01 to 2027-02-28; leap day falls in `FY-2027-28`, `FY-2031-32`, and so on). Always assign a date to a fiscal year from the Europe/London civil date via `shared/clock.london_civil_date`, never a UTC-truncated date.

## Credential availability (confirmed 2026-04-17)

- Anthropic API key: available.
- Google Cloud OAuth client (Sheets and Drive) must be in Production status, not Testing: Testing cuts refresh-token life to 7 days.
- MS Graph Entra app: admin consent complete.
- GoCardless Bank Account Data: unavailable (closed to new signups since July 2025). The plan does not depend on it.
- TrueLayer and Plaid UK: not procured. Paid aggregators are rejected by the zero-subscription constraint.

## Where output lives

- Invoice PDFs: Google Drive `Accounts/FY-YYYY-YY/<category>/<YYYY-MM>/`.
- Reconciliation workbook: one Google Sheet per fiscal year, tabs `Reconciliation / Unmatched / Exceptions / Sales / Run Status`.
- State: `.state/pipeline.db` (SQLite, mode 0600, project-local).
- Logs: `~/Library/Logs/granite-accounts/`.

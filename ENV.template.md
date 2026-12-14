# Environment variable reference (proposed)

No real values; no services configured. After approval create a gitignored local .env and deploy secrets through hosting configuration. Never expose server secrets in Vite public variables.

| Variable | Purpose |
|---|---|
| NODE_ENV | Runtime environment |
| PORT | Application port |
| APP_URL | Canonical origin |
| DB_HOST / DB_PORT / DB_NAME | Database connection target |
| DB_USER / DB_PASSWORD | Restricted database credentials |
| SESSION_SECRET | Strong random server-side session secret |
| SMTP_HOST / SMTP_PORT | Mail transport |
| SMTP_USER / SMTP_PASSWORD | Mail credentials |
| MAIL_FROM / AGENCY_EMAIL | Notification sender and recipient |
| WHATSAPP_NUMBER | Approved public agency contact |

Optional API keys only if separately authorized. Rotate credentials at handover. Document required/optional values after architecture selection.

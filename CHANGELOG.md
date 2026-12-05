# Changelog

## 1.0.0
- Bootstrap-token gated tenant provisioning with admin account creation.
- PBKDF2 password hashing and expiring signed bearer sessions.
- Optional TOTP MFA and role-aware user management.
- PostgreSQL Docker Compose deployment and SQLite local development.
- Optional OpenAI-compatible LLM adapter with evidence-only prompting.
- Tenant-scoped support, knowledge, analytics, audit and browser dashboard.


## 1.0.1-demo
- Added Render Blueprint for a demo web service and PostgreSQL database.
- Updated container startup to honor the platform-provided PORT.
- Normalized Render PostgreSQL URLs to use psycopg v3.
- Added an interactive one-time demo tenant seeding utility and deployment guide.

## 1.1.0-commercial-candidate
- Hardened role boundaries: API keys cannot access admin user management or audit logs; viewers cannot mutate ticket status or knowledge; admin routes require a named admin session.
- Enforced globally unique email identities to avoid ambiguous email-based login across tenants.
- Added baseline security headers, production-mode API-docs suppression, production signing-secret validation and database readiness health check.
- Switched Docker images to a non-root runtime user and added container health checks.
- Added exclusive-sale handover checklist, draft IP-assignment term sheet, buyer acceptance test plan, production deployment gap register, third-party dependency inventory, buyer one-page brief and demo script.
- Not a security-certified or production-hardened release; see the documented limitations before handling customer data.

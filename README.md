# Nexus AI Enterprise 1.1.0

Commercial-candidate MVP for AI-assisted customer support. Includes organization provisioning, tenant-scoped API keys, user login, signed bearer sessions, optional TOTP MFA, role-aware user management, tickets, knowledge base, retrieval-grounded AI drafts, audit log, analytics, Docker and PostgreSQL.

## Status

This is a technical MVP for controlled demos and buyer evaluation, not certified or independently audited enterprise software. Do not use real customer or sensitive personal data until the production security gaps are closed and independently reviewed.

## Quick start

1. Copy `.env.example` to `.env`.
2. Set strong unique values for `POSTGRES_PASSWORD`, `APP_SECRET`, and `BOOTSTRAP_TOKEN`.
3. Optionally configure `LLM_API_KEY`, `LLM_BASE_URL`, and `LLM_MODEL`.
4. Run `docker compose up --build -d`.
5. Visit `http://localhost:8000` and `http://localhost:8000/docs` (interactive docs may be disabled in production).

See `docs/DEPLOYMENT_PRODUCTION.md`, `docs/SECURITY.md`, and `docs/COMMERCIAL_HANDOVER.md` before deployment or buyer evaluation. Review third-party notices and verify IP ownership and licenses before any exclusive transfer.

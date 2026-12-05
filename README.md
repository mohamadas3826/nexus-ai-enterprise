# Nexus AI Enterprise 1.0.0

A deployable enterprise-oriented MVP for AI-assisted customer support. Includes organization provisioning, tenant-scoped API keys, user login, signed bearer sessions, optional TOTP MFA, role-aware user management, tickets, knowledge base, retrieval-grounded AI drafts, audit log, analytics, Docker and PostgreSQL.

## Quick start (Docker Compose)
1. `cp .env.example .env`
2. Set strong unique values for `POSTGRES_PASSWORD`, `APP_SECRET`, and `BOOTSTRAP_TOKEN`.
3. Optional: set `LLM_API_KEY` and provider-compatible `LLM_BASE_URL` / `LLM_MODEL`.
4. `docker compose up --build -d`
5. Visit `http://localhost:8000` and `http://localhost:8000/docs`.

## Provision first organization
```bash
curl -X POST http://localhost:8000/api/v1/organizations \
 -H 'Content-Type: application/json' -H 'X-Bootstrap-Token: YOUR_BOOTSTRAP_TOKEN' \
 -d '{"name":"Acme Support","admin_email":"admin@acme.example","admin_password":"ChangeThisToALongPassword123!"}'
```
Save the returned API key. Log in:
```bash
curl -X POST http://localhost:8000/api/v1/auth/login \
 -H 'Content-Type: application/json' \
 -d '{"email":"admin@acme.example","password":"ChangeThisToALongPassword123!"}'
```
Use `Authorization: Bearer ACCESS_TOKEN` for API calls, or the organization API key using `X-API-Key`.

## MFA
While logged in, call `POST /api/v1/auth/mfa/setup`, add the returned secret to an authenticator app, then call `POST /api/v1/auth/mfa/verify` with `{"code":"123456"}`. Subsequent logins require the TOTP code.

## Local development
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export APP_SECRET='a-long-random-development-secret'
export BOOTSTRAP_TOKEN='local-bootstrap-secret'
uvicorn app.main:app --reload
pytest -q
```
Local development defaults to SQLite. Docker Compose uses PostgreSQL.

## Product boundaries
This is a feature-complete technical MVP, not a certified or independently audited enterprise platform. Before production/customer data: conduct independent security testing; add rate limiting, email verification/password reset, session revocation, key rotation, migrations, backup/restore drills, monitoring/alerting, privacy retention/deletion controls, upload scanning, and legal review. API-key authentication is intended for service integrations; prefer user bearer sessions for staff. Configure TLS at a reverse proxy/load balancer. LLM mode requires a provider API key and incurs provider charges. All AI drafts require human review.

## Commercial-candidate release 1.1.0

This release tightens access control: API-key integrations cannot access user administration or audit logs; viewer accounts are read-only for knowledge changes and ticket status updates; administrator-only endpoints require a named administrator session; and email addresses are globally unique to prevent ambiguous login identities. Security response headers and a database readiness check are included. Production mode hides interactive API documentation and rejects the development signing secret.

### Production configuration

Set `ENVIRONMENT=production`, a unique `APP_SECRET` (32+ random characters), a separate random `BOOTSTRAP_TOKEN`, PostgreSQL `DATABASE_URL`, and an explicit `CORS_ORIGINS` allowlist. Terminate TLS at a trusted proxy. Use a secret manager and do not place secrets in source control, browser code, issue trackers or logs. See `docs/DEPLOYMENT_PRODUCTION.md`.

### Exclusive-sale preparation

Review `docs/COMMERCIAL_HANDOVER.md`, `docs/EXCLUSIVE_IP_ASSIGNMENT_TERM_SHEET.md`, `docs/ACCEPTANCE_TEST_PLAN.md`, `THIRD_PARTY_NOTICES.md`, and the security limitations in `docs/SECURITY.md`. These materials support buyer due diligence; they do not establish ownership of all intellectual property or constitute a legal agreement. Verify contributor assignments and third-party licenses before offering an exclusive IP transfer.

### Release status

**Commercial candidate for a controlled demo and buyer technical evaluation — not certified production software.** Do not process real customer or sensitive personal data until the production gaps listed in `docs/DEPLOYMENT_PRODUCTION.md` are closed and independently reviewed. The automated test suite is not a penetration test or a guarantee of security.

### Sales enablement

Use `sales/ONE_PAGE_BRIEF.md` as the buyer-facing product overview and `sales/DEMO_SCRIPT.md` for a synthetic-data demonstration. Do not claim certifications, guaranteed ROI, production readiness or complete exclusivity until diligence and contract execution are complete.

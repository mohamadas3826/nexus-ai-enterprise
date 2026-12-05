# Third-party dependency notices

Nexus AI uses the following direct Python dependencies. Their licenses and current versions must be re-verified from the exact installed distribution metadata and lockfile at the time of a commercial transfer. This file is an inventory starter, not a legal license opinion.

| Package | Purpose | License (verify against shipped distribution) |
|---|---|---|
| FastAPI | HTTP API framework | MIT |
| Uvicorn | ASGI server | BSD-3-Clause |
| SQLAlchemy | Database ORM | MIT |
| Pydantic | Validation and settings | MIT |
| HTTPX | HTTP client | BSD-3-Clause |
| psycopg | PostgreSQL driver | LGPL-3.0-or-later (binary extra may bundle additional components; verify) |
| pytest | Test runner | MIT |

The runtime image is based on the official Python slim image. PostgreSQL is used by the Docker Compose deployment. The optional LLM provider, model, hosting platform and any buyer-selected infrastructure are third-party services subject to their own terms, privacy policies, pricing and licenses. Generate a complete software bill of materials (SBOM) and obtain legal review before signing an exclusive transfer.

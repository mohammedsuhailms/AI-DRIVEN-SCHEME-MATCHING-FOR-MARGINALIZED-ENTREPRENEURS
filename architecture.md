# System Architecture – INCLUDe AI

## Overview

INCLUDe AI follows a clean three-tier separation of concerns:

1. **Presentation Layer (`frontend/`)**: React + TypeScript + Vite SPA styled with Tailwind CSS (`Deep Navy #0B1F3A`, `Royal Blue #1D4ED8`, `Teal #0D9488`). Communicates exclusively via REST JSON APIs and JWT Bearer authentication.
2. **Application & Intelligence Layer (`backend/app/`)**:
   - **API Routers (`app/api/`)**: FastAPI routers with Pydantic v2 request/response validation and role-based dependencies (`get_current_user`, `require_admin`).
   - **Deterministic Matching Engine (`app/matching/engine.py`)**: Pure deterministic rule evaluator that computes mandatory pass/fail/unknown states and weighted 100-point relevance scores using editable `ScoringConfig` weights.
   - **AI Layer (`app/ai/gemini_service.py`)**: Server-side Google Gemini integration (`google-genai`) used strictly for business description parsing and retrieval-grounded English/Tamil explanations, with deterministic fallback when `GEMINI_API_KEY` is unconfigured.
3. **Persistence Layer (`app/models/`, `alembic/`)**: Normalized SQLAlchemy 2.0 ORM schema managed via Alembic migrations targeting PostgreSQL in production and supporting SQLite for zero-dependency local development and automated testing.

## Key Architectural Guarantees

- **No AI Override of Eligibility**: Gemini cannot modify `eligibility_status` or `relevance_score`.
- **Unknown Criteria Never Auto-Pass**: Missing or unconsented attributes produce `more_info_required`.
- **Expired Schemes Excluded**: Schemes with `status="expired"` or past deadlines are marked `closed_expired` and excluded from active recommendations.
- **Demo vs Verified Separation**: Every scheme carries `is_demo_record` and `verification_status` (`demonstration`, `pending_review`, `verified`).

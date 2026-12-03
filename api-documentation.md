# API Documentation – INCLUDe AI

Interactive OpenAPI / Swagger UI is served automatically by FastAPI at `/docs` and ReDoc at `/redoc`.

## Endpoint Summary

### Health
- `GET /api/health` – Service health check.

### Authentication (`/api/auth`)
- `POST /api/auth/register` – Register entrepreneur account (requires explicit `consent_accepted: true`).
- `POST /api/auth/login` – Obtain JWT Bearer token.
- `POST /api/auth/logout` – Logout acknowledgment.
- `GET /api/auth/me` – Current authenticated user.
- `POST /api/auth/forgot-password` / `POST /api/auth/reset-password` – Tokenized password reset.
- `DELETE /api/auth/account` – Permanent account & personal data deletion.

### Entrepreneur Profile (`/api/profile`)
- `GET /api/profile` – Fetch personal + business profile and completion %.
- `POST /api/profile` / `PUT /api/profile` – Upsert 6-step profile wizard data.

### Schemes & Comparison (`/api/schemes`)
- `GET /api/schemes` – Filterable active schemes (`q`, `state`, `district`, `industry`, `funding_type`, `business_stage`, `include_demo`, `include_expired`).
- `GET /api/schemes/search?q=...` – Keyword search.
- `GET /api/schemes/{id}` – Scheme details + rules + documents + sources.
- `POST /api/schemes/compare` – Compare 1 to 3 schemes (`{ "scheme_ids": [1, 2, 3] }`).

### Matching Engine (`/api/matching`)
- `POST /api/matching/run` – Run deterministic rule evaluation & scoring for current user.
- `GET /api/matching/results` – Retrieve persisted matches with filters & sorting.

### AI Analyzer & IncluDe Assistant (`/api/ai`)
- `GET /api/ai/status` – Check Gemini availability & supported languages.
- `POST /api/ai/analyze-profile` – Extract structured insights from business description.
- `POST /api/ai/chat` – Multilingual (`en` / `ta`) retrieval-grounded chat with citations.
- `GET /api/ai/sessions` – List chat sessions & history.

### Document Readiness (`/api/documents`)
- `GET /api/documents/checklist` – Aggregated checklist for matched schemes.
- `POST /api/documents` – Update declared document availability.
- `POST /api/documents/upload` – Consent-gated validated file upload (PDF/PNG/JPG, <= 5 MB).
- `DELETE /api/documents/{record_id}` – Delete uploaded file.

### Saved Schemes & Application Tracking (`/api/applications`)
- `GET /api/applications/saved`, `POST /api/applications/saved`, `DELETE /api/applications/saved/{scheme_id}`
- `GET /api/applications`, `POST /api/applications`, `PUT /api/applications/{id}`

### Notifications, Analytics & Feedback
- `GET /api/notifications`, `POST /api/notifications/{id}/read`, `POST /api/notifications/read-all`
- `GET /api/analytics/overview`, `POST /api/feedback`, `GET /api/announcements`

### Admin Console (`/api/admin` – Requires `role == "admin"`)
- `GET /api/admin/dashboard`, `GET /api/admin/users`, `PATCH /api/admin/users/{id}/toggle-active`
- `GET/POST /api/admin/schemes`, `PUT /api/admin/schemes/{id}`, `POST /api/admin/schemes/{id}/verify`, `POST /api/admin/schemes/{id}/expire`, `POST /api/admin/schemes/import`
- `GET/PUT /api/admin/scoring-config`, `GET /api/admin/audit-logs`, `GET /api/admin/feedback`, `POST /api/admin/announcements`

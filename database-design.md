# Database Design – INCLUDe AI

## Schema Entities

All entities are defined in [models.py](file:///c:/Users/suhai/OneDrive/Documents/Desktop/INCLUDE_AI/backend/app/models/models.py) and migrated via Alembic (`backend/alembic/versions/`).

| Table | Purpose | Key Relationships / Constraints |
|---|---|---|
| `users` | Auth credentials, role (`entrepreneur`/`admin`), consent timestamp | Unique `email`, cascade delete to user records |
| `password_reset_tokens` | SHA-256 hashed short-lived reset tokens | FK `user_id -> users.id` |
| `entrepreneur_profiles` | Personal info, consent-gated eligibility fields, declared docs, AI analysis JSON | Unique FK `user_id -> users.id` |
| `business_profiles` | Business type, industry, description, stage, financial needs | Unique FK `user_id -> users.id` |
| `schemes` | Centralized opportunity metadata, verification & demo flags | Unique `scheme_code`, indexed `state`, `status`, `verification_status` |
| `scheme_eligibility_rules` | Deterministic rule rows (`rule_key`, `operator`, `expected_value`, `is_mandatory`) | FK `scheme_id -> schemes.id` |
| `scheme_documents` | Required documents and official guidance links per scheme | FK `scheme_id -> schemes.id` |
| `scheme_sources` | Provenance links and retrieval timestamps | FK `scheme_id -> schemes.id` |
| `scheme_verifications` | Admin verification history | FKs `scheme_id`, `verified_by_user_id` |
| `scoring_configs` | Editable 100-point matching weights | Unique `name` (`default`) |
| `scheme_matches` | Persisted eligibility status, score breakdown, satisfied/unverified/failed conditions | Unique `(user_id, scheme_id)` |
| `saved_schemes` | Bookmarked / shortlisted schemes per user | Unique `(user_id, scheme_id)` |
| `applications` | Self-reported application tracking & status history | FKs `user_id`, `scheme_id` |
| `document_records` | Checklist readiness & optional uploaded file metadata | FK `user_id` |
| `notifications` | In-app notifications for matching, deadlines, and profile reminders | FK `user_id` |
| `chat_sessions` / `chat_messages` | Multilingual IncluDe Assistant history & source citations | FK `user_id`, `session_id` |
| `admin_audit_logs` | Immutable audit trail for administrative actions | FK `admin_user_id` |
| `feedback_messages` | Contact / feedback submissions | Optional FK `user_id` |
| `announcements` | Admin-published platform announcements | FK `created_by_user_id` |

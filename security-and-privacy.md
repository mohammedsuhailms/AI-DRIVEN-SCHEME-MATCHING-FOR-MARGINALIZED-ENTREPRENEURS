# Security and Privacy – INCLUDe AI

## Implemented Controls
- **Password Security**: `bcrypt` (12 rounds) hashing; plaintext passwords are never stored or logged.
- **JWT Authentication & RBAC**: Signed HS256 tokens with expiry; role-based guards (`entrepreneur` vs `admin`).
- **Row-Level Ownership**: Users can read, update, and delete only their own profiles, saved schemes, applications, documents, notifications, and chat sessions.
- **Input & Upload Validation**: Pydantic v2 strict schemas; file uploads restricted to `.pdf`, `.png`, `.jpg`, `.jpeg` with MIME validation, 5 MB cap, sanitized filenames, and mandatory user consent.
- **Rate Limiting & Security Headers**: Per-IP sliding-window rate limits (stricter on auth routes) plus `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, and `X-XSS-Protection`.
- **SQL Injection & XSS Protection**: SQLAlchemy parameterized ORM queries; React automatic output escaping.
- **Consent & Data Minimization**: Sensitive eligibility fields (community, gender, disability) are optional and stored only when `eligibility_consent=true`. Users can permanently delete their account and files via `DELETE /api/auth/account` (`/privacy`).
- **No Secret Leakage**: `GEMINI_API_KEY` and `SECRET_KEY` remain strictly on the backend and are never bundled into frontend code.

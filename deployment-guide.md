# Deployment Guide – INCLUDe AI

## Production Architecture
- **Frontend**: Vercel (static Vite build from `frontend/`)
- **Backend**: Render Web Service (Docker or Python runtime from `backend/`, configured via `render.yaml`)
- **Database**: Managed PostgreSQL (Render PostgreSQL / Neon / RDS)

## 1. Backend & Database on Render
1. Push repository to GitHub (never commit `.env`).
2. Create a Blueprint or Web Service on Render using `render.yaml`:
   - Root Directory: `backend`
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port $PORT`
3. Configure Environment Variables in Render:
   - `ENVIRONMENT=production`
   - `DEBUG=false`
   - `SECRET_KEY=<strong-random-secret>`
   - `DATABASE_URL=<managed-postgresql-connection-string>`
   - `GEMINI_API_KEY=<your-gemini-api-key>`
   - `CORS_ORIGINS=https://<your-vercel-domain>`
   - `SEED_DEMO_DATA=false` (recommended in production; import & verify real scheme records via `/admin`)

## 2. Frontend on Vercel
1. Import repository in Vercel with Root Directory `frontend`.
2. Framework Preset: `Vite` (`npm run build`, output `dist`).
3. SPA routing is handled by `frontend/vercel.json`.
4. Set Environment Variable in Vercel:
   - `VITE_API_BASE_URL=https://<your-render-backend-url>/api`

# Setup Guide – INCLUDe AI

## Prerequisites
- **Node.js** 20+ (with `npm`)
- **Python** 3.12+ (or `uv`)
- **PostgreSQL** 16+ (optional for local dev; SQLite works out of the box, and `docker-compose.yml` provides Postgres)

## Step 1: Configure Environment Variables
Copy `.env.example` to `.env` in the project root (and optionally inside `backend/.env` if running from `backend/`):
- Set `SECRET_KEY` to a random 32+ character string.
- Set `GEMINI_API_KEY` if you want live Google Gemini explanations and chatbot responses (leaving it blank activates the retrieval-grounded deterministic fallback).
- For PostgreSQL: `DATABASE_URL=postgresql+psycopg://include_ai:include_ai_password@localhost:5432/include_ai`

## Step 2: Database Migrations & Backend Start
```bash
cd backend
uv venv .venv --python 3.12
uv pip install --python .venv/Scripts/python.exe -r requirements.txt
.venv/Scripts/alembic.exe upgrade head
.venv/Scripts/uvicorn.exe app.main:app --reload --port 8000
```

## Step 3: Frontend Start
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173`.

## Step 4: Docker Compose (Full Stack with PostgreSQL)
```bash
docker compose up --build
```

# INCLUDe AI

### AI-Powered Inclusive Entrepreneurship Opportunity Matching and Assistance Platform

INCLUDe AI is an AI-powered entrepreneurship assistance platform designed to help marginalized and underserved entrepreneurs discover, understand, and navigate relevant government schemes, funding opportunities, subsidies, loans, and business-support programs.

The platform acts as an **intelligent assistance layer alongside existing entrepreneurship-support ecosystems** rather than replacing existing government portals or schemes.

---

## 🎯 Problem Statement

Many entrepreneurs, especially those from underserved and marginalized communities, may struggle to identify suitable government schemes and understand their eligibility requirements, benefits, required documents, and application procedures.

Although many entrepreneurship-support opportunities already exist, the information can be fragmented and difficult to navigate.

INCLUDe AI aims to reduce this accessibility gap by bringing personalized opportunity discovery, eligibility matching, explanation, document readiness, and application tracking into one platform.

---

## 💡 Solution

INCLUDe AI creates an entrepreneur profile and compares the user's information with available scheme eligibility rules.

The platform provides:

- Personalized scheme discovery
- Eligibility and opportunity matching
- Explainable matching results
- "More Information Required" identification
- Required-document guidance
- Scheme comparison
- Saved opportunities
- Application tracking
- Tamil and English assistance
- AI-powered entrepreneurship guidance
- Admin management and analytics

---

## 🔄 How It Works

```text
Entrepreneur
     ↓
Create Profile
     ↓
Enter Business & Eligibility Information
     ↓
INCLUDe AI Matching Engine
     ↓
Compare Profile with Scheme Rules
     ↓
Eligibility / Opportunity Analysis
     ↓
Explainable Recommendations
     ↓
Documents & Preparation Guidance
     ↓
Application Tracking
```

---

## 🏗️ System Architecture

```text
                    ┌─────────────────────┐
                    │     Entrepreneur    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   React Frontend    │
                    │ TypeScript + Vite   │
                    │   Tailwind CSS      │
                    └──────────┬──────────┘
                               │
                         REST API
                               │
                               ▼
                    ┌─────────────────────┐
                    │   FastAPI Backend   │
                    │      Python         │
                    └──────────┬──────────┘
                               │
                ┌──────────────┼──────────────┐
                ▼              ▼              ▼
        ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
        │  Matching   │ │  Database   │ │ Gemini AI   │
        │    Engine   │ │ PostgreSQL/  │ │ Assistance  │
        │             │ │    SQLite    │ │             │
        └─────────────┘ └─────────────┘ └─────────────┘
```

---

## 🧠 Core Matching Engine

The platform uses a rule-based eligibility and matching engine to evaluate entrepreneur profiles against scheme requirements.

Matching outcomes include:

- `potentially_eligible`
- `more_info_required`
- `not_currently_eligible`
- `closed_expired`

Mandatory eligibility conditions are evaluated separately, and unknown information is not treated as automatic eligibility.

The AI layer is used primarily for assistance and explanation rather than overriding deterministic eligibility rules.

---

## ✨ Key Features

### 👤 Entrepreneur Profile
- Personal profile creation
- Business profile
- Funding requirements
- Eligibility-related information

### 🔎 Opportunity Matching
- Personalized scheme recommendations
- Eligibility rule evaluation
- Explainable results
- Missing-information identification

### 📄 Document Assistance
- Required-document information
- Document readiness guidance
- Application preparation support

### 📊 Scheme Management
- Scheme explorer
- Scheme comparison
- Save schemes
- Scheme details and eligibility requirements

### 📝 Application Tracking
- Track application progress
- Manage application-related information
- Monitor saved opportunities

### 🤖 AI Assistant
- Entrepreneurship guidance
- Scheme explanation
- Tamil/English assistance
- Context-aware support

### 🛡️ Security
- JWT authentication
- Password hashing
- Consent validation
- Password reset workflow
- Account deletion
- CORS configuration
- Security headers
- Rate limiting

### 👨‍💻 Admin
- Scheme management
- User/platform management
- Analytics
- Audit information
- Feedback and announcements

---

## 🛠️ Technology Stack

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS

### Backend
- Python
- FastAPI
- SQLAlchemy
- Alembic

### Database
- PostgreSQL for production
- SQLite for local development

### AI
- Google Gemini API

### Testing
- Pytest
- Vitest
- Playwright

### Development & Deployment
- Git
- GitHub
- Docker
- Vercel
- Render

---

## 📁 Project Structure

```text
INCLUDe-AI/
│
├── frontend/          # React + TypeScript frontend
│
├── backend/           # FastAPI backend
│
├── docs/              # Project documentation
│
├── .env.example       # Environment variable template
├── .gitignore         # Git ignored files
├── docker-compose.yml  # Local container configuration
├── README.md           # Project documentation
└── LICENSE             # Project license
```

---

## 🚀 Getting Started

### Prerequisites

Install:

- Node.js
- Python 3.11+
- Git
- PostgreSQL (for production-style setup)

### Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/INCLUDe-AI.git

cd INCLUDe-AI
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend will normally be available at:

```text
http://localhost:5173
```

---

## Backend Setup

Open another terminal:

```bash
cd backend
```

Create/activate the Python virtual environment according to your project setup and install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

---

## 🔐 Environment Variables

Create your local environment file from the provided example:

```text
.env.example
```

Never upload real API keys, passwords, JWT secrets, database passwords, or other sensitive credentials.

Example:

```env
GEMINI_API_KEY=your_api_key_here
DATABASE_URL=your_database_url_here
SECRET_KEY=your_secret_key_here
```

---

## 🧪 Testing

Backend tests:

```bash
pytest
```

Frontend tests:

```bash
npm run test
```

Production frontend build:

```bash
npm run build
```

End-to-end testing can be performed using Playwright after installing the required browser binaries.

---

## 📊 Current Project Status

| Component | Status |
|---|---|
| Frontend | ✅ Implemented |
| Backend | ✅ Implemented |
| Database Models | ✅ Implemented |
| Authentication | ✅ Implemented |
| Eligibility Matching | ✅ Implemented |
| Scheme Management | ✅ Implemented |
| Document Assistance | ✅ Implemented |
| Application Tracking | ✅ Implemented |
| AI Integration | ✅ Implemented |
| Tamil/English Support | ✅ Implemented |
| Admin Dashboard | ✅ Implemented |
| Automated Testing | ✅ Implemented |
| Production Database Validation | 🔄 In Progress |
| Live Gemini Configuration | 🔄 In Progress |
| End-to-End Browser Testing | 🔄 In Progress |
| Production Deployment | 🔄 In Progress |

---

## 🔒 Data & Verification

The platform is designed to use scheme information sourced from official government and authorized sources.

During development, demonstration records may be used for testing. Demonstration data should be clearly identified and should not be represented as live or officially verified information.

For production use, scheme information should be periodically verified against official sources.

---

## 🎯 Target Users

INCLUDe AI primarily focuses on:

- Marginalized entrepreneurs
- Underserved entrepreneurs
- Women entrepreneurs
- SC/ST entrepreneurs
- Other eligible disadvantaged groups
- Early-stage entrepreneurs seeking government support

---

## 🌍 Vision

To reduce the accessibility gap between underserved entrepreneurs and existing entrepreneurship opportunities by making scheme discovery, eligibility understanding, documentation, and application preparation simpler and more accessible.

---

## 🚀 Future Enhancements

- Integration with verified government data sources
- Automated scheme-data update pipeline
- Expanded regional and national scheme coverage
- Advanced multilingual AI assistance
- Personalized opportunity ranking
- Government/API integrations where officially permitted
- Mobile application
- Advanced analytics
- Production-scale deployment

---

## ⚠️ Disclaimer

INCLUDe AI is an assistance and discovery platform. Eligibility information and recommendations should be verified against the latest official scheme guidelines before submitting an application.

The platform does not replace government portals, official authorities, or formal eligibility decisions.

---

## 👨‍💻 Author

**Mohammed Suhail M S**

BE – Computer Science / Artificial Intelligence & Machine Learning

---

## ⭐ Project Vision

**INCLUDe AI — Connecting underserved entrepreneurs with opportunities through intelligent, inclusive assistance.**

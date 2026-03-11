# 🤖 AI-Powered CRM with Agentic Workflows

**Production-ready CRM backend powered by multi-agent AI architecture**

## 🎯 Overview

An intelligent CRM system that uses six autonomous AI agents to handle customer relationship workflows. Each agent specializes in specific tasks (lead qualification, email intelligence, deal analysis, customer success, meeting scheduling, analytics) and collaborates via an orchestrator to provide seamless automation.

This is a **FastAPI backend** with REST API, webhooks, and agent trigger endpoints. Integrate with any frontend or use the API directly.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Agent Orchestrator                                 │
│  Coordinates workflows, routes tasks, manages agent communication            │
└─────────────────────────────────────────────────────────────────────────────┘
                    │
    ┌───────────────┼───────────────┬───────────────┬───────────────┬───────────┐
    ▼               ▼               ▼               ▼               ▼           ▼
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│  Lead   │   │ Email   │   │ Sales   │   │Customer │   │ Meeting │   │Analytics│
│Quality. │   │ Intel.  │   │Pipeline │   │ Success │   │Schedule │   │         │
└─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘
```

### **6 Autonomous Agents**

| Agent | Purpose | Trigger Endpoint |
|-------|---------|------------------|
| **Lead Qualification Agent** 🎯 | Scores leads (0–100), enriches data, routes to teams, identifies buying signals | `POST /api/agents/qualify-lead` |
| **Email Intelligence Agent** 📧 | Sentiment analysis, categorization, draft responses, priority scoring | `POST /api/agents/analyze-email` |
| **Sales Pipeline Agent** 💰 | Deal health, close probability, stalled detection, action recommendations | `POST /api/agents/analyze-deal/{id}` |
| **Customer Success Agent** 🎉 | Health scores, churn risk, retention triggers, upsell signals | `POST /api/agents/monitor-customer/{id}` |
| **Meeting Scheduler Agent** 📅 | Calendar management, scheduling, prep materials, follow-up tasks | `POST /api/agents/schedule-meeting` |
| **Analytics Agent** 📊 | Dashboards, metrics, insights, reports | `POST /api/agents/generate-dashboard` |

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.9+**
- **PostgreSQL 14+**
- **OpenAI** or **Anthropic** API key (for real LLM; mock LLM works out of the box)

### 1. Clone & Install

```bash
cd ai-crm-agents-main

# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Linux/macOS)
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Database Setup

Create the PostgreSQL database and user:

```bash
# Using psql
psql -U postgres -c "CREATE DATABASE ai_crm;"
psql -U postgres -c "CREATE USER crm_user WITH ENCRYPTED PASSWORD 'crm_password';"
psql -U postgres -c "GRANT ALL PRIVILEGES ON DATABASE ai_crm TO crm_user;"
```

**Or** run the automated setup (Linux/macOS):

```bash
chmod +x setup.sh
./setup.sh
```

### 3. Configure Environment

Copy the example config and add your API keys:

```bash
cp .env.example .env
# Edit .env - add OPENAI_API_KEY and/or ANTHROPIC_API_KEY
```

### 4. Run the Server

```bash
python run.py
```

| URL | Description |
|-----|-------------|
| http://localhost:8000 | Health check |
| http://localhost:8000/docs | Swagger API documentation |
| http://localhost:8000/health | Detailed health status |

---

## 📋 API Reference

### CRUD Endpoints

| Resource | Endpoints |
|----------|-----------|
| **Leads** | `GET/POST /api/leads`, `GET/DELETE /api/leads/{id}` |
| **Deals** | `GET/POST /api/deals`, `GET /api/deals/{id}`, `PATCH /api/deals/{id}/stage` |
| **Customers** | `GET /api/customers`, `GET /api/customers/{id}`, `GET /api/customers/{id}/health` |
| **Emails** | `/api/emails` |
| **Meetings** | `/api/meetings` |
| **Analytics** | `GET /api/analytics/dashboard`, `GET /api/analytics/pipeline` |

### Agent Trigger Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/agents/qualify-lead` | POST | Run lead qualification on new lead data |
| `/api/agents/analyze-email` | POST | Analyze email sentiment and draft response |
| `/api/agents/analyze-deal/{deal_id}` | POST | Analyze deal health and risks |
| `/api/agents/monitor-customer/{customer_id}` | POST | Run customer health monitoring |
| `/api/agents/schedule-meeting` | POST | Schedule a meeting |
| `/api/agents/generate-dashboard` | POST | Generate analytics dashboard |

### Webhooks

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/webhooks/email-received` | POST | Incoming email webhook (triggers Email Agent) |
| `/webhooks/form-submission` | POST | Form submission webhook (triggers Lead Agent) |

---

## 🎯 Example Requests

### Qualify a Lead

```bash
curl -X POST http://localhost:8000/api/agents/qualify-lead \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@acme.com",
    "first_name": "John",
    "last_name": "Doe",
    "job_title": "VP of Engineering",
    "company_name": "Acme Corp"
  }'
```

### Analyze Email Sentiment

```bash
curl -X POST http://localhost:8000/api/agents/analyze-email \
  -H "Content-Type: application/json" \
  -d '{
    "from": "customer@example.com",
    "subject": "Product issue",
    "body": "I am frustrated with the recent update. It broke our workflow."
  }'
```

### Get Analytics Dashboard

```bash
curl http://localhost:8000/api/analytics/dashboard
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Backend** | Python 3.9+, FastAPI, Uvicorn |
| **Database** | PostgreSQL 14+, SQLAlchemy 2.0 |
| **AI/ML** | LangChain, OpenAI, Anthropic, ChromaDB, Sentence Transformers |
| **Caching & Queue** | Redis, Celery |
| **Integrations** | Google Auth (Calendar), IMAP (Email), `requests`/`httpx` |
| **Auth & Security** | python-jose, passlib (bcrypt), pydantic-settings |
| **Monitoring** | Loguru, Sentry |
| **Testing** | pytest, pytest-asyncio, httpx |

---

## 📁 Project Structure

```
ai-crm-agents-main/
├── agents/                      # 6 AI agents
│   ├── base_agent.py            # Abstract base with tools, events, state
│   ├── lead_qualification_agent.py
│   ├── email_intelligence_agent.py
│   ├── sales_pipeline_agent.py
│   ├── customer_success_agent.py
│   ├── meeting_scheduler_agent.py
│   └── analytics_agent.py
├── api/                         # FastAPI route modules
│   ├── leads.py
│   ├── deals.py
│   ├── customers.py
│   ├── emails.py
│   ├── meetings.py
│   └── analytics.py
├── database/
│   ├── connection.py            # SQLAlchemy engine & session
│   ├── models.py                # ORM models (Contact, Deal, Customer, etc.)
│   └── schema.sql               # Reference SQL schema
├── workflows/
│   └── orchestrator.py          # Agent orchestration & workflows
├── main.py                      # FastAPI application
├── run.py                       # Dev server launcher
├── setup.sh                     # Automated setup (Linux/macOS)
├── .env.example
├── requirements.txt
├── QUICKSTART.md                # Detailed quick start guide
└── README.md                    # This file
```

---

## 📊 Database Schema (Key Entities)

| Table | Purpose |
|-------|---------|
| `companies` | Company profiles, industry, size |
| `contacts` | Leads/contacts, lead_score, lead_status |
| `deals` | Pipeline deals, stage, health_score, risk_factors |
| `customers` | Subscription, MRR/ARR, health_score, churn_risk |
| `emails` | Emails with sentiment, category, draft_response |
| `meetings` | Scheduled meetings, agenda, prep materials |
| `activities` | Calls, tasks, notes |
| `agent_logs` | Agent activity audit |
| `metrics_daily` | Daily KPIs for analytics |

Tables are created automatically on startup via `Base.metadata.create_all()`. For migrations, add Alembic or similar.

---

## 🔄 Agent Workflows

### New Lead Flow

```
Form/Webhook → Lead Qualification → Score & Enrich → Save Contact
     → (score ≥ 70) Draft welcome email
     → (score ≥ 80) Suggest meeting times
```

### Email Processing Flow

```
Incoming Email → Sentiment & Category → Save to DB
     → (negative sentiment) Alert Customer Success
```

### Deal Health Flow

```
Deal ID → Sales Agent Analysis → Update health_score, risk_factors
     → (if stalled) Meeting Scheduler suggests follow-up
```

### Customer Success Flow

```
Customer ID → Health Score & Churn Risk → Update DB
     → (high/critical risk) Alert retention team
```

---

## ⚙️ Configuration

### Environment Variables (.env)

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | Yes | `postgresql://crm_user:crm_password@localhost:5432/ai_crm` | PostgreSQL connection |
| `OPENAI_API_KEY` | No* | — | OpenAI API key |
| `ANTHROPIC_API_KEY` | No* | — | Anthropic API key |
| `REDIS_URL` | No | `redis://localhost:6379/0` | Redis for caching/events |
| `DEBUG` | No | `True` | Debug mode |
| `SECRET_KEY` | Yes (prod) | — | App secret key |

\* At least one LLM key is needed for real AI. The orchestrator uses a mock LLM if none is configured.

### Enabling Agents

```env
LEAD_QUALIFICATION_ENABLED=true
EMAIL_INTELLIGENCE_ENABLED=true
SALES_PIPELINE_ENABLED=true
CUSTOMER_SUCCESS_ENABLED=true
MEETING_SCHEDULER_ENABLED=true
ANALYTICS_ENABLED=true
```

---

## 🔐 Security Notes

- **CORS**: Currently allows all origins; restrict `allow_origins` in production
- **Auth**: JWT/auth utilities are in dependencies; implement per-route protection as needed
- **Secrets**: Store API keys and `SECRET_KEY` in `.env`; never commit `.env`
- **Data**: Supports audit via `agent_logs` and `agent_events`

---

## 🧪 Development

### Run Tests

```bash
pytest
```

### Format & Lint

```bash
black .
flake8 .
mypy .
```

### Database Reset (Development)

```bash
python -c "from database.models import Base; from database.connection import engine; Base.metadata.drop_all(bind=engine); Base.metadata.create_all(bind=engine)"
```

---

## 🎯 Use Cases

1. **SaaS** — Automated lead scoring and onboarding
2. **Sales** — Deal health and next-best-action insights
3. **Customer Success** — Churn detection and retention triggers
4. **Support** — Email sentiment and draft responses
5. **Marketing** — Lead nurturing and routing automation

---

## 🔮 Roadmap

- [ ] LLM configuration (OpenAI/Anthropic) in orchestrator
- [ ] Celery worker for background agent tasks
- [ ] Docker and docker-compose
- [ ] Alembic migrations
- [ ] JWT auth on API routes
- [ ] React/TypeScript frontend
- [ ] Voice AI, WhatsApp, multi-language
- [ ] No-code custom agent builder

---

## 📚 Additional Docs

- **QUICKSTART.md** — Step-by-step setup and examples
- **API Docs** — http://localhost:8000/docs (when server is running)
- **Database** — `database/schema.sql` for full schema

---

**Built for modern sales and customer success teams**

| | |
|---|---|
| **License** | MIT |
| **Status** | 🚧 In development |
| **Last updated** | 2025-03-11 |

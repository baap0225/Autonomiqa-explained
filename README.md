# Autonomiqa
### AI-Powered B2B Lead Generation & Outreach SaaS
Built solo as Co-Founder & Lead Systems Architect

![LangGraph](https://img.shields.io/badge/LangGraph-Orchestration-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![Gemini](https://img.shields.io/badge/Gemini%202.5%20Flash-AI-orange)
![GCP](https://img.shields.io/badge/GCP-Infrastructure-lightblue)
![Python](https://img.shields.io/badge/Python-Backend-yellow)
![React](https://img.shields.io/badge/React-Frontend-cyan)

---

## 🚀 What It Does

Autonomiqa automates the entire B2B sales prospecting workflow — from discovering thousands of LinkedIn profiles matching an Ideal Customer Profile, to qualifying them with AI scoring, to executing personalized multi-channel outreach sequences automatically.

What took a sales rep 4 hours now runs fully autonomously in under 20 minutes — with zero human intervention across discovery, qualification, and outreach.

---

## 🏗 System Architecture

```
React Frontend (Vite + TypeScript + Tailwind)
         │
         ▼
FastAPI Backend (REST API + Webhooks + APScheduler)
         │
         ▼
LangGraph Orchestration Engine
    ├── LeadGen Graph
    │     ├── build_search_matrix ───► Gemini AI
    │     ├── execute_serper_searches ───► Serper API
    │     ├── deduplicate_candidates
    │     └── Map-Reduce: qualify + draft icebreaker
    └── Outreach Graph
          ├── fetch_leads
          ├── orchestrator_router
          ├── unipile_invite_agent ───► LinkedIn
          └── unipile_email_agent ───► Email
         │
         ▼
SQLite (dev) / Supabase PostgreSQL (prod)
         │
         ▼
GCP Compute Engine + Docker + Nginx
```

---

## 🛠 Tech Stack

### AI & Orchestration
- **LangGraph** — Orchestrates complex multi-agent state machines, parallel workflows, and conditional routing loops
- **Google Gemini 2.5-flash** — Powers intelligent lead scoring and highly personalized icebreaker generation
- **Pydantic** — Enforces strict structured JSON schemas and validates all LLM outputs at runtime
- **Serper API** — Automates targeted Google Dork discovery queries at scale
- **Apify** — Executes parallel LinkedIn scraper tasks to extract and enrich full prospect profiles

### Backend
- **FastAPI** — Async, high-performance REST API routing and webhook handling
- **SQLAlchemy** — ORM layer for all SQL database transactions with multi-tenant isolation
- **APScheduler** — Background cron scheduling for parallel scraping and campaign outreach sends
- **Unipile API** — Unified gateway for LinkedIn connection requests, messages, and email sending

### Frontend
- **React + Vite + TypeScript** — Modern, type-safe, optimized UI
- **Tailwind CSS** — Responsive utility-first styling
- **Google Sheets/Drive API** — Delivers processed leads directly into clients' existing CRM workspaces

### Infrastructure
- **GCP Compute Engine VM** — Hosts all core services
- **Docker** — Containerization of backend services
- **Nginx** — Reverse proxy, SSL termination, static asset delivery
- **Supabase PostgreSQL** — Scalable managed production database

---

## 🧠 Key Technical Decisions

### Why LangGraph over plain LangChain
Autonomiqa's lead generation requires parallel execution (qualifying 50+ candidates simultaneously), conditional routing, and state persistence across long-running jobs. LangGraph's Send API enables true map-reduce fan-out — spawning parallel subgraphs per candidate and collecting results in a single reduce step. Plain LangChain chains are sequential and cannot do this natively.

### Why Gemini 2.5-flash
Chosen specifically for grammar-constrained JSON output via `response_mime_type`. At scale (thousands of profiles), this eliminates JSON parsing failures without retry overhead. Runs 10x cheaper than GPT-4o for equivalent structured output tasks — critical for per-client unit economics.

### Multi-Tenant Isolation
Every API request carries an `X-Account-ID` header. The repository layer enforces strict tenant isolation at the SQL query level — Client A can never access Client B's prospects, campaign queues, or activity logs. Zero application-layer filtering needed — isolation is enforced at the database layer.

### LinkedIn Account Safety Architecture
Three layers of protection:
- Hard daily limits (max 20 invites/day per account)
- Randomized delay intervals (45–150 seconds between actions) to mimic human behavior patterns
- Multi-tenant scheduler staggered by 2 hours minimum to prevent concurrent sessions from different IPs

Zero LinkedIn account bans since launch across all active client accounts.

---

## 📈 Results & Impact

| Metric | Before | After |
|--------|--------|-------|
| Lead discovery time | 4 hours (manual) | Under 20 minutes |
| Profiles processed per run | ~50 (manual) | 1,000+ (automated) |
| LinkedIn account bans | N/A | Zero since launch |
| Human intervention required | Full-time | Zero |

---

## 🏛 Also Built — MeitY RAG Pipeline

**AI/ML Intern — Ministry of Electronics & IT, Govt of India**

Deployed a RAG-based document retrieval chatbot over classified government policy documents, enabling policymakers and technical teams to query large unstructured document repositories in natural language.

**Impact:** Reduced document retrieval time from 2 hours to under 5 minutes across departments.

**Stack:** Python, LangChain, FAISS, Google Gemini, FastAPI, PyPDF2

**Key constraint:** Deployed entirely on government intranet — no document content, embeddings, or queries ever left secure government servers. Full data sovereignty maintained.

---

## 📝 Note on Private Codebase

The Autonomiqa codebase is private due to client data privacy agreements and proprietary business logic.

If you are a recruiter or prospective employer, I am happy to:
- Walk through the full architecture in detail
- Conduct a live technical deep-dive on any component
- Discuss specific implementation decisions

**Email:** shivam4agg@gmail.com  
**LinkedIn:** linkedin.com/in/shivam-aggarwal-333a231ab

# Autonomiqa
### AI-Powered B2B Lead Generation & Outreach SaaS
*Built solo as Co-Founder & Lead Systems Architect*

---

## 🚀 What It Does
Autonomiqa automates the entire B2B sales prospecting workflow — from discovering thousands of LinkedIn profiles matching an Ideal Customer Profile, to qualifying them with AI scoring, to executing personalized multi-channel outreach sequences automatically.

What took a sales rep 4 hours now runs fully autonomously in under 20 minutes.

---

## 🏗 System Architecture

```text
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
- **LangGraph:** Orchestrates complex multi-agent state machines, workflows, and loops.
- **Google Gemini 2.5-flash:** Powers intelligent lead scoring and highly personalized icebreaker drafts.
- **Pydantic:** Enforces strict structured JSON schemas and validates LLM outputs.
- **Serper API:** Automates targeted web discovery queries.
- **Apify:** Executes parallel LinkedIn scraper tasks to extract full profiles.

### Backend
- **FastAPI:** Async, high-performance web framework for REST API routing.
- **SQLAlchemy:** ORM layer for SQL database transactions.
- **APScheduler:** Manages background cron scheduling for parallel scraping and campaign sends.
- **Unipile API:** Unified gateway for sending LinkedIn requests, connection invites, and emails.

### Frontend
- **React + Vite + TypeScript:** Modern, type-safe, and optimized UI build.
- **Tailwind CSS:** Responsive utilities styling.
- **Google Sheets/Drive API:** Delivers processed leads directly to clients' existing workspaces.

### Infrastructure
- **GCP Compute Engine VM:** Hosts core services.
- **Docker:** Containerization of backend microservices.
- **Nginx:** Reverse proxy, SSL termination, and static asset delivery.
- **Supabase PostgreSQL:** Scalable, managed production database.

---

## 🧠 Key Technical Decisions

### Why LangGraph over plain LangChain
Autonomiqa's lead generation requires parallel execution (qualifying 50+ candidates simultaneously), conditional routing, and state persistence across long-running jobs. LangGraph's Send API enables true map-reduce fan-out — spawning parallel subgraphs per candidate and collecting results in a single reduce step.

### Why Gemini 2.5-flash
Chosen specifically for grammar-constrained JSON output via `response_mime_type`. At scale (thousands of profiles), this eliminates JSON parsing failures without retry overhead. It runs 10x cheaper than GPT-4o for equivalent structured output tasks.

### Multi-tenant isolation
Every API request carries an `X-Account-ID` header. The repository layer enforces strict tenant isolation at the SQL query level — Client A can never access Client B's prospects, campaign queues, or activity logs.

### LinkedIn account safety
Enforces hard daily limits (max 20 invites/day per account), random delay intervals (45-150 seconds between actions), and staggers multi-tenant scheduler executions by 2 hours. This prevents concurrent sessions from different IPs, avoiding LinkedIn's bot detection filters.

---

## 📈 Results & Impact

- **Drastic Prospecting Efficiency:** Mapped lead discovery time down from **4 hours** to **under 20 minutes**.
- **Massive Execution Throughput:** Successfully scrapes and evaluates **1,000+ LinkedIn profiles** per batch run.
- **Enterprise Ready:** Scalable multi-tenant infrastructure serves multiple enterprise clients simultaneously on shared resources.
- **Flawless Safety Record:** Achieved **zero LinkedIn account bans** across all active client accounts since product launch.

---

## 📝 Note on Private Codebase

The Autonomiqa codebase is private due to client data privacy agreements and proprietary business logic. If you are a recruiter or prospective employer, I am happy to walk through the architecture, system designs, or conduct a live technical deep-dive.

Feel free to connect or schedule a call at **shivam4agg@gmail.com**

# Data Scraper V2 Sprint 1
FastAPI + PostgreSQL + JWT foundation.
# Sprint 2 - Source Collection Framework
# Sprint 3 - Data Pipeline
# Sprint 4 - AI Intelligence Layer
# Sprint 5 - Research Report Engine & Export System
# Sprint 6 - Next.js Frontend Dashboard
# Sprint 7 - Production Readiness & DevOps

# Data Scraper V2

AI-Powered Research Intelligence Platform

## Features
- Reddit Collection
- Hacker News Collection
- RSS/Blog Collection
- Summarization
- Sentiment Analysis
- Research Reports

## Quick Start

```bash
docker compose up
```
# Sprint 9 - SaaS Features Scaffold
# Sprint 10 - Agentic Research Layer
# Sprint 11 - Enterprise & Governance Layer
# Sprint 12 - Integrations & Marketplace Layer
# Sprint 13 - Advanced Analytics & Intelligence Layer
# Sprint 14 - Autonomous Intelligence & Monitoring Layer
# Sprint 15 - Intelligence Operating System Layer
# Sprint 16 - Global Intelligence Network Layer
# Sprint 17 - Predictive Intelligence Layer
# Sprint 18 - Autonomous Strategy Layer
# Sprint 19 - Autonomous Execution Layer
# Sprint 20 - Autonomous Enterprise Intelligence Platform



## Vercel deployment (two projects)

After review, configure the frontend project root as `frontend` and framework as Next.js; configure the backend project root as `backend` and framework as FastAPI. Remove any inherited npm build/install overrides from the backend. Do not merge or deploy to production until checks pass. Git integration may create previews automatically.

Frontend: run `cd frontend && npm install && npm run build`. Commit the generated package-lock.json after reviewing resolved dependencies, then use npm ci for reproducible installs. No lockfile is supplied in this change because registry access was unavailable.

Backend: run `cd backend && python -m pip install -r requirements.txt`, then `uvicorn app.main:app` and verify `/health` and `/openapi.json`. Configure a unique random JWT_SECRET (at least 32 characters), DATABASE_URL and REDIS_URL using managed services; Docker Compose hostnames are local-only. Never commit actual secrets. Only the health router is currently wired; other API modules remain scaffolding. Long-running scraping and durable jobs need an external worker. Verify both preview builds and health before release.

# Kelvin6k AI Social Engine V2

A Next.js and FastAPI application for researching, drafting, and reviewing technical social media content at Kelvin6k. Operators review drafts and their research before publication.

## Architecture Overview

```text
Frontend (Next.js 14)
       │
       ▼
FastAPI Backend (Python)
       │
       ▼
LangGraph Swarm
 ├── Research Agent (Tavily)
 ├── Knowledge Agent (Supabase pgvector)
 ├── Strategist Agent (xAI Grok)
 ├── Copywriter Agent (xAI Grok)
 ├── Visual Agent (xAI Grok)
 └── Publisher Agent (Instagram & LinkedIn)
       │
       ▼
Supabase PostgreSQL / Storage / Realtime
```

## Directory Structure

* [`frontend/`](./frontend/) — Next.js 14 App Router UI
* [`backend/`](./backend/) — FastAPI + LangGraph Python backend

## Running the Project

### 1. Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Swagger API documentation will be available at `http://localhost:8000/docs`.

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

The UI will be running at `http://localhost:3000`.

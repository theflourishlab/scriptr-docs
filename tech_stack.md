# Scriptr — Tech Stack & Architecture Decision

> **Status**: Approved  
> **Last Updated**: February 24, 2026  
> **Scope**: MVP — Personal use + small group of friends

---

## Overview

Scriptr is a web application (PWA) that helps creators produce storytelling scripts for short-form video (Instagram Reels, TikTok) using Jade's 5-Part Story Structure. The app takes a rough idea, asks intelligent follow-up questions mapped to the framework, and generates a personal, ready-to-film script.

This document captures the technology decisions for building the MVP.

---

## Architecture Summary

```
┌─────────────────────┐
│   Next.js PWA        │
│   (Web / Installable)│
└──────────┬──────────┘
           │ HTTPS / REST
           ▼
┌─────────────────────┐
│   FastAPI Backend    │
│   (Google Cloud Run) │
└──────────┬──────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌─────────┐  ┌──────────────┐
│ Supabase│  │ Google Gemini │
│ (Postgres)│ │   2.5 Pro    │
└─────────┘  └──────────────┘
```

---

## Technology Choices

### 1. Frontend — Next.js (PWA)

| Detail       | Value                          |
|--------------|--------------------------------|
| **Framework** | Next.js (React / TypeScript)  |
| **Target**    | Web (PWA — installable on mobile & desktop) |
| **Why**       | Easy to share via URL (no app store needed); PWA support makes it installable; React ecosystem is mature; fast iteration for MVP |

**Key considerations for MVP:**
- Simple, clean UI focused on the core workflow (input → questions → script)
- Voice input via Web Speech API (browser-native speech-to-text)
- PWA manifest for installability and offline caching of generated scripts
- State management: React Context or Zustand (lightweight for MVP)

---

### 2. AI / LLM Service — Google Gemini 2.5 Pro

| Detail       | Value                          |
|--------------|--------------------------------|
| **Model**     | Gemini 2.5 Pro                |
| **Access**    | Google AI Studio / Vertex AI API |
| **Why**       | Strong reasoning for multi-step workflows; good at maintaining conversational context across the questioning flow; competitive pricing |

**How it's used in the app:**
- **Analyzing rough input**: Parses the user's raw idea to identify which parts of Jade's framework are present vs. missing
- **Generating questions**: Produces targeted follow-up questions to fill framework gaps
- **Generating scripts**: Takes all collected answers and produces a polished, personal script following the 5-part structure

**Integration approach:**
- All LLM calls go through the FastAPI backend (never directly from the Next.js client)
- This keeps API keys secure and allows prompt versioning/tuning server-side

---

### 3. Backend — FastAPI on Google Cloud Run

| Detail           | Value                          |
|------------------|--------------------------------|
| **Framework**     | FastAPI (Python)              |
| **Hosting**       | Google Cloud Run              |
| **Why FastAPI**   | Async-native, fast, lightweight; great for AI/ML workloads; easy to build REST APIs |
| **Why Cloud Run** | Serverless, scales to zero (cost-effective for MVP), no infra management, built-in HTTPS |

**Backend responsibilities:**
- Receive user input from the Next.js frontend
- Orchestrate the multi-step AI workflow (analyze → question → generate)
- Manage conversation state during the questioning flow
- Store scripts and session data to Supabase
- Handle authentication (simple for MVP — can use Supabase Auth)

**API structure (preliminary):**

| Endpoint                    | Purpose                                      |
|-----------------------------|----------------------------------------------|
| `POST /api/v1/sessions`     | Start a new scripting session with rough input |
| `GET /api/v1/sessions/{id}/questions` | Get AI-generated questions for the session |
| `POST /api/v1/sessions/{id}/answers`  | Submit answers, trigger script generation  |
| `GET /api/v1/sessions/{id}/script`    | Retrieve the generated script              |
| `GET /api/v1/scripts`       | List all saved scripts                       |

---

### 4. Database — Supabase (PostgreSQL)

| Detail           | Value                          |
|------------------|--------------------------------|
| **Service**       | Supabase                     |
| **Database**      | PostgreSQL (managed)          |
| **Why**           | Free tier is generous for MVP; built-in auth, real-time, and storage; PostgreSQL is robust and familiar |

**What's stored:**
- **Users**: Basic profile info (for multi-user support with friends)
- **Sessions**: Each scripting session (rough input, conversation state, timestamps)
- **Scripts**: Generated scripts with metadata (title, framework sections, creation date)
- **Answers**: User responses to AI-generated questions (useful for re-generation or editing)

**Supabase features we'll leverage:**
- **Supabase Auth**: Simple email/password or magic link auth for MVP
- **Supabase Storage**: Optional — for storing voice recordings if we support audio input uploads

---

## Deployment & Infrastructure

| Component        | Environment                    |
|------------------|--------------------------------|
| Next.js PWA       | Vercel or Cloud Run (share via URL) |
| FastAPI Backend   | Google Cloud Run (single service) |
| Database          | Supabase free tier             |
| AI API            | Google AI Studio / Vertex AI   |
| CI/CD             | Manual deploys for MVP (Cloud Build later) |

**Cost considerations for MVP:**
- **Cloud Run**: Scales to zero — you only pay when the app is in use
- **Supabase**: Free tier covers 500MB database, 50K auth users, 1GB storage
- **Gemini API**: Pay-per-use; minimal cost at MVP scale
- **Total estimated cost**: Near-zero for personal + friends usage

---

## Security (MVP-Level)

- API keys for Gemini stored as Cloud Run environment variables (never in client code)
- All communication over HTTPS
- Supabase Auth handles user authentication
- Backend validates all incoming requests
- No sensitive user data beyond scripts and session content

---

## Future Considerations (Post-MVP)

These are out of scope for now but worth noting for when the app goes to market:

- **Rate limiting & usage quotas** per user
- **Script sharing & collaboration** features
- **Voice recording upload** with server-side speech-to-text (Whisper or Google STT)
- **Analytics dashboard** — track which scripts/hooks perform best
- **CI/CD pipeline** with Cloud Build + automated testing
- **Native mobile app** (Flutter or React Native for Play Store + App Store)
- **Multi-model support** — let users choose between AI models
- **Google ADK** — for orchestrating more complex multi-agent AI workflows (e.g., specialized agents for hook writing, tension analysis, voice matching)

---

## Summary

| Layer       | Technology          | Hosting              |
|-------------|---------------------|----------------------|
| Web App     | Next.js (PWA)       | Vercel or Cloud Run  |
| Backend API | FastAPI (Python)    | Google Cloud Run     |
| Database    | PostgreSQL          | Supabase             |
| AI Engine   | Gemini 2.5 Pro      | Google AI Studio     |
| Auth        | Supabase Auth       | Supabase             |

# Suli (EchoMind) — Memory-Centric Learning-to-Hiring Platform

Suli (EchoMind) is an end-to-end learning-to-hiring platform that turns a user’s journey—skills, goals, projects, conversations, and assessments—into **persistent structured memory**. That memory powers personalized tutoring, contextual retrieval, and career pipeline workflows (applications, follow-ups, and recruiter-ready candidate context).

## What it does (high level)

- **Personalized learning + tutoring** using long-lived user memory
- **Structured memory engine** (semantic retrieval + metadata-aware ranking)
- **Conversational experiences** with real-time updates (streaming/phase updates)
- **Career workflows**: job/application context, follow-ups, and candidate pipeline automation
- **Async processing** for scalable AI workflows (background queues + scheduled tasks)
- Optional advanced modules (depending on deployment): voice agents, proctoring utilities, and outbound follow-ups

## Technical highlights (what’s interview-relevant)

- Modular **agentic query orchestration** (thread/message/context/action/response pipeline)
- pgvector-backed retrieval with hybrid scoring (semantic similarity + lexical overlap + recency)
- Durable execution state for planned actions (waiting/ready/confirmation flows)
- High-volume follow-up delivery with retries, rate limits, and delivery-truth recovery

## Tech stack

- **Backend**: Django + Django REST Framework
- **Realtime**: Django Channels (ASGI) + Daphne
- **DB**: PostgreSQL + pgvector
- **Cache / broker**: Redis
- **Workers**: Celery + scheduling (Redis-backed)
- **Integrations** (deployment-dependent): Twilio/voice, email delivery, storage providers
- **Frontend**: Next.js

## Source code access

This is a **private project**. The source code is not publicly available.

If you’re a recruiter/hiring manager and would like access to the original repository, email **`contact.nirmankhadka@gmail.com`** and I can provide an invite upon request.


# FastAPI SQLite Notes Service

A production-style REST API built with **FastAPI**, **SQLite**, and
**SQLAlchemy**.

This project demonstrates a clean backend architecture including:

- CRUD API
- API Key authentication
- Audit logging
- SQLite database
- SQLAlchemy ORM
- Alembic migrations
- Automated tests with Pytest
- Interactive API docs via Swagger

---

## Tech Stack

- FastAPI
- SQLAlchemy 2.x
- SQLite
- Alembic
- Pydantic v2
- Pytest
- HTTPX

---

## Getting Started

## Setup

### Clone repository

git clone `<repo-url>`{=html} cd fastapi-sqlite-service

### Create virtual environment

p### 1. Create virtual environment

```bash
python -m venv venv
```

### 2. Activate environment

```bash
source venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run server

```bash
uvicorn app.main:app --reload
```

### Configure environment

Create `.env`

APP_NAME=FastAPI SQLite Service DATABASE_URL=sqlite:///./app.db
API_KEY=changeme

### Run migrations

alembic upgrade head

### Start server

uvicorn app.main:app --reload

API docs available at:

http://127.0.0.1:8000/docs

---

## Authentication

Protected routes require:

X-API-Key: changeme

You can enter this in the **Authorize** button inside Swagger UI.

---

## Endpoints

### Notes

POST /notes --- create note\
GET /notes --- list notes\
GET /notes/{id} --- get note\
PATCH /notes/{id} --- update note\
DELETE /notes/{id} --- delete note

### Audit

GET /audit --- view audit history

---

## Running Tests

pytest

Verbose:

pytest -v

Tests run against a separate SQLite test database.

---

## Architecture Highlights

- Dependency Injection via FastAPI
- Service layer architecture
- Secure API key authentication
- Database migrations with Alembic
- Structured audit logging

---

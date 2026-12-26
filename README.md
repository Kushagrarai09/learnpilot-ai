# LearnPilot AI

**An AI-assisted learning and teaching workspace that turns text-based study PDFs into interactive, document-grounded learning activities.**

LearnPilot AI helps students study from their own material instead of relying only on generic answers. Upload a PDF, ask questions about its contents, and create supporting study resources such as quizzes, flashcards, and a seven-day learning roadmap. It also includes a teacher-oriented lesson-plan generator and basic learning analytics.

The project combines a **Next.js web application** with a **FastAPI backend**, PDF text extraction, semantic retrieval, and optional LLM-powered generation.

> **Project status:** MVP / active development. This repository is suitable for local development and demonstration. It is not yet hardened for production use.

## Contents

- [What it does](#what-it-does)
- [Key capabilities](#key-capabilities)
- [How it works](#how-it-works)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Environment configuration](#environment-configuration)
- [API overview](#api-overview)
- [Testing](#testing)
- [Docker setup](#docker-setup)
- [Known limitations](#known-limitations)
- [Potential next steps](#potential-next-steps)
- [Security notes](#security-notes)

## What it does

Many learners have notes, textbooks, and course material in PDF form, but turning those materials into useful practice takes time. LearnPilot AI provides a workflow for:

1. Creating an account and signing in.
2. Uploading a text-based PDF as study material.
3. Asking questions using the uploaded material as context.
4. Reviewing answers alongside source filename and page citations.
5. Generating quizzes, flashcards, and a seven-day study roadmap.
6. Tracking quiz attempts and basic learning statistics.
7. Preparing a teacher-focused lesson plan from the selected material.

The application scopes document and learning-event queries to the authenticated user.

## Key capabilities

### Document-based study
- Upload PDF documents.
- Validate the PDF file signature, file size, page count, and readable text.
- Extract text and split it into page-aware chunks.
- Store document metadata and track indexing status.
- Retry vector indexing when an upload is saved but indexing fails.

**Current PDF scope:** selectable text is supported. Scanned PDFs that require OCR are not supported.

### Ask questions with retrieval
- Retrieve relevant passages from the learner's uploaded documents.
- Use semantic search with Sentence Transformers and ChromaDB.
- Fall back to lexical retrieval when vector search is unavailable.
- Return source filename and page information with retrieved context.
- Use an optional language model to synthesize a tutor-style answer.

When no LLM is configured or generation is unavailable, the API can return relevant retrieved passages in retrieval-demo mode.

### Learning content generation
From uploaded study material, the backend provides endpoints for:
- Multiple-choice quizzes with answer and explanation fields.
- Flashcards for active recall.
- A seven-day learning roadmap.
- Teacher-oriented lesson-plan and worksheet content.

Generated content can fall back to simpler locally generated content when LLM generation is unavailable. Review generated material for accuracy before using it for assessment or instruction.

### Accounts and learning analytics
- Registration and login using JWT bearer authentication.
- Password hashing with PBKDF2.
- User-scoped document and quiz-event queries.
- Quiz-result recording.
- Basic analytics including document count, quiz attempts, questions answered, and accuracy.

## How it works

### 1. Upload and extract
The frontend sends a PDF to the FastAPI upload endpoint. The backend checks the file type signature, size, page count, and whether selectable text can be extracted. It then saves the file and document metadata.

### 2. Chunk and index
Extracted page text is divided into chunks while retaining page information. The vector-store layer indexes chunks using ChromaDB and embeddings from Sentence Transformers. The document status records whether indexing succeeded or failed.

### 3. Retrieve relevant context
When a learner asks a question, the API searches only the documents owned by that authenticated user. It retrieves a small set of relevant passages and retains their filenames and page numbers for source context.

### 4. Generate or display an answer
When an LLM provider is configured, retrieved passages are sent as context for a tutor-style response. The prompt instructs the model to rely on the supplied excerpts and cite source pages. Without a working LLM configuration, the API returns retrieved passages as a demonstration fallback.

### 5. Create study resources and record results
Quiz, flashcard, roadmap, and lesson-plan endpoints use the selected user's document text. Quiz results are stored as study events and used by the analytics endpoint.

## Architecture

```text
                  Learner / Teacher
                         |
                         v
              Next.js 15 + React 19
                 Web Frontend
                         |
                  HTTP / JSON API
                         |
                         v
                  FastAPI Backend
                  /      |       \
                 /       |        \
           Auth API   Study API   Generation API
              |          |             |
              v          v             v
          JWT + DB   PDF Processing   Optional LLM
                         |
                   Text Extraction
                         |
                    Text Chunks
                         |
                         v
                Retrieval / Vector Store
                 ChromaDB + Embeddings
                         |
                  Retrieved passages
                         |
                         v
                Grounded response context

          SQLAlchemy persistence (SQLite by default)
          File storage for uploaded PDFs
          Basic quiz-event analytics
```

**Persistence:** SQLAlchemy is used for relational application data. SQLite is the default database configuration. Uploaded files are stored on the backend filesystem, and ChromaDB stores vector-index data separately.

**Redis:** The current Docker Compose file defines a Redis service, but the current application flow does not depend on Redis for its core features. Its presence in Compose should not be interpreted as proof that background jobs or caching are implemented.

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript |
| Backend API | Python 3.11+, FastAPI, Uvicorn |
| PDF processing | PyMuPDF |
| Retrieval | Sentence Transformers, ChromaDB, lexical fallback |
| Database layer | SQLAlchemy |
| Default database | SQLite |
| Authentication | JWT bearer tokens, PBKDF2 password hashing |
| Optional LLM providers | Groq-compatible API or Gemini configuration |
| Containerization | Docker, Docker Compose |
| CI | GitHub Actions, pytest, Next.js production build |

## Repository structure

```text
learnpilot-ai/
├── .github/
│   └── workflows/
│       └── ci.yml
├── backend/
│   ├── app/
│   │   ├── ai.py
│   │   ├── auth.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   ├── security.py
│   │   └── vector_store.py
│   ├── tests/
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
├── frontend/
│   ├── app/
│   ├── public/
│   ├── package.json
│   └── .env.local.example
├── docker-compose.yml
└── README.md
```

Some generated, local, or runtime files are intentionally not included in the repository. Uploaded PDFs, local databases, vector-store data, virtual environments, and environment files should remain local.

## Getting started

### Prerequisites

Install the following before starting:

- Git
- Python 3.11
- Node.js 20 or later
- npm
- (Optional) Docker Desktop with Docker Compose

### 1. Clone the repository

```powershell
git clone https://github.com/Kushagrarai09/learnpilot-ai.git
cd learnpilot-ai
```

### 2. Configure and run the backend

From the repository root:

```powershell
cd backend
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
```

Open `backend/.env` and set a strong, random `JWT_SECRET`. Keep the secret private.

Start the API:

```powershell
uvicorn app.main:app --reload --port 8000
```

The backend will be available at:

- API base: http://localhost:8000
- Interactive API docs: http://localhost:8000/docs
- Health check: http://localhost:8000/api/health

### 3. Configure and run the frontend

Open a second PowerShell terminal at the repository root:

```powershell
cd frontend
npm install
Copy-Item .env.local.example .env.local
npm run dev
```

The example frontend environment file points to the local API:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Open http://localhost:3000 in your browser. Register an account and upload a text-based PDF to begin.

## Environment configuration

### Backend: `backend/.env`

Start from `backend/.env.example`. Important settings include:

| Variable | Purpose |
|---|---|
| `JWT_SECRET` | Secret used to sign access tokens. Replace the example value. |
| `DATABASE_URL` | SQLAlchemy database connection; SQLite is the default. |
| `CORS_ORIGINS` | Comma-separated allowed frontend origins. |
| `LLM_PROVIDER` | LLM provider selection; use `none` for retrieval-demo mode. |
| `LLM_API_KEY` | API key for the configured LLM provider. |
| `LLM_MODEL` | Model name used by the provider. |
| `LLM_BASE_URL` | Base URL for a compatible API provider. |
| `UPLOAD_DIR` | Local directory for uploaded PDFs. |
| `MAX_UPLOAD_MB` | Maximum accepted PDF file size. |
| `MAX_PDF_PAGES` | Maximum accepted PDF page count. |

The application can run without an LLM key in retrieval-demo mode. To configure a Groq-compatible provider, set the provider, key, model, and base URL according to your account and chosen model. Gemini can also be configured using the provider settings supported by the backend.

### Frontend: `frontend/.env.local`

Set:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

For a deployed frontend, this value must point to the publicly reachable backend API URL. Do not use a Docker-only service hostname for a browser-side API URL.

## API overview

The backend exposes the following main routes:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Health status and LLM configuration indicator |
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate and receive a JWT |
| GET | `/api/auth/me` | Get the current authenticated user |
| GET | `/api/documents` | List the current user's documents |
| POST | `/api/documents/upload` | Upload and index a PDF |
| POST | `/api/documents/{id}/retry-index` | Retry indexing for an owned document |
| DELETE | `/api/documents/{id}` | Delete an owned document |
| POST | `/api/chat` | Ask a question grounded in selected documents |
| POST | `/api/quiz` | Generate quiz questions |
| POST | `/api/flashcards` | Generate flashcards |
| POST | `/api/roadmap` | Generate a seven-day learning roadmap |
| POST | `/api/teacher/lesson-plan` | Generate lesson-plan content |
| POST | `/api/events/quiz-result` | Save a quiz result |
| GET | `/api/analytics` | Retrieve current user's learning statistics |

See the interactive Swagger documentation at http://localhost:8000/docs for request schemas and response details.

## Testing

### Backend tests

From the repository root:

```powershell
cd backend
pip install -r requirements.txt
pytest -q
```

### Frontend production build

From the repository root:

```powershell
cd frontend
npm install
npm run build
```

### Continuous integration

The GitHub Actions workflow in `.github/workflows/ci.yml` runs backend tests and a frontend production build on pushes and pull requests targeting `main`.

## Docker setup

A root-level `docker-compose.yml` is included. It currently defines:
- An `api` service built from `backend/Dockerfile`, exposed on port `8000`.
- A `redis` service exposed on port `6379`.

Before starting Compose, create the backend environment file:

```powershell
Copy-Item .\backend\.env.example .\backend\.env
New-Item -ItemType Directory -Force .\backend\uploads
```

Review `backend/.env` and replace the development JWT secret. Then run from the repository root:

```powershell
docker compose config
docker compose up --build -d
docker compose ps
docker compose logs -f api
```

The current Compose configuration does **not** define a frontend service. Run the Next.js frontend separately using the frontend instructions above. The Compose file also mounts the SQLite database file and uploads directory; preserve these paths when maintaining local data.

## Known limitations

This is an MVP and has not been presented as a production-ready platform. Current limitations include:

- OCR for scanned/image-only PDFs is not implemented.
- Formal Alembic schema migrations are not implemented. SQLAlchemy table creation does not upgrade existing table schemas; back up existing databases and use a deliberate migration or a fresh development database when schemas change.
- Document indexing and retry run synchronously in the API request path; a background worker/queue workflow is not implemented in the current application flow.
- Redis is declared in Docker Compose but is not integrated into the main application workflow.
- Token refresh and server-side token revocation are not implemented.
- Email verification and password reset flows are not implemented.
- Production monitoring, centralized logs, and a hardened deployment/secrets strategy are not implemented.
- Uploaded files and vector data require deliberate persistent storage and backup configuration for deployment.
- The frontend stores the access token in browser local storage; review the security trade-offs before production use.
- LLM-generated explanations and learning materials may be inaccurate and should be reviewed.

## Potential next steps

Possible areas for future development:

- Add Alembic migrations and support a production database such as PostgreSQL.
- Move PDF ingestion and indexing into background workers with retry handling.
- Add OCR support for scanned PDFs.
- Improve retrieval with hybrid search, reranking, citation verification, and RAG evaluation.
- Add spaced repetition, learner history, topic mastery, and adaptive difficulty.
- Improve authentication with token lifecycle controls, email verification, and password recovery.
- Add structured logging, metrics, monitoring, backups, and deployment documentation.

## Security notes

- Never commit `.env` files, API keys, passwords, JWT secrets, uploaded personal documents, or local database files.
- Use a unique, high-entropy `JWT_SECRET` outside local demonstrations.
- Restrict CORS origins to the frontend domains you operate.
- Do not expose database or internal service ports publicly in a deployment.
- Treat user-uploaded study material and LLM output as untrusted input.
- Review the authentication and file-storage design before handling real user data.

## License

No license has been specified in this repository yet. Unless and until a license is added, standard copyright restrictions apply; do not assume the code is open for unrestricted reuse.

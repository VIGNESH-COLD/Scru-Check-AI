<div align="center">
  <img src="frontend/public/logo.svg" alt="ScruCheck AI Logo" width="280" />
  <h1>ScruCheck AI</h1>
  <p><strong>Automated Institutional Question Paper Scrutiny and Hybrid RAG Platform</strong></p>
  <p>Built for Anna University examination patterns (<code>CAT-1</code>, <code>CAT-2</code>, <code>CAT-3</code>, and <code>University</code>)</p>
</div>

---

## Live Deployment

- **Frontend (Cloudflare Pages):** https://scru-check-ai.pages.dev/
- **Backend API (Hugging Face Spaces):** https://hero1224-scrucheck-api.hf.space
- **Database (Neon PostgreSQL 16 + pgvector):** Cloud-hosted vector store for syllabus chunk ingestion and semantic retrieval.

---

## Screenshots

### Light Mode & Dark Mode (Pattern Selection & Document Upload)

| Light Mode (Mint Paper) | Dark Mode (Pure Black Obsidian) |
| :---: | :---: |
| <img src="docs/screenshots/dashboard-light.png" alt="ScruCheck AI Light Mode Dashboard" width="100%" /> | <img src="docs/screenshots/dashboard-dark.png" alt="ScruCheck AI Dark Mode Dashboard" width="100%" /> |

### Unified 7-Criteria Scrutiny Overview & All-Criteria Health Chart

<img src="docs/screenshots/scrutiny-overview.png" alt="ScruCheck AI Scrutiny Overview and All-Criteria Health Chart" width="100%" />

### Syllabus Coverage & Bloom's Taxonomy Analytics

| Syllabus Alignment & Coverage Pie Chart | Bloom's Target vs. Actual & A1–C2 Breakdown |
| :---: | :---: |
| <img src="docs/screenshots/syllabus-coverage.png" alt="Syllabus Alignment and Unit Coverage Pie Chart" width="100%" /> | <img src="docs/screenshots/blooms-analysis.png" alt="Bloom's Taxonomy Distribution and Level Breakdown" width="100%" /> |

### Mobile Responsive View

<div align="center">
  <img src="docs/screenshots/mobile-view.png" alt="ScruCheck AI Mobile Responsive Scrutiny View" width="320" />
</div>

---

## Core Scrutiny Capabilities

ScruCheck AI requires both a Question Paper (`.pdf` / `.docx`) and a Syllabus document (`.pdf` / `.docx`) and evaluates compliance across 7 weighted criteria:

1. **Format Compliance (15%)** — Validates question counts, part formulas, maximum marks, duration, and regulation codes against `CAT-1`, `CAT-2`, `CAT-3`, and `University` templates.
2. **Mandatory Exam Details (10%)** — Checks 8 institutional header fields (Course Code, Course Title, Programme, Branch, Semester, Exam Date / Month & Year, Duration, and Maximum Marks) with `Auto`, `2023`, and `2021` regulation enforcement.
3. **Hybrid RAG Syllabus Alignment (20%)** — Ingests syllabus units with `all-MiniLM-L6-v2` (384-dim) embeddings into `pgvector` (or local `simple` fallback), maps questions to prescribed units/topics, and visualizes unit coverage via bar and donut charts.
4. **Mark & Time Distribution (15%)** — Verifies Part A monolithic rules, Part B/C subdivision limits, and subdivision mark arithmetic.
5. **Bloom's Taxonomy (15%)** — Evaluates cognitive levels (`A1–C2`), checks `Either / Or` choice parity, and tracks UG target distribution (`Category A / B / C`) with Target vs. Actual and level breakdown charts.
6. **Grammar & Clarity Review (15%)** — Flags spelling, grammar, punctuation, and clarity issues with technical whitelist awareness and suggested revisions.
7. **Repetition Risk (10%)** — Detects duplicate and high-similarity questions across the paper.
8. **Overview & PDF Report Export** — Displays a unified 7-criteria weighted compliance score, interactive All-Criteria Health Chart, Unified Scrutiny Punchlist with `Show Flagged Only` filtering, and downloadable ReportLab PDF audit reports (`/api/v1/reports/download-pdf`).

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS 4, TanStack React Query, Recharts, Lucide React, Radix UI |
| **Backend** | Python 3.12, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2, Alembic |
| **Database / Vector Store** | PostgreSQL 16 + `pgvector` (`asyncpg` / `psycopg`), with local `simple` fallback |
| **Embeddings & Document Parsing** | `sentence-transformers` (`all-MiniLM-L6-v2`), `llama-index-core`, PyMuPDF (`pymupdf`), `python-docx`, `pytesseract` |
| **LLM Providers** | Groq / Google Gemini (with automatic fallback and local heuristic fallback) |
| **Reporting** | ReportLab (`reportlab>=5.1.0`) |
| **Deployment** | Cloudflare Pages (Frontend), Hugging Face Spaces Docker + Gradio passthrough (Backend), Neon (Database) |

---

## Repository Structure

```text
Scru-Check-AI/
├── backend/
│   ├── app/
│   │   ├── core/            # Settings (config.py) and database/vector configuration
│   │   ├── services/        # Scrutiny, Hybrid RAG, Bloom's, Grammar, Repetition, and PDF services
│   │   └── main.py          # FastAPI application and /api/v1/* endpoints
│   ├── patterns/            # Question paper pattern definitions (CAT-1, CAT-2, CAT-3, University)
│   ├── format_compliance.py # Format checker and unified 7-criteria weighted score calculator
│   ├── regulation.py        # Institutional regulation year validation
│   ├── Dockerfile           # Production container for Hugging Face Spaces
│   ├── packages.txt         # System packages for container builds
│   ├── pyproject.toml       # Python dependencies (uv / pip)
│   ├── requirements.txt     # Exported requirements for Docker/Spaces
│   └── server.py            # Gradio + FastAPI passthrough entrypoint (port 7860)
├── docs/
│   └── screenshots/         # Application UI screenshots (light, dark, overview, charts, mobile)
├── frontend/
│   ├── public/
│   │   ├── favicon.svg      # Monochrome capsule tab icon
│   │   └── logo.svg         # Official Monochrome Capsule Frame wordmark logo
│   ├── src/
│   │   ├── App.tsx          # Single-page scrutiny dashboard, uploaders, sticky criteria nav, PDF export
│   │   └── index.css        # Mint Paper light & Pure Black dark mode tokens
│   ├── index.html
│   ├── package.json
│   └── vite.config.ts
├── docker-compose.yml       # Optional local PostgreSQL + pgvector service
├── neon.ts                  # Neon database helper/configuration
├── SECURITY.md              # Security guidelines and secret handling
└── README.md
```

---

## Local Development

### Prerequisites

- **Python 3.12+** (with `uv` or `venv`)
- **Node.js 20+** and `npm`
- **PostgreSQL 16 with `pgvector`** (Neon cloud `DATABASE_URL` or local Docker container)

### 1. Environment Configuration

Configure `backend/.env` (or `.env.local` at the repository root) without committing secrets:

```env
ENVIRONMENT="development"
ENABLE_API_DOCS="true"
VECTOR_STORE_BACKEND="pgvector"
POSTGRES_URL="postgresql+asyncpg://<user>:<password>@<host>/<db>"
LLM_PROVIDER="groq"
GROQ_API_KEY="your_groq_api_key"
FALLBACK_LLM_PROVIDER="gemini"
GEMINI_API_KEY="your_gemini_api_key"
BACKEND_CORS_ORIGINS="http://localhost:5173,http://127.0.0.1:5173"
```

For the frontend (`frontend/.env.local`):

```env
VITE_API_URL="http://127.0.0.1:8000/api/v1"
```

### 2. Optional Local Database (Docker)

```powershell
docker compose up -d postgres
```

### 3. Start the Backend

```powershell
cd C:\Users\vigne\Desktop\Scru-Check-AI\backend
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

> **Note (Windows `uv`):** If `.\.venv\Scripts\uvicorn` fails with `uv trampoline failed to canonicalize script path` after moving the project folder, invoke Uvicorn via `.\.venv\Scripts\python.exe -m uvicorn ...` or recreate the virtual environment (`Remove-Item .venv -Recurse -Force; uv sync`).

Backend health check: `http://127.0.0.1:8000/healthz`

### 4. Start the Frontend

```powershell
cd C:\Users\vigne\Desktop\Scru-Check-AI\frontend
npm install
npm run dev
```

Frontend local URL: `http://localhost:5173`

### 5. Production Frontend Build

```powershell
cd C:\Users\vigne\Desktop\Scru-Check-AI\frontend
npm run build
```

---

## Key API Endpoints

- `GET /healthz` — Service and vector/LLM readiness check
- `GET /api/v1/scrutiny/patterns` — Supported question paper patterns
- `POST /api/v1/scrutiny/check-format` — Full 7-criteria question paper + syllabus scrutiny check
- `POST /api/v1/scrutiny/extract-syllabus` — Syllabus text extraction
- `POST /api/v1/scrutiny/check-regulation` — Mandatory exam details & regulation validation
- `POST /api/v1/syllabus/ingest` — Chunk and embed syllabus into vector store
- `POST /api/v1/syllabus/retrieve` — Semantic retrieval from ingested syllabus
- `POST /api/v1/syllabus/map-questions` — Map questions against syllabus units/topics
- `POST /api/v1/scrutiny/check-mark-distribution` — Mark totals and subdivision arithmetic
- `POST /api/v1/scrutiny/check-blooms-taxonomy` — Bloom's K1–K6 classification & OR-choice parity
- `POST /api/v1/scrutiny/check-grammar` — Grammar and clarity analysis
- `POST /api/v1/scrutiny/check-repetition-risk` — Cross-question repetition detection
- `POST /api/v1/reports/download-pdf` — Generate and download PDF scrutiny report

<div align="center">

<img src="docs/assets/landtrace-banner.jpg" alt="LandTrace AI — Geospatial Land Intelligence Banner" width="100%" />

<br />

# 🛰️ LandTrace AI

### AI-Powered Geospatial Land Intelligence, Multilingual Document OCR & Cadastral Verification Platform

*Digitizing land records, validating parcel geometry with PostGIS, detecting duplicates safely, and delivering privacy-first English & Tamil AI guidance.*

<br />

[![Live App](https://img.shields.io/badge/Live%20Demo-Vercel-059669?style=for-the-badge&logo=vercel&logoColor=white)](https://landtrace-ai.vercel.app)
[![Backend API](https://img.shields.io/badge/API-FastAPI%20v0.6.0-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://landtrace-ai-backend.onrender.com/docs)
[![React](https://img.shields.io/badge/Frontend-React%2018%20%2B%20TS-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](frontend/package.json)
[![PostgreSQL + PostGIS](https://img.shields.io/badge/Database-PostGIS%203.3.7-336791?style=for-the-badge&logo=postgresql&logoColor=white)](docs/DATABASE_SCHEMA.md)
[![Pytest](https://img.shields.io/badge/Pytest-24%20Passed-16a34a?style=for-the-badge&logo=pytest&logoColor=white)](docs/TESTING.md)
[![Vitest](https://img.shields.io/badge/Vitest-23%20Passed-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)](docs/TESTING.md)

<br />

[**Live Application**](https://landtrace-ai.vercel.app) · [**Swagger API Docs**](https://landtrace-ai-backend.onrender.com/docs) · [**Architecture**](docs/ARCHITECTURE.md) · [**API Reference**](docs/API_DOCUMENTATION.md) · [**Database Schema**](docs/DATABASE_SCHEMA.md) · [**Deployment Guide**](docs/DEPLOYMENT.md)

</div>

---

## 📑 Table of Contents

| | | |
|---|---|---|
| [1. Project Overview](#-1-project-overview) | [10. Technology Stack](#-10-technology-stack) | [19. API Documentation](#-19-api-documentation) |
| [2. Problem Statement](#-2-problem-statement) | [11. System Architecture](#-11-system-architecture) | [20. Project Folder Structure](#-20-project-folder-structure) |
| [3. Proposed Solution](#-3-proposed-solution) | [12. Project Workflow](#-12-project-workflow) | [21. Usage Instructions](#-21-usage-instructions) |
| [4. Main Objectives](#-4-main-objectives) | [13. Application Screenshots](#-13-application-screenshots) | [22. Security Considerations](#-22-security-considerations) |
| [5. Key Features](#-5-key-features) | [14. Installation Instructions](#-14-installation-instructions) | [23. Limitations & Future Enhancements](#-23-limitations--future-enhancements) |
| [6. AI, ML & OCR Capabilities](#-6-ai-ml--ocr-capabilities) | [15. Environment Configuration](#-15-environment-configuration) | [24. Contributors](#-24-contributors) |
| [7. Role Governance](#-7-role-governance) | [16. Backend Setup](#-16-backend-setup) | [25. License](#-25-license) |
| [8. Testing & Verification](#-8-testing--verification) | [17. Frontend Setup](#-17-frontend-setup) | |
| [9. Deep-Dive Docs Index](#-9-deep-dive-docs-index) | [18. Database Configuration](#-18-database-configuration) | |

---

## 🌍 1. Project Overview

**LandTrace AI** (`v0.6.0`) is an industry-grade, full-stack **geospatial land intelligence, citizen record registry, and multilingual document verification platform** built with **React 18 + TypeScript + Vite**, **Python FastAPI**, and **PostgreSQL + PostGIS** (with automatic local SQLite fallback for offline development).

Designed around real Indian and Tamil Nadu land administration workflows (Patta, Chitta, Adangal, Sale Deeds, Encumbrance Certificates, and FMB sketches), LandTrace AI unites:

- **Geospatial Parcel Registration & GIS Explorer** (`EPSG:4326` / `SRID 4326` polygons, Leaflet map, dynamic UTM area calculation).
- **Multilingual Document OCR & Verification** (PyMuPDF + OpenCV preprocessing + Tesseract `tam+eng+hin` / RapidOCR ONNX fallback + 12-field human correction workspace).
- **Non-Destructive Duplicate Detection** (SHA-256 + `SequenceMatcher` pairwise document matching and safe record merging via `archived_merged`).
- **Role-Governed Review Workflow** (dedicated Citizen, Revenue Officer, and Administrator workspaces with immutable `audit_logs`).
- **Privacy-First Bilingual AI Land Assistant** (English & Tamil assistant isolating private user records strictly inside PostgreSQL and pairing optional `gemini-3.5-flash-lite` with a 7-source Offline RAG knowledge base).

> [!NOTE]
> LandTrace AI assists citizen record organization, spatial validation, and preliminary review only. OCR extractions, automated risk indicators, and AI Assistant responses **do not confer statutory land ownership** or replace official verification by Revenue, Survey, or Sub-Registrar authorities.

---

## ⚠️ 2. Problem Statement

Land diligence and record verification commonly rely on fragmented paper documents and disconnected spreadsheets, creating critical operational risks:

1. **Unstructured Bilingual Scans**: Patta, Chitta, Adangal, and Sale Deed scans are frequently skewed, low-contrast, noisy, and written across **Tamil, English, and Hindi**, making manual data entry slow and error-prone.
2. **Spatial & Boundary Blind Spots**: Flat tabular records cannot detect self-intersecting polygons, cross-parcel overlaps, or discrepancies between declared acreage and actual projected area.
3. **Hidden Duplicate Filings**: Identical or slightly modified deeds and survey entries are often uploaded multiple times without flagging conflicts or preserving historical audit trails.
4. **Data Privacy Risks with Generative AI**: Sending private property deeds blindly to external LLM APIs risks exposing personal ownership information.
5. **Lack of Explainable Review Trails**: Automated extraction mistakes can mislead reviewers if raw OCR output is not separated from human-verified fields and formal audit logs.

---

## 💡 3. Proposed Solution

| Operational Challenge | LandTrace AI Solution |
|---|---|
| Skewed, noisy bilingual land scans | PyMuPDF Unicode text extraction (or 200-DPI rasterization) + OpenCV EXIF/upscale/bilateral/CLAHE/Otsu deskew + Tesseract (`tam+eng+hin`) with RapidOCR ONNX fallback |
| Unreliable automated OCR output | Side-by-side binary preview + editable 12-field human review workspace preserving `original_ocr_value`, per-page confidence scores, and explicit non-legal disclaimers |
| Overlapping boundaries & area mismatches | Dual PostGIS (`ST_IsValid`, `ST_Overlaps`, `ST_Covers`, `ST_Distance`) & Shapely/PyProj dynamic UTM engine flagging `> 15%` area variance and `> 1.0 m²` overlaps |
| Duplicate uploads & survey filings | SHA-256 + `SequenceMatcher` pairwise matching and human-approved merge workflow archiving secondary records as `archived_merged` without erasing audit history |
| Privacy exposure on LLM queries | Strict privacy router executing personal parcel/document queries locally against PostgreSQL (`external_ai_received_private_data = false`), restricting Gemini/Offline RAG to general guidance |

---

## 🎯 4. Main Objectives

- **Digitize** multilingual land documents into structured, confidence-scored, human-editable fields.
- **Validate** parcel geometry mathematically using PostGIS / dynamic UTM projections and surface explainable topology issues.
- **Prevent** silent data loss with SHA-256 document hashing, duplicate review queues, and non-destructive archival merges.
- **Enforce** role-based access control (Citizen, Revenue Officer, Administrator) with Argon2id security, rotated refresh tokens, and immutable audit logging.
- **Assist** users in English and Tamil through a privacy-scoped AI assistant backed by verified government governance sources.

---

## ✨ 5. Key Features

<details open>
<summary><strong>Complete Verified Module Inventory (27 Frontend Routes · 12 FastAPI Routers · 24 Database Tables)</strong></summary>

| Domain | Modules & Capabilities |
|---|---|
| **Public & Onboarding** | Interactive landing showcase (`/`), role-aware registration (`/register`), Argon2id + JWT Sign In (`/login`), 2-step reset flow (`/forgot-password`), 9-step **How It Works** guide (`/how-it-works`) |
| **Role Dashboards** | Citizen Command Center (`/dashboard`), Citizen Portfolio & Provenance (`/citizen`), Revenue Officer Verification Queue (`/officer`), Administrator Control Center (`/admin`), Design System Telemetry Workbench (`/design-system`) |
| **Land Records & Merge** | Searchable registry (`/land-records`) with district/village/status filters, duplicate candidate scanner (`POST /api/v1/records/duplicates/scan`), and safe human merge (`confirm_distinct`, `dismiss`, `merge_into_primary`) |
| **Document Intelligence** | **9 sub-modules under `/documents/*`**: Multi-file Upload Center, Processing Job Monitor, Side-by-Side OCR Workspace & Inline Preview, Document Classification, 2–6 Document Comparison Matrix, Pairwise Duplicate Detection, Explainable Risk Analysis, Human Verification Workspace, and Verification Report / Download / Delete |
| **GIS & Spatial Tools** | Interactive Leaflet + OpenStreetMap GIS Explorer (`/gis-map`), server-aggregated Land Analytics with CSV/JSON export (`/analytics`), and **6-tab Spatial Workbench** (`/workbench`: boundary validation, GeoJSON import, distance calculation, point-in-polygon, polygon intersection, ambiguity-preserving document-to-parcel matching) |
| **AI Assistant & Support** | Bilingual EN/Tamil AI Assistant (`/assistant` + floating drawer), persistent Notification Alert Log (`/notifications`), and Profile & Language Settings (`/profile`) |

</details>

Full feature breakdown: [`docs/FEATURES.md`](docs/FEATURES.md)

---

## 🧠 6. AI, ML & OCR Capabilities

<div align="center">
  <img src="docs/architecture/ai-document-processing.png" alt="AI Document Processing & Privacy Architecture" width="100%" />
</div>

<br />

- **Hybrid Multilingual OCR Pipeline (`backend/app/services/ocr_service.py`)**
  - Extracts native Unicode text directly from digital PDFs via **PyMuPDF (`fitz`)** when `>= 15` characters are present.
  - Renders scanned PDFs at **200 DPI** and runs **OpenCV Headless** preprocessing: EXIF transpose, upscaling, bilateral denoising, CLAHE contrast enhancement, and Otsu affine deskewing.
  - Executes **Tesseract OCR (`tam+eng+hin`)** with automatic **RapidOCR (`rapidocr-onnxruntime`)** fallback and per-page confidence flagging.
- **Entity Extraction & Document Classification**
  - Extracts **12 structured land fields** (`survey_number`, `owner_name`, `village`, `land_extent`, etc.) with source page references and text evidence.
  - Rule-based classification across `patta`, `chitta`, `adangal`, `sale_deed`, `encumbrance_certificate`, `fmb_sketch`, `land_tax_receipt`, `other_land_document`, and `unknown_non_land` with confidence scores.
- **Duplicate & Risk Intelligence**
  - Flags `exact_duplicate` (matching SHA-256), `near_duplicate` (`>= 0.78`), and `potentially_related` (`>= 0.45`) document pairs.
  - Computes explainable risk indicators for low OCR confidence, missing registration references, unrecognized document types, duplicate flags, and parcel area variances.
- **Privacy-Scoped Bilingual AI Land Assistant (`gemini-3.5-flash-lite` + Offline RAG)**
  - Private account queries (`"my parcels"`, `"my documents"`) run strictly inside PostgreSQL and return `external_ai_received_private_data = false`.
  - Includes a deterministic Indian land area unit converter.
  - Pairs optional **Google Gemini (`gemini-3.5-flash-lite`)** with an automatic **7-source Offline RAG** fallback grounded in official portals (`eservices.tn.gov.in`, `tnreginet.gov.in`, `dolr.gov.in`).

---

## 👥 7. Role Governance

| Role | Access Scope |
|---|---|
| **Citizen (`citizen`)** | Registers parcels, uploads deeds/extracts, corrects OCR fields, uses GIS Explorer & Spatial Workbench, scans own records for duplicates, and consults the EN/Tamil AI Assistant. Default active role on self-registration. |
| **Revenue Officer (`revenue_officer`)** | Claims unassigned `VerificationRequest`s (`OfficerAssignment`), audits document comparisons, spatial overlaps, and risk flags, resolves duplicate matches, and records `approve` / `reject` / `request_correction` decisions. Requires Admin approval on signup. |
| **Administrator (`administrator`)** | Approves pending Officer/Admin requests (`PATCH /api/v1/admin/users/{id}/authorization`), monitors user directory and platform telemetry, deletes uploaded documents if needed, and audits immutable `audit_logs`. |

---

## ✅ 8. Testing & Verification

```powershell
# Backend test suite (from backend/)
.\.venv\Scripts\python.exe -m pytest -q

# Frontend type check, unit tests, and production build (from frontend/)
npx tsc -b
npm test -- --run
npm run build
```

| Suite | Coverage | Result |
|---|---|---|
| **Backend (`pytest`)** | 6 test suites (`test_phase01_foundation.py` .. `test_phase06_security_ai_spatial_merge.py`) | **24 / 24 passed** |
| **Frontend (`vitest`)** | 7 test suites (`designSystem.test.tsx` .. `redesignedWorkspace.test.tsx`) | **23 / 23 passed** |
| **TypeScript & Build** | `tsc -b && vite build` | **0 errors** |

Details: [`docs/TESTING.md`](docs/TESTING.md)

---

## 📚 9. Deep-Dive Docs Index

| Document | Description |
|---|---|
| [`docs/PROJECT_OVERVIEW.md`](docs/PROJECT_OVERVIEW.md) | Executive summary, problem statement & solution overview |
| [`docs/FEATURES.md`](docs/FEATURES.md) | Verified module-by-module feature catalog |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Cloud, compute, storage, and data-flow design |
| [`docs/API_DOCUMENTATION.md`](docs/API_DOCUMENTATION.md) | Complete REST API contract across all 12 routers |
| [`docs/DATABASE_SCHEMA.md`](docs/DATABASE_SCHEMA.md) | Full schema across 24 tables and 6 Alembic migrations |
| [`docs/SECURITY.md`](docs/SECURITY.md) | Argon2id, JWT rotation, upload safety & CORS controls |
| [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) | Vercel, Render Docker & Supabase production guide |
| [`docs/FREE_DEPLOYMENT_GUIDE.md`](docs/FREE_DEPLOYMENT_GUIDE.md) | Free-tier deployment checklist |
| [`docs/HOW_IT_WORKS.md`](docs/HOW_IT_WORKS.md) | End-to-end 9-step functional walkthrough |
| [`docs/SCREENSHOT_GUIDE.md`](docs/SCREENSHOT_GUIDE.md) | Capture policy, PII redaction & screenshot inventory |
| [`docs/TECH_STACK.md`](docs/TECH_STACK.md) | Detailed version & library reference |
| [`docs/TESTING.md`](docs/TESTING.md) | Automated & live browser verification summary |

---

## 🛠️ 10. Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React `18.3.1`, TypeScript `~5.6.2`, Vite `6.0.1`, React Router `6.28.0`, Tailwind CSS `3.4.15`, Leaflet `1.9.4`, Three.js `0.187.0`, Recharts `2.13.3`, Framer Motion `11.11.17`, Lucide React `0.460.0` |
| **Backend API** | Python `3.11+`, FastAPI, Uvicorn, Pydantic v2 & `pydantic-settings`, `python-multipart`, `httpx`, `boto3` |
| **Database & GIS** | PostgreSQL `16`, PostGIS `3.3.7` / `3.4`, SQLAlchemy `2.0`, GeoAlchemy2 `0.15`, Alembic `1.14`, `psycopg[binary]`, Shapely `2.0`, PyProj `3.6`, SQLite fallback (`WAL`) |
| **AI & OCR** | PyMuPDF (`fitz`), OpenCV Headless, Pillow, Tesseract OCR (`tam+eng+hin`), RapidOCR (`rapidocr-onnxruntime`), Google Gemini (`gemini-3.5-flash-lite`), Offline 7-source RAG |
| **Security** | `argon2-cffi`, `PyJWT` (`HS256`), SHA-256 token digests, CORS allowlist, security headers middleware, per-worker sliding rate limiter |
| **Cloud & CI/CD** | Vercel (`frontend/vercel.json`), Render Docker (`render.yaml`), Supabase PostgreSQL + S3 Storage, Docker Compose, Vitest, Pytest |

---

## 🏗️ 11. System Architecture

LandTrace AI decouples static edge delivery on **Vercel**, containerized API / OCR / GIS compute on **Render**, and ACID spatial + S3 object persistence on **Supabase**.

```mermaid
flowchart LR
    U[Citizen / Officer / Admin] --> FE[React 18 + Vite\nVercel Edge]
    FE -->|HTTPS + Bearer JWT| API[FastAPI v0.6.0\nRender Docker]
    API --> AUTH[Argon2id + HS256 JWT\nRate Limiter & Audit Logs]
    API --> OCR[PyMuPDF + OpenCV\nTesseract / RapidOCR]
    API --> GIS[PostGIS / Shapely + PyProj\nDynamic UTM Engine]
    API --> AI[Privacy Router\nLocal DB / Gemini / Offline RAG]
    API --> DB[(PostgreSQL + PostGIS\n24 Tables · Supabase)]
    API --> S3[(Supabase S3 Storage\nlandtrace-documents)]
```

<div align="center">
  <img src="docs/architecture/system-architecture.png" alt="LandTrace AI High-Level System Architecture" width="100%" />
</div>

---

## 🔄 12. Project Workflow

<div align="center">
  <img src="docs/architecture/application-workflow.png" alt="LandTrace AI Application & Governance Workflow" width="100%" />
</div>

1. **Authenticate**: Register as a Citizen (or request Officer/Admin verification) and sign in using Argon2id + HS256 JWT with rotated refresh tokens.
2. **Register Parcel**: Submit survey number, district/taluk/village hierarchy, acreage, and `EPSG:4326` WKT polygon geometry (auto-creating a linked `VerificationRequest`).
3. **Upload & Extract**: Stream PDF/image deeds (`<= 15 MB`) to Local or Supabase S3 storage, compute SHA-256 hashes, run OpenCV + Tesseract/RapidOCR, and review/edit the 12 extracted fields.
4. **Validate & Deduplicate**: Execute PostGIS/Shapely boundary validation, UTM area comparisons, cross-parcel overlap checks, GeoJSON import/export, and human-reviewed duplicate merges.
5. **Review & Consult AI**: Revenue Officers claim and record verification decisions; citizens query local holdings or Tamil Nadu / India land governance guidance in English or Tamil.

---

## 📸 13. Application Screenshots

All screenshots below are genuine captures from the live production deployment at **[landtrace-ai.vercel.app](https://landtrace-ai.vercel.app)** with personal identifiers masked for privacy. See [`docs/SCREENSHOT_GUIDE.md`](docs/SCREENSHOT_GUIDE.md) for the complete index and intentionally omitted role-restricted views.

### Public Onboarding & Authentication

| Landing Page (`/`) | Sign In (`/login`) |
|---|---|
| ![Landing Page](docs/screenshots/01_landing_page.png) | ![Login Page](docs/screenshots/02_login.png) |

| Role-Aware Registration (`/register`) | 9-Step How It Works (`/how-it-works`) |
|---|---|
| ![Registration Page](docs/screenshots/03_registration.png) | ![How It Works](docs/screenshots/04_how_it_works.png) |

### Citizen Workspace, Records & Document Intelligence

| Citizen Command Center (`/dashboard`) | Citizen Portfolio (`/citizen`) |
|---|---|
| ![Citizen Dashboard](docs/screenshots/05_citizen_dashboard.png) | ![Citizen Portfolio](docs/screenshots/06_citizen_portfolio.png) |

| Land Records & Duplicate Scan (`/land-records`) | Document Intelligence Upload (`/documents/upload`) |
|---|---|
| ![Land Records](docs/screenshots/07_land_records.png) | ![Document Upload](docs/screenshots/08_document_upload.png) |

### GIS Explorer, Spatial Workbench, Analytics & AI Assistant

| GIS Explorer (`/gis-map`) | Land Intelligence Analytics (`/analytics`) |
|---|---|
| ![GIS Explorer](docs/screenshots/09_gis_explorer.png) | ![Land Analytics](docs/screenshots/10_analytics.png) |

| Spatial Workbench (`/workbench`) | Bilingual AI Land Assistant (`/assistant`) |
|---|---|
| ![Spatial Workbench](docs/screenshots/11_spatial_workbench.png) | ![AI Assistant](docs/screenshots/12_ai_assistant.png) |

### Notifications, Settings & Mobile Responsiveness

| Notifications (`/notifications`) | Profile & Settings (`/profile`) |
|---|---|
| ![Notifications](docs/screenshots/13_notifications.png) | ![Profile & Settings](docs/screenshots/14_profile_settings.png) |

| Mobile Landing (`390×844`) | Mobile Sign In (`390×844`) |
|---|---|
| ![Mobile Landing](docs/screenshots/15_mobile_landing.png) | ![Mobile Login](docs/screenshots/16_mobile_login.png) |

---

## 📦 14. Installation Instructions

### Quick Start — Docker Compose (Recommended Full Stack with PostGIS)

```powershell
git clone https://github.com/nachiar187/LandTrace-AI.git
cd LandTraceAI
Copy-Item .env.example .env
docker compose up -d --build
```

- **Frontend:** `http://localhost:5173`
- **Backend API & Swagger UI:** `http://localhost:8000` · `http://localhost:8000/docs`
- **PostgreSQL + PostGIS:** `localhost:5432` (`landtrace`)

---

## ⚙️ 15. Environment Configuration

> [!IMPORTANT]
> Never commit `.env`, `backend/.env`, API keys, passwords, or `.sql` backups. Always replace placeholders with your own credentials.

| Scope | Variable | Example / Placeholder | Notes |
|---|---|---|---|
| **Backend (Prod)** | `DATABASE_URL` | `postgresql+psycopg://postgres.<ref>:<URL_ENCODED_PW>@<region>.pooler.supabase.com:5432/postgres?sslmode=require` | IPv4 Session Pooler URI; URL-encode `@` as `%40` |
| **Backend (Prod)** | `JWT_SECRET_KEY` | `<CRYPTO_RANDOM_64_CHAR_SECRET>` | Startup enforces `len >= 32` when `APP_ENV=production` |
| **Backend** | `APP_ENV` / `ALLOW_SQLITE_FALLBACK` / `ENABLE_DEMO_SEEDING` | `production` / `false` / `false` | Fail-closed PostGIS & zero demo seeding in prod |
| **Backend** | `CORS_ORIGINS` | `https://<your-vercel-app>.vercel.app` | Exact origin allowlist (`allow_credentials=True`) |
| **Backend (S3)** | `STORAGE_BACKEND` / `S3_BUCKET` / `S3_ENDPOINT_URL` / `S3_REGION` | `s3` / `landtrace-documents` / `https://<ref>.supabase.co/storage/v1/s3` / `ap-south-1` | Uses `local` (`LOCAL_STORAGE_DIR`) in local dev |
| **Backend (S3 Auth)** | `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` | `<SUPABASE_S3_KEY_ID>` / `<SUPABASE_S3_SECRET>` | Supabase Storage Settings → S3 Access Keys |
| **Backend (AI/OCR)** | `OCR_DEFAULT_LANGUAGES` / `GEMINI_MODEL` / `GEMINI_API_KEY` | `tam+eng+hin` / `gemini-3.5-flash-lite` / `<OPTIONAL_GEMINI_KEY>` | Falls back to Offline RAG when key is unset |
| **Frontend** | `VITE_API_BASE_URL` | `https://<your-render-service>.onrender.com` | Leave empty locally to proxy `/api` via Vite |
| **Frontend (Dev)** | `VITE_API_PROXY_TARGET` | `http://localhost:8000` | Docker Compose sets `http://backend:8000` |

---

## 🐍 16. Backend Setup

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

*If local PostgreSQL is stopped and `ALLOW_SQLITE_FALLBACK=true` is enabled in `.env`, the backend automatically falls back to `./data/landtrace_fallback.db`.*

---

## ⚛️ 17. Frontend Setup

```powershell
cd frontend
npm install
npm run dev
```

For production bundling:

```powershell
npx tsc -b && npm run build
```

---

## 🗄️ 18. Database Configuration

LandTrace AI manages **24 database tables** across **6 Alembic migrations** (`0001` .. `0006`) using SQLAlchemy `2.0` + GeoAlchemy2 `0.15` (`GeoGeometry(GEOMETRY, 4326)`).

<div align="center">
  <img src="docs/architecture/database-architecture.png" alt="LandTrace AI Database Architecture" width="100%" />
</div>

| Domain | Tables |
|---|---|
| **Identity & Governance** | `users`, `refresh_tokens`, `password_reset_tokens`, `notifications`, `audit_logs` |
| **Parcels & Verification** | `parcels`, `land_records`, `verification_requests`, `officer_assignments`, `land_record_duplicate_candidates` |
| **Document & OCR Pipeline** | `land_documents`, `document_processing_jobs`, `document_ocr_pages`, `extracted_land_fields`, `document_comparison_results`, `duplicate_matches`, `document_risk_indicators`, `document_review_history` |
| **Spatial & AI Memory** | `land_record_history`, `document_parcel_matches`, `spatial_validation_issues`, `spatial_risk_indicators`, `ai_conversations`, `ai_messages` |

Bootstrap PostGIS locally via [`infra/postgres/init-postgis.sql`](infra/postgres/init-postgis.sql), and manage backups with [`scripts/backup_database.ps1`](scripts/backup_database.ps1) / [`scripts/restore_database.ps1`](scripts/restore_database.ps1).

---

## 🔌 19. API Documentation

- **Interactive Swagger UI:** `https://landtrace-ai-backend.onrender.com/docs` (local: `http://localhost:8000/docs`)
- **OpenAPI Schema:** `/api/v1/openapi.json`
- **Full Reference:** [`docs/API_DOCUMENTATION.md`](docs/API_DOCUMENTATION.md)

| Router Prefix | Key Endpoints | Auth / Role |
|---|---|---|
| `/` & `/api/v1/health` | Root status, DB connectivity, PostGIS/SQLite mode & parcel count | Public |
| `/api/v1/auth` | `POST /register`, `/login`, `/refresh`, `/logout`, `/forgot-password`, `/reset-password` | Public / Refresh Token |
| `/api/v1/users` | `GET/PATCH /me`, `/officer/jurisdiction`, `/admin/pending-verifications`, `PATCH /admin/{id}/role` | Authenticated / RBAC |
| `/api/v1/citizen` | `/dashboard`, `GET/POST /records`, `/records/{id}/documents`, `/applications` | Citizen (owner-scoped) |
| `/api/v1/records` | Search, `GET/PATCH /{id}`, `POST /duplicates/scan`, `/duplicates/{id}/review` | Authenticated |
| `/api/v1/officer` | `/dashboard`, `/verifications`, `/{id}/claim`, `/{id}/decision` | Officer / Admin |
| `/api/v1/admin` | `/dashboard`, `/users`, `PATCH /users/{id}/authorization`, `/audit-logs` | Admin only |
| `/api/v1/documents` | `/capabilities`, `/upload`, `/compare`, `/{id}/process`, `/extracted-data`, `/preview`, `/download`, `/duplicates`, `/risk-analysis`, `/review`, `/report` | Authenticated (uploader/RBAC) |
| `/api/v1/gis` | `/parcels`, `/parcels/geojson`, `/spatial-validation`, `/document-matching`, `/risk-indicators`, `/analytics`, `/tools/distance`, `/tools/point-in-polygon`, `/tools/intersection`, `/import/geojson` | Authenticated |
| `/api/v1/ai` | `/status`, `/sources`, `/conversations`, `POST /chat` | Authenticated |
| `/api/v1/notifications` | `GET /`, `PATCH /{id}/read`, `POST /read-all` | Authenticated |
| `/api/v1/parcels` | `GET /`, `POST /` baseline parcel telemetry | Authenticated |

---

## 📂 20. Project Folder Structure

```text
LandTraceAI/
├── backend/
│   ├── alembic/                  # Revisions 0001..0006 + Alembic env
│   ├── app/
│   │   ├── api/v1/               # 12 FastAPI v1 domain routers + deps
│   │   ├── core/                 # config.py, security.py, rate_limit.py, logging.py
│   │   ├── db/                   # session.py (PG+PostGIS / SQLite), types.py, init_db.py
│   │   ├── models/               # 10 SQLAlchemy / GeoAlchemy2 modules (24 tables)
│   │   ├── schemas/              # Pydantic v2 request/response contracts
│   │   ├── services/             # OCR, extraction, classification, GIS, S3, AI & RAG services
│   │   └── main.py               # FastAPI bootstrap, CORS & SecurityHeadersMiddleware
│   ├── tests/                    # 6 pytest suites (24 tests)
│   ├── Dockerfile                # python:3.11-slim + tesseract-ocr (tam/eng/hin) + libgeos-c1v5
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/           # assistant, dashboard, design-system, documents, geospatial, onboarding
│   │   ├── context/              # AuthContext.tsx (memory access token + refresh rotation)
│   │   ├── data/                 # indianRegions.ts
│   │   ├── hooks/                # useDocumentCatalog.ts
│   │   ├── layouts/              # AppShell.tsx, DashboardShell.tsx
│   │   ├── lib/                  # wktPreview.ts
│   │   ├── pages/                # 16 top-level pages + 9 pages/documents/* workspaces
│   │   ├── services/             # api.ts typed HTTP client
│   │   ├── styles/               # tokens.css, globals.css, components.css
│   │   ├── test/                 # 7 Vitest suites (23 tests)
│   │   └── App.tsx               # 27 client routes + RBAC guards
│   ├── Dockerfile
│   ├── package.json
│   ├── vercel.json               # SPA rewrite & security headers
│   └── vite.config.ts
├── docs/
│   ├── architecture/             # 4 architecture PNG diagrams
│   ├── assets/                   # README hero banner
│   ├── screenshots/              # 16 live Vercel captures (desktop + mobile, PII-redacted)
│   └── *.md                      # 12 technical documentation guides
├── infra/postgres/               # init-postgis.sql
├── scripts/                      # backup_database.ps1, restore_database.ps1
├── .env.example
├── .gitignore
├── docker-compose.yml
├── render.yaml
└── README.md
```

---

## 🧭 21. Usage Instructions

1. **Citizens**: Create an account → open `/citizen` to register a land holding with WKT coordinates → upload Patta/Chitta/Deed files in `/documents/upload` → review OCR fields in `/documents/review` → inspect boundaries in `/gis-map` or `/workbench` → ask questions in `/assistant`.
2. **Revenue Officers**: Sign in after Administrator approval → open `/officer` → filter pending verification requests → click **Claim** → inspect documents, overlaps & risk flags → submit **Approve**, **Request Correction**, or **Reject**.
3. **Administrators**: Open `/admin` → review pending Officer/Admin signups → approve/reject role authorizations → monitor platform metrics and immutable `audit_logs`.

---

## 🔒 22. Security Considerations

- **Password Hashing**: Argon2id (`time_cost=2, memory_cost=65536, parallelism=2`).
- **Session Rotation & Reuse Revocation**: 15-minute HS256 access JWT + single-use SHA-256 hashed refresh tokens; reusing a revoked token invalidates all active sessions for that user.
- **Role & Ownership Guards**: Strict self-registration citizen role, Officer/Admin approval gating, blocked self-demotion/deactivation, and owner checks on every document/record/conversation endpoint.
- **Upload & HTTP Hardening**: 15 MB stream cap, extension + magic-byte + structural PDF/image checks, path-traversal guards, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and strict `CORS_ORIGINS`.

Full details: [`docs/SECURITY.md`](docs/SECURITY.md)

---

## 🚀 23. Limitations & Future Enhancements

### Current Honest Limitations
- **No SMTP Provider Yet**: In production, password-reset tokens are generated and hashed server-side without returning tokens over HTTP (`dev_reset_token = null`); outbound email requires configuring an SMTP / transactional email provider.
- **Per-Worker Rate Limiting**: `core/rate_limit.py` tracks sliding-window counters in memory rather than a shared Redis store.
- **In-Memory Upload Reads**: `document_storage_service.py` reads uploaded bytes into memory during hashing, OCR, preview, and download (bounded by the 15 MB upload cap).
- **RapidOCR Fallback Languages**: When `tesseract-ocr` is unavailable on a host, RapidOCR handles Latin/CJK ONNX models and flags a missing Tesseract warning for Tamil/Devanagari traineddata.
- **Free-Tier Hosting Limits**: Render Free sleeps after 15 minutes idle (30–50s cold start, 512 MB RAM); Supabase Free auto-pauses after 7 days idle.

### Planned Enhancements
- Configure authenticated SMTP / transactional email delivery for production password resets and officer alerts.
- Back rate limiting and asynchronous OCR processing jobs with Redis + dedicated workers for large batch PDFs.
- Expand semantic vector search over verified Tamil Nadu / India revenue circulars.

---

## 👨‍💻 24. Contributors

- [**nachiar187**](https://github.com/nachiar187) — Repository Maintainer

---

## 📄 25. License

No open-source `LICENSE` file is currently present in this repository. All rights remain with the repository author unless a formal license file is added.

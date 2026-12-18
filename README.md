## 👋 Hi, I'm Aminul Islam


Senior Software Engineer with 10+ years of experience building enterprise applications, AI-powered solutions, and data engineering platforms. Passionate about AI integration, scalable architectures, enterprise software, and intelligent automation.

---

## 🛠 Tech Stack

### Backend
- Python
- Django
- FastAPI
- Flask
- REST APIs
- Node.js

### AI & LLM
- Ollama
- Groq
- LangGraph
- MCP (Model Context Protocol)
- AI Agents
- RAG / pgvector
- Pinecone (hybrid retrieval)
- PaddleOCR

### Data Engineering
- Kafka
- PySpark
- Spark SQL
- Polars
- Elasticsearch
- Data Lakes

### DevOps & Cloud
- Docker
- GitLab CI/CD
- AWS S3
- Redis
- Playwright / Chromium

### Databases
- PostgreSQL
- MySQL
- MariaDB
- Oracle

---

## ⭐ Featured Projects

### AI Search Assistant (AIChatAPI)
A conversational assistant for a multi-module that classifies each question and routes it to a self-correcting SQL agent, permission-filtered navigation, or session-aware recall. Built using LangGraph, Ollama, Django REST Framework, and MySQL.

📄 [Technical README →](ai-search-assistant/README.md)

### Intelligent Document Extraction Platform (Extraction Workbench)
A human-in-the-loop review tool for AI-extracted document data. A Flask API converts invoices and forms with MarkItDown and maps them onto a reference schema with a Groq-hosted LLM, while in-browser OCR (Tesseract.js) locates every value on the page so reviewers can confirm, correct, and submit verified JSON back to the host application.

💻 [GitHub Repo →](https://github.com/Aminul1993/Extraction-Workbench) · 📄 [In-house Django/Ollama version →](extraction-workbench/README.md)

### Pest Identification Platform
A multimodal AI diagnostic platform that lets field users photograph crop damage and receive a structured, expert-grade pest/disease diagnosis in seconds — combining color-agnostic background removal, content-aware multi-crop embedding, vision-LLM attribute extraction, and triple-signal confidence gating. Built on AWS Bedrock, OpenSearch, DynamoDB, and S3.

📄 [Technical README →](pest-identification-platform/README.md)

### HRMS Agent
A permission-aware conversational AI layer over an existing HRMS platform, letting employees check leave balances, apply for leave, and review team attendance in plain language instead of multi-step UI forms. Built with FastAPI, LangGraph, and Anthropic Claude, with fail-closed authorization and per-user permission-gated tools.

📄 [Technical README →](hrms-agent/README.md)

### AI Tender Eligibility Screening (Tender Processing)
An AI screening pipeline for a contractor's bid team. It downloads each public-sector tender's documents, reads every file (nested zips and scans included, with local-first OCR), indexes them in a per-tender Pinecone namespace with hybrid retrieval, and checks the company's eligibility criterion by criterion, alone and as JV lead, showing the calculation and source file behind every verdict. Built with FastAPI, Groq LLMs, Pinecone, PaddleOCR, and PostgreSQL.

📄 [Technical README →](tender-processing/README.md)

### Project Management System (PMS)
Version control, comparison, and audit for Microsoft Project schedules. Every upload, restore, and browser edit becomes an immutable version; any two revisions compare task by task on MS Project Unique IDs; and schedules open in the browser (Gantt, critical path) with light editing and MS Project-style recalculation, no desktop licence needed. Built with FastAPI, PostgreSQL, MPXJ (Java via JPype), and Docker.

📄 [Technical README →](project-management-system/README.md)

### Log-Parser
LangGraph + Ollama log analytics over millions of syslog records. A Polars engine runs deterministic error, anomaly, and outage detection, then specialist agents produce root-cause analysis, incident summaries, and recommended actions, backed by hybrid RAG over log patterns in PostgreSQL + pgvector. Built with FastAPI and Docker Compose.

💻 [GitHub Repo →](https://github.com/Aminul1993/Log-Parser)

### Researcher
A dynamic multi-agent research engine that designs a new team of 2–5 specialist agents for every task, routes work between them with a LangGraph supervisor, and streams each agent's contribution live over Server-Sent Events. Built with Flask, LangGraph, Groq, and vanilla JavaScript.

💻 [GitHub Repo →](https://github.com/Aminul1993/Researcher)

### SOL AI Platform
A healthcare-focused AI platform delivering conversational assistance and digital support experiences through LLM-powered interactions.

### Data Lake Analytics Platform
Kafka and PySpark-based large-scale data processing architecture supporting scalable analytics and operational intelligence.

> 🧪 Plus open-source automation, consumer, and creative builds: see [Open-Source Tools & Creative Builds](#-open-source-tools--creative-builds).

---

# 📘 Case Study 1: AI Search Assistant

> Internally implemented as the `AIChatAPI` module (`ai_module.views.AIChatAPI`).
> 📄 Full technical write-up: [ai-search-assistant/README.md](ai-search-assistant/README.md)

## Overview

The AI Search Assistant was developed to simplify information retrieval inside an Enterprise Project Management System. Instead of manually navigating modules or searching through menus, users can interact with the system using natural language.

---

## Business Problem

Enterprise users frequently struggle to:

- Locate information across multiple modules
- Identify the correct workflow or screen
- Retrieve project information quickly
- Understand module relationships

These challenges reduce productivity and increase onboarding efforts.

---

## Solution

The AI Search Assistant uses a multi-stage AI orchestration workflow to analyse user intent and determine the most appropriate action.

### Workflow

```text
User Query
    │
    ▼
decide_flow (LangGraph router)
    │
    ├── A · Database Query        → generate → self-check → run SQL
    │
    ├── B · Navigation / Knowledge → permission-filtered route match
    │                                  or domain knowledge answer
    │
    └── C · History Recall        → answer from rolling session summary
    │
    ▼
Persist turn + refresh session summary
    │
    ▼
Final Response
```

A single classifier decides, per question, whether it needs:

- A self-correcting, read-only SQL query against live project data
- A permission-filtered link to the right screen, or a general knowledge answer
- Recall of what was already discussed earlier in the same session

and routes the request accordingly, carrying context across the conversation via a per-session rolling summary.

---

## Key Features

### Intelligent Query Routing
A LangGraph decision graph classifies every question and routes it to a dedicated agent instead of relying on one monolithic prompt.

### Permission-Aware Navigation
Candidate screens are filtered against the asking user's own module, sub-module, and settings permissions *before* the LLM ever sees them — the model can't recommend a page the user isn't entitled to.

### Self-Correcting SQL Agent
Natural-language reporting questions become a generated SQL query that is reviewed and re-planned before it ever runs against live data.

### Session-Aware Memory
A rolling per-session summary lets the assistant answer "what did we discuss earlier" without replaying the full transcript.

---

## Technology Stack

```text
Python
Django
Django REST Framework
LangGraph
Ollama
MySQL
Knox Authentication
```

---

## Business Impact

- Faster information discovery
- Reduced navigation effort
- Improved user productivity
- Enhanced adoption of enterprise applications

---

# 📘 Case Study 2: Intelligent Document Extraction Platform

> 💻 GitHub repo: [Aminul1993/Extraction-Workbench](https://github.com/Aminul1993/Extraction-Workbench)
> 📄 Write-up of the original in-house Django/Ollama version: [extraction-workbench/README.md](extraction-workbench/README.md)

## Overview

The Intelligent Document Extraction Platform (Extraction Workbench) is a human-in-the-loop review tool for AI-extracted document data. A user uploads an invoice or form, an LLM maps it onto a reference schema, every extracted value is checked against the page, and the verified record is posted back to the application that opened the workbench.

---

## Business Challenge

Organisations often receive:

- Scanned invoices
- Purchase orders
- Vendor documents
- Image-based forms

Traditional OCR solutions struggle with:

- Variable layouts
- Poor image quality
- Missing labels
- Changing field positions

leading to manual intervention and data entry efforts. LLM extraction handles layout variation far better, but its output can't be trusted without a fast way to verify each value against the source document.

---

## Solution Architecture

```text
Document Upload (PDF / JPG / PNG)
        │
        ├── In-browser OCR (Tesseract.js) → text + word positions
        │
        └── Extraction API (Flask)        → MarkItDown → Groq LLM → schema-held JSON
        │
        ▼
Locate Each Extracted Value on the Page
        │
        ▼
Status Model (Confirmed · Needs a look · Not found)
        │
        ▼
Human Review & Correction (marker boxes + review rail)
        │
        ▼
Verified JSON → posted back to the parent application
```

OCR and extraction run in parallel. If the extraction API is unavailable, the page falls back to matching `label: value` lines in the in-browser OCR text, and every value found that way waits for a reviewer.

---

## Core Features

### Schema-Driven Extraction (One Schema File, Any Document Type)

The extraction target is a single reference schema that mirrors the backend serializer or model the data is saved to. The review UI builds its fields from the same schema the API extracts against, so the two always agree: top-level keys become review fields, and `nested` objects become repeatable line-item groups. Onboarding a new document type is a schema change, not new code.

The API holds the model's output to that schema: every field comes back as a string (empty when not found), every group as rows with exactly the group's keys, and anything outside the schema is dropped.

---

### OCR & Text Conversion

Extracts text from:

- PDFs
- Office documents (DOCX, XLSX, PPTX) and HTML
- Scanned files and mobile images

Server-side, MarkItDown normalizes each format into Markdown before LLM extraction. In the browser, Tesseract.js reads the page and locates each value's position, and "Re-read box" re-runs OCR on just the region of a moved or resized marker.

---

### LLM-Based Information Extraction

A Groq-hosted model (for example `openai/gpt-oss-120b`) transforms unstructured content into structured business data, with optional JSON Schema structured output for models that support it.

Example:

```json
{
  "invoice_no": "INV-1001",
  "invoice_date": "2026-08-01",
  "vendor_company_name": "ABC Industries",
  "construction_services": [
    { "description": "Drywall installation", "sq_ft": "1200", "price_per_sq_ft": "2.50", "total": "3000.00" }
  ]
}
```

---

### Human-in-the-Loop Validation

Allows users to:

- Confirm, edit, flag, or skip every value from a review rail (*To check*, *All*, *Done*)
- Drag and resize marker boxes onto the correct text with a mouse, finger, or pen
- Accept one-click suggestions when the OCR reading differs from the extracted value
- Review entirely from the keyboard

A value is confirmed automatically only when the page backs it up: read with high OCR confidence on a line that also carries a word of the field's label. A line-item row is confirmed only when every filled cell reads on the same line. Everything else waits for a reviewer.

---

### Secure Host Integration

The workbench opens as a popup from the host application and returns the verified record via `postMessage` to an exact target origin. Signed, expiring launch tokens, per-client rate limits, upload and document-size limits, and a Content Security Policy keep the API private to that application.

---

## Technology Stack

```text
Python
Flask
MarkItDown
Groq (LLM extraction)
JavaScript (ES modules, no build step)
Tesseract.js
pdf.js
Waitress
Playwright (end-to-end tests)
```

---

## Business Impact

- Reduced manual data entry
- Reviewer time focused on uncertain values, while page-backed values confirm automatically
- Fewer extraction errors reaching downstream systems
- Reusable extraction workflow across document types via a single schema file
- Keeps working when the AI service is down, via the in-browser OCR fallback

---

# 📘 Case Study 3: Pest Identification Platform

> 📄 Full technical write-up: [pest-identification-platform/README.md](pest-identification-platform/README.md)

## Overview

The Pest Identification Platform is a proof-of-concept AI-powered visual diagnostic system for tea and specialty-crop plantations. It lets anyone with a smartphone photograph a damaged leaf, stem, or fruit and receive, in seconds, a structured, expert-grade diagnosis — pest or disease identity, affected plant part, seasonal behavior, symptoms, and recommended treatment.

---

## Business Problem

Plantation crop-protection expertise is scarce and centralized in a handful of agronomists who cannot be present on every estate, so diagnosis latency is bound by expert availability rather than damage-detection speed. Real-world field photos — arbitrary angles, variable lighting, unmarked diagnostic regions — defeat naïve, whole-image similarity matching, and existing digital tools only work by exact filename or catalog lookup, which is useless to someone who doesn't already know what they're looking at.

---

## Solution

The platform layers four complementary AI techniques into a single pipeline rather than relying on any one in isolation.

### Workflow

```text
Photo Upload
    │
    ▼
Color-Agnostic Background Removal
    │
    ▼
Content-Aware 5-Crop Variant Generation
    │
    ▼
Titan Multimodal Embeddings → OpenSearch k-NN Search
    │
    ▼
Vision-LLM Structured Attribute Extraction
    │
    ▼
LLM Evaluator — Triple-Signal Confidence Gate
    │
    ├── Confident  → Structured diagnosis + matched region
    │
    └── Unconfident → Honest "unidentified" + queued for expert review
```

A result is only returned as a confident match when the evaluator's confidence, an explicit match against the admin's verified description, and the candidate's raw similarity all agree — otherwise the system honestly reports "unidentified" and queues the case for human review, pre-enriched with the AI's own best-effort guess.

---

## Key Features

### Color-Agnostic Background Removal
Strips soil, grass, hands, and surfaces from the frame before embedding — deliberately avoiding a hue-based mask, since crop damage is itself often a color deviation from healthy tissue.

### Content-Aware Multi-Crop Embedding
Generates five crop variants per photo via edge-density scoring, so a diagnostic region anywhere in an unposed field photo is captured tightly instead of diluted inside one large frame.

### Vision-LLM Attribute Extraction
Extracts structured, plant-part-aware attributes — texture, lesion shape, color, description — adding a language-based signal that raw pixel similarity cannot provide.

### Triple-Signal Confidence Gating
Requires image similarity, evaluator confidence, and a match against the admin's fact-checked description to all agree before returning a confident result, with a deterministic numeric fallback if the evaluator is unavailable.

### Human-in-the-Loop Review Queue
Every unresolved case is queued for expert review and enriched in the background with an AI-suggested lead, turning every "we don't know" moment into a knowledge-base growth opportunity.

---

## Technology Stack

```text
Python
FastAPI
AWS Bedrock (Titan Multimodal Embeddings + vision LLM)
Amazon OpenSearch (k-NN)
DynamoDB
S3
rembg
```

---

## Business Impact

- First-pass diagnosis in seconds instead of days of expert-relay latency
- Targeted early-stage treatment instead of reactive, broad-spectrum spraying
- Expert time refocused on genuinely ambiguous cases
- A compounding, self-improving crop-protection knowledge asset

---

# 📘 Case Study 4: HRMS Agent

> 📄 Full technical write-up: [hrms-agent/README.md](hrms-agent/README.md)

## Overview

HRMS Agent replaces multi-step HRMS UI forms with a natural-language chat interface layered on top of the existing HRMS backend, letting employees check leave balances, apply for leave, and review team attendance by simply describing what they want — without HRMS Agent becoming a second source of truth for HR data.

---

## Business Problem

Routine HR tasks required navigating complex, multi-step UI forms, and HRMS exposed no conversational access path. Any new interface layer had to avoid duplicating HRMS's system of record, respect HRMS's individually-permissioned (not role-based) access model exactly, and integrate with the existing Angular frontend without a second login.

---

## Solution

HRMS Agent is a standalone FastAPI service that orchestrates a LangGraph tool-calling agent backed by Anthropic Claude, authenticating against HRMS and inheriting the user's exact permission set.

### Workflow

```text
User Login (HRMS credentials or SSO)
    │
    ▼
Fetch Permission Tree from HRMS (fail-closed)
    │
    ▼
Session Issued (HttpOnly token, 8h TTL)
    │
    ▼
LangGraph Agent Loop
    call_model → execute_tools → finish / force_final   (≤ 4 rounds)
    │
    ├── Read action        → Tool call → HRMS REST API → response
    │
    └── Mutating action     → Show payload → user confirms → execute → async audit log
    │
    ▼
Natural-Language Response
```

All HR data continues to live exclusively in HRMS's MySQL database; HRMS Agent stores only conversational and operational metadata — sessions, capabilities, chat history, and audit logs — in its own schema.

---

## Key Features

### LangGraph Tool-Calling Agent
An explicit `StateGraph` (`call_model → execute_tools → finish`), capped at 4 rounds, with a hallucination-detection module that retries when the model emits a tool call as plain text instead of a structured call.

### Permission-Based Tool Gating
Tools are assembled per user at login by exact alias matching against the user's live HRMS permission tree — the LLM can never see or call a tool the user isn't authorized to use.

### Fail-Closed Authorization
Login is blocked outright if the HRMS permission-list fetch fails, with no role fallback or approximation.

### Mutation Confirmation Gate
Every state-changing action (apply/cancel leave, approvals, regularization) shows the exact payload and waits for explicit user confirmation before executing.

### Async Audit Trail & Prompt Caching
Every mutation is logged asynchronously without adding latency, and the static system prompt is cached via Anthropic's prompt caching API, cutting input token cost by roughly 90% on cached turns.

---

## Technology Stack

```text
Python
FastAPI
LangChain / LangGraph
Anthropic Claude (Haiku / Sonnet)
httpx
PostgreSQL / MySQL
Pydantic v2
```

---

## Business Impact

- Reduced friction for routine HR self-service tasks
- No duplication of HRMS as the system of record
- Extensible foundation for future HR domains (payroll, appraisal)
- Lower, more predictable LLM inference cost via prompt caching
- Auditable, compliance-oriented operation with no added chat latency

---

# 📘 Case Study 5: AI Tender Eligibility Screening (Tender Processing)

> 📄 Full technical write-up: [tender-processing/README.md](tender-processing/README.md)

## Overview

Tender Processing is an AI screening tool for the bid team of an infrastructure contractor that bids on Indian public-sector works. It reads every document in a tender, checks the company profile against each eligibility criterion, and gives a verdict the team can verify in seconds, so the team reads only the tenders it can actually bid for.

---

## Business Problem

Each tender arrives as a zip of NITs, annexures, BOQs, and corrigenda, often scanned and nested, with the eligibility criteria buried inside and stated relative to other figures ("average turnover of 150% of the estimated cost"). Screening means:

- Reading hundreds of pages per tender, including scanned annexures
- Working out thresholds in mixed units (crore, lakh, rupees)
- Comparing each requirement with the company's own figures
- Repeating it for joint-venture terms, where the company may qualify as lead member

And the cost of error is lopsided: a wrong "not eligible" silently loses a real opportunity.

---

## Solution

A FastAPI pipeline reads and indexes every tender once, then has an LLM check the company criterion by criterion, with verdict rules built to never guess.

### Workflow

```text
Select Tenders (a batch, or the daily watchlist run)
    │
    ▼
Job Queue in PostgreSQL → worker takes a lease
    │
    ├── Index exists → re-check from the tender's namespace (1 LLM call)
    │
    └── New tender   → download → recursive unzip → MarkItDown
                       → PaddleOCR (vision LLM only for unsure / table pages)
                       → chunk · embed · upsert into the tender's Pinecone namespace
    │
    ▼
Retrieval (portal sources · whole qualification sections · adaptive hybrid search)
    │
    ▼
LLM Eligibility Check (alone + as JV lead · calculations and sources shown)
    │
    ▼
Verdict Guards → Eligible · Not Eligible · Requires Review
    │
    ▼
Bid Team Review → overrides reused by later checks · optional 5-agent deep analysis
```

An Eligible verdict is downgraded to Requires Review whenever a file couldn't be read or the model's own criteria table contradicts it, so an incomplete check never passes as eligible. Every Not Eligible names the failed criterion, its source file, and the figures compared.

---

## Key Features

### Per-Tender Vector Namespaces
Each tender's documents live in their own Pinecone namespace with a manifest, so re-checking a tender after a company-profile change takes one LLM call, and regenerating re-embeds only the files that changed.

### Hybrid, Hierarchical Retrieval
A custom sparse encoder matches rupee amounts, clause numbers, percentages, and financial years however they're written. Qualification sections picked by a small LLM are sent whole, and adaptive search sends 24% less text to the model.

### Local-First OCR with a Cost Budget
PaddleOCR reads scans locally for free; only uncertain and table pages go to a vision LLM, and a tender whose scans would exceed the OCR budget waits for approval instead of spending tokens.

### Safe Verdicts with the Working Shown
Fixed status rules (Met only when the profile states it, nothing inferred) make results repeatable, and every criterion shows its requirement, company figure, calculation, and source file.

### Human-in-the-Loop Learning & Deep Analysis
Status overrides by the bid team are offered to later tenders with the same requirement, and a five-agent deep analysis audits both the AI's result and the team's own overrides for confirmation bias.

---

## Technology Stack

```text
Python
FastAPI
Groq (gpt-oss-120b · gpt-oss-20b · Qwen vision)
LangChain
Pinecone (hybrid dense + sparse retrieval)
PaddleOCR / PyMuPDF
MarkItDown
PostgreSQL
```

---

## Business Impact

- Reading time spent only on tenders the company can bid for
- Every verdict checkable in seconds without opening the PDFs
- No opportunity lost to an incomplete reading
- Re-checks after a profile change in a single LLM call
- Unattended daily screening of the departments the team tracks

---

# 📘 Case Study 6: Project Management System (PMS)

> 📄 Full technical write-up: [project-management-system/README.md](project-management-system/README.md)

## Overview

The Project Management System (PMS) is a version-control and audit platform for a construction contractor's Microsoft Project schedules. It files every revision as an immutable version, shows exactly what changed between any two revisions, and opens schedules in the browser without an MS Project licence.

---

## Business Problem

Construction programmes are re-issued constantly as site conditions change, but on a shared drive each revision is just a file:

- Revisions can be overwritten or lost, with no official register
- Finding what moved between two revisions means comparing them by eye
- Opening a schedule needs an MS Project licence and a desktop install
- There's no record of who uploaded, restored, or changed a schedule, or when

---

## Solution

PMS reads each revision once, at upload, and stores the schedule as structured data alongside the original file, so history, comparison, viewing, and editing become fast operations on data.

### Workflow

```text
Upload .mpp / MS Project XML
    │
    ▼
Gates: type & signature · 100 MB · XXE block · SHA-256 · ClamAV (fails closed)
    │
    ▼
Parse once with MPXJ → normalised schedule snapshot
    │
    ▼
Row lock → duplicate check → next version number (never reused)
    │
    ▼
Write-once gzip storage + version + snapshot + audit row (one transaction)
    │
    ├── View    → outline · Gantt · critical path · resources · calendars
    ├── Compare → tasks · milestones · resources · allocations · dependencies
    ├── Restore → an old version filed as the next version
    └── Edit    → validate links → MS Project-style recalculation → new .xml version
```

Nothing ever overwrites a revision: restores and browser edits add new versions, and every state-changing action writes its audit record in the same database transaction as the change itself.

---

## Key Features

### Immutable, Audited Versions
Minor and major versions with write-once, gzip-compressed storage (about 10× smaller), byte-identical downloads with SHA-256 checksums, and an audit trail of every login, upload, download, restore, compare, edit, and export.

### Unique-ID Comparison
Revisions are compared on MS Project Unique IDs, so a renamed or re-ordered task shows as a modification, not as a deletion plus an addition. Diffs display side by side and export to CSV or JSON.

### Browser Schedule Viewer & Editor
Outline table, zoomable Gantt chart, critical path, milestones, resources, and calendars, plus light editing (dates, progress, tasks, predecessors) recalculated with MS Project's own scheduling rules and saved as a new version.

### Defense-in-Depth Security
Role-based access (Admin, Editor, Viewer) checked in routes and services, Argon2id passwords, rotating single-use refresh tokens, CSRF protection, a strict Content Security Policy, XXE-safe XML intake, and fail-closed virus scanning.

### Pluggable Storage & Clean Layering
Routers, services, and repositories with dependency injection; local disk, AWS S3, or Azure Blob storage behind one interface; and Docker Compose deployment with health probes.

---

## Technology Stack

```text
Python
FastAPI / Pydantic v2
PostgreSQL 16
SQLAlchemy 2 / Alembic
MPXJ (Java) via JPype
Jinja2 / Bootstrap 5 / Chart.js
Docker / Docker Compose
AWS S3 / Azure Blob Storage
```

---

## Business Impact

- One place for every revision, its full history, and what changed
- Schedules readable on any device, with no MS Project licence
- A record that holds up: no overwritten revisions and a complete audit trail
- Faster progress reviews with exportable, task-level diffs

---

# 📘 Case Study 7: Log-Parser

> 💻 GitHub repo: [Aminul1993/Log-Parser](https://github.com/Aminul1993/Log-Parser)

## Overview

Log-Parser turns raw syslog data into incidents, root causes, and recommended actions. Operators ask questions in plain English, such as "What are today's critical issues?" or "Why did errors spike on web-01?", and a LangGraph workflow of specialist agents answers them over millions of log records stored as Parquet.

---

## Business Problem

Infrastructure teams generate millions of syslog lines across hosts and processes. Finding the signal means:

- Searching high-volume, unstructured text by hand
- Manually correlating errors, restarts, and outages across hosts
- Telling scheduled spikes apart from genuine anomalies
- Reconstructing root cause after the incident is already over

Volume dashboards show *what* happened but not *why*, and LLM-only approaches can neither hold millions of rows in context nor guarantee repeatable results.

---

## Solution

Log-Parser pairs a fast, deterministic Polars analytics engine with a LangGraph workflow of specialised agents. Ollama-hosted LLMs are used only where language adds value, and every LLM step has a deterministic fallback.

### Workflow

```text
Natural-Language Question
    │
    ▼
Query Planner (rule match → LLM fallback, entities validated)
    │
    ├── Semantic search → hybrid RAG retrieval (pgvector + full-text)
    │
    ▼
Polars Loader (lazy scan · predicate pushdown · streaming)
    │
    ▼
Classification + Secret Redaction
    │
    ▼
Detection Agents
    ├── Error Detection    → severity rules + template mining
    ├── Anomaly Detection  → robust z-score vs. rolling median
    └── Correlation        → outages, process failures, host health
    │
    ▼
Root-Cause Analysis (Ollama · JSON-schema constrained output)
    │
    ▼
Incident Summary + Recommended Actions
    │
    ▼
Reports (executive summary · incident · RCA · host health)
```

Common phrasings are mapped to an intent by rules instantly; the LLM planner is consulted only when no rule matches, and any host or process it extracts is validated against the dataset, so hallucinated entities are rejected. Lighter questions such as "Summarize errors by host" skip the RCA, summary, and recommendation agents entirely.

---

## Key Features

### High-Throughput Polars Engine
Lazy scans, predicate pushdown, and streaming analyse all 1.46M rows of the bundled dataset in under a second once warm, and a streaming ingester converts 269 MB of raw syslog to Parquet in about 2 seconds.

### Multi-Agent LangGraph Workflow
Planning, loading, classification, error detection, anomaly detection, correlation, root-cause analysis, incident summaries, and recommendations each run as a dedicated agent, and the compiled graph is exposed live as a Mermaid diagram.

### Deterministic Detection Before LLM Reasoning
Critical errors, recurring patterns (template mining with IPs, IDs, and timestamps masked), service outages, process failures, per-host 0–100 health scores, and volume spikes are computed deterministically. Daily-recurring spikes are flagged as scheduled jobs rather than incidents.

### Resilient LLM Integration
Ollama calls use JSON-schema constrained outputs with a schema-repair retry and a circuit breaker, and every LLM step has a deterministic fallback, so analysis still completes when the model is unavailable.

### Hybrid RAG over Log Patterns
Log templates are indexed in PostgreSQL + pgvector and retrieved with combined vector and full-text search for semantic questions like "Find logs about SSM credential failures".

### Production-Ready API
FastAPI with async background jobs, API-key auth enforced in production, bounded job concurrency that answers `429 Retry-After` instead of running out of memory, secret and email redaction before any prompt or embedding, readiness probes, and 130+ tests including golden-master report snapshots.

---

## Technology Stack

```text
Python
FastAPI
LangGraph
Ollama (Llama 3.1 / Qwen / Mistral)
Polars
PostgreSQL / pgvector
RAG (hybrid vector + full-text retrieval)
Docker Compose
```

---

## Business Impact

- Sub-second analysis over millions of log records instead of manual searching
- Faster incident triage and root-cause analysis
- Fewer false alarms by separating scheduled spikes from genuine anomalies
- Repeatable results through deterministic fallbacks and golden-master tests
- Safe to run on sensitive logs, with redaction before any LLM or embedding call

---

# 📘 Case Study 8: Researcher

> 💻 GitHub repo: [Aminul1993/Researcher](https://github.com/Aminul1993/Researcher)

## Overview

Researcher is a dynamic multi-agent research engine that designs a new team of specialist AI agents for every task. A supervisor routes work between the agents, a finalizer merges their contributions into one answer, and every step streams to the browser live over Server-Sent Events.

---

## Business Problem

Single-prompt assistants handle complex, multi-step tasks poorly:

- One generalist prompt can't plan, research, code, and review equally well
- Hard-coded agent pipelines don't adapt to the shape of each task
- Long-running agent workflows are a black box with no visibility into progress
- Unbounded agent loops can run up cost and never return an answer

---

## Solution

Researcher generates a task-specific agent team on the fly with LangGraph, assigns each agent the model best suited to its skill, and streams the whole orchestration to the UI as it happens.

### Workflow

```text
Task
    │
    ▼
Team Designer (LLM) → 2–5 specialist agents, one skill each
    │                 (fallback team: Planner · Researcher · Coder · Reviewer)
    ▼
Supervisor · picks next agent + logs reason  ◄──┐
    │                                           │
    ├── Specialist Agent (model chosen by skill)┘
    │
    └── FINISH  (or 10-step / time budget reached)
    │
    ▼
Finalizer → merged Markdown answer
    │
    ▼
SSE Stream → start · team · routing · step · final · done
```

The supervisor only needs to route, so it reads the first and last 600 characters of long replies rather than the full transcript, and records why it chose each agent; the UI shows that reason next to every step. After 10 agent replies, or once the run's time budget is spent, routing stops and the finalizer answers with the work done so far, so every run ends with an answer.

---

## Key Features

### Dynamic Team Design
An LLM designer reads each task and creates 2–5 specialist agents, each with a name, a role prompt, and one skill (planning, research, coding, review, analysis, writing, or general), with a fixed fallback team if the design can't be used.

### Skill-Based Model Routing
Each agent runs on the model suited to its skill, so the coder, reviewer, and writer can all use different models, with automatic fallback to the default model when a role's model is rate-limited or refused.

### Live SSE Streaming & Workflow Graph
Team, routing decisions, agent steps, and the final answer stream as Server-Sent Events with keep-alives. A live JavaScript workflow graph lights up each node as it works and lists the execution path with per-step durations and the supervisor's reasoning.

### Bounded, Observable Execution
Step and time budgets, a concurrent-run cap that answers `429 Retry-After`, and a run ID on every log line with per-call latency and token counts make runs predictable and traceable.

### Secure by Default
Optional HTTP Basic login, a strict Content Security Policy with SRI-pinned CDN assets, DOMPurify-sanitized Markdown output, security headers, and request-size limits.

---

## Technology Stack

```text
Python
Flask
LangGraph
Groq (per-skill model routing)
JavaScript
Server-Sent Events (SSE)
Bootstrap 5
```

---

## Business Impact

- Higher-quality answers on complex tasks through specialist division of labour
- Full transparency into agent reasoning instead of black-box output
- Predictable cost and latency via step, time, and concurrency budgets
- Reusable orchestration core, available through the UI, a JSON API, or directly from Python

---

# 📘 Case Study 9: SOL AI Platform

## Overview

SOL is a digital healthcare platform designed to provide AI-powered conversational support through an always-available intelligent assistant. The platform integrates LLM technologies within a healthcare-oriented workflow to enhance user engagement and accessibility.

---

## Objectives

- Deliver 24×7 AI-driven assistance
- Improve digital engagement
- Provide responsive conversational experiences
- Support users through intelligent interactions

---

## Core Components

### Conversational AI Engine

Provides context-aware interactions using Ollama-hosted LLMs.

### Secure Backend Services

Built using Django and REST APIs to support scalable integrations.

### Modular Architecture

Designed for future enhancement and additional AI capabilities.

---

## Technology Stack

```text
Python
Django
REST APIs
Ollama
MySQL
Docker
```

---

## Business Impact

- Improved accessibility
- Increased user engagement
- Enabled AI-assisted support workflows
- Demonstrated practical healthcare AI implementation

---

## 🧪 Open-Source Tools & Creative Builds

Smaller builds outside enterprise work: automation tools, consumer apps, and a browser game.

### 🎯 [Shortlister](https://github.com/Aminul1993/Shortlister)
Freelance gig scout and proposal assistant. Pulls beginner-friendly web gigs from Freelancer.com and RSS feeds, ranks the ten easiest on velocity, independence, and clarity, and has a Groq-powered Pitch Writer agent draft versioned proposals with a suggested bid and delivery time. You review each bid beside the live project and place it through Freelancer.com's API.

`Python` `Waitress` `Groq` `Playwright` `httpx` `Freelancer.com API`

### 📅 [Poster](https://github.com/Aminul1993/Poster)
Self-hosted social media scheduler for Facebook Pages and Instagram. A pluggable vision-model layer (Groq, OpenAI, Anthropic, Gemini, Azure OpenAI) drafts captions, hashtags, a category, and an engagement score for each image, then Poster queues the posts and publishes them through Meta's Graph API when they fall due.

`Python` `Flask` `Vision LLMs` `Meta Graph API` `Redis / SQLite` `Vercel`

### 🕌 [Deen](https://github.com/Aminul1993/Deen)
Multilingual Islamic knowledge assistant in English, Bengali, and Arabic (full right-to-left support). Answers questions from the Quran and Hadith with RAG, citing every claim with its source and hadith grade, and links answers to pages in a built-in PDF reader, alongside prayer-time and zakat tools.

`Python` `FastAPI` `RAG` `Pinecone` `Groq` `Redis` `pdf.js`

### ⚔️ [Aethoria](https://github.com/Aminul1993/Aethoria)
Zero-dependency real-time strategy game written as a single HTML file in plain JavaScript. Seeded procedural maps, an AI opponent, fog of war, A* pathfinding across land and water, and a hand-painted, animated Canvas 2D world, with all sound and music synthesized through the Web Audio API. [▶ Play the live demo](https://aminul1993.github.io/Aethoria/)

`JavaScript` `HTML5 Canvas` `Web Audio API` `A* Pathfinding` `Procedural Generation`

---

## 📫 Contact

- LinkedIn: linkedin.com/in/sk-aminul-islam-60300165
- Email: skaminulislam1993@gmail.com

> Building enterprise-grade AI solutions with Python, Django, LLMs, and modern cloud technologies.

---
title: "Project Management System: Technical & Business Case Study"
description: "A case study of the platform that versions, compares, audits and edits Microsoft Project schedules in the browser."
layout: default
---

# Project Management System (PMS)
### Every revision kept. Every change visible. No MS Project licence needed to read it.

*How PMS turns Microsoft Project files passed around shared drives into an official, audited register of schedule revisions, with task-by-task comparison, a browser schedule viewer and light editing, without ever overwriting a revision.*

| | |
|---|---|
| **Application** | FastAPI web app + REST API · embedded MPXJ (Java) schedule engine |
| **Stack** | FastAPI · PostgreSQL 16 · SQLAlchemy 2 · Alembic · MPXJ via JPype · Docker |

> **Status markers:** ✅ **Current**: built and running today. 🔜 **Roadmap**: planned, not yet built.
>
> All project names, tasks and figures in this document are synthetic examples, not real project data.

---

## Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Challenge](#2-business-challenge)
3. [Solution Overview](#3-solution-overview)
4. [System Architecture](#4-system-architecture)
5. [API Design](#5-api-design)
6. [Detailed Processing Flow](#6-detailed-processing-flow)
7. [Key Features](#7-key-features)
8. [Technical Deep Dive](#8-technical-deep-dive)
9. [Security & Compliance](#9-security--compliance)
10. [Performance Optimization](#10-performance-optimization)
11. [Business Outcomes](#11-business-outcomes)
12. [Before vs. After Comparison](#12-before-vs-after-comparison)
13. [Lessons Learned](#13-lessons-learned)
14. [Future Enhancements](#14-future-enhancements)
15. [Conclusion](#15-conclusion)

---

## 1. Executive Summary

The Project Management System (PMS) is an internal platform for a construction contractor's planning team. Planning engineers build project schedules in Microsoft Project and re-issue them as conditions on site change; project managers need to know what slipped between revisions; site staff need to read the current programme on a phone. Before PMS, each revision was an `.mpp` file on a shared drive: no official register, no record of who changed what, no way to see what moved between two revisions without opening both side by side, and no way to open one at all without an MS Project licence.

PMS reads every revision once, at upload, and stores the schedule as structured data alongside the original file. That single decision is what makes the rest possible:

- **See what changed.** Any two revisions compare task by task, matched on MS Project **Unique IDs**, so a renamed or re-ordered task counts as modified, not as removed plus added.
- **Keep a controlled record.** Every upload, restore and browser edit adds an immutable version, and every state-changing action writes its audit record in the same database transaction as the change itself.
- **Open schedules without MS Project.** Anyone with access can view the outline, Gantt chart, critical path, milestones, resources and calendars in a browser, and editors can make light edits that save as a new version.

| Metric | Value |
|---|---|
| Revisions overwritten | **0**: uploads, restores and browser edits always add a new, immutable version |
| Comparison dimensions | **6**: general, tasks, milestones, resources, allocations and dependencies |
| Storage per version | **~10× smaller** with gzip (a real 4 MB schedule stored as 0.4 MB), byte-identical on download |
| MS Project licences needed to view, compare or lightly edit | **None** |
| Lossless conversion | An `.mpp` → MS Project XML conversion round-trips with **zero** reported differences |
| Automated tests | **206** passing in the default suite (no Java needed), plus opt-in integration tests against real MPXJ parsing |

**The business problem it solves:** schedule revisions are the contractual and operational record of a construction programme, but on a shared drive they are just files: easy to overwrite, hard to compare, impossible to audit, and unreadable without desktop software.

**Key benefits:** one place for the current revision, its full history, and what changed between any two revisions; an audit trail that holds up as a record; and schedules readable by anyone with access, on any device.

**Target users:** planning engineers (upload and edit), project managers (compare and review), site staff and managers (read on phones and tablets), and administrators (users, audit, retention).

**Expected outcome:** schedule questions ("what moved since R4?", "who changed the finish date?", "what does the current programme say?") answered in the browser in seconds, with evidence, instead of by email and file archaeology.

---

## 2. Business Challenge

Construction programmes are revised constantly against site conditions, and every revision matters: it is what the client, the site and the subcontractors plan against.

- **Files, not records.** Shared drives and SharePoint store `.mpp` files but not what is in them. Nothing stops a revision being overwritten, renamed or lost.
- **Invisible change.** Finding what moved between two revisions means opening both in MS Project and comparing by eye: hundreds of tasks, deeply nested summary tasks, shifted dependencies.
- **Licence and install barrier.** MS Project needs a licence and a desktop install to open a schedule, so most of the people who need to read the programme can't.
- **No audit trail.** There is no record of who uploaded, restored, downloaded or changed a schedule, or when, which weakens the schedule as evidence in a delay or variation discussion.
- **Mobile sites.** Site staff and managers check schedules on phones and tablets, where dense schedule data is hardest to read.
- **Large files.** Real schedules run to several megabytes, hundreds of rows and deep outlines, which any web replacement has to handle without slowing down.

| Question | Before PMS |
|---|---|
| "Which revision is current?" | Whichever file was saved last to the right folder |
| "What changed since the last revision?" | Open both files in MS Project and compare by eye |
| "Who changed this, and when?" | Unknown, unless someone remembers |
| "Can site staff read it?" | Only with an MS Project licence, or a PDF export that is already out of date |
| "Can we go back to the baseline?" | Only if someone kept a copy, and copying it back overwrites the history |

---

## 3. Solution Overview

PMS is a document-management system built around project schedules rather than generic files: think SharePoint versioning, but it understands what is inside the file.

**End-to-end narrative:** A planning engineer uploads a new revision of a construction programme. PMS checks the file's extension and signature, its size, whether an identical file already exists, and (optionally) runs a virus scan, all before anything is stored. It files the revision as the next version (`1.1`, or `2.0` for a major re-plan), stores the file compressed and write-once, and parses the schedule with MPXJ into a structured snapshot. A project manager opens **Compare**, picks the last two revisions, and sees side by side which tasks were added, removed or modified, and exactly which fields changed, then exports the diff to CSV for the progress meeting. A site manager opens the current version on a phone and reads the Gantt chart with the critical path highlighted. When the planner needs to shift three activities, they do it in the browser editor; dates recalculate from links exactly as MS Project would, and the save files a new version without touching the old one.

| Capability | Status | Notes |
|---|---|---|
| Upload with validation | ✅ Current | `.mpp` and MS Project XML (MSPDI) up to 100 MB; extension, signature, size, duplicate and virus checks |
| Version management | ✅ Current | Minor (`1.0 → 1.1`) and major (`1.3 → 2.0`) versions; immutable and write-once |
| Non-destructive restore | ✅ Current | Restoring `1.0` while `1.2` is current creates `1.3`, flagged as restored from `1.0` |
| Schedule parsing | ✅ Current | MPXJ reads every MS Project format; the snapshot is stored once, at upload |
| Version comparison | ✅ Current | Tasks, milestones, resources, allocations, dependencies and general changes; CSV/JSON export |
| Browser schedule viewer | ✅ Current | Outline table, Gantt with zoom and today line, critical path, milestones, resources, calendars |
| Browser editing | ✅ Current | Rename, dates, durations, progress, milestones, add/delete/indent tasks, predecessors; saved as a new version |
| Download as `.mpp` | ✅ Current *(optional)* | Converted native `.mpp` for XML versions, when a template from MS Project is configured |
| Audit trail | ✅ Current | Every login, upload, download, restore, compare, view, edit and export, with before/after values |
| Role-based access | ✅ Current | `ADMIN`, `EDITOR`, `VIEWER`, enforced in the API and in the services |
| Dashboard | ✅ Current | Upload activity, statuses, storage, restored versions and recent user activity |
| Pluggable storage | ✅ Current | Local disk (default), AWS S3 or Azure Blob Storage |
| Mapping team revisions (R1, R2…) to versions | 🔜 Roadmap | An open product decision |

---

## 4. System Architecture

PMS is a layered FastAPI application. Routers contain no business logic; services own the use cases and transaction boundaries; repositories own the queries. The schedule engine (MPXJ, a Java library) runs inside each worker process through JPype, and the file store is swappable behind one interface.

```text
┌──────────────────────────────────┐   ┌──────────────────────────────────┐
│ BROWSER UI                        │   │ API CLIENTS                      │
│ Jinja2 · Bootstrap 5.3 · vanilla  │   │ JSON over HTTPS                  │
│ JS · Chart.js                     │   │ Authorization: Bearer <JWT>      │
│ HttpOnly cookies + CSRF token     │   │                                  │
└─────────────────┬────────────────┘   └─────────────────┬────────────────┘
                  └──────────────────┬──────────────────┘
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ FASTAPI                                                                  │
│ middleware: request ID · access log · security headers · body-size limit │
│ app/web (HTML pages)                 app/api (REST routers, /docs)       │
│                └──── dependency injection (per-request services) ────┘   │
│ SERVICES   Project · Version · Auth · User · Audit · Dashboard           │
│            FileIntake (validate, hash, scan) · MPPService                │
│            ComparisonEngine · ScheduleCache · Storage · ReportExport     │
│ REPOSITORIES   Project · Version · Audit · User · Token                  │
└──────────┬───────────────────────┬──────────────────────┬────────────────┘
           │ SQLAlchemy 2          │ StorageBackend       │ JPype
           ▼                       ▼                      ▼
┌────────────────────┐  ┌────────────────────────┐  ┌──────────────────────┐
│ POSTGRESQL 16      │  │ FILE STORE             │  │ MPXJ (Java 11+)      │
│ users              │  │ local disk · AWS S3 ·  │  │ reads all MS Project │
│ revoked_tokens     │  │ Azure Blob             │  │ formats · writes     │
│ projects           │  │ gzip at rest           │  │ MSPDI XML · MS       │
│ project_versions   │  │ write-once objects     │  │ Project scheduler    │
│ version_metadata   │  │ active/ · archived/    │  │ (CPM recalculation)  │
│ audit_logs         │  └────────────────────────┘  └──────────────────────┘
└────────────────────┘
 OPTIONAL ─── ClamAV (INSTREAM virus scan, fails closed) · pymppwriter (.mpp export from a template)
```

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Jinja2, Bootstrap 5.3, vanilla JS, Chart.js | Projects, workspace tabs, schedule viewer/editor, comparison, dashboard, audit log |
| API | FastAPI, Pydantic v2, Uvicorn | REST under `/api`, OpenAPI docs, one error envelope with a request ID |
| Auth | JWT (HS256) + rotating refresh tokens, Argon2id | Login, sessions, role checks in routes and services |
| Services | Plain Python classes, built per request via `Depends` | Use cases and transaction boundaries; audit in the same transaction |
| Data | PostgreSQL 16, SQLAlchemy 2, Alembic | Projects, versions, parsed metadata (JSON snapshots), audit log, users, revoked tokens |
| Schedule engine | MPXJ via JPype (Java 11+) | Parsing, MSPDI writing, MS Project-compatible recalculation |
| Storage | Local disk, AWS S3, Azure Blob | Write-once, gzip-compressed version files; archive area for archived projects |
| Deployment | Docker, Docker Compose | App, PostgreSQL and optional ClamAV; migrations on start-up; health probes |

![PMS Solution Architecture](PMS%20Solution%20Architecture.png)

![Schedule Version Data Flow](Schedule%20Version%20Data%20Flow.png)

![Version Lifecycle Decision Flow](Version%20Lifecycle%20Decision%20Flow.png)

---

## 5. API Design

**Purpose:** a JSON REST API under `/api` for every capability of the UI, so schedules can also be filed, compared and exported by scripts and other systems. Interactive OpenAPI docs are served at `/docs`.

| Method | Route | Role | Purpose |
|---|---|---|---|
| `POST` | `/api/auth/login` · `/refresh` · `/logout` | — | Access + single-use refresh tokens; logout revokes both |
| `POST` | `/api/projects/upload` | EDITOR | Upload a schedule; creates the project at `1.0` |
| `POST` | `/api/projects` | EDITOR | Blank project: `1.0` is an empty MS Project XML schedule |
| `GET` | `/api/projects` | VIEWER | Search, filter, sort and paginate projects |
| `POST` | `/api/projects/{id}/versions` | EDITOR | Upload a revision with `bump=MINOR\|MAJOR` |
| `GET` | `/api/projects/{id}/versions/{version}/download` | VIEWER | Original file with `X-Checksum-SHA256`; `?format=mpp` for a converted `.mpp` |
| `POST` | `/api/projects/{id}/restore` | EDITOR | Restore an old version as the next version |
| `POST` | `/api/projects/{id}/versions/{version}/edit` | EDITOR | Edit the current version's schedule; saved as a new version |
| `POST` | `/api/projects/{id}/versions/{version}/edit/preview` | EDITOR | Preview recalculated dates (MS Project's F9) without saving |
| `GET` | `/api/projects/{id}/compare` | VIEWER | Diff two versions; `&format=csv` to export |
| `DELETE` | `/api/projects/{id}/versions/{version}` | ADMIN | Permanently delete one version, with a reason kept in the audit log |
| `GET` | `/api/audit` · `/api/audit/export` | ADMIN | Filter the audit log; stream it as CSV |
| `GET` | `/api/dashboard` | VIEWER | Overview, activity, storage and uploads per day |

### Example request: an edit saved as a new version

```http
POST /api/projects/7/versions/1.2/edit HTTP/1.1
Authorization: Bearer <access token>
Content-Type: application/json

{
  "edits": {
    "updated_tasks": [
      {"unique_id": 27, "percent_complete": 75},
      {"unique_id": 41, "finish": "2027-03-12T17:00",
       "predecessors": [{"predecessor_uid": 39, "type": "FS", "lag": 2, "lag_unit": "d"}]}
    ],
    "added_tasks": [
      {"name": "Weather contingency", "parent_unique_id": 1, "start": "2027-06-01T08:00", "duration_days": 10}
    ]
  },
  "comments": "Re-planned after site review",
  "bump": "MINOR"
}
```

Response: the new version `1.3` (`change_type: EDIT`, `source_version: 1.2`), with `recalculated: true` and `tasks_moved`, the number of tasks whose dates the recalculation changed.

### Example response: comparing two versions (`GET /api/projects/7/compare?version_a=1.0&version_b=1.1`, trimmed)

```json
{
  "project_code": "DEMO-101",
  "project_name": "Sample Warehouse Block A",
  "version_a": {"version_no": "1.0", "file_name": "programme.mpp", "checksum": "9f2c…"},
  "version_b": {"version_no": "1.1", "file_name": "programme_rev2.mpp", "checksum": "41ab…"},
  "identical_files": false,
  "summary": {"tasks_added": 1, "tasks_modified": 2, "milestones_modified": 1, "dependencies_added": 1},
  "tasks": {
    "added": [{"unique_id": 58, "name": "Weather contingency", "duration": "10d"}],
    "modified": [
      {"unique_id": 27, "name": "Steel erection",
       "changes": [
         {"field": "finish", "label": "Finish", "old": "2027-02-26T17:00:00", "new": "2027-03-12T17:00:00"},
         {"field": "is_critical", "label": "Critical", "old": false, "new": true}
       ]}
    ]
  },
  "total_changes": 5
}
```

### Error handling

Every error uses one envelope, `{"detail": "…", "code": "…", "request_id": "…"}`, and the request ID matches the server's log line for that request.

| Condition | Response |
|---|---|
| Not logged in, expired or revoked token | `401` |
| Too many failed sign-ins from an IP address or for a user | `429`, with the minutes to wait |
| Role not allowed (for example, a VIEWER uploading) | `403` |
| Wrong file type or signature, XML with `DOCTYPE`/`ENTITY` | `415` |
| File over 100 MB (rejected while streaming) | `413` |
| Duplicate file, duplicate project code, editing a version that is no longer current, deleting the last version | `409` |
| Invalid edit: unknown task, circular dependency, link on a summary task | `422` |
| Virus scanner rejects the file, or is unreachable | `422` / rejected (fails closed) |
| Converted `.mpp` requested with no template configured | `503` |

### Authentication, authorization, versioning

| Concern | Implementation |
|---|---|
| Authentication | JWT access tokens (30 min) + single-use refresh tokens (7 days) that rotate on every refresh; reuse is rejected |
| Browser sessions | HttpOnly, SameSite cookies plus a double-submit CSRF token on every state-changing request |
| Authorization | Role dependencies on every route **and** role checks inside the services |
| Brute-force protection | Failed sign-ins are throttled per IP address and per user, counted from the audit trail so the limit holds across workers |
| Versioning | Unversioned `/api` today; the response shapes are defined by Pydantic schemas and published in OpenAPI |

---

## 6. Detailed Processing Flow

A new revision moves through ten stages, from an upload to a version anyone can compare, view or edit.

**Step 1: Upload**
The file is streamed to a staging folder, never buffered whole in memory. Oversized bodies are refused early by the ASGI middleware, and the 100 MB limit is enforced again while streaming.
*Data in: the file, project code or ID, comments, and a `MINOR` or `MAJOR` bump.*

**Step 2: Validation**
The extension **and** the content are checked: the OLE2 compound-file signature (`D0 CF 11 E0 A1 B1 1A E1`) for `.mpp`, the MSPDI namespace for `.xml`. XML containing a `DOCTYPE` or `ENTITY` declaration is rejected while streaming, before any parser sees it. Filenames are sanitised, and the file's SHA-256 is computed on the way through.

**Step 3: Virus scan**
With ClamAV enabled, the file is streamed to `clamd` over `INSTREAM`. The scan **fails closed**: if the scanner is unreachable, the upload is rejected.

**Step 4: Parsing**
MPXJ reads the schedule (at most two files at once per worker) *before* any lock is taken, because a large schedule can take a few seconds. The result is normalised into parser-independent Pydantic models: tasks, resources, assignments, calendars, milestones, dependencies and summary information. Without Java, the version is still filed, marked *Not parsed*.
*Data out: a JSON snapshot of the schedule, stored once and never re-read from the file.*

**Step 5: Lock, duplicate check & version number**
The project row is locked (`SELECT … FOR UPDATE`) so concurrent uploads serialise. A file identical to an existing version is refused with a pointer to **Restore** instead. The next number continues from the highest ever issued, so a deleted version's number is never reused, and a `UNIQUE(project_id, version_no)` constraint backs it up.
*Data out: the new version number, e.g. `1.3`.*

**Step 6: Write-once storage**
The file is stored gzip-compressed under a server-generated key, with an exclusive create (`O_CREAT | O_EXCL` on disk, `If-None-Match: *` on S3, `overwrite=False` on Azure), so an existing version file can never be overwritten. The write is tracked by `StagedWrites`, so it is rolled back if the database transaction fails.

**Step 7: Commit & audit**
The version row, its parsed snapshot, the project's new current version and the audit record (user, timestamp, IP address, before/after values) are committed in **one transaction**. Either all of it exists, or none of it does, and the staged file is removed.

**Step 8: Compare & view**
Comparisons and the schedule viewer work from the stored snapshots, never from the files. Tasks and resources match on MS Project Unique IDs, assignments on `(task, resource)`, and dependencies on `(predecessor, successor)`.

**Step 9: Edit (optional)**
An editor changes tasks in the browser. The edit applies only to the current version (otherwise `409`), is validated against MS Project's rules, recalculated by MPXJ's MS Project scheduler, written as MS Project XML, and filed as a new `EDIT` version through steps 5–7. The original file is never modified.

**Step 10: Download & restore**
Downloads return exactly the bytes that were uploaded, with their checksum in `X-Checksum-SHA256`. A restore copies an old version's file into a new version, re-hashes the copy, and aborts if the checksum doesn't match.

---

## 7. Key Features

| Feature | Status | Description |
|---|---|---|
| Immutable versions | ✅ Current | Minor and major versions; files written once and never overwritten |
| Non-destructive restore | ✅ Current | A restore files the old content as the next version, flagged with its source; the restored copy is re-hashed and checked |
| Unique-ID comparison | ✅ Current | Renames and re-ordering are detected as modifications, not as remove + add |
| Six-way diff | ✅ Current | General, tasks, milestones, resources, allocations and dependencies, side by side, with CSV/JSON export |
| Browser schedule viewer | ✅ Current | Outline table with filter and critical-only, Gantt with Fit → Days zoom and today line, critical path, milestones, resources, calendars |
| Browser editing | ✅ Current | Rename, dates, drag Gantt bars, % complete, milestones, add/delete/indent/outdent tasks, predecessors with lags |
| MS Project-compatible recalculation | ✅ Current | Dates recalculated from links, constraints, calendars and progress by MPXJ's MS Project scheduler; preview with F9 |
| Blank projects | ✅ Current | Start a schedule in the browser with a standard working calendar |
| Converted `.mpp` downloads | ✅ Current *(optional)* | Native `.mpp` built from an XML version and a template, with an audited list of what isn't carried over |
| Audit trail by construction | ✅ Current | Every state-changing use case writes its audit row in the same transaction; CSV export |
| Compressed storage | ✅ Current | ~10× smaller files at rest; downloads byte-identical to the upload |
| Mobile-friendly schedule views | ✅ Current | Tables, Gantt and comparisons usable on phones and tablets on site |
| Revision-name mapping (R1, R2…) | 🔜 Roadmap | Map the team's revision names onto version numbers |

---

## 8. Technical Deep Dive

### Clean layering and dependency injection

Routers translate HTTP into calls on services and contain no business logic. Services own each use case and its transaction boundary; repositories own the queries. Every service is built per request through FastAPI `Depends`, and the storage backend, parser and virus scanner are swappable singletons, which is also how the test suite runs the full pipeline with a fake parser and temporary storage.

```python
def upload_new_version(self, project_id, incoming, ctx, *, comments=None, bump=VersionBump.MINOR):
    require_writer(ctx)
    outcome = self.parse_incoming(incoming)          # parse outside the row lock: it can take seconds
    staged = StagedWrites(self.storage)              # file writes to undo if the transaction fails
    try:
        project = self.load_project(project_id, ctx, for_update=True)   # SELECT ... FOR UPDATE
        if self.versions.find_in_project_by_checksum(project.id, incoming.checksum):
            raise DuplicateFileError("This file is identical to an existing version. Use 'Restore'.")
        previous, new_version = self._next_version(project, bump)       # never reuses a deleted number
        record = self.add_version(project, version=new_version, incoming=incoming,
                                  outcome=outcome, staged=staged, ...)  # write-once, gzip, + snapshot
        project.current_version = str(new_version)
        self.audit.record(AuditAction.UPLOAD, ctx, old_value={"current_version": str(previous)},
                          new_value={"current_version": str(new_version), ...})
        self.session.commit()                        # version, snapshot and audit row: all or nothing
    except IntegrityError as exc:                    # UNIQUE(project_id, version_no) caught a race
        self._fail(staged)
        raise ConflictError("Another upload created this version concurrently; please retry") from exc
    except BaseException:
        self._fail(staged)                           # roll back the database and the staged files
        raise
    return record
```

*(Condensed from `VersionService.upload_new_version`.)*

### The schedule engine behind an interface

```text
MPPParserInterface (abstract)
 ├── MPXJParser            reads every MS Project format; writes MSPDI XML; supports editing
 └── NullParser            MPP_PARSER=none

MPPService
 ├── parse_project(path)        -> ParsedProject     (parser-independent Pydantic models)
 ├── analyze(path)              -> ParseOutcome      (best effort, used during upload)
 └── compare_versions(a, b)     -> ComparisonResult  (ComparisonEngine)
```

The JVM starts lazily, once per worker process, and parsing is limited to two files at a time per worker. Because the parser output is normalised into PMS's own models, a different parser can be added by implementing one method, without touching comparison, storage or the UI.

### Comparison on Unique IDs

`ComparisonEngine` indexes both snapshots by key and diffs a fixed list of fields per entity:

| Entity | Matched on | Fields compared |
|---|---|---|
| Tasks | Unique ID | Name, WBS, outline level, start, finish, duration, % complete, work, cost, milestone, critical, predecessors |
| Milestones | Unique ID | Name, date, % complete |
| Resources | Unique ID | Name, type, group, email, max units, standard rate, cost |
| Allocations | (task, resource) | Units, work, start, finish |
| Dependencies | (predecessor, successor) | Type, lag |

Matching on Unique ID rather than row number or name is what makes the diff trustworthy: re-ordering the outline or correcting a task's name shows up as one modification, not as a deleted task and a new one.

### Editing that behaves like MS Project

MPXJ, like every free library, cannot *write* the binary `.mpp` format, so browser edits are saved as MS Project XML, which MS Project opens natively. A plain conversion round-trips with zero reported differences. The edit pipeline follows MS Project's own rules so planners get no surprises:

- **Start dates pin tasks:** typing a start adds a *Start No Earlier Than* constraint, as MS Project does.
- **Recalculation:** after a date, duration, progress, link or outline change, every date is recalculated from links (FS, SS, FF, SF, with lags), constraints, calendars and progress by MPXJ's MS Project scheduler. Successors move, summary tasks roll up, and critical flags are recomputed from total slack.
- **Validation:** links MS Project would refuse (unknown tasks, self-links, links to a task's own summary, circular dependencies including loops through summary tasks) are rejected with `422`.
- **Optimistic concurrency:** edits apply only to the current version; if someone saved a newer one first, the save fails with `409` and the editor asks to reload.
- **Honest limits:** resources, assignments and calendars are not editable in the browser; those changes are made in MS Project and come back as a new upload.

### Process-wide schedule cache

A version's snapshot is written once and never changed, so parsed schedules (and the comparisons made from them) are cached in each worker process with nothing to invalidate. Rebuilding a 2,000-task schedule from its JSON takes about 13 ms, and the schedule page needs two; a comparison of two such schedules costs about 50 ms more. The cache key includes the file checksum and parse timestamp, so a reused database row ID can never return another file's schedule.

---

## 9. Security & Compliance

Schedules are commercial records and the audit trail is relied on as evidence, so the platform is defensive at every boundary.

| Area | Current state | Recommendation |
|---|---|---|
| Passwords | Argon2id, transparently re-hashed when parameters change; constant-time login for unknown users; failures audited without revealing whether the user exists; repeated failures locked out per IP and user | Add rate limits at the proxy or WAF as well |
| Tokens | JWT (HS256) with `iss`, `exp`, `nbf`, `jti`; single-use rotating refresh tokens; reuse rejected; logout revokes both | Keep `SECRET_KEY` in a secrets manager; rotating it ends all sessions |
| CSRF | Double-submit CSRF token on every state-changing browser request; API clients use Bearer tokens | — |
| RBAC | `ADMIN` / `EDITOR` / `VIEWER`, checked on routes **and** inside services | Record which job titles get which role |
| Upload safety | Extension and content signature checks; 100 MB limit while streaming; XXE and "billion laughs" blocked before parsing | — |
| Malware | ClamAV `INSTREAM` scan that fails closed when enabled | Enable ClamAV in production |
| Path traversal | Server-generated, validated storage keys; every path resolved and checked to stay inside the storage root | — |
| Integrity | SHA-256 on every file; `X-Checksum-SHA256` on every download; restores re-hash and abort on mismatch | — |
| HTTP hardening | Strict CSP (no inline scripts), `X-Frame-Options: DENY`, `nosniff`, Referrer-Policy, Permissions-Policy, COOP, HSTS in production; local-only login redirects | Serve over HTTPS behind a reverse proxy |
| Injection | LIKE wildcards escaped in search; CSV exports neutralise spreadsheet formula injection | — |
| Audit trail | User, timestamp, IP address and before/after values for every login, upload, download, restore, compare, view, edit, export and delete, written in the same transaction | Ship JSON logs to a central log platform |
| Retention | Soft delete moves files to an archive area; only an admin can permanently delete a version, with a reason, and the audit log keeps its details | Back up the database and the file store together |

---

## 10. Performance Optimization

Schedules are large and the views are dense, so the expensive work is done once and everything else reads structured data.

| Lever | What it addresses |
|---|---|
| Parse once, at upload | Comparisons and views read the stored JSON snapshot; files are never re-parsed |
| Process-wide schedule cache | Immutable snapshots and comparisons cached per worker, with nothing to invalidate |
| Streaming uploads | Files are hashed, validated and scanned as they stream, with no full in-memory buffering |
| gzip at rest | ~10× smaller storage per version; every version remains a complete, independent file (no deltas), so one damaged file never affects another |
| Bounded parsing | At most two concurrent parses per worker; JVM heap sized per worker (`WEB_CONCURRENCY × JVM_MAX_HEAP_MB`) |
| Summary columns | Dates, durations and counts stored as columns for listings, so lists don't load full snapshots |
| Stateless app tier | Scale out by adding replicas against shared PostgreSQL and S3 or Azure storage |
| Health probes | `/health` for liveness; `/health/ready` checks the database and storage |

### Measured notes

Local benchmark on a 2,000-task schedule (single worker, test configuration):

| Operation | Median | p95 |
|---|---|---|
| Version detail (API) | 9 ms | 12 ms |
| Full schedule content (API) | 26 ms | 44 ms |
| Compare two versions (API) | 24 ms | 37 ms |
| Compare page (HTML) | 98 ms | 183 ms |
| Schedule viewer page (HTML) | 154 ms | 275 ms |

---

## 11. Business Outcomes

PMS is measured by one outcome: **for any project, the current revision, its full history, and what changed between any two revisions are always in one place, and they hold up as a record.** No adoption or time-saved figures have been measured yet, so the platform's own data is the source for them:

| Outcome | How it is measured |
|---|---|
| A single source of truth | Every project's current version and history in the register, with no schedule kept only on a shared drive |
| Faster change review | Comparisons run per week, and CSV/JSON exports used in progress meetings (both audited) |
| Wider access | Users viewing schedules without an MS Project licence, from the audit log's `VIEW` events |
| Record integrity | Zero overwritten revisions by design; every permanent deletion carries an admin and a reason |
| Fewer desktop round-trips | Light edits saved in the browser (`EDIT` versions) instead of a download, edit and re-upload |

**Reduced operational risk:** in a delay or variation discussion, the team can show exactly which revision said what, when it was filed, by whom, and how it differed from the one before, backed by checksums and an audit trail written in the same transaction as each change.

---

## 12. Before vs. After Comparison

| Dimension | Shared drive + MS Project desktop | PMS |
|---|---|---|
| Current revision | Whichever file was saved last | One current version per project, always |
| History | Overwritable files, ad-hoc copies | Immutable versions; restores and edits add new ones |
| What changed | Open two files and compare by eye | Task-by-task diff on Unique IDs, exportable to CSV/JSON |
| Who did what | Unknown | Audit trail with user, time, IP and before/after values |
| Access | MS Project licence and desktop install | Any browser, including phones and tablets on site |
| Light edits | Download, edit in MS Project, re-upload | Edit in the browser with MS Project-style recalculation |
| Integrity | No checks | Signature, size, duplicate and virus checks; SHA-256 on every file |

---

## 13. Lessons Learned

**Stable identity is everything in a diff**
Matching tasks by row or name made every outline change look like mass deletion and re-creation. MS Project's Unique IDs are stable across renames and re-ordering, and building the comparison on them made the results something planners trust.

**Parse once, store structure**
Reading a schedule is the slow, Java-dependent step. Doing it once at upload, and storing a normalised snapshot, made comparisons and views fast, made them independent of the file format, and let a version stay useful even if the parser changes later.

**Write-once storage needs the database and the files to agree**
A version row without its file, or a file without its row, breaks the record. Exclusive-create writes, staged writes rolled back on a failed commit, and erasing files only after a delete commits kept the two in step.

**Follow the authoring tool's rules exactly**
Planners know MS Project's behaviour. Pinning typed start dates, recalculating with MS Project's own scheduling rules, and refusing the links MS Project refuses meant browser edits never produced a schedule that MS Project would disagree with.

**Be honest about limits**
MPXJ can't write `.mpp`, the browser can't edit resources, and parsing needs Java. Saying so plainly in the UI, and naming the next step (install Java, edit in MS Project and re-upload, reload), built more trust than hiding the gaps.

**Audit by construction, not by convention**
Writing each audit record in the same transaction as the change it describes means there is no code path where an action happens without its record.

---

## 14. Future Enhancements

| Enhancement | Business Value |
|---|---|
| Revision-name mapping (R1, R2… ↔ 1.0, 1.1…) | Matches how the planning team already talks about revisions |
| Baseline and earned-value reporting | Schedule variance against the baseline, per revision, for progress reporting |
| Slippage alerts | Notify project managers when a new revision moves a milestone or the critical path |
| Offline schedule viewing | For sites with poor connectivity; network quality at sites is an open question |
| AI change summaries | A plain-language summary of a comparison ("the structure finish slipped 2 weeks because…") for the progress meeting |
| Resource editing in the browser | Fewer round-trips to MS Project for routine resource changes |
| Accessibility standard | Agree and meet a target such as WCAG 2.2 AA |

---

## 15. Conclusion

PMS treats a project schedule as a record, not a file. By reading each revision once and storing its structure, it turns version history, comparison, viewing and light editing into fast operations on data, while keeping the original files byte-for-byte intact and every action audited.

**Business impact:** one place for every schedule revision, visible change between any two of them, and access for everyone who needs the programme, with no MS Project licence.

**Technical innovation:** comparison on MS Project Unique IDs; write-once, compressed, pluggable storage kept in step with the database; browser edits recalculated by MS Project's own scheduling rules; and an audit trail written in the same transaction as every change.

**What's next:** revision-name mapping, baseline reporting and slippage alerts. None of them change the core design; they build on it.

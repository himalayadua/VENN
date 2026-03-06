<p>
  <img src="extras/venn-diagram.png" alt="Venn logo" width="80" align="left" style="margin-right: 16px;">
  <h1>Venn</h1>
  <strong>A research intelligence workspace that turns papers into navigable knowledge graphs.</strong>
</p>

<br clear="left"/>

Venn combines a modern paper library, a deep PDF reader, grounded AI chat, and a canvas-first knowledge model so research turns into reusable structure, not just chat history.

---

## What This Is

Venn is built to help researchers and technical teams:

- Upload and organize papers at library scale
- Read PDFs with highlights, annotations, and citation-linked context
- Ask grounded questions across one paper or an entire collection
- Materialize insights into a visual canvas/graph that can be edited and shared
- Re-index and monitor RAG state as content evolves


---

## Product Showcase

### 📚 Library

Organize your research at scale. Papers are displayed as rich, metadata-driven cards with status indicators, reading progress, and quick-access actions — all in a responsive grid that feels like a personal research catalog.

![Venn Library](extras/Venn_Library.png)

### 📖 Reader

A focused PDF reading experience with zoom, search, and page-level navigation. Pick up right where you left off with automatic reading progress tracking and bookmarks.

![Venn Reader](extras/Venn_Reader.png)

### 🖍️ Highlights

Capture what matters as you read. Typed highlights and annotations stay linked to their source context, making it easy to resurface key passages across your entire collection.

![Venn Highlights](extras/Venn_highlights.png)

### 🗂️ Shelves

Group papers into thematic collections. Shelves give you a flexible layer of organization on top of your library — think playlists for research.

![Venn Shelf](extras/Venn_shelf.png)

---

## High-Level Architecture

```mermaid
graph TD
    U[User] --> C[Client: Next.js + React + TypeScript]
    C --> S[Server: FastAPI + SQLAlchemy]
    S --> DB[(PostgreSQL)]
    S --> Q[(Redis/RabbitMQ)]
    Q --> J[Jobs: Celery workers]
    J --> ST[(File/Object Storage)]
    S --> RAG[RAG Manager + LightRAG]
    RAG --> RG[(rag_storage: chunks, entities, graph)]
    C --> CV[Paper Workspace UI]
    CV --> PDF[PDF Reader]
    CV --> CANVAS[JSON Canvas]
    CV --> CHAT[Grounded Chat]
```

### Core Services

- **Client (`venn_v2/client`)**: library UI, paper workspace, PDF reading, chat and canvas interactions
- **Server (`venn_v2/server`)**: auth, paper/project APIs, chat orchestration, canvas persistence, RAG lifecycle
- **Jobs (`venn_v2/jobs`)**: asynchronous PDF processing, extraction, and webhook-driven pipeline continuation
- **Data layer**: PostgreSQL + file/object storage + RAG artifact storage under `rag_storage/`

---

## Feature Highlights

- **Research Library UX**: responsive grid, metadata-rich cards, search/sort, upload pipeline, paper status indicators
- **PDF Intelligence**: zoom/search, typed highlights, annotations, reading progress, resume/bookmark patterns
- **Grounded AI Chat**: evidence-linked responses with citation flow from source documents
- **Knowledge Canvas**: JSON Canvas model with drag/pan/zoom, node/edge persistence, paper-linked graph state
- **RAG Operations**: indexing lifecycle, status inspection, reprocessing controls, chunk/entity graph artifacts
- **Collaboration Surface**: projects/collections, sharing patterns, and multi-paper workflows

---

## Timeline of Code Changes

> Most Recent Changes

### Feb 20 (Status Baseline)

- Established 3-tier architecture and primary routes (`/library`, `/paper/[id]`, project/chat surfaces)
- Documented end-to-end user flow from upload to workspace
- Identified and prioritized critical upload/webhook/runtime issues

### Feb 21 (Core Hardening + Feature Expansion)

- Implemented backend fixes for upload/webhook reliability, validation, and timestamp consistency
- Added enhanced PDF feature utilities (duplicate detection, covers, reading progress, tagging, search utilities)
- Completed JSON Canvas persistence path: models, CRUD, API endpoints, and client integration
- Finalized library-first UI direction and component system (sidebar, header, book grid/card)

### Mar 1 (RAG/Canvas Operations Maturity)

- Added processing visibility improvements (status endpoint + progress indicators)
- Added paper rename and stale-while-revalidate fetch behavior for UI responsiveness
- Added/expanded workflows for auditing and reprocessing indexing state
- Advanced RAG graph extraction pipeline debugging and entity/relationship generation validation

### Current Direction

- Continue tightening RAG graph quality and extraction robustness
- Deepen chat-to-canvas automation loops
- Improve operational observability and indexing confidence at scale

---

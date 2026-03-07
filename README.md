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


### ⭐ Insights

Highlights are intent signals. When someone highlights something, they're saying "this matters to me" in a way that's much stronger than just reading it. That's gold. Most tools ignore this signal entirely.
Venn's Insight Engine watches those signals across all your papers — clustering themes, detecting contradictions between papers, surfacing questions you didn't know you were asking, and inferring your research direction from your reading patterns. It's not a search tool. It's a thinking partner that turns your highlights into ideas you haven't had yet.

![Insights](extras/Venn_Insights.gif)


#### Insights in action:
![Insights](extras/Venn_Insights1.png)

#### Generation Complete
Ideas and Insights are clustered by groups and topics, each assigned to a column:
![Insights](extras/Venn_Insights_generate.png)

#### Presentation view
Read insights and ideas synthesized in presentation mode:
![Insights](extras/Venn_Insights_synthesis.png)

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

## The flowchart covers:

- Both entry paths (PDF upload vs webpage URL)
- PDF path: upload → S3 → Celery worker → webhook → Paper record → chunking → background thread
- Webpage path: scrape → DB record → chunk → RAG + canvas in background
- Canvas build pipeline detail: topic extraction (batched 3:1), knowledge graph, view tree generation, coverage validation/repair, structure validation
- Landscape branch: extraction (capped at 5 chunks), global taxonomy placement with Zone 2 node creation, landscape tree, bridge links
- All 7 file artifacts per paper + the shared global_taxonomy.json
- DB records created (papers, annotations, conversations, etc.)
- LLM call summary with the optimized counts


## File/URL Upload Flowchart

```mermaid
flowchart TD
    %% ── Entry Points ──────────────────────────────────────────────
    USER["👤 User uploads PDF or Webpage URL"]
    USER -->|PDF file| UPLOAD_PDF["/api/paper-upload/ — upload_pdf()"]
    USER -->|URL| UPLOAD_URL["/api/paper-upload/from-url"]

    %% ── URL routing ───────────────────────────────────────────────
    UPLOAD_URL --> IS_PDF{URL points to PDF?}
    IS_PDF -->|Yes| UPLOAD_PDF
    IS_PDF -->|No — webpage| WP_SCRAPE

    %% ═══════════════════════════════════════════════════════════════
    %% PDF PATH
    %% ═══════════════════════════════════════════════════════════════
    UPLOAD_PDF --> STEP1["① Create PaperUploadJob\n📄 DB: paper_upload_jobs"]
    STEP1 --> STEP2["② Upload to S3 + submit Celery task"]
    STEP2 --> STEP3["③ Jobs microservice processes PDF\n• S3 storage\n• Metadata extraction (title, authors, abstract)\n• Preview image generation\n• Full text extraction → raw_content\n• MD5, page_count, cover_url"]
    STEP3 -->|webhook POST| STEP4["④ Webhook received\nhandle_paper_processing_webhook()"]
    STEP4 --> STEP5["⑤ Create/Update Paper record\n📄 DB: papers\n→ title, authors, abstract, keywords\n→ raw_content, preview_url, page_offset_map"]
    STEP5 --> CHUNK_PDF["⑥ Chunk raw_content\nTextChunker — 512 tokens, 128 overlap\n→ N text chunks"]
    CHUNK_PDF --> MARK_DONE["✅ Mark job COMPLETED\nClient can navigate to paper"]
    MARK_DONE --> BG_START{{"🔀 Background thread\n_background_process_paper()"}}

    %% ── Background Steps (PDF) ───────────────────────────────────
    BG_START --> RAG["⑦ RAG Indexing\nlightrag_manager.index_paper()\n📄 rag_storage/paper/{id}/ — graph, chunks, embeddings"]
    RAG --> CANVAS_ENTRY["⑧ Canvas Build\nbuild_canvas_for_paper()"]
    CANVAS_ENTRY --> SHELF["⑨ Shelf RAG reindex\n(for each project containing this paper)"]
    SHELF --> ANNOT["⑩ AI Annotations\n📄 DB: annotations\n(highlights extracted from metadata)"]
    ANNOT --> SUMMARY["⑪ Summary Conversation\n📄 DB: conversations + messages"]
    SUMMARY --> DOI["⑫ DOI Lookup\n📄 DB: papers.doi"]
    DOI --> CANVAS_UPD["⑬ Canvas Updater\nupdate_canvas_from_paper_processing()"]

    %% ═══════════════════════════════════════════════════════════════
    %% WEBPAGE PATH
    %% ═══════════════════════════════════════════════════════════════
    WP_SCRAPE["W① Scrape webpage\n→ title, markdown_content, favicon_url"]
    WP_SCRAPE --> WP_DB["W② Create Webpage record\n📄 DB: webpages"]
    WP_DB --> WP_CHUNK["W③ Chunk markdown\nTextChunker — 512 tokens, 128 overlap"]
    WP_CHUNK --> WP_DONE["✅ Mark job COMPLETED"]
    WP_DONE --> WP_RAG["W④ RAG index\nlightrag_manager.index_paper()"]
    WP_RAG --> WP_CANVAS["W⑤ Canvas build\nbuild_canvas_for_paper()"]

    %% ═══════════════════════════════════════════════════════════════
    %% CANVAS BUILD PIPELINE (detail of step ⑧ / W⑤)
    %% ═══════════════════════════════════════════════════════════════
    CANVAS_ENTRY --> CB{{"build_canvas_for_paper(paper_id, chunks)"}}
    WP_CANVAS --> CB

    %% ── Topic Branch ──────────────────────────────────────────────
    CB --> TOPIC["Phase T — Topic Atom Extraction\nextract_topic_atoms_for_chunks()\n⚡ Batched 3 chunks/call → ⌈N/3⌉ LLM calls\nDedup + repair section hints"]
    TOPIC --> TOPIC_OUT["📄 topic_atoms.json\nPer atom: label, short_summary, importance,\nsupporting_quote, chunk_id, type,\nsection_hint, entities, evidence_span,\natom_id, suggested_parent"]

    TOPIC_OUT --> GRAPH_BUILD["Phase 3a — Knowledge Graph\nbuild_core_graph()\n1 LLM call"]
    GRAPH_BUILD --> GRAPH_FILE["📄 knowledge_graph.json\nnodes (concepts) + edges (relationships)"]
    GRAPH_FILE --> VIEW_GEN["Phase 3b — View Tree Generation\ngenerate_view_tree()\ngraph → hierarchical tree"]
    VIEW_GEN --> COVERAGE{"Coverage = 100%?"}
    COVERAGE -->|No| REPAIR["repair_tree_coverage()\n0-1 LLM calls for missing atoms"]
    COVERAGE -->|Yes| STRUCT_VAL
    REPAIR --> STRUCT_VAL["Structure Validation & Repair\n• max depth 4, max width 8\n• dedup by atom_id\n• assign stable leaf IDs\n• fix_counts()"]
    STRUCT_VAL --> TREE_FILE["📄 canvas_tree.json\nEASE-encoded hierarchical tree\nStable leaf IDs → atom_id refs"]

    %% ── Landscape Branch ──────────────────────────────────────────
    CB --> LAND["Phase L — Landscape Extraction\nextract_landscape_atoms_for_chunks()\n⚡ Only first 5 chunks (LANDSCAPE_CHUNK_CAP)\n5 LLM calls"]
    LAND --> LAND_OUT["📄 landscape_atoms.json\nPer atom: label, short_summary, importance,\nsupporting_quote, landscape_type,\nhierarchy_hint, builder_intent_path,\nentities, atom_id, chunk_id"]

    LAND_OUT --> TAX["Global Taxonomy Placement\nplace_and_update_taxonomy()\n• Embed atoms → cosine match to backbone\n• Walk builder_intent_path\n• Zone 2: create new nodes on mismatch"]
    TAX --> TAX_FILES["📄 global_taxonomy.json (mutated)\n→ new Zone 2 nodes added\n→ paper_count++ up the tree\n→ sibling_coverage recalculated\n→ paper_index entry\n📄 taxonomy_placements.json\n→ per-atom node_id, confidence, match_type"]

    LAND_OUT --> LTREE["Build Landscape Tree\nbuild_landscape_tree_for_paper()"]
    LTREE --> LTREE_FILE["📄 landscape_tree.json\nHierarchical grouping of landscape atoms"]

    LAND_OUT --> BRIDGE["Build Bridge Links\nbuild_bridge_links_for_paper()\n1 LLM call"]
    BRIDGE --> BRIDGE_FILE["📄 bridge_links.json\ntopic ↔ landscape atom connections"]

    %% ═══════════════════════════════════════════════════════════════
    %% LLM CALL SUMMARY
    %% ═══════════════════════════════════════════════════════════════
    LLM_SUMMARY["📊 LLM Calls Summary (N chunks)
    Topic extraction: ⌈N/3⌉ (batched 3:1)
    Landscape extraction: 5 (capped)
    Knowledge graph: 1
    Coverage repair: 0–1
    Bridge links: 1
    
    Total ≈ ⌈N/3⌉ + 7
    Example: 61 chunks → 28 calls
    (was 2N+3 = 125 before optimization)"]

    %% ═══════════════════════════════════════════════════════════════
    %% ALL ARTIFACTS SUMMARY
    %% ═══════════════════════════════════════════════════════════════
    ARTIFACTS["📦 All Artifacts per Paper
    rag_storage/paper/{id}/
        ├── topic_atoms.json
        ├── canvas_tree.json
        ├── knowledge_graph.json
        ├── landscape_atoms.json
        ├── landscape_tree.json
        ├── bridge_links.json 
        └── taxonomy_placements.json
    
    rag_storage/global_taxonomy.json (shared)
    DB Records:
      • papers / webpages
      • annotations (AI highlights)
      • conversations + messages (summary)
      • paper_upload_jobs (status tracking)"]

    %% ── Styling ───────────────────────────────────────────────────
    style USER fill:#e1f5fe,stroke:#0288d1,color:#000
    style MARK_DONE fill:#c8e6c9,stroke:#388e3c,color:#000
    style WP_DONE fill:#c8e6c9,stroke:#388e3c,color:#000
    style CB fill:#e8eaf6,stroke:#3f51b5,color:#000
    style BG_START fill:#e8eaf6,stroke:#3f51b5,color:#000
    style TOPIC_OUT fill:#fff3e0,stroke:#f57c00,color:#000
    style TREE_FILE fill:#fff3e0,stroke:#f57c00,color:#000
    style GRAPH_FILE fill:#fff3e0,stroke:#f57c00,color:#000
    style LAND_OUT fill:#fff3e0,stroke:#f57c00,color:#000
    style TAX_FILES fill:#fff3e0,stroke:#f57c00,color:#000
    style LTREE_FILE fill:#fff3e0,stroke:#f57c00,color:#000
    style BRIDGE_FILE fill:#fff3e0,stroke:#f57c00,color:#000
    style LLM_SUMMARY fill:#f3e5f5,stroke:#7b1fa2,color:#000
    style ARTIFACTS fill:#fce4ec,stroke:#c62828,color:#000
```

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

### Mar 2 (Processing Progress + RAG Diagnostics)

- Built `ProcessingPie` SVG component on book covers showing real-time RAG indexing progress
- Fixed background processing race condition (progress sentinel set before `run_in_executor`, not inside)
- Replaced broken `aget_docs_by_ids` status check with disk-based ground truth (`kv_store_text_chunks.json`)
- Created `rag_index_status.py` CLI tool for auditing and bulk-reprocessing paper index state
- Diagnosed empty knowledge graphs across all papers (entity extraction LLM format errors)

### Mar 3 (Entity Extraction Fix + Canvas Pipeline Flowchart)

- Fixed LightRAG entity extraction delimiter corruption (`fix_tuple_delimiter_corruption`)
- Confirmed full graph generation: 729 entities, 754 relations on test paper
- Documented complete upload-to-canvas pipeline as Mermaid flowchart (PDF path + webpage path)
- Mapped all per-paper artifacts and LLM call breakdown (`2N + 3` formula)

### Mar 4 (LLM Call Optimization — Test & Validate)

- Built `test_llm_optimizations.py` test suite (4 strategies, 21 tests) against production pipeline
- Validated landscape cap at 5 chunks: 92% call reduction, higher per-atom quality, no positioning loss
- Validated batch topic extraction (3 chunks/call): 66% call reduction, same concept coverage
- Rejected smart chunk selection (position-biased scoring lost high-importance atoms from paper's second half)
- Projected combined savings: 125 → 28 LLM calls per 61-chunk paper (78% reduction)

### Mar 5 (LLM Optimizations Shipped + Global Taxonomy Design)

- Shipped landscape cap (`LANDSCAPE_CHUNK_CAP = 5`) and batch topic extraction (3:1) to production
- All 88 existing tests passing after optimization changes
- Designed global taxonomy system: 3-zone model (Zone 1 backbone, Zone 2 dynamic, Zone 3 papers)
- Created builder-intent taxonomy backbone (~350 nodes across 9 engineering domains)
- Planned embed-and-match placement pipeline with 0.75/0.92 cosine thresholds and EDC canonicalization

### Mar 6 (Global Taxonomy Implementation)

- Built `global_taxonomy.py`: backbone parser, seed script, embed-and-match placement, file-locked updates
- Implemented multi-dimensional placement (primary + secondary cross-domain matches)
- Added Zone 2 consolidation with RAPTOR-style clustering (triggered every 10 papers)
- Wired taxonomy placement into `build_canvas_for_paper()` with auto-seed on first paper
- Added taxonomy API endpoints and `get_knowledge_map_for_paper()` for "you are here" UI data

### Current Direction

- Validate taxonomy placement quality across paper corpus
- Build frontend for global taxonomy navigation and "adjacent areas" discovery
- Tune Zone 2 consolidation thresholds and sibling coverage signals

---

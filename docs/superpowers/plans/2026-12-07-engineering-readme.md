# Engineering README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace `README.md` with a concise, code-verified engineering guide for the Agentic Financial Intelligence Platform.

**Architecture:** The README will document the existing FastAPI-to-LangGraph request path, SEC EDGAR ingestion path, local Chroma persistence, reranking, structured LLM outputs, Streamlit client, and Docker entry point. It will cite implementation paths and keep the historic Cloud Run evidence in a brief closing note.

**Tech Stack:** Python 3.12+, FastAPI, LangGraph, LiteLLM/Groq, HuggingFace embeddings, ChromaDB, edgartools, Streamlit, Docker, uv.

## Global Constraints

- Cite only paths, models, schemas, metadata fields, thresholds, and environment-variable names verified in the repository.
- Use a Mermaid `flowchart TD` reflecting `backend/graph/workflow.py`, `backend/nodes/assign_workers.py`, and the worker/synthesizer nodes.
- Include the exact required Docker command before the concise historical deployment note and link to `deployment/deployment-evidence.yaml`.
- Do not expose environment-variable values.

---

### Task 1: Rewrite the engineering README

**Files:**
- Modify: `README.md`
- Test: `README.md` Markdown whitespace and repository-path checks

**Interfaces:**
- Consumes: `backend/app/main.py`, `backend/graph/workflow.py`, `backend/graph/state.py`, `backend/nodes/*.py`, `backend/config/llm_gateway.py`, `backend/vectordb/vectorstore.py`, `backend/utils/*.py`, `frontend/app.py`, `backend/Dockerfile`, and `deployment/deployment-evidence.yaml`.
- Produces: A self-contained Markdown guide with sections for overview, technologies, architecture/control flow, components, ingestion, storage/configuration, setup/API usage, required Docker command, and historical deployment evidence.

- [ ] **Step 1: Confirm cited implementation facts**

Run: `rg -n "MODEL1|MODEL2|MAX_RETRIES|BATCH_SIZE|MAX_WORDS_PER_CHUNK|OVERLAP_WORDS|WORKER_CONFIG|class GraphState|@app\.(get|post)" backend frontend`

Expected: The command identifies the code-defined model names, retry limit, retrieval limits, chunking settings, graph state, and API routes used in the README.

- [ ] **Step 2: Replace the README with verified structure**

Write Markdown with this minimum skeleton:

```markdown
# Agentic Financial Intelligence Platform

## Overview
## Technologies
## Architecture and Control Flow
```mermaid
flowchart TD
    query --> decompose --> route
```
## Key Components
## Data and Ingestion Pipelines
## Storage, Schema, and Configuration
## Local Development and API
Run this to run docker image in Backend Folder: docker run --env-file .env -p 8000:8080 sohamdatta05/fin-agentic-assistant:latest
```

Use the exact components and settings discovered in Step 1 and the listed source files; do not claim non-existent query filters, persistence guarantees, or deployment availability.

- [ ] **Step 3: Validate Markdown and references**

Run: `git diff --check; rg --files backend frontend deployment | rg "(main.py|workflow.py|state.py|constructDB.py|workers.py|synthesizer.py|vectorstore.py|llm_gateway.py|fetch_filings.py|convert_filings_updated.py|reranker.py|app.py|Dockerfile|deployment-evidence.yaml)$"`

Expected: `git diff --check` exits 0 and every cited file is present.

- [ ] **Step 4: Review the closing operational notes**

Confirm `README.md` ends with exactly the requested Docker command followed by a brief historical deployment note that links `deployment/deployment-evidence.yaml`.

- [ ] **Step 5: Commit**

```bash
git add README.md
git commit -m "docs: add engineering-focused README"
```

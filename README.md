
# Agentic Financial Intelligence Platform

A retrieval-augmented financial research system that ingests SEC EDGAR filings, indexes filing sections in ChromaDB, and answers company-level questions through a LangGraph workflow of specialized financial agents. The backend entry point is `backend/app/main.py`, while the Streamlit interface is `frontend/app.py`.

## System Overview

The system has two distinct paths:

- **Ingestion:** Resolve a company name to a ticker, fetch SEC filings for a selected year, convert filing sections into metadata-bearing chunks, generate embeddings, and persist them in ChromaDB.
- **Query:** Decompose a natural-language question into structured company, intent, and section metadata; route it to specialized financial agents; retrieve and rerank filing evidence; and synthesize structured findings with citations.

The FastAPI backend exposes four endpoints:

- `/ingest` – Ingest SEC filings into the vector database.
- `/query` – Execute the multi-agent financial research workflow.
- `/health` – Check backend health.
- `/clear_vectorstore` – Clear the indexed vector database.

## Technology Stack

| Responsibility | Technologies |
|---|---|
| API and Serving | Python 3.12+, FastAPI, Pydantic, Uvicorn |
| Agent Orchestration | LangGraph, LangChain, StateGraph, conditional routing, Send |
| LLM Gateway | LiteLLM, Groq API |
| Planning and Worker LLM | `groq/openai/gpt-oss-20b` |
| Final Synthesis LLM | `groq/openai/gpt-oss-120b` |
| Embeddings | HuggingFaceEmbeddings, `BAAI/bge-small-en-v1.5` |
| Vector Database | ChromaDB, langchain-chroma |
| Reranking | Sentence Transformers, `cross-encoder/ms-marco-MiniLM-L-6-v2` |
| Data Ingestion | edgartools, SEC EDGAR |
| Structured Outputs | Pydantic |
| Observability | LangSmith, Python logging |
| Frontend | Streamlit, Requests |
| Environment Management | uv, python-dotenv |
| Containerization | Docker |
| Deployment | Google Cloud Run (historical deployment) |

Dependency versions are declared in `backend/pyproject.toml` and locked in `backend/uv.lock`.

## Architecture and Control Flow

### Query Execution

The workflow is implemented using LangGraph's `StateGraph`. A shared `GraphState` maintains the query context, company information, requested sections, accumulated agent findings, and final response.

The planner executes first and determines which financial domains are relevant. The `assign_workers` routing function dynamically dispatches the request to the corresponding worker agents using LangGraph's `Send` API.

Each worker independently retrieves and analyzes relevant SEC filing evidence. Their outputs are accumulated and passed to the synthesizer.

### Architecture Diagram

```mermaid
flowchart TD
    A["User Query"] --> B["FastAPI /query"]
    B --> C["Initialize GraphState"]
    C --> D["Query Decomposition Agent"]
    D --> E["Resolve Company to Ticker"]
    E --> F{"assign_workers"}

    F -->|Revenue| R["Revenue Agent"]
    F -->|Profitability| P["Profitability Agent"]
    F -->|Liquidity| L["Liquidity Agent"]
    F -->|Management| M["Management Agent"]
    F -->|Risk| K["Risk Agent"]

    subgraph Retrieval["Worker Retrieval Pipeline"]
        W1["Metadata Filtering"]
        W2["Chroma Vector Search: k=20"]
        W3["Cross-Encoder Reranking: top 5"]
        W4["Evidence Context Construction"]
        W1 --> W2 --> W3 --> W4
    end

    R --> W1
    P --> W1
    L --> W1
    M --> W1
    K --> W1

    W4 --> G["Structured LLM Findings"]
    G --> S["Synthesizer Agent"]
    S --> T["Final Structured Answer"]
    T --> U["Answer + Citations"]

    I["POST /ingest"] --> I1["Company Resolution"]
    I1 --> I2["SEC Filing Retrieval"]
    I2 --> I3["Parsing and Chunking"]
    I3 --> I4["Embedding Generation"]
    I4 --> I5["ChromaDB Persistence"]
```

### Routing and Retry Logic

- The query planner generates a structured `queryDecompose` object containing the company, year hints, intent, requested sections, and optimized retrieval query.
- `assign_workers` maps five supported sections to their corresponding worker agents.
- Unrecognized section names are ignored by the routing function.
- Each worker retrieves up to 20 documents and reranks the candidates to retain the top 5.
- `report` requests use domain-specific financial analysis prompts.
- `specific` requests use a focused question-answering prompt.
- LiteLLM calls retry `RateLimitError` up to five attempts.
- Retry delays use exponential backoff (`2**attempt`) with up to 0.5 seconds of random jitter.
- Worker LLM calls are controlled using an `asyncio.Semaphore(2)`.
- If no valid final response is produced, the API returns `No relevant disclosures were found.` with an empty citation list.

## Key Components

| Component | File | Responsibility |
|---|---|---|
| FastAPI Application | `backend/app/main.py` | Defines API endpoints, request models, response models, ingestion, and query execution. |
| Shared Graph State | `backend/graph/state.py` | Defines `GraphState`, message accumulation, citation structures, and the additive reducer for completed worker findings. |
| Graph Workflow | `backend/graph/workflow.py` | Constructs and compiles the LangGraph StateGraph, including conditional routing and worker-to-synthesizer edges. |
| Query Planner | `backend/nodes/query_decompose.py` | Decomposes user questions into structured financial research tasks and resolves company names to tickers. |
| Worker Router | `backend/nodes/assign_workers.py` | Dynamically dispatches requests to relevant financial agents using LangGraph `Send`. |
| Financial Workers | `backend/nodes/workers.py` | Implements Revenue, Profitability, Liquidity, Management, and Risk agents. Each worker performs metadata-filtered retrieval and evidence-based analysis. |
| Synthesizer | `backend/nodes/synthesizer.py` | Aggregates worker findings and produces the final structured financial response. |
| LLM Gateway | `backend/config/llm_gateway.py` | Centralizes model configuration, embeddings, reranking, structured LLM calls, concurrency control, retries, and LangSmith tracing. |
| Output Schemas | `backend/output_val/structured_outputs.py` | Defines Pydantic schemas for query decomposition, worker findings, citations, and final responses. |
| Database Construction | `backend/nodes/constructDB.py` | Coordinates SEC filing retrieval, document conversion, and vector database indexing. |
| SEC Filing Fetcher | `backend/utils/fetch_filings.py` | Retrieves 10-K, 10-Q, and 8-K filings using edgartools. |
| Filing Parser | `backend/utils/convert_filings_updated.py` | Extracts filing sections, normalizes text, filters duplicates, and creates overlapping chunks. |
| Vector Store | `backend/vectordb/vectorstore.py` | Manages ChromaDB persistence, document insertion, deterministic IDs, and collection clearing. |
| Reranker | `backend/utils/reranker.py` | Applies cross-encoder relevance scoring and constructs evidence context for the LLM. |
| Company Resolution | `backend/utils/resolve_c.py` | Resolves company names to ticker symbols using `backend/data/company_lookup.json`. |
| Streamlit Frontend | `frontend/app.py` | Provides the user interface for ingestion, querying, displaying citations, checking backend health, and clearing the vector store. |

## Data and Ingestion Pipelines

### 1. SEC Filing Ingestion

The ingestion pipeline begins at `POST /ingest` and is coordinated by `ConstructDB.build_vectordb`.

1. **Company Resolution:** Normalize the supplied company name and resolve it to a ticker using `backend/data/company_lookup.json`. If no mapping is found, the input is treated as a ticker.
2. **Filing Retrieval:** Use `edgartools` to retrieve SEC 10-K, 10-Q, and 8-K filings for the selected filing year.
3. **Document Parsing:** Convert filing objects into structured document sections using `filings_to_langchain_docs`.
4. **Text Normalization:** Normalize whitespace and remove duplicate or excessively short chunks.
5. **Chunking:** Split oversized sections into chunks of up to 500 words with 50-word overlap.
6. **Metadata Enrichment:** Attach filing metadata to every LangChain Document.
7. **Embedding Generation:** Generate normalized embeddings using `BAAI/bge-small-en-v1.5`.
8. **Vector Indexing:** Insert documents into ChromaDB in batches of 350 using deterministic SHA-256 document IDs.

### 2. Document Metadata

Each indexed document contains the following metadata:

| Field | Description |
|---|---|
| `ticker` | Company ticker symbol |
| `form` | SEC filing type: 10-K, 10-Q, or 8-K |
| `filing_date` | Original filing date |
| `filing_year` | Filing year |
| `accession_number` | SEC filing accession identifier |
| `section` | Filing section or item |
| `source` | Document source, currently SEC |
| `chunk_id` | Identifier for the generated chunk |

### 3. Query-Time Retrieval

1. The planner extracts the company, intent, requested financial sections, year hints, and optimized query.
2. The router dispatches the shared graph state to the requested financial workers.
3. Each worker constructs metadata filters using ticker, filing form, section, and source.
4. ChromaDB performs similarity retrieval with `k=20`.
5. A cross-encoder reranks the retrieved documents and selects the top 5.
6. The selected evidence is passed to the worker LLM alongside the original question.
7. The worker generates structured findings and supporting citations.
8. The synthesizer combines findings from all selected workers into a final response.

## Storage and Database Design

### ChromaDB

The vector database uses local persistent ChromaDB storage.

| Environment | Persistence Directory |
|---|---|
| Local execution | `backend/chroma_db/` |
| Cloud Run | `/tmp/chroma_db` |

The implementation uses `langchain_chroma.Chroma` without explicitly specifying a collection name, so the default collection is used.

Cloud Run uses instance-local temporary storage. Indexed documents should therefore not be considered durable across instance replacement or scaling.

### Retrieval Configuration

| Parameter | Value |
|---|---|
| Embedding Model | `BAAI/bge-small-en-v1.5` |
| Embedding Normalization | Enabled |
| Initial Retrieval Top-K | 20 |
| Reranking Model | `cross-encoder/ms-marco-MiniLM-L-6-v2` |
| Reranking Top-K | 5 |
| Supported Worker Filing Types | 10-K, 10-Q |
| Worker Domains | Revenue, Profitability, Liquidity, Management, Risk |
| Ingestion Batch Size | 350 |

Note: Although the planner extracts filing-year information, the current worker retrieval filters do not apply a year predicate.

## Structured Output Schemas

Pydantic models enforce consistent outputs across the agent workflow.

| Schema | Purpose |
|---|---|
| `queryDecompose` | Structured query planning and task decomposition |
| `Finding` | Individual financial finding or claim |
| `sectionOutput` | Structured worker output |
| `Citation` | Filing form, section, and accession number |
| `final_answer` | Final synthesized answer and citations |

Definitions are maintained in `backend/output_val/structured_outputs.py`.

## Configuration and Environment Variables

The backend uses `python-dotenv` to load environment variables.

| Variable | Purpose |
|---|---|
| `GROQ_API_KEY` | Authentication for Groq-hosted LLMs |
| `LANGSMITH_API_KEY` | LangSmith authentication |
| `LANGSMITH_TRACING` | Enables or disables LangSmith tracing |
| `BACKEND_URL` | FastAPI base URL used by the Streamlit frontend |



## Docker Deployment

The backend Docker image is built using `backend/Dockerfile`.

The Dockerfile:

- Uses `python:3.12.12-slim`.
- Installs `uv`.
- Installs dependencies using the committed `uv.lock`.
- Copies the backend application into `/app`.
- Exposes port `8080`.
- Starts FastAPI using Uvicorn.

Build the image from the repository root:

```bash
docker build -t fin-agentic-assistant:latest ./backend
```

Run this to run docker image in Backend Folder:

```bash
docker run --env-file .env -p 8000:8080 sohamdatta05/fin-agentic-assistant:latest
```

The `.env` file must be present in the current working directory and contain the required backend environment variables.

## Engineering Considerations and Limitations

- The backend and frontend communicate through HTTP APIs.
- The current implementation does not provide a separate authentication or tenant-isolation layer.
- `/clear_vectorstore` clears the shared Chroma collection and is a destructive operation.
- The ingestion endpoint processes one filing year per request.
- The filing fetcher retrieves 8-K filings, but the financial workers currently filter retrieval to 10-K and 10-Q.
- Filing-year metadata is stored but is not currently applied as a retrieval filter.
- Cloud Run's `/tmp` storage is ephemeral and should not be treated as persistent production storage.
- The system uses structured Pydantic outputs to constrain planner, worker, and synthesis responses.
- LangSmith tracing provides visibility into LLM invocation execution when enabled.

## Historical Deployment

The backend was successfully deployed to Google Cloud Run on July 28, 2026.

- Platform: Google Cloud Run
- Region: `asia-south1`
- Containerization: Docker
- Container Registry: Docker Hub
- Resources: 1 vCPU, 2 GiB memory

Deployment evidence is maintained in [`deployment/deployment-evidence.yaml`](deployment/deployment-evidence.yaml).

The historical deployment is currently unavailable because its associated Google Cloud billing account was closed.

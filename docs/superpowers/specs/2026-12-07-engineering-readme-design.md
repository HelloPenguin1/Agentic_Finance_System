# Engineering README Design

## Goal

Replace the repository README with a concise, engineering-focused guide for AI Engineering roles. The document must be grounded only in code, configuration, and deployment artifacts present in this repository.

## Scope

- Describe the system's FastAPI, LangGraph, retrieval, ingestion, reranking, and Streamlit implementation using verified file paths and symbols.
- Include a Mermaid `flowchart TD` that matches the implemented control flow, including shared state, routing, and fallback or retry behavior where present.
- Provide compact technologies, components, ingestion, storage/schema, configuration, setup, and run sections.
- End with the exact Docker run command supplied by the user.
- Follow that command with a brief historical Cloud Run note and a link to `deployment/deployment-evidence.yaml`; do not make deployment history the README's focus.

## Content Structure

1. Title, concise overview, and entry-point references.
2. Technology table grouped by responsibility, using exact libraries, models, and services confirmed from the codebase.
3. Architecture and control-flow summary with Mermaid diagram.
4. Component map with file paths, responsibilities, I/O, and code-defined parameters or guardrails.
5. Numbered pipelines for SEC filing ingestion and query-time retrieval.
6. Storage, metadata, environment variables, and local/Docker setup.
7. Required Docker command and small historical deployment note at the end.

## Accuracy Rules

- Do not infer unavailable infrastructure, data schemas, metrics, or model settings.
- Label historical Cloud Run details as historical and link the repository evidence file.
- Prefer short tables, bullets, and concrete references over promotional language.
- Preserve the README as the only product-documentation artifact changed by implementation; this design document is workflow metadata.

## Verification

- Validate Markdown whitespace with `git diff --check`.
- Confirm every cited path exists using `rg --files`.
- Re-read the final README against this document and the user-supplied required closing command.

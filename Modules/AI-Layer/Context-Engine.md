# Context Engine

## Purpose

The Context Engine collects code, logs, and telemetry from the platform and prepares them for AI processing. It assembles the input context that the LLM needs to generate an accurate patch.

## Inputs

- Error log or stack trace from the remediation task
- File path of the affected source code
- Branch and commit SHA from the failure
- Source code stored in the remediation record
- Repository metadata (language, framework)
- Related code chunks from vector similarity search (v2)

## Processing

### Context Engine v1 — Structured Bundles

The Context Engine assembles provenance-tracked `ContextBundle` objects with labeled fragments:

1. **Error context extraction** — The error log, file path, branch, and commit SHA are read from the remediation record
2. **Source code inclusion** — Fetched from git at the specified commit/branch, or the stored `rem_source_code` field
3. **Description context** — User-provided description (if distinct from error log)
4. **Security metadata** — Severity, category, CWE, rule from security scan findings

Each fragment carries a `ContextSource` label (`error_log`, `git_fetch`, `user_input`, `security_finding`, `vector_search`) for provenance tracking.

### Context Engine v2 — Vector-Based Retrieval

The v2 enhancement adds embedding-based search over repository code:

1. **Indexing** — Repository files are crawled via git tree, split into overlapping chunks (60 lines, 10-line overlap), and embedded using TF-IDF feature hashing into 512-dimensional vectors
2. **Lazy indexing** — Repos are indexed on first access (when a remediation for that repo is processed) and cached in memory
3. **Similarity search** — Error log + description + file path are embedded as a query; cosine similarity finds the top-3 most relevant code chunks from the same repo
4. **Fragment inclusion** — Retrieved chunks (above a 0.15 similarity threshold, excluding the target file itself) are added as `vector_search` fragments in the context bundle

The embedding approach uses feature hashing (hashing trick) with FNV-1a, which is self-contained and requires no external API. It can be upgraded to real embeddings (OpenAI, Cohere) by swapping the `Embed()` function.

## Outputs

- `ContextBundle` with labeled fragments and provenance tracking
- JSON-serialized bundle stored in remediation metadata for audit
- Formatted user prompt via `BuildPromptFromBundle()`

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/vector-search/index` | Index a repository for vector search |
| POST | `/vector-search/search` | Query indexed code by similarity |
| GET | `/vector-search/stats` | Report vector store statistics |

## Key Paths

| Purpose | Path |
|---------|------|
| Context Engine service | `app/services/contextengine/service.go` |
| Context types (bundle, fragment) | `app/services/contextengine/types.go` |
| Prompt builder | `app/services/contextengine/prompt.go` |
| Vector store (in-memory) | `app/services/vectorstore/store.go` |
| TF-IDF embedding | `app/services/vectorstore/embedding.go` |
| Code indexer | `app/services/vectorstore/indexer.go` |
| Vector search controller | `app/api/controller/vectorsearch/controller.go` |
| Vector search handler | `app/api/handler/vectorsearch/handler.go` |

## Status

**Implemented** — Both v1 (structured provenance bundles) and v2 (vector-based retrieval) are implemented and integrated into the AI remediation pipeline.

## Future Work

- Upgrade to real embedding models (OpenAI, Cohere) for higher-quality vectors
- Persistent vector storage (pg_vector) instead of in-memory
- Multi-file context inclusion for cross-file bugs
- Dependency graph analysis for import chain context
- Historical remediation context (similar past fixes)
- Incremental indexing (re-index only changed files on push)

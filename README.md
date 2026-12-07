# CodeLens: Local Semantic Code Search

> Ask questions about a codebase in plain English and get the exact files, functions and line numbers that answer them. It runs fully offline, with no paid APIs.

**Status:** In development (MVP phase)

---

## 1. Problem Statement

Developers joining a new codebase, or returning to an old one, spend a large part of their time answering one question: **"where is X handled?"**

Typical tools fall short:

| Tool | Limitation |
|------|------------|
| `grep` / IDE search | Matches exact keywords only. Searching "login" misses `authenticateUser()` or `verifyCredentials()`. |
| Reading folder by folder | Slow, and does not scale beyond small repos. |
| Cloud AI code assistants | Require sending proprietary code to third parties, cost money, and need internet access. |

**CodeLens solves this by searching code by meaning instead of by keyword**, entirely on the developer's own machine.

### Example

```
Query:  "where is password hashing done?"

1. src/auth/user.service.js   L42-60   hashPassword()      score 0.82
2. src/utils/crypto.js        L10-25   bcryptWrapper()     score 0.78
3. src/models/user.model.js   L88-95   pre('save') hook    score 0.71
```

---

## 2. Goals and Non-Goals

### Goals
- Semantic search over any local or GitHub repository
- Function/class-level results with file path and line numbers
- 100% local: no API keys, no data leaves the machine
- Measurable retrieval quality (Recall@k, MRR) with a reproducible benchmark
- Clean, documented, testable codebase

### Non-Goals (for v1)
- Code generation or auto-editing
- Real-time indexing of unsaved editor changes
- Multi-repo organization-wide search
- Cloud hosting or multi-user auth

---

## 3. Features

**MVP**
- [ ] Ingest a repo (local path or Git URL), respecting `.gitignore`
- [ ] Language-aware chunking (function/class level)
- [ ] Local embedding generation
- [ ] Vector storage and similarity search
- [ ] CLI and/or web UI for querying
- [ ] Results with file, line range, snippet, score

**v1**
- [ ] Hybrid search (keyword BM25 + semantic) with score fusion
- [ ] Re-ranking of top results
- [ ] Incremental re-indexing (only changed files)
- [ ] Evaluation suite with a labeled query set
- [ ] Optional local LLM (Ollama) to produce a natural-language answer with citations

**Later**
- [ ] VS Code extension
- [ ] Support for more languages
- [ ] Call-graph aware results

---

## 4. How It Works

### Phase 1: Indexing (run once per repo, then incrementally)

```
Repo -> File Filter -> Chunker (AST) -> Embedding Model -> Vector Store
```

1. **File filter**: include source files only; skip `node_modules`, build output, binaries, and anything in `.gitignore`.
2. **Chunker**: parse each file with `tree-sitter` and split at function/class boundaries. Each chunk stores `file_path`, `start_line`, `end_line`, `language`, `symbol_name`.
3. **Embedder**: convert each chunk to a dense vector using a local `sentence-transformers` model.
4. **Store**: persist vectors and metadata in Postgres with `pgvector`.

### Phase 2: Query (every search)

```
Query -> Embedding -> Vector Search (+ BM25) -> Fusion/Re-rank -> Results
```

1. Embed the user's question with the same model.
2. Retrieve the top-K nearest chunks by cosine similarity.
3. (v1) Combine with keyword results and re-rank.
4. Return ranked results with snippets and locations.

---

## 5. Architecture

```
+-----------+     +----------------+     +-------------------+
|  Web UI   | --> |   API Server   | --> |  Search Service   |
| (Next.js) |     |   (FastAPI)    |     | embed + retrieve  |
+-----------+     +----------------+     +---------+---------+
                          |                        |
                          v                        v
                  +---------------+      +------------------+
                  | Indexer Job   | ---> | Postgres+pgvector|
                  | chunk + embed |      +------------------+
                  +---------------+
```

---

## 6. Tech Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Language (core) | Python 3.11+ | Best ecosystem for embeddings and parsing |
| Parsing | `tree-sitter` | Accurate, multi-language syntax trees |
| Embeddings | `sentence-transformers` (`all-MiniLM-L6-v2`, optionally a code-specific model) | Free, runs on CPU |
| Vector DB | PostgreSQL + `pgvector` | Familiar, production-grade, one DB for vectors and metadata |
| Keyword search | Postgres full-text search or `rank_bm25` | Enables hybrid retrieval |
| API | FastAPI | Typed, fast, auto-generated docs |
| Frontend | Next.js + TypeScript | Search UI with result highlighting |
| Local LLM (optional) | Ollama | Offline answer generation |
| Testing | `pytest` | Unit and integration tests |
| Tooling | Docker Compose, `ruff`, GitHub Actions | Reproducible setup and CI |

---

## 7. Project Structure

```
codelens/
├── README.md
├── docker-compose.yml
├── pyproject.toml
├── docs/
│   ├── architecture.md
│   └── decisions/            # Architecture Decision Records (ADRs)
├── backend/
│   ├── app/
│   │   ├── api/              # FastAPI routes
│   │   ├── indexer/          # file walker, chunker, embedder
│   │   ├── search/           # vector search, BM25, fusion, rerank
│   │   ├── db/               # schema, migrations
│   │   └── config.py
│   └── tests/
├── frontend/                 # Next.js app
├── eval/
│   ├── queries.yaml          # labeled benchmark queries
│   └── run_eval.py           # computes Recall@k and MRR
└── scripts/
```

---

## 8. Getting Started

> Commands below describe the intended setup and will be finalized as the project is built.

### Prerequisites
- Python 3.11+
- Docker and Docker Compose
- Node.js 20+ (for the web UI)

### Setup

```bash
git clone <repo-url>
cd codelens
docker compose up -d db          # start Postgres + pgvector
pip install -e ".[dev]"
python -m app.indexer --path /path/to/target/repo
uvicorn app.main:app --reload
```

### Query

```bash
curl "http://localhost:8000/search?q=where+is+password+hashing+done&k=5"
```

---

## 9. Evaluation

Retrieval quality is measured, not guessed.

1. Pick a target repo and write **30-50 realistic questions**, each labeled with the correct file(s)/function(s) in `eval/queries.yaml`.
2. Run `python eval/run_eval.py`.
3. Metrics reported:
   - **Recall@k** (k = 1, 3, 5): how often the right chunk appears in the top k
   - **MRR** (Mean Reciprocal Rank): how high the right chunk ranks
   - **Latency** (p50/p95 per query)

Experiments to track in `docs/experiments.md`:

| Experiment | Recall@5 | MRR | Notes |
|------------|----------|-----|-------|
| Fixed-size chunks (baseline) | TBD | TBD | |
| AST function-level chunks | TBD | TBD | |
| + Hybrid BM25 | TBD | TBD | |
| + Re-ranking | TBD | TBD | |

---

## 10. Design Decisions

Key choices are documented as ADRs in `docs/decisions/`, for example:

- **ADR-001:** Why pgvector over FAISS or a dedicated vector DB
- **ADR-002:** Why AST-based chunking over fixed-size windows
- **ADR-003:** Embedding model selection and tradeoffs (size vs. quality vs. speed)

---

## 11. Limitations

- Embedding quality depends on the model; general text models may under-perform on code-heavy queries.
- Very large repos need batching and may take minutes to index on CPU.
- Results are only as fresh as the last index run.

---

## 12. Roadmap

| Milestone | Scope |
|-----------|-------|
| M1 | Indexer + embeddings + vector search (CLI) |
| M2 | API + web UI |
| M3 | Evaluation suite + baseline metrics |
| M4 | Hybrid search + re-ranking, measured improvements |
| M5 | Incremental indexing + Docker + CI |
| M6 | Optional Ollama answer generation, docs polish, demo |

---

## 13. Contributing

1. Fork and create a feature branch
2. Run `ruff check .` and `pytest` before committing
3. Open a PR with a clear description and, for search changes, updated eval numbers

---

## 14. License

MIT
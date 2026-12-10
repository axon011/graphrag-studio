# GraphRAG Studio

A small web app on top of [`graphrag-agent`](https://github.com/axon011/graphrag-agent): paste or upload
text, build a typed **knowledge graph** from it, look at the graph in the browser, and ask questions
that are answered from a **k-hop subgraph** with the retrieved relations listed as citations.

Plain vector RAG retrieves *passages*. GraphRAG retrieves *structure*, which is meant to help with
multi-hop questions ("how is X connected to Y?"). That advantage is the design goal; this repo does not
measure it against a flat-RAG baseline.

```
 ┌── Next.js + TypeScript frontend ──┐        ┌── FastAPI backend ──────┐
 │  force-directed graph view        │  HTTP  │  /api/build  /api/upload│
 │  document input                   │ ─────▶ │  /api/graph  /api/ask   │
 │  chat panel + citations           │        │  /api/health /api/reset │
 └───────────────────────────────────┘        └──────────┬──────────────┘
                                                         │ in-memory state
                                                  ┌──────▼──────┐
                                                  │ graphrag-   │
                                                  │ agent (lib) │
                                                  │ extract→KG  │
                                                  │ →k-hop      │
                                                  └─────────────┘
```

The graph engine is the separate [`graphrag-agent`](https://github.com/axon011/graphrag-agent) library;
Studio is the application layer on top of it. All state lives in memory in one backend process and is
lost on restart.

## What works today

- `POST /api/build` ingests raw text, `POST /api/upload` ingests a text file, `POST /api/reset` clears the graph.
- `GET /api/graph` returns nodes and edges for the visualisation; `GET /api/health` returns graph stats.
- `POST /api/ask` links the question to entities, expands k hops, and returns an answer, citations and the subgraph.
- The frontend renders the graph (entities coloured by type), highlights the retrieved subgraph, and has a chat panel.
- Extraction uses the LLM provider chosen by `GRAPHRAG_LLM` (`api|codex|claude|gemini|off`, default `auto`).
  With `off`, or when no provider is found, it falls back to the heuristic extractor, which produces
  `co_occurs_with` edges only.

## Demo

![GraphRAG Studio](docs/screenshot-home.png)

_A graph built from one document: 52 entities and 49 relations, entities coloured by type._

![GraphRAG Studio, question asked](docs/screenshot-thesis.png)

_The same graph after a question: the retrieved subgraph is highlighted and the rest dims. In this
screenshot the cited relations are all `co_occurs_with`, which is what the heuristic extractor
produces, even though the header badge reads "llm". So it shows the UI and the highlighting, not typed
LLM-extracted relations._

## Stack

- **Frontend:** Next.js 15 (App Router), TypeScript, React 19, `react-force-graph-2d`
- **Backend:** FastAPI, Pydantic, the `graphrag-agent` package
- **LLM:** provider-agnostic via `graphrag-agent` (`GRAPHRAG_LLM=api|codex|claude|gemini|off`)

## Run it

```bash
# backend
cd backend
pip install -r requirements.txt          # installs graphrag-agent from its git URL
uvicorn app.main:app --reload --port 8000

# frontend
cd frontend
cp .env.local.example .env.local         # points at http://localhost:8000
npm install && npm run dev               # http://localhost:3000
```

Then build a graph from some text:

```bash
curl -X POST localhost:8000/api/build \
     -H 'content-type: application/json' \
     -d '{"text": "Perinet builds industrial IoT devices. The MessageSense module publishes telemetry over MQTT. Perinet uses MQTT for device communication.", "source": "demo"}'

curl -X POST localhost:8000/api/ask \
     -H 'content-type: application/json' \
     -d '{"question": "How is Perinet connected to MQTT?"}'
```

Setup details and environment variables: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Tests

```bash
cd backend && python -m pytest -q        # offline, no API key needed (GRAPHRAG_LLM=off)
```

22 tests: API routes and an extraction cache module (`backend/app/cache.py`). The cache is tested but
not used by the app yet.

## Roadmap

Nothing in this section is built. The `docs/` folder describes the intended design.

- **Document librarian**: per-file labels derived from the graph, concept search, `/api/docs`,
  `/api/search`, `/api/ingest` (ingest a folder), `/api/enrich`.
- **Librarian crew**: a LangGraph crew (Cataloguer, Linker, Critic, bounded Repair) that proposes
  `supersedes` / `derived_from` / `duplicates` links between documents.
- **MCP tools**: `search_docs`, `get_document`, `get_labels`, `find_related`, `ingest_path`
  (none would move, rename or delete files; see [ADR 0004](docs/adr/0004-propose-never-move.md)).
- **SQLite store** for documents, labels, links and the extraction cache (design in
  [DATA_MODEL.md](docs/DATA_MODEL.md)); wiring `backend/app/cache.py` into ingestion.
- **Langfuse tracing**, optional.
- **Measured comparison** with flat vector RAG on multi-hop questions.
- Auth on write routes (`/api/reset` is open today) and a persistent graph.

## Documentation

The files in `docs/` are design documents for the roadmap above, except where they match the routes
listed under "What works today".

| Document | What it covers |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Planned layers and request flows |
| [DATA_MODEL.md](docs/DATA_MODEL.md) | Planned SQLite schema |
| [AGENTS.md](docs/AGENTS.md) | Planned crew roles |
| [API.md](docs/API.md) | Planned HTTP routes and MCP tools |
| [DEVELOPMENT.md](docs/DEVELOPMENT.md) | Setup, env vars, testing |
| [adr/](docs/adr/) | Decision records |

## License

MIT, see [LICENSE](LICENSE).

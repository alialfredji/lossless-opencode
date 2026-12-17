# How it works

LCM stores every conversation message in SQLite, indexes message and summary text with FTS5/BM25, and compacts older history into a summary DAG instead of a single flat summary.

```text
User Message
    |
    v
chat.message hook
    |
    v
Persist to DB -----> Track Session
    |
    v
messages.transform hook
    |
    v
Check Compaction Thresholds
    |
    +-------------------------------+
    | threshold met                 |
    v                               |
Compaction Engine                   |
    |                               |
    v                               |
Summarize Messages                  |
    |                               |
    v                               |
Store in DAG -----> Update FTS <----+
    |
    v
Assemble Context
    |
    v
BM25 Retrieve Relevant
    |
    v
Format XML
    |
    v
Return Transformed Messages
```

High-level flow:

1. Persist incoming messages to SQLite.
2. Detect oversized content and replace it with a large-file placeholder.
3. Index messages and summaries for BM25 search.
4. Summarize unsummarized history once message or token thresholds are crossed.
5. Condense summaries upward into a DAG as depth grows.
6. Reassemble context from root summaries, leaf summaries, and the fresh tail under the token budget.
7. Expose retrieval tools so the model can drill back into exact history when needed.

Core ideas:

- Hierarchical summarization: leaf summaries cover raw messages, deeper summaries condense earlier summaries.
- DAG history: parent-child summary links preserve structure instead of flattening everything.
- BM25 retrieval: `lcm_grep` and `lcm_expand_query` recover exact prior details from persisted history.

## Architecture

Module overview:

- `src/index.ts` — plugin entry point, hook wiring, tool registration.
- `src/pipeline.ts` — main message transform pipeline.
- `src/messages/persistence.ts` — message persistence and unsummarized-message queries.
- `src/compaction/engine.ts` — summarization orchestration, condensation, deterministic truncation.
- `src/context/assembler.ts` — context selection under budget.
- `src/context/formatter.ts` — XML-style summary and large-file formatting.
- `src/search/indexer.ts` — FTS5 indexing and BM25 retrieval.
- `src/summaries/dag-store.ts` — summary storage, edges, and DAG tree reconstruction.
- `src/files/large-file-handler.ts` — oversized content detection and storage.
- `src/session/manager.ts` — session lifecycle helpers plus `lcm_new` and `lcm_reset`.
- `src/db/database.ts` / `src/db/migrations.ts` — SQLite setup and schema.
- `src/integrity/checker.ts` — integrity checks and repair helpers.
- `src/summarization/summarizer.ts` — prompt construction, chunking, LLM summarization calls.
- `src/errors/handler.ts` — retry, fallback, and error logging helpers.

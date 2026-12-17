# Tools and commands

## `lcm_grep`

BM25 full-text search across persisted conversation history.

Args:

- `query: string` required
- `limit?: number` default `10`
- `type?: "messages" | "summaries" | "all"` default `"all"`

Examples:

```text
lcm_grep(query="foreign key failure")
lcm_grep(query="reset session", type="summaries", limit=5)
```

## `lcm_describe`

Shows session state: total messages, fresh tail, summary DAG counts, token budget usage, FTS counts, and compaction level.

Args: none.

Example:

```text
lcm_describe()
```

## `lcm_expand_query`

Expands a summary, a message range, or a search query into full stored content.

Args:

- `target: string` required. Accepts a summary UUID, `messages:N-M`, or a free-text search query.
- `format?: "full" | "condensed"` default `"full"`

Examples:

```text
lcm_expand_query(target="messages:10-25")
lcm_expand_query(target="550e8400-e29b-41d4-a716-446655440000", format="condensed")
lcm_expand_query(target="migration error")
```

## Commands

The plugin registers two session-management commands through the OpenCode tool hook:

- `lcm_new` — generates a new session ID and starts a fresh tracked session.
- `lcm_reset` — deletes messages, summaries, and large-file records for the current session.

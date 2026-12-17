# Configuration

Configure the plugin under the `lcm` key. Defaults come from `DEFAULT_CONFIG` in `src/types.ts` and are re-exported via `src/config/defaults.ts`.

| Key | Type | Default | Notes |
|---|---|---|---|
| `dataDir` | `string` | `".lcm"` | Runtime directory for SQLite DB and log/output files. |
| `maxContextTokens` | `number` | `120000` | Global context budget for assembled LCM context. |
| `softTokenThreshold` | `number` | `100000` | Preferred threshold before compaction pressure increases. |
| `hardTokenThreshold` | `number` | `150000` | Aggressive threshold before harder compaction behavior. |
| `freshTailSize` | `number` | `64` | Max recent unsummarized messages kept in full text. |
| `maxLeafSummaryTokens` | `number` | `1200` | Target size for depth-0 summaries. |
| `maxCondensedSummaryTokens` | `number` | `2000` | Target size for condensed summaries. |
| `leafSummaryBudget` | `number` | `1200` | Token budget used when chunking raw messages for summarization. |
| `condensedSummaryBudget` | `number` | `2000` | Budget used for deterministic truncation / higher-level compaction. |
| `maxSummaryDepth` | `number` | `5` | Maximum DAG depth before deterministic truncation. |
| `summaryMaxOverageFactor` | `number` | `3` | Allowed summary overage factor. Present in config shape for tuning. |
| `compactionBatchSize` | `number` | `10` | Batch size config key exposed by the plugin. |
| `aggressiveThreshold` | `number` | `3` | Depth at or above which compaction becomes aggressive. |
| `model` | `string` | `""` | Empty string means derive the model from the active OpenCode session. Non-empty values must look like `provider:model` or `provider/model`. |
| `enableIntegrity` | `boolean` | `true` | Enables integrity-related config state. |
| `enableFts` | `boolean` | `true` | Enables full-text-search-related config state. |
| `largeFileThreshold` | `number` | `50000` | Token threshold for large-file extraction. |
| `dbPath` | `string` | `".lcm/lcm.db"` | SQLite database path. Relative paths resolve from the plugin config directory. |
| `summarizeAfterMessages` | `number` | `20` | Trigger summarization after this many unsummarized messages. |
| `summarizeAfterTokens` | `number` | `20000` | Trigger summarization after this many unsummarized tokens. |

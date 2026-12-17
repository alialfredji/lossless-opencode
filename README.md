# lossless-opencode

[![npm](https://img.shields.io/npm/v/lossless-opencode)](https://www.npmjs.com/package/lossless-opencode)
[![tests](https://img.shields.io/badge/tests-181%20passing-brightgreen)](https://github.com/alialfredji/lossless-opencode)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

An [OpenCode](https://opencode.ai) plugin that keeps long sessions in context without throwing old messages away.

- For OpenCode users whose long sessions lose detail when old context gets cut or flattened.
- Old history is compressed into layers of summaries (LCM, Lossless Context Management).
- Every original message stays stored, so the model can search and pull back exact details.

Status: early (v0.1.2), last updated April 2026.

## Quick start

Install from npm:

```bash
bun add lossless-opencode
```

Add it to your OpenCode config (`~/.config/opencode/opencode.json`):

```json
{
  "plugin": [
    "lossless-opencode"
  ]
}
```

With custom options (all go under the `lcm` key):

```json
{
  "plugin": [
    ["lossless-opencode", {
      "lcm": {
        "model": "anthropic/claude-sonnet-4-20250514",
        "maxContextTokens": 120000,
        "freshTailSize": 64
      }
    }]
  ]
}
```

All options: [docs/configuration.md](docs/configuration.md).

## Usage

The plugin works on its own once loaded. It also gives the model these tools:

- `lcm_grep`: search the stored history (BM25 full-text search).
- `lcm_describe`: show session state, summary counts and token use.
- `lcm_expand_query`: expand a summary, a message range or a search back into full text.
- `lcm_new`: start a fresh tracked session.
- `lcm_reset`: delete stored data for the current session.

Arguments and examples: [docs/tools.md](docs/tools.md).

## How it works

Every message is saved in SQLite (by default in `.lcm/`) and indexed for search.
When enough new messages or tokens pile up, older ones are summarized.
Summaries are condensed again into deeper levels, linked as a tree (a DAG).
Each turn, the context is rebuilt from the summaries plus the most recent messages, within a token budget.
Details: [docs/how-it-works.md](docs/how-it-works.md).

## Development

```bash
bun install
bun test
bun run typecheck
bun run bench
```

There is no separate build step. Bun runs `src/index.ts` directly.

## Docs

- [docs/configuration.md](docs/configuration.md): every config option and its default.
- [docs/tools.md](docs/tools.md): tools and commands with examples.
- [docs/how-it-works.md](docs/how-it-works.md): flow diagram and module overview.
- [docs/troubleshooting.md](docs/troubleshooting.md): common problems.
- [LLM-MAP.md](LLM-MAP.md): code map for AI coding agents.

## Credits

- Inspired by the LCM paper: [Lossless Context Management for Agentic AI](https://arxiv.org/abs/2502.14258)
- Reference implementation inspiration: [lossless-claw](https://github.com/martian-engineering/lossless-claw)

## License

MIT

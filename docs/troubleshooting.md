# Troubleshooting

- Plugin loads but config is ignored: use the `plugin` array with a `lossless-opencode` entry and put settings under `lcm`.
- Unexpected model validation error: `model` must be empty or match `provider:model` / `provider/model`.
- `.lcm` keeps showing up in git: add `.lcm/` to `.gitignore` in consuming repos too if needed.
- Search returns no useful results: confirm the session has persisted history and FTS is enabled in config.
- Native compaction still happens: LCM sets a high OpenCode token budget, but OpenCode still needs the plugin loaded for custom compaction to run.
- Session reset fails on old runtime data: delete the local `.lcm/` directory and start a fresh session.

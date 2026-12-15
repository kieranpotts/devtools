# Codex settings

`~/.codex/config.toml` holds the user-level configuration for the OpenAI Codex
CLI. It is symlinked from [`config.toml`](./config.toml) by `run/install`.

The file is currently empty apart from commented-out examples, so Codex runs
with its defaults.

> [!NOTE]
> Everything else under `~/.codex` — `auth.json`, session history, logs, and
> SQLite databases — is runtime state or credentials. Do not copy it into this
> repository.

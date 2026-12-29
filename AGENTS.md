# Devtools

Configurations for Kieran Potts' development tools, plus programming fonts
and Windows ports of Unix tools (`make`, `wget`, `jq`, etc., for use in
MSysGit/Git Bash).

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **POSIX** shell (`run/install`).

- **Config files** for various devtools including Claude Code, Ghostty, LazyGit,
  Neovim, Pi, Qwen, Sublime Merge, tmux, VS Code/VSCodium, and Zed.

- **Windows `.exe` ports** for `delta`, `jq`, `lazygit`, etc.

## Project structure

- **`etc/<tool>/`** — Source-of-truth config files, one directory per tool.

- **`bin/`** — Bundled Windows binaries (x86-64/amd64) for use in Git Bash.

- **`run/install`** — POSIX shell installer.

- **`run/install-zeta`** — Pulls the Zeta 2.1 edit prediction model into the
  local Ollama model store and aliases it to `zeta2.1`, the model name
  that `etc/zed/settings.json` points at. Not run by `run/install`, as this
  is not required on all installation targets.

- **`docs/`** — Dev docs.

## Tools

- **`make install`** — Symlink all tracked configs into place (Linux; run from
  Git Bash on Windows for the applicable subset).

- **`make install-zeta`** — Pull the Zeta 2.1 edit prediction model into
  Ollama, for Zed.

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- MUST update `etc/README.md` when adding, removing, or retargeting a config
  file under `etc/`. It is the canonical map of source file to install location.

- MUST add a corresponding symlink command to `run/install` for any new
  config file that should be installed automatically (Docker Desktop's
  settings file is the documented exception. It is copied, not symlinked).

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-31: Unix Shells and POSIX Standards**](https://kieranpotts.com/standards/031/AGENTS.md)

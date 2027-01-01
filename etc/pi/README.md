# Pi config

Run `/model` to pick a model from any provider you are signed in to. See below
for instructions to configure and authenticate with model providers.

Logins are saved to `~/.pi/agent/auth.json`. It holds credentials and MUST NOT
be committed source control.

The devcontainer mounts `~/.pi`, so logins are shared between the host and
the container.

## Model providers

I currently use three model providers with Pi.

- **Ollama**, my default. It serves both local and remote models through a
  single HTTP API running locally, allowing seamless toggling between local
  and cloud models.

- **Anthropic's Claude**, through Pi's built-in `anthropic` provider.

- **OpenAI's Codex**, through Pi's built-in `openai-codex` provider.

Claude and Codex need no entries in `models.json`. Pi already knows their
models, so you only need to sign in.

See Pi's docs on [providers](https://pi.dev/docs/latest/providers) for other
ways to authenticate with these and other model providers.

### Claude

In Pi, run `/login anthropic`, then choose one of the following options.

- **Claude Pro/Max sign-in.** Usage by third-party tools such as Pi, rather
  than via Claude Code, is billed per token as "extra usage". It does not
  count against a subscription plan's usage quota.

- **API key**, billed per token to the API account. Setting the
  `ANTHROPIC_API_KEY` environment variable works too, without `/login`.

### Codex

In Pi, run `/login openai-codex` and sign in with your ChatGPT account. Usage
is deducted from your subscription quota.

The separate `openai` provider (`/login openai`) also accepts a ChatGPT
sign-in, but serves OpenAI's general-purpose GPT models, instead of its
specialist Codex models that are optimized for software engineering tasks.

You may authenticate with both. Use the `openai-codex` models for everyday
software engineering. Use `openai` for research, architectural discussions,
writing, and access to other specialist models. But there is no inherent
reason to prefer a Codex-branded model over a newer general-purpose GPT model
for programming. The distinction between the two has become increasingly
blurred. For example, GPT-5.4, a general-purpose model, incorporated the coding
capabilities of  GPT-5.3-Codex.

### Ollama

There is no need to run `/login` in Pi. Pi talks only to the local Ollama
server, which does not require authentication. The `"apiKey": "ollama"` entry
in `models.json` is a placeholder, not a secret.

Cloud models (those tagged `:cloud`) and the web search tools require the local
Ollama server to be signed in to an ollama.com account. Run this once, on the
host.

```sh
ollama signin
```

Ollama then authenticates cloud requests on Pi's behalf. Local models work
without signing in.

An API key (`OLLAMA_API_KEY`) is needed only to call Ollama Cloud directly at
`https://ollama.com`, bypassing the local server. It's RECOMMENDED do always
go via the local Ollama server, for convenience. See Ollama's docs on
[authentication](https://docs.ollama.com/api/authentication).

#### models.json

Pi's `models.json` configuration SHOULD be maintained manually and MUST be
synchronized with Ollama's "integrations" config – see instructions in the
adjacent directory.

See the [Pi docs](https://pi.dev/docs/latest/models) for more details about
configuring custom models.

`models.json` defines the `ollama` provider models, all served locally via the
Ollama OpenAI-compatible endpoint (`http://127.0.0.1:11434/v1`).

All are reasoning/thinking models with support for tools.

#### cost

Every model sets `cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 }`.
The Pi TUI multiplies these per-million-token rates against usage to render a
running $ total.

Zero is the correct value here for both cloud and local models. Locally-served
models cost real money in electricity but nothing per token. Cloud models I run
on Ollama Cloud's flat subscription quote, not per-token billing.

#### maxTokens

Pi's default `maxTokens` is only 16384 if the field is omitted, which can
truncate long responses ("Model stopped because it reached the maximum output
token limit"). Always set it explicitly. It is capped at 8192 here so a single
verbose reasoning turn cannot dominate the small context window.

#### Context window alignment

My workstation's GPU has ~32 GB VRAM, so Ollama's VRAM-based default `num_ctx`
is **32768** (for the 24–48 GB tier). This is also my explicit config override
— see my Ollama config in the adjacent directory.

`contextWindow` is therefore set to 32768 for every locally-served model to
match. This SHOULD NOT be raised without first raising Ollama's `num_ctx` AND
confirming the larger context still fits in VRAM via `ollama ps` (want "100%
GPU" — CPU offload means it doesn't fit).

64k+ context will offload 27–35B models to CPU, tanking throughput.

Diagnose truncation with `ollama ps` (shows the live context length) or the
Ollama journal (`memory_seq_rm` entries mark tokens being evicted).

The three `:cloud`-tagged models (`glm-5.3-flash:cloud`, `glm-5.3:cloud`,
`kimi-k2.7-code:cloud`) are exempt from this cap, since they run on Ollama's
cloud infrastructure. Their `contextWindow` is set to their native context
length, instead.

Native context lengths per model, per the
[Ollama library](https://ollama.com/library) (2026-07):

| Model                                   | `contextWindow` | Native max  | Note                                                      |
|-----------------------------------------|-----------------|-------------|-----------------------------------------------------------|
| `deepseek-r1:8b` / `:14b` / `:32b`      | 32768           | 128K        | Capped to VRAM tier; local.                               |
| `gemma4:12b` / `:26b` / `:31b`          | 32768           | 256K        | Capped to VRAM tier; local.                               |
| `glm-4.7-flash`                         | 32768           | ~198K       | Capped to VRAM tier; local.                               |
| `glm-5.3-flash:cloud`                   | 1048576         | 1M          | Cloud-served — set to native max, VRAM cap doesn't apply. |
| `glm-5.3:cloud`                         | 999424          | ~976K (~1M) | Cloud-served — set to native max, VRAM cap doesn't apply. |
| `gpt-oss:20b` / `gpt-oss-safeguard:20b` | 32768           | 128K        | Capped to VRAM tier; local.                               |
| `kimi-k2.7-code:cloud`                  | 262144          | 256K        | Cloud-served — set to native max, VRAM cap doesn't apply. |
| `magistral:24b`                         | 32768           | 128K (*)    | Capped to VRAM tier; local.                               |
| `nemotron-3-nano:4b` / `:30b`           | 32768           | 256K / 1M   | Capped to VRAM tier; local.                               |
| `qwen3.6:27b` / `:35b`                  | 32768           | 256K        | Capped to VRAM tier; local.                               |

(*) Mistral recommends ≤40K in practice.

#### Longer-running sessions

When the context window fills, Pi automatically triggers compaction, which
involves summarizing older messages to reduce current context length.

The following settings control Pi's compaction globally. The `reserveTokens`
setting compacts early, before the context window is blown, to leave some
headroom for new response output. The `keepRecentTokens` stops the most recent
context from being compacts — only older messages are summarized.

- `compaction.enabled`: `true`

- `compaction.reserveTokens`: `8192`: Headroom for the response. Compaction
  triggers at `contextWindow - reserveTokens`. For example, if a model's
  `contextWindow` is 32768, the compaction will happen at 32768 - 8192 = 24576.

- `compaction.keepRecentTokens`: `14000`: Recent work kept verbatim through
  each compaction.

These settings have been deliberately reduced from Pi's defaults, which are
`reserveTokens: 16384` and `keepRecentTokens: 20000`. The sum of these two
settings overflows a 32k window. You want to keep the sum well below the
minimum context window you have available for your models.

## Packages

The `packages` setting in `settings.json` lists the third-party Pi packages to
load in every session. It's empty: every extension is built from the
[Pi extensions][pi-repo] bundle and installed into
`~/.pi/agent/extensions/`, where Pi discovers them automatically.

### web-search

The [`web-search`][web-search] extension replaces Ollama's own
`@ollama/pi-web-search` package. It registers two tools, which are available
to models from any provider, not only Ollama's:

- `web_search` searches the web. It returns five results by default.

- `web_fetch` extracts the text content of a web page, given its URL.

Both tools call the local Ollama server's experimental web API, so Ollama MUST
be running. If a tool call fails with an "unauthorized" error, run
`ollama signin`.

Set `KP_PI_WEB_SEARCH_HOST` to override the default server address,
`http://localhost:11434`. Export it before starting Pi; `/reload` isn't
enough, because it doesn't change the environment of the running process.

`web_fetch` does not truncate page content, so a long page can use up much of
a locally-served model's 32k context window.

[pi-repo]: https://github.com/kieranpotts/pi
[web-search]: https://github.com/kieranpotts/pi/blob/latest/dev/src/extensions/web-search/README.md

# openclaude

use claude code with **any llm**, not just claude.

openclaude is a fork of the [claude code source leak](https://gitlawb.com/node/repos/z6MkgKkb/instructkr-claude-code) (exposed via npm source maps on march 31, 2026). we added an openai-compatible provider shim so you can plug in gpt-4o, deepseek, gemini, llama, mistral, or any model that speaks the openai chat completions api. it now also supports the chatgpt codex backend for `codexplan` and `codexspark`.

you still get claude code's tools: bash, file reads and edits, grep, glob, agents, tasks, and mcp. you pick the model.

---

## install

### option a: npm (recommended)

```bash
npm install -g @gitlawb/openclaude
```

### option b: from source (requires bun)

```bash
# Clone from gitlawb
git clone https://node.gitlawb.com/z6MkqDnb7Siv3Cwj7pGJq4T5EsUisECqR8KpnDLwcaZq5TPr/openclaude.git
cd openclaude

# Install dependencies
bun install

# Build
bun run build

# Link globally (optional)
npm link
```

### option c: run directly with bun (no build step)

```bash
git clone https://node.gitlawb.com/z6MkqDnb7Siv3Cwj7pGJq4T5EsUisECqR8KpnDLwcaZq5TPr/openclaude.git
cd openclaude
bun install
bun run dev
```

---

## quick start

### 1. set 3 environment variables

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY=sk-your-key-here
export OPENAI_MODEL=gpt-4o
```

### 2. run it

```bash
# If installed via npm
openclaude

# If built from source
bun run dev
# or after build:
node dist/cli.mjs
```

that's it. the tool system, streaming, file editing, multi-step reasoning — everything works through the model you picked.

the npm package name is `@gitlawb/openclaude`, but the installed cli command is still `openclaude`.

---

## provider examples

### openai

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY=sk-...
export OPENAI_MODEL=gpt-4o
```

### codex via chatgpt auth

`codexplan` maps to gpt-5.4 on the codex backend with high reasoning.
`codexspark` maps to gpt-5.3 codex spark for faster loops.

if you already use the codex cli, openclaude will read `~/.codex/auth.json`
automatically. you can also point it elsewhere with `CODEX_AUTH_JSON_PATH` or
override the token directly with `CODEX_API_KEY`.

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_MODEL=codexplan

# optional if you do not already have ~/.codex/auth.json
export CODEX_API_KEY=...

openclaude
```

### deepseek

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY=sk-...
export OPENAI_BASE_URL=https://api.deepseek.com/v1
export OPENAI_MODEL=deepseek-chat
```

### google gemini (via openrouter)

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY=sk-or-...
export OPENAI_BASE_URL=https://openrouter.ai/api/v1
export OPENAI_MODEL=google/gemini-2.0-flash
```

### ollama (local, free)

```bash
ollama pull llama3.3:70b

export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_BASE_URL=http://localhost:11434/v1
export OPENAI_MODEL=llama3.3:70b
# no API key needed for local models
```

### lm studio (local)

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_BASE_URL=http://localhost:1234/v1
export OPENAI_MODEL=your-model-name
```

### together ai

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY=...
export OPENAI_BASE_URL=https://api.together.xyz/v1
export OPENAI_MODEL=meta-llama/Llama-3.3-70B-Instruct-Turbo
```

### groq

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY=gsk_...
export OPENAI_BASE_URL=https://api.groq.com/openai/v1
export OPENAI_MODEL=llama-3.3-70b-versatile
```

### mistral

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY=...
export OPENAI_BASE_URL=https://api.mistral.ai/v1
export OPENAI_MODEL=mistral-large-latest
```

### azure openai

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY=your-azure-key
export OPENAI_BASE_URL=https://your-resource.openai.azure.com/openai/deployments/your-deployment/v1
export OPENAI_MODEL=gpt-4o
```

---

## environment variables

| variable | required | description |
|----------|----------|-------------|
| `CLAUDE_CODE_USE_OPENAI` | yes | set to `1` to enable the openai provider |
| `OPENAI_API_KEY` | yes* | your api key (*not needed for local models like ollama) |
| `OPENAI_MODEL` | yes | model name (e.g. `gpt-4o`, `deepseek-chat`, `llama3.3:70b`) |
| `OPENAI_BASE_URL` | no | api endpoint (defaults to `https://api.openai.com/v1`) |
| `CODEX_API_KEY` | codex only | Codex/ChatGPT access token override |
| `CODEX_AUTH_JSON_PATH` | codex only | path to a codex cli `auth.json` file |
| `CODEX_HOME` | codex only | alternative codex home directory (`auth.json` will be read from here) |

you can also use `ANTHROPIC_MODEL` to override the model name. `OPENAI_MODEL` takes priority.

---

## runtime hardening

use these commands to keep the cli stable and catch environment mistakes early:

```bash
# quick startup sanity check
bun run smoke

# validate provider env + reachability
bun run doctor:runtime

# print machine-readable runtime diagnostics
bun run doctor:runtime:json

# persist a diagnostics report to reports/doctor-runtime.json
bun run doctor:report

# full local hardening check (smoke + runtime doctor)
bun run hardening:check

# strict hardening (includes project-wide typecheck)
bun run hardening:strict
```

notes:
- `doctor:runtime` fails fast if `CLAUDE_CODE_USE_OPENAI=1` with a placeholder key (`SUA_CHAVE`) or a missing key for non-local providers.
- local providers (for example `http://localhost:11434/v1`) can run without `OPENAI_API_KEY`.
- codex profiles validate `CODEX_API_KEY` or the codex cli auth file and probe `POST /responses` instead of `GET /models`.

### provider launch profiles

use profile launchers to avoid repeated environment setup:

```bash
# one-time profile bootstrap (prefer viable local Ollama, otherwise OpenAI)
bun run profile:init

# preview the best provider/model for your goal
bun run profile:recommend -- --goal coding --benchmark

# auto-apply the best available local/openai provider/model for your goal
bun run profile:auto -- --goal latency

# codex bootstrap (defaults to codexplan and ~/.codex/auth.json)
bun run profile:codex

# openai bootstrap with explicit key
bun run profile:init -- --provider openai --api-key sk-...

# ollama bootstrap with custom model
bun run profile:init -- --provider ollama --model llama3.1:8b

# ollama bootstrap with intelligent model auto-selection
bun run profile:init -- --provider ollama --goal coding

# codex bootstrap with a fast model alias
bun run profile:init -- --provider codex --model codexspark

# launch using persisted profile (.openclaude-profile.json)
bun run dev:profile

# codex profile (uses CODEX_API_KEY or ~/.codex/auth.json)
bun run dev:codex

# OpenAI profile (requires OPENAI_API_KEY in your shell)
bun run dev:openai

# Ollama profile (defaults: localhost:11434, llama3.1:8b)
bun run dev:ollama
```

`profile:recommend` ranks installed ollama models for `latency`, `balanced`, or `coding`, and `profile:auto` can persist the recommendation directly.
if no profile exists yet, `dev:profile` now uses the same goal-aware defaults when picking the initial model.

use `--provider ollama` when you want a local-only path. auto mode falls back to openai when no viable local chat model is installed.
goal-based ollama selection only recommends among models that are already installed and reachable from ollama.

use `profile:codex` or `--provider codex` when you want the chatgpt codex backend.

`dev:openai`, `dev:ollama`, and `dev:codex` run `doctor:runtime` first and only launch the app if checks pass.
for `dev:ollama`, make sure ollama is running locally before launch.

---

## what works

- **all tools**: bash, fileread, filewrite, fileedit, glob, grep, webfetch, websearch, agent, mcp, lsp, notebookedit, tasks
- **streaming**: real-time token streaming
- **tool calling**: multi-step tool chains (the model calls tools, gets results, continues)
- **images**: base64 and url images passed to vision models
- **slash commands**: /commit, /review, /compact, /diff, /doctor, etc.
- **sub-agents**: agenttool spawns sub-agents using the same provider
- **memory**: persistent memory system

## what's different

- **no thinking mode**: anthropic's extended thinking is disabled (openai models use different reasoning)
- **no prompt caching**: anthropic-specific cache headers are skipped
- **no beta features**: anthropic-specific beta headers are ignored
- **token limits**: defaults to 32k max output — some models may cap lower, which is handled gracefully

---

## how it works

the shim (`src/services/api/openaiShim.ts`) sits between claude code and the llm api:

```
Claude Code Tool System
        |
        v
  Anthropic SDK interface (duck-typed)
        |
        v
  openaiShim.ts  <-- translates formats
        |
        v
  OpenAI Chat Completions API
        |
        v
  Any compatible model
```

it translates:
- anthropic message blocks → openai messages
- anthropic tool_use/tool_result → openai function calls
- openai sse streaming → anthropic stream events
- anthropic system prompt arrays → openai system messages

the rest of claude code doesn't know it's talking to a different model.

---

## model quality notes

not all models are equal at agentic tool use. here's a rough guide:

| model | tool calling | code quality | speed |
|-------|-------------|-------------|-------|
| gpt-4o | excellent | excellent | fast |
| deepseek-v3 | great | great | fast |
| gemini 2.0 flash | great | good | very fast |
| llama 3.3 70b | good | good | medium |
| mistral large | good | good | fast |
| gpt-4o-mini | good | good | very fast |
| qwen 2.5 72b | good | good | medium |
| smaller models (<7b) | limited | limited | very fast |

for best results, use models with strong function/tool calling support.

---

## files changed from original

```
src/services/api/openaiShim.ts   — NEW: OpenAI-compatible API shim (724 lines)
src/services/api/client.ts       — Routes to shim when CLAUDE_CODE_USE_OPENAI=1
src/utils/model/providers.ts     — Added 'openai' provider type
src/utils/model/configs.ts       — Added openai model mappings
src/utils/model/model.ts         — Respects OPENAI_MODEL for defaults
src/utils/auth.ts                — Recognizes OpenAI as valid 3P provider
```

6 files changed. 786 lines added. zero dependencies added.

---

## origin

this is a fork of [instructkr/claude-code](https://gitlawb.com/node/repos/z6MkgKkb/instructkr-claude-code), which mirrored the claude code source snapshot that became publicly accessible through an npm source map exposure on march 31, 2026.

the original claude code source is the property of anthropic. this repository is not affiliated with or endorsed by anthropic.

---

## license

this repository is provided for educational and research purposes. the original source code is subject to anthropic's terms. the openai shim additions are public domain.

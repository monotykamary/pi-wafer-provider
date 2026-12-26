<div align="center">

# 🧇 pi-wafer-provider

**Qwen3.5, GLM-5.1, Kimi K2.6 & more via [Wafer](https://wafer.ai)**

_Serverless inference with free DeepSeek V4 models for [pi](https://github.com/earendil-works/pi-coding-agent)._

[![pi extension](https://img.shields.io/badge/pi-extension-blueviolet)](https://github.com/earendil-works/pi-coding-agent)
[![license](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

</div>

---

## Features

- **Fast Open-Source Models** via Wafer Serverless
- **Unified API** via Wafer's OpenAI-compatible completions endpoint
- **Cost Tracking** with per-model pricing for budget management
- **Reasoning Models** support for advanced reasoning capabilities
- **Vision Support** for Qwen3.5 (image + text input)
- **Quiet live model sync** — Models refresh from the Wafer API in the background, at most hourly and by one pi process at a time ([details](#model-sync))

## Provider

| Provider | API Key Env Var | Auth JSON Key |
|----------|----------------|---------------|
| `wafer-serverless` | `WAFER_SERVERLESS_API_KEY` | `wafer-serverless` |

Use `/model` in pi to select from available models.

## Installation

### Option 1: Using `pi install` (Recommended)

Install directly from GitHub:

```bash
pi install https://github.com/monotykamary/pi-wafer-provider
```

Then set your API key and run pi:
```bash
# Recommended: add to auth.json
# See Authentication section below

# Or set as environment variables
export WAFER_SERVERLESS_API_KEY=your-serverless-key

pi
```

### Option 2: Manual Clone

1. Clone this repository:
   ```bash
   git clone https://github.com/monotykamary/pi-wafer-provider.git
   cd pi-wafer-provider
   ```

2. Set your Wafer API key:
   ```bash
   # Recommended: add to auth.json
   # See Authentication section below

   # Or set as environment variables
   export WAFER_SERVERLESS_API_KEY=your-serverless-key
   ```

3. Run pi with the extension:
   ```bash
   pi -e /path/to/pi-wafer-provider
   ```

## Available Models

| Model | Type | Context | Max Output | Input Cost | Output Cost | Cached Input |
|-------|------|---------|------------|------------|-------------|--------------|
| DeepSeek-V4-Flash-0731-Fast | Text | 1M | 1M | $0.13 | $0.23 | $0.03 |
| DeepSeek-V4-Pro | Text | 1M | 1M | $0.28 | $3.96 | $0.04 |
| DeepSeek-V4.1-Flash | Text + Image | 1M | 1M | $0.19 | $0.65 | $0.01 |
| DeepSeek-V4.1-Flash-1017 | Text + Image | 1M | 1M | $0.07 | $0.50 | $0.01 |
| DeepSeek-V4.1-Flash-1214 | Text + Image | 1M | 1M | $0.07 | $0.50 | $0.01 |
| Ergo | Text | 1M | 1M | $1.00 | $3.00 | $0.03 |
| GLM-5.2 | Text | 1M | 1M | $0.19 | $4.40 | $0.18 |
| GLM-5.3 | Text | 1M | 1M | $0.18 | $1.40 | $0.18 |
| GLM-5.3-Flash | Text + Image | 1M | 1M | $0.05 | $0.20 | $0.03 |
| GLM-5.4 | Text + Image | 1M | 262K | $1.20 | $4.00 | $0.22 |
| Kimi-K3 | Text + Image | 1M | 16K | $0.19 | $15.00 | $0.18 |
| Kimi-K3.1-Pro | Text + Image | 1M | 1M | $1.80 | $9.00 | $0.18 |
| Kimi-K3.1-Pro (US) | Text + Image | 1M | 1M | $1.80 | $8.10 | $0.18 |
| Qwen3.8-27B | Text + Image | 262K | 262K | $0.06 | $1.96 | $0.05 |
| Qwen4 35B A3B | Text + Image | 262K | 262K | $0.03 | $0.18 | — |

*Costs are per million tokens. Prices based on official provider pricing.*

## Usage

After loading the extension, use the `/model` command in pi to select your preferred model:

```
/model
```

Then select `wafer-serverless` as the provider and choose from the available models.

## Authentication

API keys can be configured in multiple ways (resolved in this order):

1. **`auth.json`** (recommended) — Add to `~/.pi/agent/auth.json`:
   ```json
   {
     "wafer-serverless":  { "type": "api_key", "key": "your-serverless-key" }
   }
   ```
   The `key` field supports literal values, env var names, and shell commands (prefix with `!`). See [pi's auth file docs](https://github.com/badlogic/pi-mono) for details.
2. **Runtime override** — Use the `--api-key` CLI flag
3. **Environment variable** — Set `WAFER_SERVERLESS_API_KEY` (falls back to `WAFER_API_KEY` for backwards compatibility)

## Environment Variables

| Variable | Provider | Description |
|----------|----------|-------------|
| `WAFER_SERVERLESS_API_KEY` | `wafer-serverless` | Primary API key |
| `WAFER_API_KEY` | `wafer-serverless` | Legacy fallback (used if `WAFER_SERVERLESS_API_KEY` is unset) |
| `PI_PROVIDER_SYNC_TTL_MS` | `wafer-serverless` | Model sync freshness window in ms (default `3600000`; `0` = revalidate every session start) |

## Configuration

Add to your pi configuration for automatic loading:

```json
{
  "extensions": [
    "/path/to/pi-wafer-provider"
  ]
}
```

## Model sync

Startup never waits on the network. pi starts with the cached catalog (`~/.pi/agent/cache/wafer-serverless-models.json`,
falling back to the bundled `models.json`) and revalidates against `/v1/models` in the background — only when:

- a Wafer API key is configured (no key, no request),
- the cache is older than 1 hour, missing, or was fetched with a different API key, and
- no other pi process is already refreshing it (a `wafer-serverless-models.lock` file next to the cache).

So `/new`, `/reload`, `pi -p` and fan-out child agents share one cache instead of each calling the API; a
session that skips the fetch still picks up a cache another process refreshed. A failed refresh is retried after
5 minutes at the earliest. `PI_PROVIDER_SYNC_TTL_MS` changes the window (`0` revalidates on every session start).
Only a hash fingerprint of the key is stored (`wafer-serverless-models.sync.json`), never the key itself.

## License

MIT

# Opencode stack

Three services behind the agent server's HTTP port `3000`:

| Service | Purpose |
|---------|---------|
| `opencode` | AI coding agent server (`ghcr.io/anomalyco/opencode:2.4.1`) |
| `opencode-proxy` | nginx on host port `3000`, injects the Basic auth header |
| `litellm` | LiteLLM Proxy on host port `4001` — the routing layer for the models |

## LiteLLM Proxy

```
opencode  ──►  litellm :4000  ──►  oMLX on the MacBook (Tailscale 100.77.176.25:8082)
                                 └──►  NVIDIA NIM (minimax-m3.1-flash)
```

One endpoint, one key, one place to change models and fallbacks. The container listens on
port `4000` inside the compose network and is published on host port `4001` (host port `4000`
is used by the pricool-dev API).

### Models (`litellm-config.yaml`)

| Model name | Upstream | Notes |
|------------|----------|-------|
| `qwen3.6-35b` | oMLX `Qwen3.6-35B-A3B-4bit` | Local, needs ~20 GB free on the MacBook |
| `qwen3-coder-30b` | oMLX `Qwen3-Coder-30B-A3B-Instruct-4bit` | Local, needs ~17 GB free |
| `minimax-m3.1-flash` | NVIDIA NIM | Cloud fallback |
| `chat` | oMLX `Qwen3.6-35B-A3B-4bit` | Alias for the default chat model |

All local models fall back to `minimax-m3.1-flash`: when the MacBook is busy, oMLX answers
HTTP 507 ("does not fit under the dynamic memory ceiling") and LiteLLM retries the request
against the cloud model instead of failing.

### Environment

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `LITELLM_MASTER_KEY` | yes | `sk-litellm-local` | Key opencode uses (`apiKey`); change it before deploying |
| `NVIDIA_API_KEY` | yes | — | NVIDIA NIM key (`nvapi-...`), currently in opencode's `auth.json` |
| `OMLX_BASE_URL` | no | `http://100.77.176.25:8082/v1` | oMLX endpoint (tailnet address of the MacBook; the Docker host has no route to the LAN) |
| `OMLX_API_KEY` | no | `1234` | oMLX API key |
| `TZ` | no | `America/Guatemala` | Timezone |

### Wiring opencode

When the proxy is running, replace the `omlx` provider in `/app/config/opencode.json` with a
single `litellm` provider:

```json
"litellm": {
  "npm": "@ai-sdk/openai-compatible",
  "name": "LiteLLM",
  "options": {
    "baseURL": "http://litellm:4000/v1",
    "apiKey": "sk-litellm-local"
  },
  "models": {
    "qwen3.6-35b": { "name": "Qwen3.6 35B (local)" },
    "qwen3-coder-30b": { "name": "Qwen3 Coder 30B (local)" },
    "minimax-m3.1-flash": { "name": "MiniMax M3.1 Flash" }
  }
}
```

`opencode` and `litellm` share the stack's default network, so `http://litellm:4000/v1` works
directly; `http://host.docker.internal:4001/v1` is the equivalent from the host or another
stack. Keep the provider model ids identical to the `model_name` entries in
`litellm-config.yaml` — that is what makes routing transparent to opencode.

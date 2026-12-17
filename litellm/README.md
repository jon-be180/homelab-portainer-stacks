# LiteLLM Proxy

Central routing layer between opencode and the model upstreams:

```
opencode  ──►  litellm :4001  ──►  oMLX on the MacBook (Tailscale 100.77.176.25:8082)
                            └──►  NVIDIA NIM (minimax-m3.1-flash)
```

One endpoint, one key, one place to change models, fallbacks and limits. opencode keeps a single
provider (`litellm`) and the routing lives here.

## Files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | The `litellm` container, published on host port `4001` (4000 is the pricool-dev API) |
| `config.yaml` | Model list, fallbacks and router settings |

## Models

| Model name | Upstream | Notes |
|------------|----------|-------|
| `qwen3.6-35b` | oMLX `Qwen3.6-35B-A3B-4bit` | Local, needs ~20 GB free on the MacBook |
| `qwen3-coder-30b` | oMLX `Qwen3-Coder-30B-A3B-Instruct-4bit` | Local, needs ~17 GB free |
| `minimax-m3.1-flash` | NVIDIA NIM | Cloud fallback |
| `chat` | oMLX `Qwen3.6-35B-A3B-4bit` | Alias for the default chat model |

All local models fall back to `minimax-m3.1-flash`: when the MacBook is busy, oMLX answers HTTP 507
("does not fit under the dynamic memory ceiling") and LiteLLM retries the request against the cloud
model instead of failing.

## Environment

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `LITELLM_MASTER_KEY` | yes | `sk-litellm-local` | Key opencode uses (`apiKey`); change it before deploying |
| `NVIDIA_API_KEY` | yes | — | NVIDIA NIM key (`nvapi-...`), currently in opencode's `auth.json` |
| `OMLX_BASE_URL` | no | `http://100.77.176.25:8082/v1` | oMLX endpoint (tailnet address of the MacBook; the Docker host has no route to the LAN) |
| `OMLX_API_KEY` | no | `1234` | oMLX API key |
| `TZ` | no | `America/Guatemala` | Timezone |

## Deploying (later)

Not deployed yet — the Portainer stack is created when the opencode config is ready to point at it.
When that happens, the stack env needs `LITELLM_MASTER_KEY` and `NVIDIA_API_KEY`.

## Wiring opencode

When the proxy is up, replace the `omlx` provider in `/app/config/opencode.json` with a single
`litellm` provider:

```json
"litellm": {
  "npm": "@ai-sdk/openai-compatible",
  "name": "LiteLLM",
  "options": {
    "baseURL": "http://host.docker.internal:4001/v1",
    "apiKey": "sk-litellm-local"
  },
  "models": {
    "qwen3.6-35b": { "name": "Qwen3.6 35B (local)" },
    "qwen3-coder-30b": { "name": "Qwen3 Coder 30B (local)" },
    "minimax-m3.1-flash": { "name": "MiniMax M3.1 Flash" }
  }
}
```

`opencode` reaches the proxy through `host.docker.internal:4001` (the opencode container already has
that host entry). Keep the provider model ids identical to the `model_name` entries in
`config.yaml` — that is what makes routing transparent to opencode.

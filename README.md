# Beenkorp — Umbrel Community App Store

A personal [Umbrel Community App Store](https://github.com/getumbrel/umbrel-community-app-store)
with one app so far:

## LiteLLM Gateway (`beenkorp-litellm`)

[LiteLLM Proxy](https://docs.litellm.ai) unifies a bunch of different AI APIs
into one thing: a single OpenAI-compatible endpoint in front of OpenAI,
Anthropic, Google Gemini, OpenRouter, Groq, Mistral, local Ollama, and 100+
other providers — with virtual keys, spend tracking, and an admin UI.

It is also an **A2A (Agent2Agent) gateway**: register A2A agents and invoke
them through the same endpoint, keys, and logs as your models.

- Umbrel port: **4001** (admin UI at `http://umbrel.local:4001/ui`)
- Image: `ghcr.io/berriai/litellm:v1.108.31` (LTS) + Postgres for virtual
  keys / UI-added models and agents
- Master key: `sk-` + the Umbrel-generated app password (shown in the app's
  details in Umbrel). Log into the UI with it, then mint **virtual keys**
  for clients — don't hand out the master key.

## Layout

```
umbrel-app-store.yml            store manifest (id: beenkorp)
beenkorp-litellm/
  umbrel-app.yml                app manifest (id must start with store id)
  docker-compose.yml            app_proxy + LiteLLM + Postgres
  icon.svg                      app icon
  data/
    config.yaml                 model + A2A agent template (no secrets)
    litellm.env.example         provider-key template
```

## Publish this store

1. Create a public GitHub repo (e.g. `BeenWithDaK/umbrel-app-store`).
2. Fix the placeholder `icon:` URL in `beenkorp-litellm/umbrel-app.yml` to
   point at your repo/branch.
3. Push this folder to the repo.

## Add it to Umbrel

Umbrel → **App Store → ⋯ → Community App Stores → Add Custom Store** →
paste the GitHub repo URL → install **LiteLLM Gateway** from the Beenkorp store.

## Add your API keys

Keys never go in git or in `config.yaml`. After installing, in the app's
data folder (`~/umbrel/app-data/beenkorp-litellm/data/`):

1. Copy `litellm.env.example` to `litellm.env` and fill in the provider
   keys you have.
2. Edit `config.yaml` if you want different model names/models (delete
   providers you don't use).
3. Restart the app in Umbrel.

## Connect clients

Any OpenAI-compatible client:

- Base URL: `http://umbrel.local:4001/v1`
- API key: a virtual key from the LiteLLM UI (or the master key for testing)
- Model: the `model_name` from `config.yaml` (`gpt`, `claude`, `gemini`,
  `openrouter`, `groq`, `mistral`, `local`, …)

## A2A agents

Two ways to register an agent:

- **UI:** Admin UI → **Agentic → Agents → Add New Agent** — name, agent URL,
  protocol version (`1.0` or `0.3`). Stored in Postgres.
- **Config:** uncomment the `agents:` block in `data/config.yaml`, set the
  agent URL, restart. Config-defined agents can't be edited in the UI.

Endpoints (auth: `Authorization: Bearer <virtual key>`):

- `GET /v1/agents` — list agents your key can access
- `GET /a2a/{agent_name}/.well-known/agent.json` — proxied agent card
- `POST /a2a/{agent_name}` — A2A JSON-RPC (`message/send`, `message/stream`,
  `tasks/get`, …)
- Or call an agent like a model: `model: "a2a/{agent_name}"` on
  `/v1/chat/completions`

Docs: https://docs.litellm.ai/docs/a2a

## Security notes

- **LAN/Tailscale only.** Never port-forward port 4001 to the public
  internet; anyone with a key can spend your provider credits.
- Umbrel proxy auth is off for this app (API clients can't do Umbrel login);
  LiteLLM's own master/virtual keys are the gate.
- Provider keys live only in `data/litellm.env` on the Umbrel. The
  `.gitignore` here keeps `litellm.env` out of the store repo — keep it that way.

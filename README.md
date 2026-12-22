<img src="assets/sh-logo.svg" alt="SH" width="64" align="left">
<br clear="all">

# agent-lab

[![License: PolyForm NC 1.0.0 + MIT](https://img.shields.io/badge/license-PolyForm%20NC%201.0.0%20%2B%20MIT-blue)](#license)

Part of · Teil von [Sven-Hotzkow](https://github.com/Sven-Hotzkow) · Docs & research: [Cross-platform_inter-agent_communication](https://github.com/svensons001/Cross-platform_inter-agent_communication)

Self-hosted agent-platform lab on a single Proxmox VM (8 vCPU / 16 GiB): six isolated Docker Compose stacks behind one Caddy reverse proxy with internal-CA TLS. **All credentials in this repository are placeholders** — see [SANITIZATION.md](SANITIZATION.md).

**DE:** Selbst gehostetes Agent-Plattform-Labor auf einer Proxmox-VM (8 vCPU / 16 GiB): sechs isolierte Docker-Compose-Stacks hinter einem Caddy-Reverse-Proxy mit TLS über interne CA. **Alle Zugangsdaten in diesem Repo sind Platzhalter** — siehe [SANITIZATION.md](SANITIZATION.md).

## Stacks

| Stack | Image | Host | Notes |
|---|---|---|---|
| `nodered/` | nodered/node-red:5.0.12 | nodered.agent.lab | flow engine, very light |
| `n8n/` | n8nio/n8n:2.50.17 | n8n.agent.lab | workflow automation |
| `dify/` | langgenius/dify-api:1.21.0 | dify.agent.lab | vendor compose + override; needs `.env` from `.env.example`; model providers are plugins since 1.x |
| `open-webui/` | ghcr.io/open-webui/open-webui:v0.14.3 | openwebui.agent.lab | Ollama provider URL is DB-persisted after first boot |
| `anythingllm/` | mintplexlabs/anythingllm:1.21.0 | anythingllm.agent.lab | multi-user workspace chat |
| `fastgpt/` | labring/fastgpt (vendor compose v4.18.3, pg variant) | fastgpt.agent.lab | vendor compose + override; mongo/redis/pg/rustfs/sandboxes |
| `proxy/` | caddy:2.11.9 | *.agent.lab | single 80/443 entry, `tls internal`, HTTP→HTTPS 308 |

Every stack owns its network and named volumes; only the proxy publishes ports. All app services attach to the shared external `edge` network:

```bash
docker network create edge
```

## Network / DNS / TLS

- DNS: one wildcard record in the LAN Pi-hole (v6): `misc.dnsmasq_lines = ["address=/agent.lab/<VM-IP>"]` in `pihole.toml`.
- TLS: Caddy internal CA. Export the root cert from the proxy container (`/data/caddy/pki/authorities/local/root.crt`) and import it into client trust stores; until then browsers show a certificate warning. The public root certificate of the lab instance is included at `proxy/agent-lab-root-ca.crt` (certificate only, **no private key**).
- Firewall: only 22/80/443 exposed; 443 restricted to the LAN subnet.

## Before you run

1. Replace every `CHANGE_ME_*` placeholder (see [SANITIZATION.md](SANITIZATION.md)); generate secrets with `openssl rand -hex 24` (or the length noted inline).
2. `cp dify/.env.example dify/.env` and set `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN`.
3. FastGPT: the vendor compose anchors and the embedded default config must use the **same** token values; the override sets `ROOT_KEY`.
4. Model backend: the lab used an allowlist-restricted Ollama proxy (OpenAI-compatible `/v1`); point `OLLAMA_BASE_URL` / provider credentials at your own endpoint.

## Acceptance (lab, 2026-12-22)

Trigger + readback per product with a small local LLM: Node-RED http-in roundtrip, n8n webhook + executions readback, Dify blocking chat, OpenWebUI completions, AnythingLLM workspace chat, FastGPT chat completions — all passed with real model answers.
Node-RED additionally runs a demo flow set `Lab-Demo`: `GET /lab/status` returns uptime, Node version, flow count and timestamp; `GET /lab/llm` performs a real mini-completion through the Ollama proxy and returns `{antwort, modell, ms}`; an inject node ticks every 5 minutes into the debug log. Endpoints are served on the Node-RED vhost (`nodered.agent.lab`).
n8n runs the same demo schema as workflow `Lab-Demo`: `GET /webhook/lab-status` returns workflow info and timestamp, `GET /webhook/lab-llm` performs a real mini-completion through the Ollama proxy and returns `{antwort, modell, ms}` (max_tokens 2048 because the model's think block consumes small budgets). Endpoints are served on the n8n vhost (`n8n.agent.lab`); activation uses the internal REST activate endpoint with versionId, and webhook registration needs a deactivate/activate cycle after node updates. Full status log: [hosting plan P1–P5](https://github.com/svensons001/Cross-platform_inter-agent_communication/blob/main/docs/hosting/agent-platforms-hosting-plan-2026-12-22.md).

## License

Dual-licensed — choose either:

- [PolyForm Noncommercial License 1.0.0](LICENSE) (`LICENSE`) — free for noncommercial use.
- [MIT License](LICENSE-MIT) (`LICENSE-MIT`) — permissive alternative, Copyright (c) 2026 Sven Hotzkow.
- Commercial licensing: [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md).

**DE:** Doppelt lizenziert — wahlweise PolyForm Noncommercial 1.0.0 (nicht-kommerziell frei) oder MIT (Copyright (c) 2026 Sven Hotzkow); kommerzielle Nutzung siehe LICENSE-COMMERCIAL.md. Vendor-Compose-Dateien (Dify, FastGPT) bleiben unter ihren Upstream-Lizenzen; sie sind hier nur als Deployment-Konfiguration mit Platzhaltern enthalten.

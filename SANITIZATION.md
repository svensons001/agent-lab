# Sanitization report / Entschärfungsliste

Stand: 2026-12-22. Quelle: Labor-VM 101 (`/opt/agent-lab/*`). Veröffentlicht wurde **nur Konfiguration mit Platzhaltern** — keine Passwörter, App-Keys, ROOT_KEY, Token-Werte, keine `.secrets`-Inhalte, keine Private Keys.

## Ersetzte Werte (Original → Platzhalter)

| Datei | Stelle | Original (Typ) | Platzhalter |
|---|---|---|---|
| `open-webui/compose.yaml` | `WEBUI_SECRET_KEY` | generiertes Hex-Secret (48 Z.) | `CHANGE_ME_WEBUI_SECRET_KEY` |
| `anythingllm/compose.yaml` | `JWT_SECRET` | generiertes Hex-Secret (48 Z.) | `CHANGE_ME_JWT_SECRET` |
| `dify/.env` | `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` | generiertes Hex-Secret (48 Z.) | **Datei nicht veröffentlicht**; `dify/.env.example` mit leerem Token + Generier-Hinweis |
| `dify/docker-compose.yaml` | `DIFY_INNER_API_KEY`-Fallback (2 Stellen) | Vendor-Default-Key (im Labor aktiv) | `CHANGE_ME_DIFY_INNER_API_KEY` |
| `dify/docker-compose.yaml` | `XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY` | Vendor-Default-UUID | `CHANGE_ME_XPACK_ENCRYPTION_KEY` |
| `fastgpt/docker-compose.override.yaml` | `ROOT_KEY` | generiertes Hex-Secret (32 Z.) | `CHANGE_ME_ROOT_KEY` |
| `fastgpt/docker-compose.yaml` | Anker `x-system-key` | Vendor-Default (im Labor aktiv) | `CHANGE_ME_ROOT_KEY` |
| `fastgpt/docker-compose.yaml` | Anker `x-plugin-auth-token` | Vendor-Default | `CHANGE_ME_PLUGIN_AUTH_TOKEN_32CHAR` |
| `fastgpt/docker-compose.yaml` | Anker `x-code-sandbox-token` + defaultConfig `token` | Vendor-Default | `CHANGE_ME_CODE_SANDBOX_TOKEN` |
| `fastgpt/docker-compose.yaml` | Anker `x-agent-sandbox-proxy-secret` + defaultConfig `secret` | Vendor-Default | `CHANGE_ME_AGENT_SANDBOX_PROXY_SECRET_32CHAR_MIN` |
| `fastgpt/docker-compose.yaml` | Anker `x-volume-manager-auth-token` + defaultConfig `volumeManagerToken` | Vendor-Default | `CHANGE_ME_VOLUME_MANAGER_TOKEN` |
| `fastgpt/docker-compose.yaml` | Anker `x-aiproxy-token` (AIPROXY_API_TOKEN/ADMIN_KEY) | Vendor-Default | `CHANGE_ME_AIPROXY_TOKEN` |
| `fastgpt/docker-compose.yaml` | Anker `x-rustfs-access-key` / `x-rustfs-secret-key` | Vendor-Default | `CHANGE_ME_RUSTFS_ACCESS_KEY` / `CHANGE_ME_RUSTFS_SECRET_KEY` |
| `fastgpt/docker-compose.yaml` | Mongo-URI, `MONGO_INITDB_ROOT_USERNAME/PASSWORD`, Healthchecks, Init-Command | Vendor-Default-Credentials (im Labor aktiv) | `CHANGE_ME_DB_USERNAME` / `CHANGE_ME_DB_PASSWORD` |
| `fastgpt/docker-compose.yaml` | Redis-`requirepass` + Healthcheck | Vendor-Default (geteilt mit Mongo) | `CHANGE_ME_DB_PASSWORD` |
| `fastgpt/docker-compose.yaml` | `PG_URL`, `POSTGRES_PASSWORD` (vector + aiproxy-pg) | Vendor-Default | `CHANGE_ME_PG_USER` / `CHANGE_ME_PG_PASSWORD` / `CHANGE_ME_AIPROXY_PG_PASSWORD` |
| `fastgpt/docker-compose.yaml` | `FILE_TOKEN_KEY`, `AES256_SECRET_KEY`, `INVOKE_TOKEN_SECRET` | Vendor-Default | `CHANGE_ME_FILE_TOKEN_KEY` / `CHANGE_ME_AES256_SECRET_KEY` / `CHANGE_ME_INVOKE_TOKEN_SECRET_32_CHARS_MIN` |

Hinweis: Die FastGPT-/Dify-„Vendor-Defaults“ sind upstream öffentlich, waren in der Labor-Instanz aber **aktiv genutzt** — deshalb konsequent ersetzt. Anker und eingebettete Default-Config verwenden dieselben Platzhalter (Konsistenzpflicht laut Vendor-Kommentaren).

## Nicht veröffentlicht

- `fastgpt/config.json` — Inhalt war nur die Fehlerzeile „404: Not Found“ (Artefakt eines fehlgeschlagenen Downloads), keine echte Konfiguration.
- `dify/.env` (Realwerte) — stattdessen `.env.example`.
- Sämtliche `.bak-*`/Backup-Dateien, Datenverzeichnisse/Volumes, `dify/`-Vendor-Nebendateien (Templates, pytest/e2b/middleware-Varianten, Skripte, PNG).
- Private Keys jeder Art. Das einzige enthaltene Zertifikat ist das **öffentliche** Root-CA-Zertifikat `proxy/agent-lab-root-ca.crt` (kein Key).
- Keine App-Keys, Session-Tokens, HA-Tokens, API-Keys aus `/root/.secrets`.

## Verifikation

- Rest-Scan über alle veröffentlichten Dateien: keine Original-Secret-Werte, keine `mypassword`/`myusername`/Vendor-Token-Literale mehr (grep, 0 Treffer).
- YAML-Struktur unverändert außer den Wert-Ersetzungen; Compose-Dateien bleiben parsebar.

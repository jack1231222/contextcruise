# Connect your AI sources

[简体中文](CONNECT.zh-Hans.md) · [繁體中文](CONNECT.zh-Hant.md)

## First launch

Choose your Codex data folder, or select **Enter App without Codex**. Open **Settings → Data Sources**. Enable only services you actually use. Built-in log readers support automatic discovery or a specific directory; choose a folder, test its readability, apply it, and refresh. To recover, restore automatic discovery. A readable but empty folder is not proof of a supported log format.

## Subscription quotas

Open **Quotas → Manage**. Enable Codex or Antigravity; choose the official signed-in CLI executable if auto-discovery fails, then test the connection. A connected status requires an actual quota response. No model request is made to detect the quota. Disable sources you do not need. Use **Settings → Menu Bar** to select and position individual quota cards.

To connect another quota tool, choose **Connect JSON** and select a local snapshot exported by your own tool. The producer must update the file independently; ContextCruise never runs the producer or sends API keys. Schema:

~~~json
{
  "schema_version": 1,
  "remaining_percent": 42.5,
  "reset_at": null,
  "observed_at": "2026-12-28T03:00:00Z"
}
~~~

Use the actual current observation timestamp, not the example. `remaining_percent` is 0–100 or `null` (unknown); timestamps use ISO 8601 with timezone or Unix seconds. `reset_at` may be null. The file must be a regular local JSON file no larger than 64 KiB. Update it at least every five minutes. Expired snapshots do not show a percentage. Manual quotas are separate and do not update automatically.

## Local AI services

Under **Settings → Data Sources → Local AI Services**, choose the service, enter its local base URL, test, then enable. Common defaults: Ollama `http://127.0.0.1:11434`, LM Studio `http://127.0.0.1:1234`, MLX and OpenAI-compatible servers use their configured loopback URLs. Start the server using your own tool before testing. Only confirmed model lists and supported loaded state are shown; loaded does not mean generating. If a server requires authentication, this release explains the error without requesting secrets. No inference requests or model loads are made.

Other desktop AI apps can be added explicitly under custom desktop sources and selected read-only visible panes. Custom local JSON/JSONL data can be selected for field sampling. These are not universal token or quota readers. Unsupported values remain unavailable.

You can also choose **Custom automatic quota** in **Settings → Data sources → AI quota connections**. Supply a local regular JSON file or an explicit loopback URL using 127.0.0.1 or ::1 with a port. GET-only; no API keys, credentials, redirects or remote requests. The optional mapping supports nested JSON fields and distinguishes a 0–1 fraction from a 0–100 percentage. An omitted observation mapping uses local file modification time or local API read time; self-reported values are not verified official quotas.

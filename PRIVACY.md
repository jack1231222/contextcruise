# Privacy notice

## Local data and permissions

ContextCruise reads session records in the Codex folder you select. Settings, indexes, and derived history are stored locally in the app's data directory. Titles and excerpts may contain sensitive information.

ChatGPT, Kimi Desktop, DeepSeek Harness, and Antigravity desktop are independent options under **Settings → Data sources** in the full window. These sources are off on new installations. Upgrades retain saved choices.

- **ChatGPT** looks up conversation titles in the selected local catalog. With macOS Accessibility access, it also reads visible text locally to estimate token rates.
- **Kimi Desktop** reads local activity records and titles. Kimi Chat also uses Accessibility to estimate output speed from visible text.
- **DeepSeek Harness** reads local session records, including titles and usage.
- **Antigravity desktop** reads local conversation-summary metadata, including titles, status and timestamps, and supported local usage records when available. Native summaries are read-only; unsupported timing, context, and cost are left unavailable.

Optional custom sources are off until you configure them. A local custom source reads only the selected JSON or JSONL file within its approved folder and presents selected fields. A custom desktop app source uses macOS Accessibility to read a selected visible, read-only text pane locally and estimate output rate. It excludes secure and editable controls. Custom readings are separate from the built-in source totals.

Accessibility is optional for log monitoring. You can revoke it in **System Settings → Privacy & Security → Accessibility**. Visible-text estimates are computed locally.

Message search scans loaded Codex and DeepSeek Harness records on demand. You can include archived records. Leaving search releases the matching snippets. The app does not build a persistent full-text index for this search.

**Follow System** uses the first language in your macOS preferred languages list. If that language is unsupported, ContextCruise uses English, even if a supported language appears later in the list. The app saves your language preference locally. Changing it affects the interface after you reopen the app and leaves your conversations in their original language.

## Network activity

- **Traffic monitoring** samples machine-wide byte counts and rates locally. Public IP detection is separate. Manual or automatic checks contact `ip111.cn`, `us.ip111.cn`, and `sspanel.net`. These services see the public IP used for each request and may return a country or region.
- **Prices and exchange rates** can be refreshed online. When enabled, the app checks at startup and hourly, retaining cached values if a refresh fails. Public price requests do not include conversation content or API keys.
- **Statistical reporting** is off by default. Saving a service address stores it locally. Checking compatibility contacts that HTTPS service. Review its terms and preview the report fields before registering and enabling reports. Reports can include a device ID, display name, activity, timestamps, token rates, and usage by source and model. Depending on the service, reports may also include cost estimates and traffic counts. Conversation titles and message text are excluded from statistical reports. Service credentials are stored in Keychain.
- **Sparkle** contacts the selected update feed for manual or automatic update checks. Beta updates are opt-in.

Traffic sampling, automatic IP checks, and online price and exchange-rate updates are off on new installations. Local monitoring does not request paid model analysis.

## Public feedback

[Discussions and Issues](docs/FEEDBACK.md) are public. Use fictional examples. Keep conversations, session logs, databases, personal paths, credentials, and identifying screenshots private. Report suspected vulnerabilities through the [private security channel](SECURITY.md).

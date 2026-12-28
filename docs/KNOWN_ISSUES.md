# Scope and limitations

The current stable release requires Apple Silicon and macOS 14 or later. The minimum OS requirement does not establish clean-install test coverage on every supported macOS version. Earlier macOS 13 test results apply only to the older beta.

- The interface supports English, Simplified Chinese, and Traditional Chinese (Taiwan). **Follow System** uses the first language in your macOS preferred languages list. If that language is unsupported, ContextCruise uses English, even if a supported language appears later in the list. [Changing the language](INSTALL.md#interface-language) takes effect when you reopen the app.
- ChatGPT and Kimi Chat token counts and rates depend on text exposed through Accessibility. Hidden reasoning, attachment contents, and server-side context changes are outside these estimates.
- Message search covers loaded local Codex and DeepSeek Harness records only. Refine your query if it reaches the limit of 250 matches.
- Quota availability depends on the signed-in official CLI returning a verified quota snapshot. Manual entries do not establish a live connection. External JSON files require a compatible producer and timely snapshots.
- Local model service connections are restricted to the same device (loopback). Some servers require authentication that this version does not collect; model lists and loaded state are not evidence of generation speed or remaining account quota. Generic compatible APIs do not provide universal usage history.
- Usage depends on available local records. DeepSeek Harness may record usage only after a request finishes. Missing samples can leave gaps in charts.
- API-equivalent costs depend on available prices and exchange rates. Check your provider's bill for actual charges.
- Public IP and region results reflect the route to each lookup service. Cached results can be stale. Optional reporting requires a compatible HTTPS service configured by the user.

See [Feedback](FEEDBACK.md) for questions, suggestions, and bug reports.

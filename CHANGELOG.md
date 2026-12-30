# Release Notes

## 12.0.133 · Stable

- Streamlined Antigravity cards: removed the visible-text-growth and Codex-call summary rows. Verified receipt details and aggregate statistics remain available.
- Reduced unnecessary background work using visibility-aware refresh, cached local metadata and incremental updates; improved monitoring responsiveness when opening a visible panel.
- Improved network traffic sampling and wake handling, while keeping the existing data-source permissions, language options and update settings.

## 12.0.131 · Stable

- Sort the conversation grid by 11 metrics, including total and output rates, today's tokens and requests, performance, compactions and context. Toggle ascending/descending; missing values stay last. Recent completions are arranged newest first.
- Distinct AI-platform badges (not model badges) distinguish Antigravity, Codex and other sources. The aggregate dashboard is compact and can be fully collapsed.
- Verified Anti → Codex CLI receipts are attributed to conversations and displayed separately from native Codex logs without double counting. Unknown and unresolved evidence is explicit.
- Quota menu indicators use compact spacing, independently colored remaining percentages, and optional speed-based animation. Historical readings are marked; expired values are unavailable, not zero.
- Configure custom quota sources through Data Sources: local JSON files or explicit loopback JSON APIs with configurable fields, alongside official CLI setup. No API keys, remote quota requests, or inference requests are sent by custom quota connections.

## 12.0.117 · Stable

- New quota dashboard and menu-bar cards with independently configurable providers, official CLI detection and connection tests, and five-hour reset countdowns. Optional read-only JSON quota snapshots and manual entries are clearly distinguished.
- Flexible data-source setup: enter without Codex, choose or reset log directories, verify paths, and configure Antigravity and Kimi desktop roots.
- Local AI service connections: Ollama, LM Studio, MLX and OpenAI-compatible loopback services expose validated model lists and loaded state when available, without sending generation requests.
- Expanded Antigravity conversation cards, confirmed compaction counts, context and original-conversation navigation where available, completion reminders and explicitly marked estimated rates. Partial speed samples no longer blank the entire aggregate.
- Updated English, Simplified Chinese and Traditional Chinese setup and quota layouts. Online price and FX checks now run every seven days if enabled.

## 12.0.89 · Stable

- More precise model versus execution timing, with elapsed-time overlap accounted for. The execution side is normalized to 1; unavailable evidence is not presented as zero or guessed.
- Conversation cards distinguish lifetime reference cost from today's usage and only display confirmed output/compaction samples. Previous-turn context samples are marked while new usage is pending.
- Better Codex 0.180 compatibility: initialization-only checkpoints and duplicate compaction events are excluded from counts; delayed tool updates do not create false activity. Remaining context tokens are visible when evidence is available.
- Direct navigation to supported original conversations, configurable menu-bar speed displays, and compact detail controls.
- Optional Antigravity desktop monitoring reads local conversation metadata only when enabled; unsupported context, cost, and timing values remain unavailable. This release does not estimate missing native events.

## 12.0.58 · Stable

- **More detail, less scrolling.** Open a conversation from the menu bar to see speed, activity time, usage and cost, context, subagents and tool calls in one compact overview. Click any section to drill down. Drag the lower-right corner to resize the menu bar panel; double-click it to reset.
- **Clearer conversation cards.** The context ring and compaction count are easier to scan. Live total throughput uses whole tokens per second, without a “K” abbreviation. The dashboard still shows averages. Main and side conversation usage is labeled separately from today's usage.
- **Customize the menu bar.** Choose which counts and speeds appear, and place them on either side of the app icon.
- **Better DeepSeek Harness cards.** Pin or favorite a conversation and see subagents and side chats as separate counts where the logs provide them.
- **Optional extra sources.** Add a selected local JSON or JSONL log, or opt into a supported visible read-only pane in a chosen desktop app. These sources are separate from built-in usage totals and are off until configured.

## 12.0.42 · Stable

- **Check for updates when you open ContextCruise.** With automatic checks enabled, startup checks run quietly in the background, then open the update prompt only when a new version is available and you’re using ContextCruise.
- **The update prompt is visible in menu bar mode.** A waiting reminder comes forward when you open the app, without interrupting work in another app.
- **No repeat prompts or automatic installation.** Briefly reopening the window does not launch another check. Remind Me Later holds that version's reminder for a day; Check for Updates still works at any time.
- **Recover from a lost connection.** Temporary connectivity errors can retry while the app is in view. No error dialog appears for a failed background check, and ignoring a reminder never installs an update.

## 12.0.41 · Stable

- **Completion reminders, built in.** Open **Settings → Display & Alerts → FinishInbox** to enable menu-bar reminders for confirmed Codex, DeepSeek Harness, and Kimi Desktop completions from your enabled sources. No separate app is needed. Past, failed, and canceled tasks do not trigger new reminders.
- **Live rates and today's network traffic.** See download and upload rates and the amounts recorded today. Details show traffic for identified desktop AI apps and their attributable tools, not usage for the entire Mac or each individual model.
- **Controls stay open while data refreshes.** The live trend's speed metric and time range now use direct controls. Other live menus preserve the options you opened even as underlying data refreshes.
- **Read active time without visual seams.** The conversation timeline joins active intervals in order; it does not turn waiting or idle time into model or tool time.

## 12.0.32 · Stable

- Interface Language is visible at the top of every Settings tab, with English, Simplified Chinese, Traditional Chinese (Taiwan), and Follow System.
- Codex card titles open original threads; sorting uses a native menu that remains available during live refreshes.
- Three or more compactions qualify for follow-up independently of context usage. Exactly two still require a recent sample that meets the context threshold.
- Live cards distinguish total and output throughput and display a whole-number model-to-tool ratio. Attached conversations contribute to their parent where supported.
- Timing cache changes are saved incrementally, reducing background writes.

## 12.0.13 · Stable

- Choose English, Simplified Chinese, or Traditional Chinese (Taiwan) for the interface. Conversation titles and messages keep their original language.
- **Follow System** uses the first language in your macOS preferred languages list. If that language is unsupported, ContextCruise uses English, even if a supported language appears later in the list.
- Change the language during initial setup, in **Settings → General & Monitoring → Language**, or from **ContextCruise → Language**. Quit and reopen the app to apply the change.
- [Install or update](docs/INSTALL.md) on Apple Silicon with macOS 14 or later. Both update channels offer this stable release. You can keep your current beta preference.
- Ask a question in [Q&A](https://github.com/jack1231222/contextcruise/discussions/categories/q-a), or [request a feature or report a bug](docs/FEEDBACK.md).

## 12.0.12-beta.1 · Build 10024

- Filter conversations by activity, compaction count, context usage, or recent completion. Reorder cards and undo a hide.
- Search loaded Codex and DeepSeek Harness messages with **Shift-Command-F**. Use **Command-F** for card search.
- Enable ChatGPT, Kimi Desktop, and DeepSeek Harness separately. All three are off by default on new installations. Upgrades retain saved settings.
- Compare model performance and active subagents, browse weekly, monthly, and yearly usage, and review unpriced requests.
- Set independent zoom levels for the menu bar and full window. Public IP checks can show the reported country or region.
- Requires Apple Silicon and macOS 14 or later. The interface is in Simplified Chinese.

## 11.21.45 statistics beta (build 10022)

- Compact menu bar and full window share conversation cards, counts, search, and detail views.
- One-line overview adds a five-minute output trend alongside live rates, logged daily usage, and machine traffic. Missing observations remain gaps.
- Includes per-conversation performance, cost estimates, tool and subagent breakdowns, global comparisons, and history.
- Requires Apple Silicon and macOS 14 or later. This edition uses Simplified Chinese.

## 1.0.0-beta.2 · Build 10020

- Selectable English and Simplified Chinese throughout onboarding, menus, settings, monitoring, advice, accessibility labels, import, and update notices. The saved selection applies after reopening the app.
- English public documentation, issue forms, installer naming, and release notes.
- New AI advice is requested in the selected app language. Original conversation titles and source excerpts keep their original language.
- Saved settings, statistics, credentials, and original source records keep their existing storage formats. Previously saved advice remains visible in its original language; changing the app language does not translate it or issue a paid request.
- Fixes macOS 13 first-use timezone detection and safely handles background workers that exit during communication.
- The app and DMG use Developer ID signing, Apple notarization, and the existing Sparkle update channel.

## 1.0.0-beta.1 · Build 10015

- Free Codex conversation monitoring with an embedded ARM64 Python runtime and no paid conversation limit.
- Separate settings, statistics, and credentials; optional AI off by default.
- Explicit allowlisted legacy import that refuses to overwrite existing data.
- Stable and opt-in beta Sparkle channels. No stable release yet.
- Pre-update disk-space checks and a notice when an attempted update has not completed after relaunch.
- Installation, redacted real-record snapshots, search, quit/reopen, and the public 10014-to-10015 Sparkle update passed on a clean macOS 13.4.1 virtual machine.

Earlier build milestones included a macOS 13-compatible Zstandard binary and recovery from missing embedded-tool paths and older failed timing caches. These historical results do not replace validation of a newer final package.

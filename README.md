<p align="center">
  <img src="assets/contextcruise-icon.png" width="64" height="64" alt="">
</p>

<h1 align="center">ContextCruise</h1>

<p align="center">Monitor AI conversations, context, quotas and local model services on your Mac.</p>

<p align="center">
  <a href="https://github.com/jack1231222/contextcruise/releases/download/v12.0.133/ContextCruise-12.0.133-macOS-arm64.zip"><img src="https://img.shields.io/badge/Download_for_Mac-v12.0.133-006e64?style=for-the-badge&amp;logo=apple&amp;logoColor=white" width="310" height="34" alt="Download ContextCruise v12.0.133 for Mac"></a>
  &nbsp; <a href="https://jack1231222.github.io/contextcruise/downloads.html"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fjqp.vercel.app%2Fapi%2Fv0%3Furl%3Dhttps%253A%252F%252Fapi.github.com%252Frepos%252Fjack1231222%252Fcontextcruise%252Freleases%253Fper_page%253D100%26url%3Dhttps%253A%252F%252Fr.jina.ai%252Fhttps%253A%252F%252Fjack1231222.github.io%252Fcontextcruise%252Fdownloads.html%253Fview%253Dinstallers%26jq%3Dif%2520%2528.%255B0%255D%257Ctype%253D%253D%2522array%2522%2520and%2520length%253E0%2520and%2520length%253C100%2529%2520then%2520%255B.%255B0%255D%255B%255D%257Cselect%2528.draft%253D%253Dfalse%2529%257C.assets%255B%255D%257Cselect%2528.state%253D%253D%2522uploaded%2522%2520and%2520%2528.name%257Ctest%2528%2522%255EContextCruise-%255B0-9%255D%252B%255C%255C.%255B0-9%255D%252B%255C%255C.%255B0-9%255D%252B%2528%253F%253A-beta%255C%255C.%255B0-9%255D%252B%2529%253F-macOS-arm64%255C%255C.%2528%253F%253Admg%257Czip%2529%2524%2522%253B%2522i%2522%2529%2529%2529%257C.download_count%255D%257Cselect%2528length%253E0%2520and%2520all%2528type%253D%253D%2522number%2522%2520and%2520.%253E%253D0%2529%2529%257Cadd%2520else%2520%255B.%255B1%255D%255B%255D%257C%255B..%257Cstrings%255D%257Cjoin%2528%2522%252C%2522%2529%255D%257Cindex%2528%2522%2523%2523%2520All%2520releases%2522%2529%2520as%2520%2524i%257Cselect%2528%2524i%2520and%2520%2528.%255B%2524i%252B2%255D%257Cstartswith%2528%2522Installer%2520downloads%2522%2529%2529%2529%257C.%255B%2524i%252B1%255D%257Csplit%2528%2522%252C%2522%2529%257Cjoin%2528%2522%2522%2529%257Ctonumber%2520end%257C%257Btotal%253A.%257D&amp;query=%24.total&amp;label=Total%20installer%20downloads&amp;color=006e64&amp;style=for-the-badge" width="266" height="34" alt="Total installer downloads across all releases"></a>
</p>

<p align="center">
  <a href="docs/INSTALL.md#verify-the-download"><img src="assets/verified-build.svg" width="459" height="34" alt="Notarized by Apple · Signed with Developer ID"></a>
</p>

<p align="center">
  <a href="FREE_USE_LICENSE.md">Free to use</a> · Apple Silicon · macOS 14 or later
</p>

<p align="center">
  <a href="docs/INSTALL.md">Install or update</a> · <a href="docs/INSTALL.md#verify-the-download">Verify the download</a> · <a href="PRIVACY.md">Privacy</a> · <a href="https://github.com/jack1231222/contextcruise/discussions/categories/q-a">Q&amp;A</a> · <a href="docs/FEEDBACK.md">Feedback</a>
</p>

<p align="center">
  <img src="assets/contextcruise-12.0.117-card-en.png" width="370" alt="Sample English Antigravity conversation card">
  <img src="assets/contextcruise-12.0.117-quotas-en.png" width="300" alt="Sample English subscription quota view">
</p>

<p align="center"><em>12.0.117 example interface with fictional data and example reset times.</em></p>

## Get started

1. [Download the v12.0.133 ZIP](https://github.com/jack1231222/contextcruise/releases/download/v12.0.133/ContextCruise-12.0.133-macOS-arm64.zip), extract it and drag ContextCruise into **Applications**. You can [verify the file](docs/INSTALL.md#verify-the-download) before opening it. Python is bundled.
2. Connect your Codex data folder (usually <code>~/.codex</code>) or enter without Codex. Under **Settings → Data sources**, choose the AI tools or local services you want. The screenshots use fictional data. Your conversation titles and messages keep their original language.
3. Click the menu bar icon for a quick view or press **Command-1** in the app to open the full window.

[Stable release](https://github.com/jack1231222/contextcruise/releases/latest) · [SHA256SUMS](https://github.com/jack1231222/contextcruise/releases/download/v12.0.133/SHA256SUMS) · [Downloads by version](https://jack1231222.github.io/contextcruise/downloads.html)

**Already installed?** With **Automatically Check for Updates** enabled, ContextCruise checks when it opens and only shows a prompt for a newer version. Choose **ContextCruise → Check for Updates** to check manually. If an old build does not show a prompt, use Check for Updates or the [ZIP installation guide](docs/INSTALL.md#install-from-a-zip-archive).

## What you can see

- **Menu-bar details** · A compact overview shows speed, timing, usage, context, subagents, and tools. Select a section to drill down. Drag the lower-right corner to resize the panel.
- **Conversations** · Find active sessions, check remaining context and see how often each conversation has been compacted. Pin an important card or save it to Favorites.
- **Search** · Use **Command-F** to filter cards or **Shift-Command-F** to search the contents of loaded Codex and DeepSeek Harness records.
- **Usage history** · Compare models, review token totals and see how much time went to model output or tools. API-equivalent costs are estimates.
- **Data sources** · ChatGPT, Kimi Desktop, DeepSeek Harness and Antigravity desktop are separate options, off on a new installation. Antigravity monitoring reads supported local metadata and usage records only; unsupported values remain unavailable. Visible-text estimates for ChatGPT and Kimi Chat require Accessibility access. [Read the privacy notice](PRIVACY.md).

- **Quotas** · Read official Codex and Antigravity account limits using their signed-in CLIs. Choose their executable path or auto-detect, test connections, show individual quota cards in the menu bar, or connect an externally maintained JSON snapshot. The five-hour countdown uses the reported reset time.
- **Local AI** · Connect Ollama, LM Studio, MLX or a compatible local service using its loopback URL. See confirmed model lists and loaded state where exposed; unavailable token rates and quotas stay unknown. No inference is sent to test a connection. [Connection guide](docs/CONNECT.md).
- **FinishInbox** · Get a menu-bar reminder when a supported task is confirmed complete. Enable it under **Settings → Display & alerts**. [Completion reminder guide](docs/finish-inbox.md).
- **Network traffic** · See live rates and the upload/download amounts recorded today for supported desktop AI apps and attributable tools.

## Language

[连接指南（简体中文）](docs/CONNECT.zh-Hans.md) · [連線指南（繁體中文）](docs/CONNECT.zh-Hant.md)

**Follow System** uses the first language in your macOS preferred languages list. If that language is unsupported, ContextCruise opens in English. Choose **English**, **Simplified Chinese** or **Traditional Chinese (Taiwan)** during setup, from **Interface Language** at the top of **Settings**, or from **ContextCruise → Language**. Restart the app to apply a change.

## Download counts

The counter adds up downloads of uploaded ContextCruise Mac installers (DMG and ZIP) across all public releases, including betas. It excludes checksums and unrelated archives. Updates, tests and repeat downloads can each count. The badge refreshes automatically but may lag behind GitHub. [Check the latest counts by version](https://jack1231222.github.io/contextcruise/downloads.html).

## Help and feedback

| I want to… | Where to go |
| --- | --- |
| Ask how something works | [Q&A](https://github.com/jack1231222/contextcruise/discussions/categories/q-a) · [FAQ](docs/FAQ.md) |
| Compare workflows or discuss an idea | [General discussion](https://github.com/jack1231222/contextcruise/discussions/categories/general) · [Ideas](https://github.com/jack1231222/contextcruise/discussions/categories/ideas) |
| Suggest a specific change | [Request a feature](https://github.com/jack1231222/contextcruise/issues/new?template=feature.yml) |
| Report a reproducible problem | [Report a bug](https://github.com/jack1231222/contextcruise/issues/new?template=bug.yml) · [Known limitations](docs/KNOWN_ISSUES.md) |
| Report a security concern | [Report privately](https://github.com/jack1231222/contextcruise/security/advisories/new) |

Issues and Discussions are public. Please remove personal details, conversation text and credentials from examples. [Feedback guide](docs/FEEDBACK.md)

---

[Release notes](CHANGELOG.md) · [All releases](https://github.com/jack1231222/contextcruise/releases) · [Free-use license](FREE_USE_LICENSE.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Security](SECURITY.md) · [GitHub stars](https://github.com/jack1231222/contextcruise/stargazers)

This repository distributes the free macOS app and its documentation. The source code is private. ContextCruise is an independent project unaffiliated with OpenAI, Moonshot AI or DeepSeek.

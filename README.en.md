<p align="center">
  <img src="assets/contextcruise-icon.png" width="72" height="72" alt="">
</p>

<h1 align="center">ContextCruise</h1>

<p align="center">See which Codex conversations are running, how much context is left and when compaction happens.</p>

<p align="center">
  <a href="https://github.com/jack1231222/contextcruise/releases/download/v12.0.13/ContextCruise-12.0.13-macOS-arm64.dmg"><img src="https://img.shields.io/badge/Download_for_Mac-v12.0.13-006e64?style=for-the-badge&amp;logo=apple&amp;logoColor=white" alt="Download ContextCruise v12.0.13 for Mac"></a>
</p>

<p align="center">
  <strong>Apple Silicon · macOS 14 or later · 40.9 MiB</strong><br>
  <a href="FREE_USE_LICENSE.md">Free to use</a> · <a href="docs/INSTALL.md#verify-the-download">Signed with Developer ID · Notarized by Apple</a> · <a href="PRIVACY.md">Local monitoring by default</a>
</p>

<p align="center">
  <a href="https://jack1231222.github.io/contextcruise/downloads.html"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fjqp.vercel.app%2Fapi%2Fv0%3Furl%3Dhttps%253A%252F%252Fapi.github.com%252Frepos%252Fjack1231222%252Fcontextcruise%252Freleases%253Fper_page%253D100%26jq%3Dif%2520type%253D%253D%2522array%2522%2520and%2520length%253E0%2520and%2520length%253C100%2520then%2520%255B%2520.%255B%255D%257Cselect%2528.draft%253D%253Dfalse%2529%257C.assets%255B%255D%257Cselect%2528.state%253D%253D%2522uploaded%2522%2520and%2520%2528.name%257Cascii_downcase%257Cendswith%2528%2522.dmg%2522%2529%2529%2529%257C.download_count%2520%255D%2520%257C%2520if%2520length%253E0%2520and%2520all%2528.%255B%255D%253Btype%253D%253D%2522number%2522%2520and%2520.%253E%253D0%2529%2520then%2520%257Btotal%253Aadd%257D%2520else%2520empty%2520end%2520else%2520empty%2520end&amp;query=%24.total&amp;label=Total%20DMG%20downloads&amp;color=006e64" alt="Total DMG downloads across all releases" align="middle"></a>
  &nbsp; <a href="https://jack1231222.github.io/contextcruise/downloads.html"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2Fjack1231222%2Fcontextcruise%2Freleases%2Fassets%2F877732201&amp;query=%24.download_count&amp;label=v12.0.13%20DMG%20downloads&amp;color=006e64" alt="DMG downloads for v12.0.13" align="middle"></a>
</p>

<p align="center">
  <a href="https://github.com/jack1231222/contextcruise/releases/latest">Stable release</a> · <a href="docs/INSTALL.md">Install or update</a> · <a href="https://github.com/jack1231222/contextcruise/releases/download/v12.0.13/SHA256SUMS">SHA256SUMS</a> · <a href="https://jack1231222.github.io/contextcruise/downloads.html">Downloads by version</a> · <a href="https://github.com/jack1231222/contextcruise/discussions/categories/q-a">Q&amp;A</a> · <a href="docs/FEEDBACK.md">Feedback</a>
</p>

![ContextCruise v12.0.13 in English showing sample conversations, compactions, context remaining and usage](assets/contextcruise-12.0.13.png)

## Get started

1. [Download the v12.0.13 disk image](https://github.com/jack1231222/contextcruise/releases/download/v12.0.13/ContextCruise-12.0.13-macOS-arm64.dmg), open it and drag ContextCruise into **Applications**. You can [verify the file](docs/INSTALL.md#verify-the-download) before opening it. Python is bundled.
2. Choose your Codex data folder, usually <code>~/.codex</code>. The screenshot uses fictional data. Your conversation titles and messages keep their original language.
3. Click the menu bar icon for a quick view or press **Command-1** in the app to open the full window.

**Already installed?** Choose **ContextCruise → Check for Updates**. Both the stable and beta channels offer v12.0.13. Keep your current beta preference and enable **Automatically Check for Updates** for periodic checks.

## What you can see

- **Conversations** · Find active sessions, check remaining context and see how often each conversation has been compacted. Pin an important card or save it to Favorites.
- **Search** · Use **Command-F** to filter cards or **Shift-Command-F** to search the contents of loaded Codex and DeepSeek Harness records.
- **Usage history** · Compare models, review token totals and see how much time went to model output or tools. API-equivalent costs are estimates.
- **Data sources** · ChatGPT, Kimi Desktop and DeepSeek Harness are separate options. All three are off on a new installation. Visible-text estimates for ChatGPT and Kimi Chat require Accessibility access. [Read the privacy notice](PRIVACY.md).

## Language

**Follow System** uses the first language in your macOS preferred languages list. If that language is unsupported, ContextCruise opens in English. Choose **English**, **Simplified Chinese** or **Traditional Chinese (Taiwan)** during setup or from **ContextCruise → Language**. Restart the app to apply a change.

## Download counts

Both counters update automatically from GitHub. The total covers stable and beta DMGs. It already includes the current version. Checksum files are excluded. Updates, tests and repeat downloads can each count. Recent downloads may take a few minutes to appear. [See downloads by version](https://jack1231222.github.io/contextcruise/downloads.html).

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

# FAQ

**Which version should I download?** [Install the stable release](INSTALL.md). The current stable release requires Apple Silicon and macOS 14 or later. For macOS 13, the [older bilingual beta](https://github.com/jack1231222/contextcruise/releases/tag/v1.0.0-beta.2) remains available. Its features differ from the current release.

**Can I get the stable release if I opted into beta updates?** Yes. The stable release is offered on both update channels. You can keep your existing beta preference. If in-app updating does not work, follow the [installation guide](INSTALL.md).

**Why might a new download still show zero?** GitHub updates the count for each release file separately. The README badge can also show a cached count. Check [downloads by version](https://jack1231222.github.io/contextcruise/downloads.html) for the latest figures available from GitHub. Only uploaded ContextCruise Mac installers (DMG and ZIP) are included. Checksums and unrelated archives are excluded. An update, a repeat download or a test may add to the count, so it cannot tell you how many people use the app.

**How can I check the installer?** Download the installer from the [latest stable release](https://github.com/jack1231222/contextcruise/releases/latest) and follow the [download verification instructions](INSTALL.md#verify-the-download) for its checksum and signing information.

**Why did the app open in English?** **Follow System** uses the first language in your macOS preferred languages list. If that language is unsupported, ContextCruise uses English, even if a supported language appears later in the list.

**How do I change the interface language?** Choose English, Simplified Chinese, or Traditional Chinese (Taiwan) during initial setup, in **Interface Language** at the top of **Settings**, or from **ContextCruise → Language**. Quit and reopen the app to apply the change. Your conversation titles and messages keep their original language.

**Do I need Codex?** No. Choose Enter App without Codex on first use and configure the sources you actually use. See the [connection guide](CONNECT.md).

**Can I connect a local model service?** Yes, through Settings → Data Sources → Local AI Services. It reads supported model metadata on loopback only; it does not generate text to test your connection.

**Do I need Accessibility access?** Only for visible-text monitoring of ChatGPT and Kimi Chat. Local log monitoring and message search work without it. Enable each source separately in Settings. Kimi Desktop can still read local activity records and titles without Accessibility.

**How do I find a message?** Press **Shift-Command-F**, select a source, enter a phrase, and press Return. You can include archived conversations. Press Escape to stop a search or clear a stopped search. **Command-F** searches card details such as title, project, model, source, and ID.

**Why do filter counts overlap?** One conversation can match several filters. Choose All for the total. Recently Finished covers the past 24 hours. The context filter uses valid samples from the last five minutes.

**Does it charge my API account?** Local monitoring does not issue model requests. Cost panels estimate API-equivalent spending from usage. Unpriced requests are listed separately.

**Why does the trend have gaps?** Only observed samples are drawn. A gap indicates missing observations.

**What do the network arrows measure?** Machine-wide download and upload rates while traffic sampling is enabled. Public IP checks and remote reporting have separate controls. See [Privacy](../PRIVACY.md).

**Where can I ask a question?** Ask in [Q&A](https://github.com/jack1231222/contextcruise/discussions/categories/q-a). For other topics, see the [feedback guide](FEEDBACK.md).

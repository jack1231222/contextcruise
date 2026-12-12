# FAQ

**Which version should I download?** Use [12.0.12-beta.1](INSTALL.md) on Apple Silicon with macOS 14 or later. The interface is in Simplified Chinese. The [previous bilingual beta](https://github.com/jack1231222/contextcruise/releases/tag/v1.0.0-beta.2) supports English and macOS 13.

**Do I need Accessibility access?** Only for visible-text monitoring of ChatGPT and Kimi Chat. Local log monitoring and message search work without it. Enable each source separately in Settings. Kimi Desktop can still read local activity records and titles without Accessibility.

**How do I find a message?** Press **Shift-Command-F**, select a source, enter a phrase, and press Return. You can include archived conversations. Press Escape to stop a search or clear a stopped search. **Command-F** searches card details such as title, project, model, source, and ID.

**Why do filter counts overlap?** One conversation can match several filters. Choose All for the total. Recently Finished covers the past 24 hours. The context filter uses valid samples from the last five minutes.

**Does it charge my API account?** Local monitoring does not issue model requests. Cost panels estimate API-equivalent spending from usage. Unpriced requests are listed separately.

**Why does the trend have gaps?** Only observed samples are drawn. A gap indicates missing observations.

**What do the network arrows measure?** Machine-wide download and upload rates while traffic sampling is enabled. Public IP checks and remote reporting have separate controls. See [Privacy](../PRIVACY.md).

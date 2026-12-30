# Install ContextCruise

ContextCruise 12.0.131 requires Apple Silicon and macOS 14 or later.

[Download the stable ZIP](https://github.com/jack1231222/contextcruise/releases/download/v12.0.131/ContextCruise-12.0.131-macOS-arm64.zip) · [SHA256SUMS](https://github.com/jack1231222/contextcruise/releases/download/v12.0.131/SHA256SUMS) · [Release notes](../CHANGELOG.md)

## Update an existing installation

1. Back up the app and `~/Library/Application Support/ContextCruise`.
2. Open **ContextCruise → Check for Updates** and follow the update prompts.
3. After relaunch, verify version 12.0.131 and review your data sources and network settings.

With **Automatically Check for Updates** enabled, 12.0.42 and later check when they open. Nothing installs without confirmation. Older builds may need a manual check once. The stable release is offered to both update channels; you do not have to change your beta preference. If the app cannot find or install the update, follow the ZIP installation instructions below.

## Verify the download

The app in the [12.0.131 stable release](https://github.com/jack1231222/contextcruise/releases/tag/v12.0.131) is Developer ID signed, notarized by Apple, and includes its notarization ticket. macOS checks downloaded software when you open it. [How macOS checks apps](https://support.apple.com/en-us/102445)

To verify the download before opening it, save the [ZIP](https://github.com/jack1231222/contextcruise/releases/download/v12.0.131/ContextCruise-12.0.131-macOS-arm64.zip) and [SHA256SUMS](https://github.com/jack1231222/contextcruise/releases/download/v12.0.131/SHA256SUMS) in the same folder. Open Terminal in that folder and run the following command.

~~~sh
shasum -a 256 -c SHA256SUMS
~~~

The result should show <code>ContextCruise-12.0.131-macOS-arm64.zip: OK</code>. If the checksum fails, discard that copy and download the two files again from the same release. If macOS reports a damaged app or an unverifiable developer, stop and [ask for help](https://github.com/jack1231222/contextcruise/discussions/categories/q-a).

## Install from a ZIP archive

1. [Download the ZIP](https://github.com/jack1231222/contextcruise/releases/download/v12.0.131/ContextCruise-12.0.131-macOS-arm64.zip) and [check the file](#verify-the-download).
2. Quit ContextCruise, extract the ZIP, drag ContextCruise into Applications, and launch it from there.
3. On first use, select your local Codex data folder (normally `~/.codex`) or explicitly enter without Codex. Existing installations reuse the saved folder if still readable; other sources remain available when it disappears.
4. Click the menu bar icon for the overview. In the full window, under **Settings → Data sources**, enable only the sources you want. Grant Accessibility access only if you want visible-text estimates for ChatGPT, Kimi Chat or an explicitly chosen desktop app. See the [connection guide](CONNECT.md) to configure log folders, official quota CLIs, JSON quota snapshots and local model services.

## Interface language

**Follow System** uses the first language in your macOS preferred languages list. If that language is unsupported, ContextCruise uses English, even if a supported language appears later in the list.

Choose English, Simplified Chinese, or Traditional Chinese (Taiwan) during initial setup, from **Interface Language** at the top of **Settings**, or from **ContextCruise → Language**. Quit and reopen the app to apply the change. Your conversation titles and messages keep their original language.

See [Privacy](../PRIVACY.md) for local storage and optional connections.

## Uninstall or revert

Quit the app and move it to Trash. Data in `~/Library/Application Support/ContextCruise` and dedicated Keychain credentials remain unless you explicitly remove them. Back up and confirm before deleting data or credentials.

Keep the installed version and a data backup before upgrading. Before reverting, separately preserve data created by the newer version. Never overwrite later records with an old backup. Cross-version rollback compatibility is not guaranteed without testing.

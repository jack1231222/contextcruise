# Install ContextCruise

ContextCruise 12.0.42 requires Apple Silicon and macOS 14 or later.

[Download the stable DMG](https://github.com/jack1231222/contextcruise/releases/download/v12.0.42/ContextCruise-12.0.42-macOS-arm64.dmg) · [SHA256SUMS](https://github.com/jack1231222/contextcruise/releases/download/v12.0.42/SHA256SUMS) · [Release notes](../CHANGELOG.md)

## Update an existing installation

1. Back up the app and `~/Library/Application Support/ContextCruise`.
2. Open **ContextCruise → Check for Updates** and follow the update prompts.
3. After relaunch, verify version 12.0.42 and review your data sources and network settings.

With **Automatically Check for Updates** enabled, 12.0.42 and later check when they open. Nothing installs without confirmation. Older builds may need a manual check once. The stable release is offered to both update channels; you do not have to change your beta preference. If the app cannot find or install the update, follow the disk image instructions below.

## Verify the download

The app and disk image in the [12.0.42 stable release](https://github.com/jack1231222/contextcruise/releases/tag/v12.0.42) carry Developer ID signatures and have passed Apple notarization. macOS checks downloaded software when you open it. [How macOS checks apps](https://support.apple.com/en-us/102445)

To verify the download before opening it, save the [DMG](https://github.com/jack1231222/contextcruise/releases/download/v12.0.42/ContextCruise-12.0.42-macOS-arm64.dmg) and [SHA256SUMS](https://github.com/jack1231222/contextcruise/releases/download/v12.0.42/SHA256SUMS) in the same folder. Open Terminal in that folder and run the following command.

~~~sh
shasum -a 256 -c SHA256SUMS
~~~

The result should show <code>ContextCruise-12.0.42-macOS-arm64.dmg: OK</code>. If the checksum fails, discard that copy and download the two files again from the same release. If macOS reports a damaged app or an unverifiable developer, stop and [ask for help](https://github.com/jack1231222/contextcruise/discussions/categories/q-a).

## Install from a disk image

1. [Download the DMG](https://github.com/jack1231222/contextcruise/releases/download/v12.0.42/ContextCruise-12.0.42-macOS-arm64.dmg) and [check the file](#verify-the-download).
2. Quit ContextCruise, open the DMG, drag ContextCruise into Applications, and launch it from there.
3. On first use, select your local Codex data folder (normally `~/.codex`). Existing installations reuse the saved folder if it is still readable.
4. Click the menu bar icon for the overview. In the full window, under **Settings → Data sources**, enable only the sources you want. Grant Accessibility access only if you want visible-text estimates for ChatGPT or Kimi Chat.

## Interface language

**Follow System** uses the first language in your macOS preferred languages list. If that language is unsupported, ContextCruise uses English, even if a supported language appears later in the list.

Choose English, Simplified Chinese, or Traditional Chinese (Taiwan) during initial setup, from **Interface Language** at the top of **Settings**, or from **ContextCruise → Language**. Quit and reopen the app to apply the change. Your conversation titles and messages keep their original language.

See [Privacy](../PRIVACY.md) for local storage and optional connections.

## Uninstall or revert

Quit the app and move it to Trash. Data in `~/Library/Application Support/ContextCruise` and dedicated Keychain credentials remain unless you explicitly remove them. Back up and confirm before deleting data or credentials.

Keep the installed version and a data backup before upgrading. Before reverting, separately preserve data created by the newer version. Never overwrite later records with an old backup. Cross-version rollback compatibility is not guaranteed without testing.

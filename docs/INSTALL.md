# Install ContextCruise

ContextCruise 12.0.13 requires Apple Silicon and macOS 14 or later.

[Download the stable DMG](https://github.com/jack1231222/contextcruise/releases/download/v12.0.13/ContextCruise-12.0.13-macOS-arm64.dmg) · [SHA256SUMS](https://github.com/jack1231222/contextcruise/releases/download/v12.0.13/SHA256SUMS) · [Release notes](../CHANGELOG.md)

## Update an existing installation

Version 12.0.13 is a stable release on both the stable and beta channels. Leave **Receive Beta Updates** as it is.

1. Quit ContextCruise and back up the app and `~/Library/Application Support/ContextCruise`.
2. Reopen the app and choose **ContextCruise → Check for Updates…**. Follow the prompts to install 12.0.13.
3. After relaunch, check the version in the full window and review your data sources and network settings.

Enable **Automatically Check for Updates** for periodic checks. If an older installation cannot find the update, use the disk image below.

## Install from a disk image

1. Save the DMG and SHA256SUMS linked above in the same folder.
2. In Terminal, open that folder with `cd` and run `shasum -a 256 -c SHA256SUMS`. Proceed only if the DMG is listed as `OK`.
3. Quit ContextCruise, open the DMG, drag ContextCruise into Applications, and launch it from there.
4. On first use, select your local Codex data folder (normally `~/.codex`). Existing installations reuse the saved folder if it is still readable.
5. Click the menu bar icon for the overview. In the full window, under **Settings → Data sources**, enable only the sources you want. Grant Accessibility access only if you want visible-text estimates for ChatGPT or Kimi Chat.

## Interface language

**Follow System** uses the first language in your macOS preferred languages list. If that language is unsupported, ContextCruise uses English, even if a supported language appears later in the list.

Choose English, Simplified Chinese, or Traditional Chinese (Taiwan) during initial setup, in **Settings → General & Monitoring → Language**, or from **ContextCruise → Language**. Quit and reopen the app to apply the change. Your conversation titles and messages keep their original language.

See [Privacy](../PRIVACY.md) for local storage and optional connections.

## Uninstall or revert

Quit the app and move it to Trash. Data in `~/Library/Application Support/ContextCruise` and dedicated Keychain credentials remain unless you explicitly remove them. Back up and confirm before deleting data or credentials.

Keep the installed version and a data backup before upgrading. Before reverting, separately preserve data created by the newer version. Never overwrite later records with an old backup. Cross-version rollback compatibility is not guaranteed without testing.

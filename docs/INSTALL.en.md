# Install ContextCruise

ContextCruise 12.0.12-beta.1 (build 10024) requires Apple Silicon and macOS 14 or later. The interface is in Simplified Chinese. Menu names below are English translations.

Before upgrading, keep a copy of your current app and back up `~/Library/Application Support/ContextCruise`. Upgrades retain saved settings. Review your source and network choices after updating.

## Join the Sparkle beta channel

1. Open the ContextCruise app menu and enable **Receive Beta Updates**.
2. Choose **Check for Updates**. For periodic checks, also enable **Automatically Check for Updates**.
3. When Sparkle offers the desired version, choose **Install Update** and follow the prompts. After relaunch, open the full window and check for 12.0.12 in the title bar.

If the update is unavailable, use the DMG below. Turn off **Receive Beta Updates** to leave the beta channel. This does not downgrade the installed app.

## Install from a disk image

1. Download the [DMG](https://github.com/jack1231222/contextcruise/releases/download/v12.0.12-beta.1/ContextCruise-12.0.12-beta.1-macOS-arm64.dmg) and [SHA256SUMS](https://github.com/jack1231222/contextcruise/releases/download/v12.0.12-beta.1/SHA256SUMS) to the same folder.
2. In Terminal, open that folder with `cd` and run `shasum -a 256 -c SHA256SUMS`. Proceed only if the DMG is listed as `OK`.
3. Quit ContextCruise, open the DMG, drag ContextCruise into Applications, and launch it from there.
4. On first use, select your local Codex data folder (normally `~/.codex`). Existing installations reuse the saved folder if it is still readable.
5. Click the menu bar icon for the overview. In **Settings > Data Sources**, enable only the sources you want. Grant Accessibility access only if you want visible-text estimates for ChatGPT or Kimi Chat.

See [Privacy](../PRIVACY.md) for local storage and optional connections.

## Uninstall or Revert

Quit the app and move it to Trash. Data in `~/Library/Application Support/ContextCruise` and dedicated Keychain credentials remain unless you explicitly remove them. Back up and confirm before deleting data or credentials.

Keep the installed version and a data backup before upgrading. Before reverting, separately preserve data created by the newer version. Never overwrite later records with an old backup. Cross-version rollback compatibility is not guaranteed without testing.

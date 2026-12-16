# FinishInbox in ContextCruise

FinishInbox is built into ContextCruise. There is no second installer or separate login item.

1. Open **Settings → Display & Alerts → FinishInbox** and enable task completion reminders. You can also use **Enable FinishInbox Reminders** from the ContextCruise app menu or the menu-bar icon’s context menu.
2. Enable the conversation sources you actually use in **Settings**. Kimi Desktop uses the existing **Kimi Desktop** switch. FinishInbox follows ContextCruise's source settings and pauses when monitoring is paused.
3. Leave ContextCruise running. You can close its main window. A checkmark appears in the macOS menu bar after a monitored task has a confirmed completion. Click the indicator to clear that project's reminder.

![FinishInbox in the Display & alerts settings, using sample sources](../assets/finish-inbox-settings-12.0.41.png)

Codex and DeepSeek Harness use explicit successful turn endings. Kimi Desktop uses locally recorded successful turn metrics; removing a window or leaving the running state alone is not enough. Cancellation, failed tasks, and old completions do not generate new checkmarks. Sources without a supported completion record do not generate inferred reminders.

The feature uses local activity records. It does not upload chat text, install another background watcher, request access to additional apps by itself, or modify a separate installation of FinishInbox.

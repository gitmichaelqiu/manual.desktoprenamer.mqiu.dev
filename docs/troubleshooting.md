---
icon: lucide/circle-help
tags:
  - Troubleshooting
---

# Get help

## Shortcuts or window moves do not work

Check **Settings → Permissions** and make sure DesktopRenamer has Accessibility permission in macOS System Settings. Window identification also uses Screen Recording permission. Quit and reopen the app after changing permissions if needed.

## Labels are out of date

Choose **Reload Space Labels** from the menu bar. Changes to displays, sleep, and full-screen apps can temporarily change the way macOS reports spaces.

## A gesture is not switching spaces

Check that the override is enabled in **Settings → Switch** and that its finger count does not conflict with **System Settings → Trackpad → More Gestures**.

## Raycast cannot connect

Check that DesktopRenamer is running, SpaceAPI is enabled, and Raycast is approved under **Manage SpaceAPI access**. See [Raycast setup](raycast.md).

## Still stuck?

You can create a diagnostic report in **Settings → General**, then [open an issue](https://github.com/gitmichaelqiu/DesktopRenamer/issues). Review the report before sharing it.

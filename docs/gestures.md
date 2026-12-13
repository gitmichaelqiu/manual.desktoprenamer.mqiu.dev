---
icon: lucide/hand
tags:
  - Spaces
  - Trackpad
---

# Trackpad gestures

Use DesktopRenamer’s gesture override to switch spaces with a three- or four-finger swipe. The override requires [Accessibility permission](permissions.md).

## Set up a gesture

1. Open **Settings → Switch**.
2. Enable the trackpad switch gesture override.
3. Choose **3 Fingers** or **4 Fingers** under **Gesture type**.
4. Adjust the threshold to change how far your fingers travel before a switch.

![Switch settings showing gesture type and switch distance](images/guides/switch-settings.webp)

## Move a window with a gesture

When the override is enabled, **Settings → Switch → Move window when holding Option** lets you hold ++option++ during the gesture to move a window. Window movement needs Accessibility and Screen Recording permission. If a particular app’s window is difficult to grab, adjust the grab offsets or add an app exception in **Settings → Switch**.

## Choose a display

Under **Switch display with**, choose **Cursor** to follow the display under your pointer or **Active Window** to use the display of the active window.

When the settings row has enough room, these two-choice settings appear as tabs. In narrower layouts, they remain menus.

## Resolve gesture conflicts

If macOS and DesktopRenamer respond to the same gesture, check **System Settings → Trackpad → More Gestures** and choose a different gesture or disable the matching macOS gesture. With three fingers selected in DesktopRenamer, four fingers can still trigger the native swipe.

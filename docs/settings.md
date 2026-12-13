---
icon: lucide/settings
tags:
  - Settings
  - Integrations
---

# Make it yours

Open DesktopRenamer’s settings from the menu bar to tune how the app behaves.

![General settings and the settings sidebar](images/guides/general-settings.webp)

## General

Choose whether DesktopRenamer launches at login, show or customize HUD messages, manage updates, and export or import settings. You can also revisit onboarding and show demo videos in settings.

## Hide the menu bar item

In **Settings → General**, turn on **Hide menubar icon** to remove the menu bar item. Launch DesktopRenamer again to reveal settings if you need to change it back.

## Import, export, and reset

Use **Export Settings** to save a settings file and **Import Settings** to load one. **Factory Reset** returns the app to its defaults; export first if you want a copy of your settings.

## Spaces and labels

Arrange desktops in **Spaces**. Under **Display Arrangement**, choose **Automatic** to order display groups by screen row from top to bottom, then left to right, or choose **Custom** and drag connected displays into your preferred order. Custom order is retained while a display is disconnected; newly recognized displays are added at the end. In **Labels**, customize preview and active space labels. See [Name and organize spaces](spaces.md), [Launcher](launcher.md), and [Labels](labels.md).

## Switch and launcher

Adjust gesture switching, window movement, and Space Lock restoration in **Switch**. **Switch duration** controls the animation; set it to zero for an instant switch, or enable **Use linear animation** for evenly paced progress. The window movement controls include horizontal and vertical grab offsets and per-app exceptions, useful when a window’s draggable area needs different offsets.

In **Launcher**, choose the separate window-management launcher, whether window actions restore displays to their previous spaces, and automatic or manual command ranking. See [Launcher](launcher.md) and [Window management](windows.md).

## SpaceAPI and connected apps

**Settings → General → Advanced** enables SpaceAPI and opens **Manage SpaceAPI access**. When **Allow only approved apps** is on, add an app and select **No Access**, **Read Only**, or **Read & Write**. The access levels apply to both restricted SpaceAPI and AppleScript access. Older clients may require unrestricted access; turning restriction off lets other local legacy clients access the API.

Usage recording is optional. The access window also lets you review and clear recorded usage. See the [developer documentation](https://docs.desktoprenamer.mqiu.dev/) for integration details.

## Widgets

Add a space widget to your desktop or Notification Center. See [Widgets](widgets.md).

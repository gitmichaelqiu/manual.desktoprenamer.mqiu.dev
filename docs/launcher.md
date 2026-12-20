---
icon: lucide/command
tags:
  - Launcher
  - Shortcuts
  - Spaces
---

# Meet the launcher

The launcher puts spaces, windows, and commands within reach. Open it with your configured shortcut, then type to find what you need.

<div class="grid" markdown>

[![DesktopRenamer launcher](images/product/launcher.webp)](images/product/launcher.webp)

[![Launcher actions for a selected window](images/guides/launcher-actions.webp)](images/guides/launcher-actions.webp)

</div>

The launcher shows spaces and commands; the Actions menu shows what you can do with a selected item. Select an image to view it at full size.

## Find and act

Type to filter the command or item list, use ++arrow-up++ and ++arrow-down++ to select a result, and press ++enter++ to perform its primary action. In a space or window list, press ++command+k++ to see actions for the selected item. You can also right-click a row to open its actions. The available actions depend on the item and launcher mode.

Hold ++command++ to reveal numbered choices, then press ++command+1++ through ++command+9++ to run a visible choice. This also works in action and destination menus.

| Key | In the launcher |
| --- | --- |
| ++arrow-up++ / ++arrow-down++ | Move through results, or switch display groups when the space bar is focused |
| ++enter++ | Perform the selected action |
| ++tab++ | Move focus between the main list and space bar, when available |
| ++command+k++ | Open actions for a selected space or window |
| ++command+shift+k++ | Open launcher options |
| ++command+comma++ | Open General settings |
| ++command+shift+comma++ | Open Launcher settings |
| ++escape++ | Clear the current search, go back, or close |

## The space bar

The row of space names at the bottom lets you switch desktops without leaving the launcher. On the classic launcher’s main screen, or in the separate window-management launcher, press ++tab++ to focus it. Press ++tab++ again to return to the list. When the main search is empty, ++arrow-left++ or ++arrow-right++ can also focus the space bar and select the neighboring space.

Display groups follow **Settings → Spaces → Display Arrangement**. **Automatic** groups screens by row, then orders rows from top to bottom and displays within each row from left to right. Choose **Custom** to drag connected displays into your preferred order. The saved order survives disconnects, and newly recognized displays are added at the end.

With **Custom** active and the space bar focused, press ++command+shift+arrow-up++ or ++command+shift+arrow-down++ to move the selected display one place. A brief preview shows the displays in order with each display’s spaces. Hold ++command++ briefly to keep the full display arrangement visible. The current display stays at the space bar while the other display lists appear around it.

With the space bar focused:

1. Press ++arrow-up++ or ++arrow-down++ to move between display groups. The active space on the selected display is selected.
2. Type part of a name to filter spaces, or use ++arrow-left++ and ++arrow-right++ to choose one.
3. Press ++enter++ to switch, or ++command+k++ to see actions for the selected space.
4. Press ++tab++ to return to the main list. ++escape++ first clears a search, then returns focus to the list.

Hold ++command++ to reveal numbers beside the first nine spaces on the selected display. Press ++command+1++ through ++command+9++ to switch to a numbered space, or hold ++command+option++ and press a number to move the previously active window there. Numbers follow the filtered space list from left to right.

You can click a space to switch, or hold ++option++ while clicking to move the previously active window there. Space actions include renaming, locking, restoring windows moved by lock, and rearranging; full-screen spaces offer rearrangement but cannot be renamed or locked. Use ++command+shift+arrow-left++ or ++command+shift+arrow-right++ to rearrange a selected space in the bar. The Actions menu shows other available shortcuts.

## Commands and options

The classic launcher includes **Switch Desktop**, **Move Window**, **List Windows**, **Manage Windows**, **Rename Current Space**, and commands to reload or toggle labels. Search for a command by name and press ++enter++ to open it or run it.

Use the bottom-left options button or ++command+shift+k++ to switch launcher modes. In window-management mode, the options also include label controls. In **Settings → Launcher**, choose whether window actions restore displays to their previous spaces. This does not affect Option-drag movement or regular space switching. Turn on **Show source space in Move to menu** to show the window's current Space and keep destination number badges aligned with Space numbers; this option is off by default. The source Space is disabled and cannot be chosen as a destination. With **Use a separate window management launcher** enabled, turn on **Automatically rank commands** to let usage affect the order, or turn it off and drag commands into your preferred order.

The launcher groups spaces by display and initially shows the display under your pointer. With the space bar focused, use ++arrow-up++ and ++arrow-down++ to move between displays. Configure the launcher shortcut in **Settings → Shortcuts**.

[Manage windows in the launcher →](windows.md)

---
icon: lucide/app-window
tags:
  - Windows
  - Launcher
---

# Manage windows

Find and move windows from the launcher, including across your spaces and displays. Window movement requires the relevant [macOS permissions](permissions.md).

## Choose a launcher mode

In **Settings → Launcher**, turn on **Use a separate window management launcher** to open directly to the window list. Leave it off to use the classic launcher and its **List Windows** command.

## Stage and execute moves

In the separate window management launcher, select a window and open **Move to…** with ++command+t++ or the Actions menu. Choose the destination to stage the move. Repeat for other windows, then choose **Execute** or press ++command+enter++ to apply the pending actions.

![Window management launcher with staged actions and Execute button](images/guides/staged-actions.webp)

Pending windows appear together at the top. Select a staged window and press ++enter++ to remove it from the pending list. Focus is unavailable while actions are pending; when none are pending, ++enter++ focuses the selected window.

Full-screen windows may take longer to move because macOS manages them differently.

## Window actions

Select a window and press ++command+k++ to see its available actions, including **Move to…**, close, minimize or unminimize, hide or unhide, enter or exit full screen, and quit the app. Availability depends on the window’s state. You can also right-click a window row.

| Shortcut | Window action |
| --- | --- |
| ++command+t++ | Choose a destination with **Move to…** |
| ++control+shift+w++ | Close the window |
| ++control+shift+m++ | Minimize or unminimize |
| ++control+shift+h++ | Hide or unhide the app |
| ++control+shift+f++ | Enter or exit full screen |
| ++control+shift+q++ | Quit the app |

In the classic **List Windows** command, actions run immediately and ++command+shift+t++ moves the selected window to the current desktop. In the separate window-management launcher, actions are staged and applied with **Execute**. The classic **Manage Windows** command also stages actions for batch execution. Check the launcher’s Actions menu for the choices available in your current context.

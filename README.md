# Hide Taskbar Only on Desktop

Hide the taskbar on a display when it shows the desktop. Open a window there
and its taskbar returns. Each display is evaluated separately, so minimizing
the last app on one monitor can hide its taskbar while the taskbar on another
monitor stays visible.

You can also choose a different taskbar edge for each display, use positioning
on its own, or hide the taskbar when an app is maximized.

[Install Hide Taskbar Only on Desktop from Windhawk](https://windhawk.net/mods/hide-taskbar-only-on-desktop)

## Demo

### Multiple Displays

Each display responds to its own windows. An app can keep one taskbar visible while the taskbar on an idle desktop hides.

![Desktop hiding on multiple displays](./Assets/multiple-display.gif)

### Single Display

Return to the desktop to hide the taskbar. Move the pointer to its docked edge to reveal it.

![Desktop hiding and hover reveal on one display](./Assets/single-display.gif)

### Example layout

With **Display 1** docked at the bottom, **Display 2** docked on the right,
and maximized hiding enabled only for Display 2, Display 1 keeps its taskbar visible while Display 2 gives the app
the full work area.

```text
Display 1 · windowed app      Display 2 · maximized app
┌──────────────────────┐      ┌────────────────────────┐
│                      │      │                        │
│      App window      │      │ App fills the display  │ ← hover here
│                      │      │                        │   to reveal
├──────────────────────┤      │                        │   the taskbar
│       Taskbar        │      │                        │
└──────────────────────┘      └────────────────────────┘
```

## Settings

### Taskbar position

- **Select taskbar position** — On Windows 11 with native four-edge taskbar layout enabled, choose **Add new item**, select a **Display**, and set **Taskbar position** to **Bottom**, **Top**, **Left**, or **Right**. Add a row for each display you want to change, then save. For example, you can keep the primary taskbar at the bottom and put a secondary taskbar on the right. Displays without a position entry use the Windows setting.
- **Taskbar positioning only** — Turn this on to apply just the per-display positions and let Windows manage visibility and window sizing. Turn it off to resume your saved hiding and hover settings. Off by default.

### Hiding and hover

- **Taskbars to hide on desktop** — Choose **All displays** (the default) or select individual display slots.
- **Hide taskbar when a window is maximized** — Hide the taskbar when the frontmost app on a selected display is maximized. Bring a windowed app in front of it and the taskbar returns. While this setting is on, supported versions of Explorer include the taskbar strip in the work area, so maximized and snapped windows can use that space. Hover can reveal the taskbar over a maximized app. Off by default.
- **Displays for maximized-window hiding** — Defaults to **Follow desktop hiding selection**. To apply maximized hiding independently, replace that entry with **All displays** or individual slots. For example, choose **Display 1** to hide its taskbar when an app is maximized while keeping the taskbar visible when an app is maximized on **Display 2**.
- **Reveal taskbar on taskbar-edge hover** — Choose the displays where moving the pointer to the docked edge reveals a taskbar hidden on the desktop or while an app is maximized. Defaults to **All displays**.
- **Extra hover margin (px)** — Extend the reveal area toward the center of the display. The area already covers the taskbar’s thickness. The default adds 8 pixels at 100% display scaling.
- **Auto-hide delay after hover (ms)** — Set how long the taskbar stays visible after the pointer leaves the reveal area. Defaults to 700 ms.

### Display mapping

**Stable monitor interface names** pins a display slot to a physical monitor so
its position, hiding, and hover selections follow it when Windows changes the
display order. Choose a slot from **Display 1** through **Display 16** and paste
the monitor’s interface name. Unpinned monitors fill the remaining slots in
their current order.

Run this PowerShell snippet to find a monitor’s interface name. Copy the full
value on its `Interface` line into **Monitor interface name**.

```powershell
Add-Type @'
using System;
using System.Runtime.InteropServices;

public static class DisplayDevices2 {
    [StructLayout(LayoutKind.Sequential, CharSet = CharSet.Unicode)]
    public struct DISPLAY_DEVICE {
        public int cb;
        [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 32)] public string DeviceName;
        [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 128)] public string DeviceString;
        public int StateFlags;
        [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 128)] public string DeviceID;
        [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 128)] public string DeviceKey;
    }

    [DllImport("user32.dll", CharSet = CharSet.Unicode, EntryPoint = "EnumDisplayDevicesW")]
    public static extern bool EnumDisplayDevices(
        string lpDevice,
        uint iDevNum,
        ref DISPLAY_DEVICE lpDisplayDevice,
        uint dwFlags);
}
'@

for ($i = 1; $i -le 16; $i++) {
    $m = New-Object DisplayDevices2+DISPLAY_DEVICE
    $m.cb = [Runtime.InteropServices.Marshal]::SizeOf($m)

    if ([DisplayDevices2]::EnumDisplayDevices("\\.\DISPLAY$i", 0, [ref]$m, 1)) {
        Write-Host "Display $i : $($m.DeviceString)"
        Write-Host "Interface : $($m.DeviceID)"
        Write-Host ""
    }
}
```

## Window and keyboard behavior

A window that spans two displays can keep both taskbars visible. The mod also
tracks borderless fullscreen apps per display and hides the corresponding
taskbar. Edge hover is suspended on that display during fullscreen use.
Opening Start or Search reveals the taskbar on that display. **Win+T**
and **Win+B** reveal the taskbar when it receives focus. **Tab** and **F6**
can also move focus from the desktop to the taskbar.

While taskbar visibility is enabled, the Windhawk tool process receives background
keyboard input to recognize navigation shortcuts and Escape. It does not record
typed text or log keystrokes. Positioning-only mode does not register for keyboard
input.

When the **Windows Animations** Windhawk mod is present, the mod recognizes
its animation windows during app transitions. For example, when an app closes
on one display, the mod filters temporary animation and shell windows to help keep
the taskbar on another desktop-only display hidden.

## How it works

A dedicated Windhawk tool process tracks application windows, taskbar focus,
Start and other shell surfaces. It hides a taskbar by making it transparent
and click-through. Window events trigger visibility updates, a cursor sampler
handles hover, and a periodic check catches missed transitions. The mod
rediscovers taskbars when Explorer recreates them or the display layout changes.

Desktop hiding uses the tool process on its own. When a position override or
maximized hiding is configured, the Explorer component applies native taskbar
layout or work-area changes on supported builds. In positioning-only mode the
tool process waits for settings changes with visibility hooks and cursor
sampling stopped.

## Compatibility and recovery

**Positioning.** Taskbar on top for Windows 11 and Vertical Taskbar for Windows
11 use the same Explorer layout hooks. Use one mod to control placement. Each secondary display can use its own edge here. For example, two secondary
monitors can reveal their taskbars on opposite sides. Pinning each monitor
once keeps its edge, desktop hiding, and hover settings together when Windows
changes the display order. [Taskbar on top](https://windhawk.net/mods/taskbar-on-top) · [Vertical Taskbar](https://windhawk.net/mods/taskbar-vertical)

**Visibility.** Taskbar auto-hide when maximized controls Windows auto-hide.
Taskbar auto-hide per monitor also changes how Explorer calculates work areas.
Use one mod to manage this behavior on a given display. This mod hides by
transparency and lets you choose separate displays for desktop and maximized
hiding. Leave native auto-hide off to use these visibility rules. [Taskbar auto-hide when maximized](https://windhawk.net/mods/taskbar-auto-hide-when-maximized) · [Taskbar auto-hide per monitor](https://windhawk.net/mods/taskbar-auto-hide-per-monitor)

A visible taskbar can cover the edge of a snapped window or a background
maximized window on a display with expanded work areas. Explorer keeps its
normal work area on builds where the mod cannot refresh it reliably.

**Transparency and recovery.** Taskbar Fade and other mods that change taskbar
opacity can overwrite the visibility set by this mod. Flashing buttons and
notification icons are invisible while the taskbar is transparent. If the
tool process stops and leaves a taskbar hidden, disable and re-enable this mod
in Windhawk. Restarting Windows Explorer also recreates the taskbar. [Taskbar Fade](https://windhawk.net/mods/taskbar-fade)

## Installation

Use Windows with the Explorer shell and Windhawk. Independent taskbar positioning
requires a Windows 11 build with native four-edge taskbar layout enabled.

- **Windhawk catalog** — Open **Explore**, search for **Hide Taskbar Only on Desktop**, and select **Install**. Open the mod’s settings to choose displays and edges. [Windhawk mod page](https://windhawk.net/mods/hide-taskbar-only-on-desktop)
- **From this repository** — Download the mod source, open **Home → Create a new mod** in Windhawk, replace the template with the source, then compile and enable it. [Mod source](./hide-taskbar-only-on-desktop.wh.cpp)

## Author and license

Created by [Sahil Dashoni](https://github.com/Sahil-Dashoni). The mod is licensed under GPL-3.0-only. Its Explorer positioning code incorporates techniques from m417z’s *Taskbar on top for Windows 11* and *Vertical Taskbar for Windows 11*. [Upstream project](https://github.com/m417z/my-windhawk-mods) · [License text](https://www.gnu.org/licenses/gpl-3.0.html)

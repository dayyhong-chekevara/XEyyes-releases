# XEyyes

[한국어](README.md) | **English**

A pair of eyes that follows your mouse. It is a new take on the classic Unix `xeyes`, built for Mac and Windows.

![XEyyes: eyes watching the mouse, eyelids that close as you scroll, and veins that appear after a long rest](preview.png)

## Download

| Your computer | File |
|---|---|
| **Mac** (Intel and Apple Silicon, macOS 11 or later) | [**XEyyes.dmg**](../../releases/latest/download/XEyyes.dmg) |
| **Windows** 10/11 (64-bit) | [**XEyyes.exe**](../../releases/latest/download/XEyyes.exe) |

If you prefer an installer on your Mac, get [XEyyes.pkg](../../releases/latest/download/XEyyes.pkg). Older versions are in [Releases](../../releases).

## Install

- **Mac:** Open `XEyyes.dmg`, drag XEyyes to the **Applications** folder, and open it.
- **Windows:** There is nothing to install. Put `XEyyes.exe` in any folder and run it.

### First launch

The app isn't signed with a paid certificate, so you will see a warning once.

- **Mac:** Close the warning, go to **System Settings > Privacy & Security**, scroll down to XEyyes, and click **Open Anyway**.
- **Windows:** In the "Windows protected your PC" window, click **More info > Run anyway**.

To check that your download is the original, compare it with the `SHA256SUMS.txt` file attached to each release.

## What it does

- **Eyes:** Drag them to move them, or drag an edge to resize them. Scroll over a pupil to change the opacity.
- **Eyelids:** Scroll the mouse wheel to lower and raise the eyelids.
- **Red eyes:** The eyes turn bloodshot when the mouse rests for a while (3 minutes by default). Turn this on or off with **Red eyes** in the settings, and set the time from 1 to 10 minutes with **Red eyes after**. Turning it off requires version 1.3.3 or later.
- **Mouse position:** The coordinates appear below the eyes. While you drag, you see the width × height instead.
- **Measure (W × H):** Hold **Shift** and drag. The screen freezes and shows a rectangle with its size in pixels. The size appears just outside the corner where the cursor is. Release the button to go back. Nothing is saved, and no text gets selected on web pages or in documents.
- **Ruler (mm):** While you measure, thin gray ruler marks appear along the top and right of the rectangle, and the size is also shown in mm, such as `260 × 156 / 50.0 × 30.0 mm`. The long marks are 10 mm apart. Turn it on or off with **Show ruler (mm)** in the settings. This requires version 1.3.0 or later.
- **Ruler calibration:** If the ruler doesn't match a real one, click **Calibrate…** next to **Show ruler (mm)** in the settings, hold a bank card against the screen with its left edge at 0, and drag the dot to its right edge. You can also use a ruler (100 mm). Each monitor keeps its own calibration. If you see ≈ before the mm values, the monitor didn't report its size and the value is an estimate, so please calibrate. This requires version 1.3.0 or later.
- **Capture:** Hold **Ctrl + Shift** and drag. The screen freezes, and the selected area is saved to your desktop as a PNG named by date and time. If **Mouse position** is on, the size in pixels appears just outside the corner where the cursor is. On a Mac, use Control (⌃) + Shift.
- **Settings:** Right-click the eyes to change the size, colors, startup, and more.
- **Language:** XEyyes is in Korean if your computer is set to Korean, and in English otherwise. You can also choose the language yourself: right-click the eyes and click **XEyyes** at the top of the menu. This requires version 1.2.0 or later. Earlier versions are in Korean only.

Right-click while dragging to cancel a measurement or a capture. If another program needs Shift + drag, right-click the eyes and turn off **Drag to Measure** for a while.

### Permissions (Mac)

- **Screen Recording:** You are asked the first time you capture the screen. After you allow it, reopen XEyyes. Without it, captures don't work, and measuring shows the rectangle without freezing the screen.
- **Accessibility:** You are asked the first time you Shift + click while measuring is on. Without it, you need to Shift + click a second time.

## Update and remove

- **Update:** Quit XEyyes and replace the old file with the new one. Your settings stay. On a Mac, you may need to allow the permissions above again.
- **New name:** Up to version 1.1.0, the app was called XEyes. XEyyes picks up your old settings and the position of the eyes the first time you open it.
  - Mac: Delete the old **XEyes** app from the Applications folder. If it opened at login, turn on **Open at login** again in the XEyyes settings.
  - Windows: Quit the old XEyes, run `XEyyes.exe`, and delete `XEyes.exe`. The startup setting moves over by itself.
- **Remove:** Turn off automatic startup in the settings, quit the app, and delete it. To remove the settings too, delete these:
  - Mac: `~/Library/Application Support/XEyyes`, `~/Library/Preferences/local.xeyyes.plist`
  - Windows: `%APPDATA%\XEyyes`

## Copyright

© 2026 chekevara. All rights reserved.

Shutter sound: [Pixabay](https://pixabay.com) (freesound_community), Pixabay Content License

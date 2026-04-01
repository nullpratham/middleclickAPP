# MiddleClick (Native App) 🖱️

A lightweight, native macOS Menu Bar application that maps a **three-finger trackpad tap** to a **middle mouse click**. 

Built in Objective-C using private system frameworks for raw trackpad access and `CoreGraphics` for reliable event synthesis.

## Features
- **Minimalist Status Item**: Lives unobtrusively in your Menu Bar.
- **Identical Terminal Logic**: Uses the same high-performance finger-tracking logic as the `middleclickTerminal` script.
- **Visual Feedback**: The icon (`⚪️⚪️⚪️`) changes to a warning (`⚠️ PERM`) if Accessibility permissions are needed.
- **High Performance**: Native binary with zero overhead.

## Installation

1.  **Download**: Click on [MiddleTap.app.zip](MiddleTap.app.zip) in this repository and then click the "Download" button.
2.  **Unzip**: Double-click the downloaded file to extract `MiddleTap.app`.
3.  **Move**: Drag `MiddleTap.app` to your **Applications** folder.
4.  **Launch**: Double-click to start.

## ⚠️ Important: Accessibility Permissions
macOS requires explicit permission for apps to synthesize mouse clicks.

1.  Open **System Settings > Privacy & Security > Accessibility**.
2.  If **MiddleTap** is already in the list, remove it using the **(—)** button.
3.  Add it back and ensure the toggle is **ON**.
4.  **Relaunch** the app if it was already running.

## Development
The source code is provided in the `src` directory for transparency.
- **MiddleTap.m**: Core Objective-C logic.
- **Info.plist**: App metadata and permissions descriptors.

### Building from source
If you have Xcode command line tools installed:
```bash
clang -fobjc-arc -framework AppKit -framework CoreGraphics -framework ApplicationServices src/MiddleTap.m -o MiddleTap
```

---
Looking for the terminal-only version? Check out [middleclickTerminal](https://github.com/nullpratham/middleclickTerminal).

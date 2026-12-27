<div align="center">

<img src="images/icon.png" width="112" alt="MacroStudio icon">

# MacroStudio

**A visual macro builder for Windows and Mac.**<br>
Connect steps on a canvas to automate your mouse and keyboard, and react to what's on screen.

[![Latest release](https://img.shields.io/github/v/release/ServerNoob/MacroStudio-releases?label=release&color=4F8DFF)](https://github.com/ServerNoob/MacroStudio-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ServerNoob/MacroStudio-releases/total?color=5CD672)](https://github.com/ServerNoob/MacroStudio-releases/releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-46B8FF)
![macOS 13 or later](https://img.shields.io/badge/macOS-13%2B-C77BFF)

[**Download**](#download) · [What's new](CHANGELOG.md) · [Report a problem](https://github.com/ServerNoob/MacroStudio-releases/issues)

<img src="images/hero.png" alt="MacroStudio with three macros open in tabs. The one in front has two flows: one presses a key in a loop while the other watches for a popup and closes it">

</div>

## What it does

- **Sees the screen.** Find an image or text and click it, or wait for it to appear
- **Records.** Do something once and turn it into steps you can edit
- **Follows windows.** Move, resize and focus them, with clicks that stay on target when a window moves
- **Works with data.** Loop over the rows of a spreadsheet, retry steps that fail, and save results to a file
- **Runs on its own.** Start macros on a schedule or when a window opens, or keep them in the tray or menu bar with their own hotkeys
- **Uses any key.** Hotkeys on the keyboard, the mouse wheel or a game controller, one key working as another, and text that types itself out
- **Opens AutoHotkey scripts.** Version 1 and 2 scripts become macros you can see and change, with a report of anything that needs another look
- **Shares easily.** Send a macro as a small file or a code you can paste into a chat, or a whole set of macros as one pack

### Watch it run

Steps light up as they run, and the log tells you what happened. Pause at any step to look at the values inside.

<div align="center">
<img src="images/run.png" width="820" alt="A macro that just finished, with its last steps glowing and the log below">
</div>

### Record, then edit

A recording becomes ordinary steps, so you can fix one click without doing it all again.

<div align="center">
<img src="images/record.png" width="480" alt="Choosing how to add a recording: as editable steps or as one step">
</div>

### Give a macro its own window

Drag together text, fields, tables and buttons, and choose what each button does. Good for picking settings before a macro starts, or for showing how far it is.

<div align="center">
<img src="images/window.png" width="820" alt="The designer with a window for a fishing macro: a rod to pick, a number of rounds, a table of catches, a progress bar and Start and Stop buttons">
</div>

### Keep macros ready

Put your macros in categories and switch a whole category on or off. Each macro remembers its own switch, and its hotkey works even with the window closed.

<div align="center">
<img src="images/active.png" width="720" alt="The active macros list: Gaming is on with one macro running, and Productivity is switched off">
</div>

### Make it yours

Seven color palettes recolor the whole window, nodes and groups included.

<div align="center">
<img src="images/palettes.png" alt="Six of the palettes: Iris, Mint, Ember, Rose, Citrus and Noob">
</div>

## Download

Go to the [latest release](https://github.com/ServerNoob/MacroStudio-releases/releases/latest) and pick your download under **Assets**.

### Windows

1. Download `MacroStudio-v<version>-windows-x64.zip`.
2. Right-click the zip, choose **Extract All**, and put the `MacroStudio` folder somewhere you own, like Documents.
3. Open `MacroStudio.exe`.

Windows may show a SmartScreen warning the first time, because the app isn't signed. Choose **More info → Run anyway**.

### Mac

1. Download `MacroStudio-v<version>-macos-universal.zip` and open it.
2. Move `MacroStudio.app` to your Applications folder. It can only update itself from there or another folder you own.
3. Open it. macOS stops it the first time, because the app isn't signed with an Apple developer account. Go to **System Settings → Privacy & Security**, scroll down and choose **Open Anyway**.
4. MacroStudio asks for two permissions: **Accessibility** to click and type, and **Screen Recording** to look at the screen. Turn MacroStudio on in both lists, then quit and reopen it. **Help → Permissions** shows what's allowed.

If macOS asks for the permissions again after an update, remove MacroStudio from the list with the − button and add it back.

## Requirements

- Windows 10 or Windows 11, 64-bit
- or macOS 13 or later, on Apple silicon or Intel
- Nothing else to install

## Updating

MacroStudio updates itself. Once a day it checks for a new version and shows what's new. Click **Update and restart** and it downloads the update, installs it and restarts, with your macros and settings kept. You can check any time from **Help → Check for updates**, or turn the daily check off in **Settings → Updates**.

Coming from 0.3.0 or earlier? Download the latest zip once and replace your `MacroStudio` folder with it. After that, updates install themselves.

To install a zip you downloaded yourself, use **Settings → Updates → Install from file**.

See what's new in each version in [CHANGELOG.md](CHANGELOG.md), or on the [releases page](https://github.com/ServerNoob/MacroStudio-releases/releases).

## License

MacroStudio is free to use. See [LICENSE.txt](LICENSE.txt). It includes open-source components, such as egui and other Rust libraries, which are covered by their own licenses. See `THIRD-PARTY-NOTICES.txt` and the `licenses` folder in the download.

Found a problem? [Open an issue](https://github.com/ServerNoob/MacroStudio-releases/issues).

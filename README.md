# MacroStudio

A visual macro builder for Windows and Mac. Connect steps on a canvas to automate your mouse and keyboard, and react to what's on screen.

- Find an image or text on screen and click it, or wait for it to appear
- Record what you do and turn it into steps you can edit
- Move, resize and focus windows, with clicks that follow a window when it moves
- Loop over the rows of a spreadsheet, retry steps that fail, and save results to a file
- Run macros on a schedule or when a window opens, or keep them running in the tray or menu bar with their own hotkeys
- Share a macro as a small file or a code you can paste into a chat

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

# MacroStudio

A visual macro builder for Windows. Connect steps on a canvas to automate your mouse and keyboard, and react to what's on screen.

- Find an image or text on screen and click it, or wait for it to appear
- Record what you do and turn it into steps you can edit
- Move, resize and focus windows, with clicks that follow a window when it moves
- Loop over the rows of a spreadsheet, retry steps that fail, and save results to a file
- Run macros on a schedule or when a window opens, or keep them running in the tray with their own hotkeys
- Share a macro as a small file or a code you can paste into a chat

## Download

1. Go to the [latest release](https://github.com/ServerNoob/MacroStudio-releases/releases/latest).
2. Under **Assets**, download `MacroStudio-v<version>-windows-x64.zip`.
3. Right-click the zip, choose **Extract All**, and put the `MacroStudio` folder somewhere you own, like Documents.
4. Open `MacroStudio.exe`. Keep the whole folder together: the exe needs the `_internal` folder next to it.

Windows may show a SmartScreen warning the first time, because the app isn't signed. Choose **More info → Run anyway**.

## Requirements

- Windows 10 or Windows 11, 64-bit
- Nothing else to install

## Updating

MacroStudio 1.0.0 and later update themselves. Once a day MacroStudio checks for a new version and shows what's new. Click **Update now** and it downloads the update, installs it and restarts, with your macros and settings kept. You can check any time from **Help → Check for updates**, or turn the daily check off in **Settings → Updates**.

Coming from 0.3.0 or earlier? Download the latest zip once and replace your `MacroStudio` folder with it. After that, updates install themselves.

To install a zip you downloaded yourself, use **Settings → Updates → Install from file**.

See what's new in each version in [CHANGELOG.md](CHANGELOG.md), or on the [releases page](https://github.com/ServerNoob/MacroStudio-releases/releases).

## License

MacroStudio is free to use. See [LICENSE.txt](LICENSE.txt). It includes open-source components, such as Qt for Python and pynput (both LGPLv3), OpenCV and Python, which are covered by their own licenses. See `THIRD-PARTY-NOTICES.txt` and the `licenses` folder in the download.

Found a problem? [Open an issue](https://github.com/ServerNoob/MacroStudio-releases/issues).

# Changelog

## 1.0.1

- When a macro finishes, MacroStudio comes back where it was instead of jumping on top of everything. Windows that were in front of it stay in front

## 1.0.0

MacroStudio can now update itself.

- MacroStudio checks for new versions once a day and offers to install them. Click **Update now** and it restarts on the new version, with your macros and settings kept
- Check for updates any time from Help or Settings, or turn automatic checks off in Settings
- **Install from file** in Settings installs a MacroStudio zip you downloaded
- Help → What's new shows what changed in your version
- If an update can't finish, MacroStudio puts the old version back and tells you

## 0.3.0

MacroStudio can now control windows, share macros, handle errors, react to events, work through spreadsheets and run in the background.

**Windows and monitors**
- New Window steps: Wait For Window, Move / Resize Window, Window State (maximise, minimise, close, keep on top) and Window Info
- Find a window by its title, the active window, its program (like notepad.exe) or its window class
- Clicks, moves, drags and search areas can be relative to a window or a monitor, so they follow a window when it moves
- Centre a window on any monitor, or send it to the next monitor or a chosen one. It keeps its place, size and maximised state

**Sharing**
- Export a macro as a small .msm file, or copy it as a share code to paste into a chat
- Before you open someone else's macro, MacroStudio lists any steps that start programs, run commands or write files

**When things go wrong**
- Try carries on from "If it fails" instead of stopping the macro
- Retry runs steps again until they work, and Fail stops with your own message
- On Error runs when anything fails, for example to send a notification
- Click Image can wait for its picture to show up, and can count "not found" as a failure

**Triggers and background macros**
- On Schedule (every few minutes, or at a time of day), On Window and On Image start a flow when something happens
- Background macros run from the tray, even with the window closed. Several can run at once, each with its own hotkey, and they can start when you sign in to Windows

**Lists and files**
- Read text, CSV spreadsheets and JSON files, and loop over each row, line, file or image match with For Each
- Write results to text, CSV or JSON files
- List steps to add, pick, sort, join and find items

**Debugging**
- F9 sets a breakpoint, F10 runs one step at a time and F5 continues
- The Values tab shows variables as the macro runs, and lets you change them while it's paused

**Recording**
- A recording can become ordinary steps you can edit: clicks, drags, scrolls, typed text, shortcuts and pauses
- Clicks can find what you clicked by its picture, so they keep working when windows move

## 0.2.0

- Realism: human-like mouse and keyboard input, with four levels (Off, Subtle, Natural, Strong)
- Curved mouse paths with natural speed-up and slow-down, and the occasional overshoot
- Clicks land at a slightly different spot each time, and typing has a human rhythm
- Each run gets its own pace
- Ignore realism, for steps that must stay exact

## 0.1.0

First release.

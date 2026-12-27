# Changelog

## 2.2.0
- Tabs: several macros can be open in one window. Opening a file, an example or a share code adds a tab instead of replacing what you had open.
  - Ctrl+T starts a new macro, Ctrl+W closes a tab, Ctrl+Tab goes to the next one and Shift+Ctrl+T opens the last one you closed. Drag tabs to reorder them.
  - Opening a file that's already open goes to its tab, and you can pick or drop several files at once.
  - Editing one macro while another runs is fine: a run stays with its own tab, which comes back if a step fails or pauses.
  - You're only asked about unsaved changes when closing a tab or quitting, and then about every macro that has some.
- Macros can run other macros:
  - The new **Run Macro** step runs a saved macro, waits for it or lets both run at once, gives it values and gets a result back.
  - **Stop Other Macro** stops one that's running, wherever it was started.
  - Stopping or pausing a macro does the same to the ones it started. Two macros that would start each other forever stop with a message instead.
- Macro packs make a set of macros easy to hand out:
  - Drop a folder or a zip of macros onto MacroStudio to add them as a category. You see what's in it first, and the category starts switched off, so nothing runs until you turn it on.
  - **Save as a pack** in a category's options makes a zip with its macros, hotkeys, options and apps, plus any macros they run. Webhook addresses are left out.
  - A newer version of a pack can replace the one you have and keep your hotkeys.
- Macros can have settings: add a **Setting** step for things like a speed or a key, and people can change it in Active macros without opening the macro.
- Hotkeys can do more, both in Active macros and on the On Hotkey step:
  - **Other apps don't get it** keeps the key from the app you're in. Combinations like Ctrl+C keep working when the hotkey is just C.
  - **Pressed again while it's running** can stop that flow, so one key turns something on and off.
- **On Text** is a new trigger for text you type in any app. It can replace what you typed, like btw with "by the way", or run steps.
- Press Key has a Key input, so the key can come from a setting or a variable.
- Sharing a macro or a pack warns you if steps in it mention your user folder.
- AutoHotkey scripts, version 1 and 2, can be opened or dropped in to convert them to macros. Most of what macro scripts use is converted: hotkeys, remaps, text replacements, keys and clicks, loops, functions, timers, lists, files, windows, colors, pictures and more. A report lists what wasn't, and each of those lines stays in the macro as a switched-off step. Nothing in a script is run while it's converted.
- Steps that aren't ready say **needs setup**, like a webhook without its address. Webhook addresses are left out of shared macros, so opening one now tells you to fill yours in.
- Macros can show **windows of their own**, with text, fields, lists, tables, trees, sliders, tabs and buttons. Drag them together in a designer. **On My Window** runs steps when a button is pressed, and **Change My Window** updates what's shown.
- **Functions take values and give one back**, and can keep variables to themselves, so a function can even run itself.
- **Classes and objects**, for keeping what belongs together in one place: every enemy with its own health, and Functions for what it can do. A class can be inside another.
- **Game controllers**: choose a button anywhere you choose a key. **Read Controller** gives the sticks and triggers.
- **Make Hotkey** makes hotkeys while a macro runs, or turns one off and on, like a key someone picks in your window.
- **Go To** and **Label** jump to another place in a macro, out of any loop.
- **Call DLL Function** and **DLL Memory** reach what Windows offers beyond the other steps. They run in a separate process, so a mistake can't crash MacroStudio. With **DLL Callback**, Windows can call one of your Functions. Windows only.
- **Windows Object** uses other programs and parts of Windows that can be controlled this way (COM), like Excel, the speech voice or the Windows shell. Windows only.
- New steps:
  - **Remap Key** makes one key work as another, including holding it.
  - **Send To Window** types or presses keys in a window that isn't in front, and on Windows clicks in it too.
  - **Edit Text** replaces, cuts, searches and measures text, with patterns too.
  - **Show Text** puts a note over the screen, and **Ask Several Things** shows a small form.
  - **Date and Time**, **Manage File**, **Read Saved Value** and **Write Saved Value** (to remember things for next time), **Set Named Value**, **Program Running**, **End Program**, and **Turn Triggers On / Off**.
- Better steps:
  - Hotkeys can use the mouse wheel and mouse buttons, and can run when the key is let go.
  - Count Images and Click All Matches can look inside a window. They offered it before, but it didn't work.
  - Call Function can start later, or run alongside the rest.
  - Click can hold keys like Ctrl. Wait For Key can wait for a key to be let go. Is Key Held can check Caps Lock.
  - If and Compare can match patterns and ignore capitals. Math can round, and more.
  - Find Image also gives the picture's top-left corner, Read Pixel gives the color as a number, and Ask Me can show just a message.
  - Windows can be named with {variables}, and Window Info gives a window's number. Math can work with bits, and Change List takes its position from a wire.
  - For Each goes over named values, and Random Number and Scroll take their numbers from wires.
- Wires go around nodes instead of under them, most of all when they lead back to an earlier step.
- Start macros from outside MacroStudio, for example from a shortcut, Stream Deck or Task Scheduler: `MacroStudio.exe --run "C:\path\to\my.macro"`. If MacroStudio isn't open, it runs the macro without a window and closes again. On Windows, `--toggle` starts it or stops it, and `--stop` stops it.
- The macros you had open come back next time. Settings → Editor → Open the same macros next time turns that off.
- If MacroStudio closes unexpectedly, your unsaved changes are recovered when you start it again.
- Categories in Active macros can be for certain apps: choose **Only while an app is in front** in a category's options and pick a program, or part of a window's title. Its macros and hotkeys only work while that app is in front, so Gaming can turn itself on with your game.
  - Switching to another app stops its macros. "Let macros finish when I switch away" in the same menu lets running ones carry on.
  - Macros set to "Keep running while it's on" start again when you come back.
  - Two categories for different apps can use the same hotkey.
- A macro with an On Error step ends when it's done, instead of waiting until it's stopped.
- On a Mac: file paths written with \ work, MacroStudio only asks for permission to control the Mac when a macro needs it, and AutoHotkey scripts can be opened from Finder. After Accessibility is turned on, MacroStudio offers to restart, since some hotkeys only work then.

## 2.1.0
- Active macros (Run → Active macros, Ctrl+B) replaces the background macros list. Your macros and hotkeys carry over.
  - Every macro has its own on/off switch.
  - Put macros in categories, like Gaming or Productivity, each with a switch of its own. Turning a category off stops everything in it and remembers each macro's switch for when you turn it back on. One more switch turns all of them off.
  - "Keep running while it's on" starts a macro as soon as it's switched on, and its hotkey then switches it on and off.
  - The same hotkey can be used in two categories, as long as only one of them is on.
  - The tray menu shows the categories too.
- Hotkeys can be exact, so a hotkey on C ignores Ctrl+C. It's an option for each active macro, and "Exact keys only" on On Hotkey. Hotkeys work as before unless you turn it on.
- On Windows, MacroStudio now runs as one copy. Opening a macro file while it's running opens it in the window you already have, and starting it again brings that window forward. Before, a second copy also answered every hotkey, so macros could start twice, and the two could overwrite each other's settings.
- When several macros run at once, one ending no longer lets go of keys and mouse buttons another is still holding.
- On a Mac, macros that only click and type no longer ask for the Screen Recording permission.
- Esc in a menu inside a window closes just the menu.

## 2.0.0
- MacroStudio is now written in Rust. It starts faster, uses less memory and no longer needs a bundled Python.
- MacroStudio now runs on Macs, both Apple silicon and Intel. macOS asks for permission to control the mouse and keyboard and to see the screen; Help → Permissions shows what's allowed.
- New look: floating panels, redesigned nodes and wires, and seven color palettes to choose from in Settings. Each one recolors the whole window, nodes and groups included.
- Your macros, .msm files, share codes, settings and background macros carry over from earlier versions.

## 1.2.4

- Wait For Text gives up on time. A read of a big area could take a second or more, and the step waited for it to finish, so it ran past "Give up after". Now the time limit cuts a read short, and Stop works in the middle of one too
- Reading the whole screen with Enlarge text set to 2× to 4× is much faster: it no longer enlarges past the size Windows can read only to shrink it back
- A text read that Windows never finishes is abandoned after 8 s and the reader is restarted, instead of hanging the macro
- When a wait step gives up and nothing is connected to its Timed out output, the log now says so. In a loop this used to look like the step never gave up, because the loop just started it again. Connect Timed out to Break Loop to leave the loop
- Wait steps no longer sleep past their give-up time between checks

## 1.2.3

- Check Pixel, Wait For Pixel and Read Pixel have a "Relative to" setting like the other screen steps: pick a pixel relative to a window (or a monitor) and it stays on the same spot of that window when it moves. Wait For Pixel follows the window even while it's waiting. A position wired in from another step, like Find Image's, is still a screen position
- Drop a .macro or .msm file anywhere on the MacroStudio window to open it (you're asked about unsaved changes first)
- The arrows and dots on node edges are drawn above the node's border, so the border no longer cuts through them

## 1.2.2

- New Organize button above the canvas (also View → Organize nodes, Ctrl+L): lays the nodes out neatly. Each flow reads left to right in the order its steps run, with straight wires; branches like Found / Not found stack top to bottom; value nodes sit next to the step that uses them; separate flows stack under each other and unconnected nodes line up at the bottom. Groups follow their nodes, and one Undo puts everything back
- Fixed "Another RecognizeAsync operation is already running" in Wait For Text and the other text steps. It happened when two text reads ran at the same moment (two flows, a background macro, or the "show what nodes see" view); now they take turns
- Clicks and mouse moves register in more apps and games:
  - moving the cursor (Click, Move Mouse, Drag and every step that moves first) sends real mouse movements, so games that read the mouse directly see it. Before, these games never saw the cursor move at all
  - there's a short beat after the cursor arrives before pressing, so buttons notice the hover first
  - a click with Hold 0 ms now lasts 30 ms instead of 0, which games that check the mouse once a frame used to miss
- Key taps last at least 30 ms (a Hold of 0, and a few built-in presses, used to be 0-20 ms), so games that check the keyboard once a frame don't miss them
- If a click or key goes to a program running as administrator, the log now says so. Windows silently ignores clicks and keys sent there unless MacroStudio also runs as administrator

## 1.2.1

- New fast screen capture: MacroStudio now reads the screen straight from the graphics card (Windows Desktop Duplication) instead of asking Windows for a screenshot each time. A small area takes about 0.2 ms instead of 6 ms, and both monitors about 8 ms instead of 40 ms, so every image, color, bar and text step reacts sooner. If it isn't available it quietly uses the old way, and Settings → Fast screen capture turns it off if a game ever shows up black or frozen
- Hold Until In Zone reads the bar much faster: about 140 times a second for a roomy area instead of about 38, so fast bars no longer shoot past the zone before it lets go. Press When In Zone, Read Bar Level, Find Color Blob and the "show what nodes see" view get faster too
- Searching the whole screen is 2 to 5 times faster: image steps (Find, Wait For, Click Image, Count Images, Click All) take about 55 ms instead of 110-200 ms, Find Color about 45 ms instead of 210 ms, and every screenshot is quicker. Pictures with fine detail, like small text, are still searched at full size so they're never missed
- "Color" is now spelled the same way everywhere (node names like Find Color and Find Color Blob, settings and help). Macros saved with the old wording open as before

## 1.2.0

- **Show what nodes see:** the new eye button draws what nodes see on top of the screen. Red shows where a node looks, green shows what it finds: matched pictures with their accuracy, matching color pixels, text it reads, a fill bar's fill and zone, and pixel colors. Turn it on for the selected node (it keeps showing while you're in another app) or for whatever a running macro is doing

## 1.1.3

- Hold Until In Zone has a new **Start looking** setting for games where the bar only appears after you've been holding for a few seconds. *When the bar appears* keeps holding and waits for the bar instead of mistaking the scenery for it; *After a delay* waits a set time

## 1.1.2

- Typing in a window box (Focus Window, Wait For Window and the other window steps) now shows a list of matching open windows under the box. The part that matches is highlighted, the closest match is first, and Enter fills it in. Windows opened while you type show up too
- Dropdowns stay the width of the settings panel. Before, a window with a very long title (like a browser tab) stretched every dropdown on the page

## 1.1.1

- Dropdowns open as a normal list under the box again, at most 10 rows with a scrollbar, instead of covering the box and growing to fill the screen

## 1.1.0

- New **Hold Until In Zone** node for fill-bar minigames: it holds the mouse while a bar fills and lets go when the fill reaches the zone. The bar can start anywhere, and the zone can move, change size and be a gradient. Set where in the zone to aim and how much lag to allow for
- New nodes for games and harder jobs:
  - **Press When In Zone**: press once while a moving marker is inside the zone
  - **Read Bar Level**: how full a health or progress bar is, 0 to 100%
  - **Press Shown Key**: presses whichever key a quick-time prompt shows, prompt after prompt. Reads lone letters like "E" or "[Q]" that text recognition used to miss, as well as "Press E" style prompts, or matches pictures you capture
  - **Click Moving Target**: clicks where a moving picture is going to be
  - **Wait For Any Image**: waits for whichever of up to four pictures appears first
  - **Wait Until Still**: waits for an area to stop changing
  - **Find Color Blob**: finds the biggest patch of a color
  - **Click All**: clicks every copy of a picture
  - **On Stuck**: runs when the screen or a variable stops changing for a while
  - **Cooldown**: lets the flow through at most once every so many seconds
  - **Send Webhook**: sends a message and screenshot to Discord or to your own website
  - **Ask Me**: asks you a question while the macro runs and saves the answer
- Scrolling over a settings page no longer changes dropdowns and number boxes you scroll past. The page scrolls instead
- Webhook addresses are left out when you share a macro
- The mouse position in the bottom-right corner is now white and also shows where the mouse is inside the window you last used, ready to type into a node set to "Relative to: Window"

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

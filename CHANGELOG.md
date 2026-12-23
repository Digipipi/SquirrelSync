# Squirrel Sync changelog

[Download the latest release](https://squirrelsync.com/#download) | [Download older releases](https://github.com/Digipipi/SquirrelSync/releases)

## 0.1.180 (2026-12-23) Testing

- iPad Feature: Holding the puck no longer opens a menu; it changes what your other hand does: Apple Pencil erases, fingers move and zoom the view, and taps Right Click, Undo or Redo
- Remote Fix: The pen's eraser end erases in Krita on a Mac you're viewing, instead of drawing
- iPad Fix: Viewing a Windows computer over USB stays connected, instead of disconnecting every few minutes and then refusing to reconnect

## 0.1.179 (2026-12-22) Testing

- iPad Feature: Hold the puck to erase with Apple Pencil, move and zoom the view with two fingers, or slide to Undo, Redo, Fit to Screen or the Shortcut Wheel
- iPad Feature: New shortcut profiles for web browsers, PDF apps, PowerPoint, Keynote, Word, OneNote, Zoom, Microsoft Teams, Miro, Figma and pixel art apps
- iPad Feature: Google Slides, Miro, Figma and other websites get their own shortcut profile when open in the remote computer's browser
- Updates Fix: On Linux, a downloaded update installs at the next start after you log out or shut down
- Remote Fix: Clicking the Dock icon opens the main window or a stream window even when the File Tray is open

## 0.1.178 (2026-12-21) Testing

## 0.1.177 (2026-12-20) Testing

## 0.1.176 (2026-12-20) Testing

## 0.1.175 (2026-12-20) Testing

## 0.1.174 (2026-12-20) Testing

## 0.1.173 (2026-12-19) Testing

- Remote Fix: Dictated or just copied text no longer pastes the remote computer's old clipboard

## 0.1.172 (2026-12-18) Testing

- iPad Feature: Pin devices to the top of the device list and the share sheet by touching and holding a device
- iPad Feature: Pinch with three fingers to zoom the canvas or page in the app you're viewing, or set the gesture to something else for each app
- Remote Fix: A Mac that uses Accessibility Zoom no longer appears enlarged to viewers, or switching between enlarged and normal, unless "Show zoomed image while screen sharing" is on

## 0.1.171 (2026-12-18) Testing

- iPad Feature: Keyboard and Handwriting buttons at the bottom of the Shortcut Sidebar while a text field is focused, and always in apps that don't report their text fields
- iPad Feature: Squirrel Keyboard, an on-screen keyboard for the viewer that stays visible while you use Apple Pencil, with dictation and emoji, and the iPad keyboard as an option
- iPad Feature: A Handwriting Pad for writing text with Apple Pencil that opens by the text field or where the Pencil was, and an option to write directly in a focused text field
- iPad Feature: Zoom to Text While Typing: with an on-screen keyboard up, the picture zooms to one set level around the text cursor, keeps it in view as you type, and zooms back when the keyboard closes
- iPad Fix: The first pictures of a stroke after a pause are no longer dropped or late: the viewer keeps the display at its full rate while the Pencil hovers or draws
- Remote Fix: A large Mac pointer, such as Pixelmator Pro's color picker, keeps its shape in a viewer instead of being squeezed

## 0.1.170 (2026-12-18) Testing

- Devices Feature: Invite an iPad plugged into this computer over its cable, with no network needed
- Devices Feature: Add Device in the toolbar adds an iPad by QR code or over its USB cable, makes an invite code for any device, or connects to a computer by name or address

## 0.1.169 (2026-12-17) Testing

- Shares Feature: The iPad's Share sheet saves into a shared folder shown in Files, synced when a computer with it is available
- Stacks Fix: A picture shared to a stack from Procreate on the iPad shows as the picture, not a placeholder
- iPad Fix: The viewer no longer misses screen refreshes in runs while a picture streams, which showed as stutter and added a refresh of delay

## 0.1.168 (2026-12-17) Testing

- iPad Feature: The Shortcut Sidebar gains a lock that stops swipes and reordering (Hold rows then press at once), the Shortcut Wheel is arranged by dragging its slices on the wheel itself, opened from the wheel, the sidebar's gear and the acorn menu, and Next Curve, Switch Touch Mode and the eraser switch show their current state as their label
- iPad Feature: App presets for 18 more drawing apps (Illustrator, Fresco, Pixelmator Pro, Corel Painter, PaintTool SAI, MediBang Paint, FireAlpaca, GIMP, Inkscape, Aseprite, ZBrush, Substance 3D Painter, Toon Boom Harmony, TVPaint, OpenToonz, Moho, Sketchbook, ArtRage), the first seven checked against their documentation, and every drawing preset's sidebar starts with Position and Pressure Smoothing sliders
- iPad Feature: Sharp zoom: zoomed in, the host sends only that part of its screen at full sharpness
- iPad Feature: A Shortcut Sidebar of an app profile's shortcuts beside the picture, a Shortcut Wheel that opens with Apple Pencil Pro's squeeze, and double tap and squeeze set per app profile with more actions, held ones too
- iPad Feature: The Shortcut Sidebar's rows swipe to edit or delete and drag to reorder, with settings for its width, hints (hidden when they don't fit) and auto-hide, a floating puck to show it, slider rows for pen settings, saved pressure curves with Pressure Curve and Next Curve actions, a bigger icon picker and an Affinity Designer preset
- iPad Fix: The viewer puts each picture on the screen about 6 ms sooner, drawing it just before the display's deadline rather than a whole refresh early
- Remote Fix: An iPad on a fast USB cable to a Mac is no longer treated as on USB 2, so PyroWave there runs at 120 frames a second
- iPad Fix: View with Debugging is no longer in the viewer's acorn menu, only in the device list
- iPad Fix: The Shortcut Sidebar's Add menu works across its whole width, slider rows only swipe from their label, and Auto-Hide shows only where it works (over the picture)
- iPad Fix: Pen Settings' Position and Pressure smoothing now change a stroke as it is drawn across their whole range; before, the most smoothing felt about the same as a little
- iPad Fix: The Special Keys bar no longer hides with Auto-Hide while its keys are being slid sideways; Hide After counts from when they stop

## 0.1.167 (2026-12-17) Testing

- Devices Feature: An iPad on a USB cable reaches other people's computers on a network it shares with them through the computer it is plugged into, for voice chat and shares, not only your own computers
- Devices Feature: Speed Test works with an iPad reached through the computer it is plugged into, and with an iPad on the app's own ZeroTier
- Devices Feature: The iPad wakes a sleeping computer through another computer that is awake on its network, the one on its USB cable too
- Chat Feature: The iPad joins a network's voice chat, with Mute, Deafen, who is talking and each person's volume, also over its own ZeroTier and its USB cable
- Remote Feature: In the file tray on a Mac, Space shows the selected files in Quick Look and the arrow keys move between files, as in the Finder; Command-Delete moves the selected files to the Trash
- Remote Feature: An iPad on a USB cable without Wi-Fi can view a far Windows computer's sign-in screen and administrator prompts through the computer it is plugged into
- Files Fix: On the iPad, deleting a folder in the Files app deletes all of it even when the folder was never opened there, instead of leaving its files behind

## 0.1.166 (2026-12-16) Testing

- Shares Feature: Send to Device lists the devices in a table with their network and IP address
- Shares Fix: A share sent with Send to Device is still offered after the other device restarts
- Devices Feature: iPad on a USB cable reaches your other computers without Wi-Fi

## 0.1.165 (2026-12-16) Testing

## 0.1.164 (2026-12-16) Testing

- Remote Feature: Advanced settings for a Windows computer's graphics card while it is viewed: Graphics card priority (Normal, High, Highest) and Full speed for PyroWave (Automatic, Always, Never). Automatic now also keeps the card at full speed at 60 FPS when another program on the card slows the pictures down

## 0.1.164 (2026-12-16) Testing

- Remote Feature: Right-click a device in the Remote tab, including a device viewing this computer now such as an iPad, or in the Devices tab to change its permissions there: Always Allow Viewing, Always Allow Incoming Files, Administrator Access through the System Host, Keyboard and Mouse, Gamepad, Share Clipboard and Block Device

## 0.1.163 (2026-12-16) Testing

## 0.1.162 (2026-12-15) Testing

- Remote Fix: An iPad on a USB cable whose speed Windows does not say gets PyroWave at 60 frames a second, as on a USB 2 cable, and a cable connection that drops comes back at full speed at once instead of falling back from PyroWave
- Remote Fix: A pen left touching the computer you view is lifted after a second when your device stops sending, so that computer's mouse and keyboard keep working

## 0.1.161 (2026-12-15) Testing

- Remote Feature: Each file in the File Tray has a trash button at its right end that moves it to the Trash (the Recycle Bin on Windows)

## 0.1.160 (2026-12-15) Testing

- Remote Feature: Click This Stream in the Acorn menu to pin the stream's statistics over the picture and drag them anywhere; turn on a graph of the last minute's FPS, Latency with Ping, and Frame Gap, with hitches while you work marked and counted
- Remote Fix: The File Tray lists the newest file first
- Shares Fix: A full disk while fetching files now says there is not enough space instead of saying the other computer would not send them, and fetching waits for room

## 0.1.159 (2026-12-15) Testing

## 0.1.158 (2026-12-15) Testing

- Remote Feature: A File Tray button left of the Settings gear shows the files sent to this computer

## 0.1.157 (2026-12-15) Testing

- Remote Feature: Files and text shared from an iPad with Share -> Squirrel Sync arrive while the share sheet is open, without opening the Squirrel Sync app on the iPad
- Notes Fix: The caret stays with your text when an edit from another computer is merged into a card you are typing in
- Notes Fix: Words merged from another computer while you compose text with an input method are no longer lost
- Notes Fix: When two copies of a card's file were both changed, for example after restoring a computer from a backup, both sets of changes are now kept in the card
- Notes Fix: A new card that is posted again after a crash or a restore from a backup is posted once, with the same contents

## 0.1.156 (2026-12-15) Testing

- Remote Feature: Show Incoming Files setting: files another device sends outside a remote session open the file tray with a notification, or show a notification only
- Remote Feature: Text sent from someone else's device follows the Incoming Files setting (Ask, Always allow, Off) instead of being refused

## 0.1.155 (2026-12-14) Testing

## 0.1.154 (2026-12-14) Testing

- Remote Feature: Virtual displays on Linux hosts (GNOME 46 and later, KDE Plasma 6.8 and later)
- Remote Feature: Pen pressure on Linux virtual displays
- Remote Feature: A virtual display made for a viewer turns with it (portrait and landscape) on Mac and Windows hosts, keeping its windows
- Remote Fix: On a Mac host, windows on a virtual display that turns are placed to fit it, and go back where they were when it turns back
- Remote Fix: PyroWave picked on a connection that can't carry it (such as Wi-Fi) steps down to 60 fps, then to HEVC, instead of breaking into blocks

## 0.1.153 (2026-12-13)

- Remote Feature: Permissions column

## 0.1.152 (2026-12-12)

- Remote Fix: Fewer short freezes on slow internet connections such as ZeroTier, where the host used to overfill the connection

## 0.1.151 (2026-12-12)

## 0.1.150 (2026-12-12)

- Updates Feature: What's New in the update banner
- Updates Feature: Testing update channel
- Remote Feature: Connection Profiles for each computer
- Remote Feature: Privacy Mode
- Remote Feature: Hosting and viewing on computers without hardware video support
- Remote Feature: Virtual displays can be the host's main display or its only one
- Remote Fix: An image file copied in Finder, Explorer or a file manager pastes as the image

## 0.1.145 (2026-12-07)

- Remote Feature: Rich clipboard sharing
- Remote Fix: Improved packet loss handling on NVIDIA cards older than Pascal

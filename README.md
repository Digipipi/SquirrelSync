<p align="center">
  <img src="assets/icon-256.png" width="128" height="128" alt="Squirrel Sync icon">
</p>

<h1 align="center">Squirrel Sync</h1>

<p align="center">
  <strong>Built for productivity within your own network.</strong><br>
  Remote desktop, voice chat, file syncing and shared notes for macOS, Windows and Linux.<br>
  No accounts or servers required.
</p>

<p align="center">
  <a href="https://github.com/Digipipi/SquirrelSync/releases/latest"><strong>Download the latest release</strong></a>
</p>

<p align="center">
  <img src="assets/hero.png" alt="Squirrel Sync: the Shares tab, a stack in Notes with image and spreadsheet attachments, the Remote tab, and a remote viewer showing another Mac's desktop">
</p>

---

Squirrel Sync isn't trying to replace Parsec or Steam for easy remote gaming with loose-knit friends. Its goal is a highly productive, unified experience for family, close friends, small teams, and solo users who simply have a lot of computers they jump between.

Everything can run directly between your own computers over your local network, but if you need to use it over the internet, [ZeroTier](https://www.zerotier.com) or [Tailscale](https://tailscale.com) makes it easy to bridge your local networks across the internet.


## Contents

- [Stand-out features, and why we built them](#stand-out-features-and-why-we-built-them)
- [Key Feature List](#key-feature-list)
- [Tablet support](#tablet-support)
- [Quick Start](#quick-start)
- [FAQ](#faq)
- [Bugs and feedback](#bugs-and-feedback)

## Stand-out features, and why we built them

### Tabbed remote viewer

Anybody who's used a modern web browser knows how productive tabs can be, so why are we still Alt-Tabbing through our Remote Desktop windows?

What about full screen? Our quick access menu allows easy switching between established connections at the top, and with a bit more scrolling down to the bottom you can even connect to other computers on the network without ever leaving immersive full screen.

Don't like tabs, or want to see more than one remote view at the same time? No worries. Every connection can still open as its own window, and you can drag a tab out or merge windows back together whenever you need to.

### Built-in voice chat

Private, easy to use, and most important of all: easy echo cancellation that includes remote audio.

We love desktop speakers and hearing game music. Having voice chat and remote desktop in the same place gave us the tools we needed to get the audio quality we wanted, without needing extra accounts and setup.

### File syncing and drag & drop transfer

Resilio, Syncthing, Seafile… we've gone through them all, and none of them worked for us. So we built a system that did.

- **Public shares.** Optionally list a share for the whole network, so any computer on the same Squirrel Sync network can self-serve.
- **Drag & drop in the remote viewer.** Drop files straight onto a remote view to send them. They land in either a temporary file tray on the other computer, or a selected folder. It works in reverse too, just drag files onto the file tray on the host to send them to the client.
- **ZPAQ backups.** Extreme incremental backups that don't take up mass quantities of space.

We especially love ZPAQ for art and writing backups. Thousands of incremental `.clip`, `.psd`, `.scriv` and other common creative files are massive in most backup systems and compression formats. 

### More than files

Files aren't the only thing you can sync.

- **Plain-text notebooks.** Quick, easy, and optionally password-protected, encrypted notes that can be kept private for your own devices or listed as a public share.
- **Stacks.** Live workspaces where you work on plain text and shared attachments at the same time. Think of it as Google Docs live editing in a chat-style stream. We find it a highly addictive way to organize ideas and to keep track of projects together.

### Tablet support

Universal tablet support is not guaranteed. But we use drawing tablets a lot, and several varieties of them, which is why on Windows we opted for Windows Ink support instead of a virtual Wacom tablet like most other projects.

Pen pressure, tilt, rotation and the eraser are supported.

| Drawing on → to | Pen support | How |
|---|:---:|---|
| macOS → Windows | ✅ | Windows Ink |
| macOS → macOS | ✅ | Native tablet |
| Windows → Windows | ✅ | Windows Ink |
| Windows → macOS | ✅ | Native tablet |
| macOS or Windows → Linux | ✅ | Virtual drawing tablet |
| Linux → Windows | ✅ | Windows Ink |
| Linux → macOS or Linux | ❔ | Built, not tested yet |

Windows limits:
* Windows Ink must be turned on and supported by your software and your drawing tablet. (Some programs like Krita refer to this as "pointer input".)
* Windows computers running below Windows 10 version 1809 are not supported. Pen input will act just like a mouse.

Linux limits:
* Turn on Allow Controllers & Tablets in Remote Settings once (it asks for your password). Until then, pen input acts just like a mouse.
* Tested with pressure on KDE Plasma (Wayland), Cinnamon (X11) and GNOME (Wayland).
* Xwayland 24.1.10, which Ubuntu 26.04 and its flavors ship, gives no pen input from any tablet (not even one plugged in) to programs that run through XWayland, such as Krita by default. Xwayland 24.1.11 and later fix this; until your system updates, start Krita with `QT_QPA_PLATFORM=wayland krita`.

### Multi-network support

Work and play shouldn't require two separate systems.

One computer can belong to several networks at once, and each keeps its own public share list and unique voice chat room.

## Key Feature List

|  | Feature | Notes |
|---|---|---|
| **Remote** | Tabbed viewer | Tabs or separate windows possible |
| | Acorn quick access menu | |
| | Immersive full screen | |
| | Hardware video encoding | HEVC, H.264 or PyroWave, up to 120 FPS |
| | Control Host Display Resolution | |
| | LAN Stream Relay | Allows systems to dynamically relay streams to other viewing devices on the same local network to improve performance in multiple viewer situations. |
| | Upscaling | Includes AMD FSR |
| | Shared Clipboard | Text only |
| | Remote audio | |
| | File drop quick transfer | |
| | Drawing tablets | See [Tablet support](#tablet-support) |
| | Game controllers | Windows hosts need ViGEmBus. Linux hosts need Allow Controllers turned on once (asks for your password). |
| | Live annotation drawing | |
| | Multiple monitor hosts | Easily switch between host monitors or connect to each one separately. |
| | Virtual displays | Dynamically creates virtual displays as needed (Manually created virtual displays can be made permanent.) |
| | Access control | Ask to view, always-allow list, optional password |
| | System Host | Windows only. When installed and configured, allows access to admin prompts and sign-in screens. |
| **Voice chat** | Voice chat room | One per network |
| | Echo cancellation | Includes remote audio |
| | Noise suppression | Includes neural voice isolation |
| **Files** | Folder sync | |
| | Public shares | Not public as in public open internet, but self-serve to anyone on the same Squirrel Sync network. |
| | Version history | Plain copies or ZPAQ |
| | Sync filter rules | |
| | Local folder pairs | Keep two folders synced on the same computer.  |
| | Mac, Windows and Linux file name support | |
| | Damage checks | Optional |
| **Notes** | Notebooks | Optional encryption |
| | Stacks | See other users' changes in near real time |
| **Network** | Local network, ZeroTier, Tailscale | Encrypted, direct between your computers |
| | Multiple networks | |
| | Invite codes | |
| | Device history and speed test | Stored only on your computers |
| **Experimental** | Git repo sync | No Git server needed |

## Quick Start

**Requirements**

- macOS 14.2 or later, Apple silicon or Intel
- Windows 10 or 11
- Linux, 64-bit Intel/AMD or Arm, from about 2022 on: glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora 36, Linux Mint 21 or later, or a current Arch), with an X11 or Wayland desktop. Sharing a Wayland desktop's screen needs PipeWire and the desktop's portal, which KDE Plasma and GNOME have.

Note:
These requirements are theoretical. We only test Squirrel Sync on:

- macOS 15, Apple silicon and Intel
- macOS 26 and 27, Apple silicon
- Windows 11 25H2+
- Kubuntu 26.04 (KDE Plasma, Wayland), Linux Mint 22.3 (Cinnamon, X11) and Fedora 45 (GNOME, Wayland), on Intel/AMD
- Ubuntu 24.04 on Arm, in a virtual machine only

Squirrel Sync is currently optimized for Nvidia video cards and AMD iGPUs on Windows and Linux. We don't have any Intel GPUs or AMD discrete graphics cards to test or develop on.

For computers that aren't on the same local network you'll need to set up ZeroTier or Tailscale on each computer.

**Install**

1. Download the newest `.dmg` (macOS), `Setup.exe` (Windows), or Linux file (see below) from [Releases](https://github.com/Digipipi/SquirrelSync/releases/latest).
2. Open Squirrel Sync on your first computer. The setup walks you through creating your first network.
3. On all other computers: request to join the network from the first computer, or any other computer that's part of the same network, or enter an invite code generated from one.

Windows setup offers to optionally install [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases), which is required for controllers, and [Parsec Virtual Display Drivers](https://builds.parsec.app/vdd/parsec-vdd-0.45.0.0.exe), which are needed for virtual displays on Windows.

**Install on Linux**

Squirrel Sync for Linux is a single file that runs on most distributions. There's nothing to install from a package manager, Flatpak or Snap.

1. Download `Squirrel-Sync-<version>-linux-x86_64` for Intel and AMD computers, or `Squirrel-Sync-<version>-linux-arm64` for 64-bit Arm.
2. Move it to where you want to keep it, such as a folder in your home folder. Squirrel Sync updates itself by replacing this file, so keep it there.
3. Allow it to run: right-click it, open Properties, and turn on "Allow executing file as program" (or "Executable as Program"). In a terminal: `chmod +x Squirrel-Sync-*-linux-*`
4. Double-click it. Squirrel Sync adds itself to your app menu, so you can start it from there next time.

On a Wayland desktop (the default on Ubuntu, Kubuntu and Fedora), your desktop asks once before your screen can be shared or controlled. The setup offers to ask right away, so the first person to view your computer doesn't have to wait for you to answer.

To use game controllers from other computers on a Linux host, turn on Allow Controllers & Tablets in Remote Settings. It asks for your password once to allow virtual controllers.

On Fedora, wired Xbox-style controllers (Xbox, GameSir, 8BitDo, PowerA) need the `kernel-modules-extra` package before any program can see them: `sudo dnf install kernel-modules-extra`, then reconnect the controller.

On GNOME, the tray icon needs the AppIndicator extension. Ubuntu includes it, but Fedora doesn't.

## FAQ

### Does Squirrel Sync have tracking?

No. Squirrel Sync keeps records such as IP addresses, the times your computers are online, and network speed, so it can show them to you. They stay on your computers and are never sent to us.

### Does Squirrel Sync need internet access?

No. It's only used to check for updates and, on Windows, to download the optional ViGEmBus and Parsec Virtual Display Drivers.

### Does Squirrel Sync have ads? Will it have ads?

Not at this time, though at some point a small donation button might appear in the status bar.

That said, if ads ever do come to Squirrel Sync, the only ads we'd want in our apps are minimally annoying, privacy-respecting ads exclusively for indie games, artists, and authors.

### Which Linux distributions are supported?

Any 64-bit distribution from about 2022 on (glibc 2.35 or later) should work, on Intel/AMD or Arm. We test on Kubuntu, Linux Mint and Fedora. Squirrel Sync is downloaded from our Releases page and updates itself. It isn't in distribution repositories, Flatpak or Snap, because their sandboxes block screen sharing, remote control and syncing outside your home folder.

### Do I need an account or a server?

No. Your computers talk directly to each other. Though you will need an account for ZeroTier or Tailscale if you choose to use them.

### Does it work over the internet?

Yes, through ZeroTier or Tailscale and other compatible VPNs.

### What does it cost?

Nothing. Squirrel Sync is free.

### Is there a warranty or guaranteed support?

No. Squirrel Sync is provided as is, without warranty. It's a tool we build for ourselves and to share, so we fix what we can, when we can. The full terms are in the [license agreement](EULA.md).

## Bugs and feedback

Found a bug or have a request? [Open an issue](https://github.com/Digipipi/SquirrelSync/issues).

Please include the steps to reproduce the problem, and, if it might matter, your operating system, CPU and graphics card. Please don't attach logs or other files. If we need anything else, we'll ask.

---

<p align="center">
  Squirrel Sync is free, made by a small team, and provided without warranty.<br>
  <a href="EULA.md">License agreement and terms</a> · © Things Worth Growing LLC
</p>

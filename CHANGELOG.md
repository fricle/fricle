# Changelog

[Fricle release notes](https://fricle.com/en/release-notes/)

## 0.1.4 — December 11, 2026

### Improvements

#### Terminal

- You can set defaults for new sessions in Terminal settings.

#### Apps

- You can open SVG files in the Image editor app and convert them to image files such as PNG in the File Converter app.

#### Remote access

- Remote desktop sessions stay connected more reliably.

#### Desktop and Fricle Host

- On macOS, permission prompts now explain why Fricle Host needs access to a folder.

### Fixes

#### Browser

- Fixed an issue where the Google sign-in window didn't open on some websites.

#### Workspace and settings

- Fixed an issue where a focus outline appeared around the app area when you opened an app.

#### Desktop and Fricle Host

- Fixed an issue on macOS where files stored only in iCloud couldn't be opened or sent to another device.

## 0.1.3 — December 8, 2026

### New

#### Agents and automation

- Fricle AI can create folders and text files on connected devices and move or copy files between devices.
- Claude Code and Codex can see images you attach in Fricle AI.
- Fricle AI can measure volume over time and find silent sections and sudden spikes in audio or video.
- Turn on “Captions” for an audio attachment to ask Fricle AI to transcribe speech.

#### Workspace and settings

- In “Recording sound”, you can choose “Automatic”, “Stereo”, or “Mono”.

### Improvements

#### Setup and administration

- On Windows, Fricle reserves its update controls and remote control of protected screens for authorized Fricle apps.

#### Remote access

- After 10 failed attempts to sign in to a remote device, Fricle shows the remaining wait, and an administrator can unlock the account from another device.
- If a direct device connection drops, Fricle switches to a relay to keep the session going.
- You can switch a remote desktop session on Linux to a single window.

#### Agents and automation

- Fricle AI can use attachment details such as file format, duration, dimensions, and whether a video has audio.
- Fricle AI fits large images into a grid and splits large batches across multiple sheets.
- You can attach HEIC photos in Fricle AI, where rotated photos are shown upright to the model.
- Fricle AI can transcribe speech from the audio track of a video attachment.

#### Workspace and settings

- On Linux, you can capture or record a single window.
- On macOS, capturing or recording the screen and sharing a screen in the browser use the same Fricle Host permission.
- You can save an open SQLite file as a connection with “Add to Connections”.
- You can create sprite sheets in a folder on another device.
- Video playback speed ranges from 0.25× to 8×.

### Fixes

#### Remote access

- Fixed an issue where restrictions on an account’s AI tools were ignored when connecting through a relay.

#### Workspace and settings

- Fixed an issue where the Fricle AI and Explorer panes could be empty after restarting with the right sidebar closed.
- Fixed an issue where Explorer could follow a file away from the folder you had opened or outside a locked Quick access folder.
- Fixed issues where text fields could show an outdated value and custom colors would not apply.

#### Browser

- Fixed an issue where opening a local HTML file in a new tab could leave the tab blank.

#### Desktop and Fricle Host

- Fixed a delay when quitting Fricle on macOS.

## 0.1.2 — December 6, 2026

### New

- You can dismiss all notifications in an expanded group at once with “Clear all”.

### Improvements

#### Setup and administration

- If an update can’t be completed, you can keep using the previous version, and Fricle tells you what blocked the update.

#### Remote access

- With “Stay signed in” on, Fricle reconnects automatically after Fricle Host restarts and remembers your last choice for each device.
- If sign-in fails, Fricle shows the reason and offers help, and you can sign in again right away with the new password.
- In Manage connections, you can disconnect a connected device directly.

#### Agents and automation

- When you resume an AI conversation, you can read earlier messages right away.

#### Workspace and settings

- Basic is now the default theme.

### Fixes

#### Setup and administration

- Fixed an issue where the first Fricle window opened behind other windows after an update on Windows.
- Fixed an issue where Fricle wouldn’t update when run from outside the Applications folder on macOS.

#### Remote access

- Fixed an issue where a brief Wi-Fi interruption on the same network disconnected the remote desktop session.
- Fixed an issue where double-clicking didn’t work when controlling a Mac remotely.

#### Agents and automation

- Fixed issues where AI conversation messages appeared out of order and Codex or Claude Code conversations couldn’t be resumed on Windows.

#### Workspace and settings

- Fixed an issue where tab search didn’t work correctly.

#### Desktop and Fricle Host

- Fixed an issue where Fricle Host stopped running when an error occurred during an operation.

## 0.1.1 — December 2, 2026

### New

- You can now [add a device or turn off remote access](https://fricle.com/docs/remote-access-overview/) from the command line.

### Fixes

#### Setup and administration

- Permission prompts that appeared together the first time you opened Fricle on macOS now appear when you first use a feature that needs them.
- The Windows installer opens in front of other windows.

#### Remote access

- Other devices can connect after you quit Fricle if Fricle Host is set to start at login.
- Connect in Remote desktop works again after Fricle Host restarts on the other device.

#### Relay server

- Resolved a conflict that could occur when running multiple relay nodes together.
- Valid relay policy values that were previously rejected are now accepted.

#### Apps

- Capture previews appear together across all monitors when you press Control+1 on macOS or Alt+1 on Windows.
- Alt+1 works again for screen capture on Linux.
- Text and images copied from Clipboard history paste directly as text and images.
- Fixed a problem that made Task Manager use more and more memory the longer it stayed open.

#### Workspace and settings

- The + button next to the clock opens the widget gallery again when the right sidebar is collapsed.

## 0.1.0 — December 1, 2026

Fricle is a browser that opens your web pages, files, and other computers in one window. Here is what you can do with it.

### Browser

Browse the web the way you already do.

- Use tabs and tab groups, split view, bookmarks, browsing history, saved passwords, and profiles.
- Block ads, and add browser extensions you load from a folder.
- Import your bookmarks and browsing history from Chrome.

### Remote desktop

See and use another computer’s desktop in a tab.

- View a connected device’s desktop, or control it with permission.
- Watch in view-only mode, and switch to interactive mode when you need to use the device yourself.
- Choose which display to show.

### Files & transfer

Work with files on any connected device.

- Browse local and remote folders in Explorer, and open files in their own tabs without copying them.
- Copy files and folders between devices, and follow each copy in **Downloads** → **File transfers**.
- Search for files, pin folders to Quick access, and paste files copied on another computer.

### Terminal & SSH

Run commands on any of your devices from one window.

- Open terminal sessions on this computer or a connected one, and split them side by side.
- Save SSH connections and reopen a server’s shell from Fricle.
- Choose your shell with terminal profiles, and manage devices, terminals, and transfers with the `frc` command line.

### AI

Bring the AI you already use.

- **Fricle AI:** ask about the page you are reading, or let it open tabs, read pages, and fill in forms. Use a CLI provider, an API key, or a local model.
- **Coding agents:** run Claude Code, Codex, Antigravity CLI, Cursor CLI, GitHub Copilot CLI, or OpenCode in a project folder on the device you choose.
- **MCP:** connect Claude Code, Codex, or another MCP client to the Fricle browser to list tabs, read pages, and run app commands. The Fricle skill shows your agent how to use Fricle.

### Built-in apps

Open and edit everyday files without leaving Fricle.

- **Documents:** open Word, Hangul (HWP, HWPX), Excel, PowerPoint, PDF, Markdown, and text files in their own tabs. Edit documents, spreadsheets, and PDFs and save them in place.
- **Images & video:** zoom, rotate, and adjust photos, and edit images in layers. Play videos, save a still frame, and convert images, audio, video, and documents to other formats.
- **Notes:** keep notes and checklists, leave sticky notes on the new tab page, and count days with the calculator’s date calculation.

### Capture

Keep what is on your screen.

- Capture the whole screen, a window, a tab, or an area, and record the screen or an area as a video.
- Mark up a capture and save it, or copy it to the clipboard.
- Recognize the text in an image.

### Devices & relay server

Connect your devices directly or through a relay server.

- Add a device by its address and port, or by the device ID a relay server assigned to it.
- Your files, screens, and terminal text stay on your devices or travel encrypted end to end between them.
- Run your own relay server from Fricle, or with `frc` on a server.

### Supported platforms

- macOS on Apple silicon and Intel
- Windows on x64 and Arm64
- Linux on x64 and Arm64

### Get started

- [Download Fricle](https://fricle.com/en/download/)
- [Quick start](https://fricle.com/docs/quick-start/)
- [Documentation](https://fricle.com/docs/)

# Elevate

DWG to render. Elevate is a desktop app for Mac and Windows that turns AutoCAD and Civil 3D drawings into 3D sites and renders, with elevation checks along the way.

- **It reads your drawings.** LandXML and DXF files are read directly. DWG files are converted first, with the free ODA File Converter when it's installed and otherwise with LibreDWG, which comes with Elevate.
- **Your drawings stay with you.** Elevate comes with no projects or samples. What you import stays on your own computer unless you share a project with your organization.
- **It works offline.** A site's surroundings are downloaded only when you ask, and only the corners of a box round the site are sent for them. Nothing else is fetched from the internet.

## Download

Version 0.3.0

| Your computer | Download |
|---|---|
| Mac with Apple Silicon (M1 or newer) | [Elevate-0.3.0-mac-arm64.dmg](https://github.com/nobluezz/Elevate/releases/download/v0.3.0/Elevate-0.3.0-mac-arm64.dmg) |
| Mac with an Intel processor | [Elevate-0.3.0-mac-x64.dmg](https://github.com/nobluezz/Elevate/releases/download/v0.3.0/Elevate-0.3.0-mac-x64.dmg) |
| Windows 10 or 11 | [Elevate-0.3.0-Windows-Setup.exe](https://github.com/nobluezz/Elevate/releases/download/v0.3.0/Elevate-0.3.0-Windows-Setup.exe) |

Not sure which Mac you have? Choose Apple menu → About This Mac. *Chip* means Apple Silicon, *Processor* means Intel. Elevate needs macOS 14 Sonoma or newer.

## Opening it the first time

The installers are not signed with a paid Apple or Microsoft developer certificate, so each system asks you to confirm once.

**Mac**

1. Open the `.dmg` and drag Elevate into Applications.
2. Open Elevate from Applications. macOS says it can't check the app for malicious software. Choose **Done**.
3. Open **System Settings → Privacy & Security**, scroll down to *Security*, choose **Open Anyway** beside the message about Elevate, and confirm with your password.

Each new version asks once more.

**Windows**

1. Run the Setup file. It installs for your account only and needs no administrator.
2. If SmartScreen says "Windows protected your PC", choose **More info → Run anyway**.

To remove it: **Settings → Apps → Installed apps → Elevate → Uninstall**.

## Two free extras

Both are optional and installed separately. Elevate finds them where their installers put them.

- [ODA File Converter](https://www.opendesign.com/guestfiles/oda_file_converter) reads DWG files most faithfully. Without it, Elevate reads them with LibreDWG.
- [Blender](https://www.blender.org/download/) makes the photoreal renders. The real-time renders work without it, and Elevate can download Blender for you (**Settings → Rendering → Download Blender**).

## Where your work is kept

Projects, converted drawings and renders stay on your computer, and are kept when Elevate is updated or removed.

- Mac: `~/Library/Application Support/Elevate`
- Windows: `%APPDATA%\Elevate` and `%LOCALAPPDATA%\Elevate`

**Help → Open Data Folder** opens it.

## Working with a team

An organization lets a team share chosen projects, each person running Elevate on their own computer. There is no Elevate server: the organization lives in a folder the team already syncs (Dropbox, OneDrive, Google Drive, iCloud Drive or a network drive), and everything Elevate writes there is encrypted. Set one up in **Settings → Organization**.

## Help

- **Help → Elevate Guide** (or **?** in the top bar) explains how drawings are read and what to do when a check warns.
- **Help → Show Log** shows what Elevate and its converter did, if a drawing won't read.
- For anything else, open an [issue](https://github.com/nobluezz/Elevate/issues) on this page. Please don't attach client drawings or anything private.

## Updating

Elevate doesn't update itself. Newer versions appear on the [releases page](https://github.com/nobluezz/Elevate/releases): download the newer one and install it over the old one. Your work stays.

---

This page holds the downloads only. Elevate's source code is not published here. The open-source software inside Elevate is listed in the app under **Help → Open-Source Licences**.

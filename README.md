# LIPI (ලිපි) — Sinhala Typing App

Public release downloads for **LIPI**, a Sinhala typing desktop app.

**Website:** https://lipilk.vercel.app

![LIPI Banner](images/banner.png)

## Features
- **Singlish typing** — type phonetic English and get Sinhala in real time
- **Wijesekara keyboard** — standard Sinhala keyboard layout support
- **Unicode output** — works in modern apps and websites
- **FM Abhaya output** — legacy font output for older documents/design tools
- **ISI output** — legacy ISI font support
- **Voice typing (Sinhala/English)** — Chrome extension bridge for speech-to-text
- **Live voice overlay** — shows live transcript while voice typing
- **On-screen keyboard** — quick reference while typing
- **Shortcut keys** — toggle typing/input/output/voice quickly
- **Status notifications** — optional top notifications for mode changes
- **Menu bar / tray app** — lightweight desktop experience
- **macOS supported now** — Windows and Linux releases coming soon

## Download

### macOS (Apple Silicon)
- **DMG (latest):** [LIPI-macOS-arm64.dmg](https://github.com/dulkith/LIPI-releases/releases/latest/download/LIPI-macOS-arm64.dmg)
- **TAR.GZ:** [LIPI-macOS-arm64.tar.gz](https://github.com/dulkith/LIPI-releases/releases/latest/download/LIPI-macOS-arm64.tar.gz)

### Chrome Extension (Voice Bridge)
- **ZIP (latest):** [lipi-chrome-voice-bridge.zip](https://github.com/dulkith/LIPI-releases/releases/latest/download/lipi-chrome-voice-bridge.zip)

All releases: https://github.com/dulkith/LIPI-releases/releases

## Install Guides

- macOS: [docs/INSTALL-macOS.md](docs/INSTALL-macOS.md)
- Windows: [docs/INSTALL-Windows.md](docs/INSTALL-Windows.md)
- Linux: [docs/INSTALL-Linux.md](docs/INSTALL-Linux.md)
- Web guide (auto-detect OS): https://lipilk.vercel.app/install

## Install (macOS)

1. Download the `.dmg`
2. Open it and drag **LIPI** to Applications
3. Open LIPI
4. If macOS blocks the app, allow it from **Privacy & Security** (click **Open Anyway**) and open again
5. Grant **Accessibility** / **Input Monitoring** permissions when prompted

### macOS install / permission steps

**1. Accessibility permission prompt**

![Accessibility access prompt](images/install/macos-accessibility-prompt.png)

**2. Enable LIPI in Accessibility settings** (and Input Monitoring if requested)

![Accessibility settings](images/install/macos-accessibility-settings.png)

**3. Confirm Open Anyway** (if macOS asks for confirmation)

![Open LIPI confirmation](images/install/macos-open-anyway.png)

**4. Accessibility Access (Events)**  
If you see “LIPI would like to control this computer using accessibility features”, click **Open System Settings** and grant access.

![Accessibility Access Events](images/install/macos-verify.png)

**5. Enable Accessibility Access**  
Enable **LIPI** in Privacy & Security settings. If macOS blocked the app before, click **Done** / **Open Anyway** in Privacy & Security, then open LIPI again.

![Enable Accessibility Access](images/install/macos-blocked.png)

### If you see “LIPI is damaged and can’t be opened”

This can happen for unsigned apps downloaded from the internet (Gatekeeper quarantine). Run:

```bash
xattr -dr com.apple.quarantine /Applications/LIPI.app
```

Then open LIPI again.

## Chrome Extension Setup (Voice Typing)

1. Download and unzip `lipi-chrome-voice-bridge.zip`
2. Open `chrome://extensions/`
3. Enable **Developer mode**
4. Click **Load unpacked** and select the `chrome-voice-bridge` folder

![Chrome extensions page](images/install/chrome-extensions.png)

After loading, open the extension and keep the LIPI bridge window open while using voice typing:

![LIPI Chrome extension](images/install/extension-ui.png)

## App

![LIPI App UI](images/app-ui.png)


## Developer
Dulkith Bataduwa

## License
GPL-3.0-or-later

# LIPI (ලිපි) — Sinhala Typing App

Public release downloads for **LIPI**, a Sinhala typing desktop app.

**Website:** https://lipilk.vercel.app

![LIPI Banner](images/banner.png)

## Download

### macOS (Apple Silicon)
- **DMG (latest):** [LIPI-macOS-arm64.dmg](https://github.com/dulkith/LIPI-releases/releases/latest/download/LIPI-macOS-arm64.dmg)
- **TAR.GZ:** [LIPI-macOS-arm64.tar.gz](https://github.com/dulkith/LIPI-releases/releases/latest/download/LIPI-macOS-arm64.tar.gz)

### Chrome Extension (Voice Bridge)
- **ZIP (latest):** [lipi-chrome-voice-bridge.zip](https://github.com/dulkith/LIPI-releases/releases/latest/download/lipi-chrome-voice-bridge.zip)

All releases: https://github.com/dulkith/LIPI-releases/releases

## Install (macOS)

1. Download the `.dmg`
2. Open it and drag **LIPI** to Applications
3. Open LIPI
4. If macOS blocks the app, allow it from **Privacy & Security** (click **Open Anyway**) and open again
5. Grant **Accessibility** / **Input Monitoring** permissions when prompted

### macOS security prompts (unsigned app)

**1. If macOS blocks LIPI**  
If you see “LIPI Not Opened”, click **Done**, then go to **System Settings → Privacy & Security** and click **Open Anyway**.

![LIPI blocked by macOS](images/install/macos-blocked.png)

**2. Privacy & Security message**

![Apple could not verify LIPI](images/install/macos-verify.png)

**3. Confirm Open Anyway**

![Open LIPI confirmation](images/install/macos-open-anyway.png)

### Accessibility permission (required for typing)

LIPI needs Accessibility permission to detect keyboard input and type Sinhala in other apps.

**4. Permission prompt**

![Accessibility access prompt](images/install/macos-accessibility-prompt.png)

**5. Enable LIPI in Accessibility settings** (and Input Monitoring if requested). If typing still doesn’t work, remove old LIPI entries and add the one from `/Applications`.

![Accessibility settings](images/install/macos-accessibility-settings.png)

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

## Features
- Singlish & Wijesekara typing
- Unicode / FM Abhaya / ISI output
- Voice typing (Sinhala/English) via Chrome extension bridge
- On-screen keyboard button
- Menu bar app

## Developer
Dulkith Bataduwa

## License
GPL-3.0-or-later

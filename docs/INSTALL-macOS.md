# Install LIPI on macOS

## Download
- DMG (Apple Silicon): https://github.com/dulkith/LIPI-releases/releases/latest/download/LIPI-macOS-arm64.dmg
- All releases: https://github.com/dulkith/LIPI-releases/releases

## Steps
1. Download the DMG and drag **LIPI** to **Applications**.
2. Open LIPI.
3. If macOS blocks the app, go to **System Settings → Privacy & Security** and click **Open Anyway**.
4. Grant **Accessibility** and **Input Monitoring** permissions for `/Applications/LIPI.app`.
5. If typing doesn’t work after granting permission, remove old LIPI entries and re-add the app, then reopen LIPI.

## If macOS says “LIPI is damaged and can’t be opened”
Run:

```bash
xattr -dr com.apple.quarantine /Applications/LIPI.app
```

Then open LIPI again.

## Screenshots

### 1. Accessibility permission prompt
![Accessibility permission prompt](../images/install/macos-accessibility-prompt.png)

### 2. Enable LIPI in Accessibility
![Accessibility settings](../images/install/macos-accessibility-settings.png)

### 3. Confirm Open Anyway
![Open Anyway confirmation](../images/install/macos-open-anyway.png)

### 4. Accessibility Access (Events)
![Accessibility Access Events](../images/install/macos-verify.png)

### 5. Enable Accessibility Access
![Enable Accessibility Access](../images/install/macos-blocked.png)

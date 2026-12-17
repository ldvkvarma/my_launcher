# VARMA Launcher

**Beyond Android. A New Experience.**  
Built by **Varma** with Kotlin, Jetpack Compose, Material 3, and Android Telecom APIs.

---

## Download

- **[Download VARMA-Launcher.apk (v1.1.0, 1.76 MB)](https://github.com/ldvkvarma/my_launcher/raw/main/VARMA-Launcher.apk)** *(direct download)*
- [Browse APK file](./VARMA-Launcher.apk)

---

## Key Features

- **VARMA Home & App Library**
  - Clean bento clock and battery/RAM summary cards, pinned Home grid, and dock (`Phone`, `Library`, `Settings`).
  - Swipe up for searchable, categorized App Library with long-press app shortcuts, pinning, app info, and uninstall.
  - Double-tap empty Home space to turn off and lock the screen while preserving fingerprint unlock (`AccessibilityService`).
  - Light Mode, Dark Mode, custom wallpapers, and accent themes.
- **VARMA Phone & Floating Call Pill (`InCallService`)**
  - Compact floating call pill over other apps showing caller name, SIM slot, live call duration, mute, speaker toggle, expand tray, and end/reject controls.
  - Recent call log (`All` / `Missed`), long-press call menu (`Delete`, `Copy number`, `Share`, `Send message`, `Add to Blocklist`, `Edit before calling`), cursor-editable & pasteable T9 dialpad, Dual-SIM selection, `Contacts`, and `Favorites`.
- **VARMA Control Center & Notifications**
  - Swipe down on the right side of Home for Control Center (Wi-Fi/Cellular/Bluetooth shortcuts, Light/Dark toggle, Torch, Camera, Brightness, and Media Volume).
  - Swipe down on the left side of Home for grouped Notifications (tap to open target app, swipe left/right to dismiss both in VARMA and the system bar, swipe up to close).
- **Lightweight & Optimized**
  - Bounded LRU app icon caching, background diagnostics/indexing, and R8-optimized release packaging (`1.76 MB`).

---

## Install & Permissions Setup

1. Download **[VARMA-Launcher.apk](https://github.com/ldvkvarma/my_launcher/raw/main/VARMA-Launcher.apk)** on your Android device (`Android 8.0+ / API 26+`) and open it to install (allow **Install unknown apps** if prompted).
   Or install via ADB:
   ```bash
   adb install -r VARMA-Launcher.apk
   ```
2. Grant the optional system roles/permissions in **VARMA Settings** or when prompted:
   - **Default Home App** — for Launcher and App Shortcuts.
   - **Default Phone App** + **Display Over Other Apps** — for real call integration (`InCallService`) and the floating call pill.
   - **Phone, Call Log, Contacts & Notifications** — for recent calls, T9 search, and incoming call notifications.
   - **Notification Access** — for the grouped Notifications dashboard.
   - **VARMA Screen Lock** (Accessibility) — for double-tap Home to lock the screen.

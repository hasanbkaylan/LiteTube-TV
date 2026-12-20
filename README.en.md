<div align="center">

<img src="assets/banner-en.svg" alt="LiteTube TV" width="100%">

[🇹🇷 Türkçe](README.md) · **🇬🇧 English**

<br>

[![Release](https://img.shields.io/github/v/release/hasanbkaylan/LiteTube-TV?style=for-the-badge&logo=github&color=E50914)](https://github.com/hasanbkaylan/LiteTube-TV/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/hasanbkaylan/LiteTube-TV/total?style=for-the-badge&logo=android&color=3DDC84)](https://github.com/hasanbkaylan/LiteTube-TV/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/hasanbkaylan/LiteTube-TV/build-apk.yml?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/hasanbkaylan/LiteTube-TV/actions)

![Android TV](https://img.shields.io/badge/Android%20TV-7.0%2B-3DDC84?style=flat-square&logo=androidtv&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![SponsorBlock](https://img.shields.io/badge/SponsorBlock-included-00D400?style=flat-square)
![DeArrow](https://img.shields.io/badge/DeArrow-included-0A84FF?style=flat-square)
![Stars](https://img.shields.io/github/stars/hasanbkaylan/LiteTube-TV?style=flat-square&logo=github&color=FFD43B)

<br>

### 📺 A lightweight, ad-free, fully tweakable YouTube for Android TV

Use the official YouTube TV interface as-is.<br>
No ads, no sponsors, and fully under your control.

<br>

<a href="https://github.com/hasanbkaylan/LiteTube-TV/releases/latest">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20DOWNLOAD%20APK-E50914?style=for-the-badge" alt="Download APK" height="46">
</a>

</div>

---

## 📑 Table of contents

<details>
<summary><b>Show sections</b></summary>

- [✨ Highlights](#-highlights)
- [🆚 Why LiteTube TV?](#-why-litetube-tv)
- [🧩 All features](#-all-features)
- [📺 Compatible devices](#-compatible-devices)
- [📲 Installation](#-installation)
- [🎮 Remote shortcuts](#-remote-shortcuts)
- [⚙️ How it works](#️-how-it-works)
- [🛠️ Build it yourself](#️-build-it-yourself)
- [🚀 Roadmap](#-roadmap)
- [❓ FAQ](#-faq)
- [🔒 Privacy](#-privacy)
- [⚠️ Disclaimer](#️-disclaimer)
- [🙏 Credits](#-credits)

</details>

---

## ✨ Highlights

| | |
|---|---|
| 🚫 **No ads** | Video ads, the home banner and feed ads are blocked |
| ⏭️ **SponsorBlock** | Auto-skip, show only, or ask |
| 🎯 **DeArrow** | Cleaner titles and thumbnails |
| 👎 **Return YouTube Dislike** | Estimated dislike count in the player |
| 🎞️ **Codec control** | Pick H.264 / VP9 / AV1 to stop playback freezes |
| 🖥️ **Up to 4K** | Choose your default resolution |
| ⚡ **0.25x – 3x speed** | Set a default playback speed |
| 🔄 **Auto update** | See what's new, then download and install on your TV. Stable or beta channel |
| 🛡️ **Resilient** | Offline screen and automatic crash recovery |
| 🪶 **Lightweight** | A lean, optimized and shrunk (R8) APK |

---

<!--
  📸 SCREENSHOTS: After putting your images in assets/screenshots/,
  delete this comment block to enable the section below.

## 📸 Screenshots

<div align="center">
  <img src="assets/screenshots/home.png" alt="Home" width="48%">
  <img src="assets/screenshots/settings.png" alt="LiteTube settings" width="48%">
  <img src="assets/screenshots/sponsorblock.png" alt="SponsorBlock markers" width="48%">
  <img src="assets/screenshots/player.png" alt="Player" width="48%">
</div>

Quick demo: <img src="assets/demo.gif" alt="Demo" width="100%">

---
-->

## 🆚 Why LiteTube TV?

| | Official app | LiteTube TV |
|---|:---:|:---:|
| Ad-free viewing | 💳 Premium | ✅ |
| SponsorBlock | ❌ | ✅ |
| DeArrow | ❌ | ✅ |
| Dislike count | ❌ | ✅ |
| Codec choice | ❌ | ✅ |
| YouTube TV interface | ✅ | ✅ |
| Install from a store | ✅ | ❌ |

> **Note:** LiteTube TV is not a replacement for the official app. Device integrations such as voice search and Cast may not work.

---

## 🧩 All features

Tap a heading to expand it.

<details>
<summary><b>🚫 Ad blocking</b></summary>

<br>

- Skips video ads. It presses the "Skip ad" button, and mutes and speeds up ads while they play
- Removes the full-screen home page banner (masthead)
- Cleans out feed ad slots and sponsored items
- Blocks requests to known ad servers
- Every option can be toggled separately

</details>

<details>
<summary><b>⏭️ SponsorBlock</b></summary>

<br>

Manages segments from the community database and shows colored markers on the progress bar. It has three modes:

- **Auto-skip** (default)
- **Show on the bar only**
- **Ask:** a notification appears when a segment starts, and you press **OK** to skip it

| Category | Default |
|---|:---:|
| 💰 Sponsor | ✅ |
| 🎬 Intro | ✅ |
| 🏁 Outro | ✅ |
| 📣 Self promotion | ✅ |
| 🔔 Subscribe / like reminder | ✅ |
| 👀 Preview / recap | ❌ |
| 🎵 Non-music section | ❌ |
| 🧱 Filler | ❌ |
| ⭐ Highlight | ✅ marker only |

A small notification appears when a segment is skipped. You can turn it off.

</details>

<details>
<summary><b>🎯 DeArrow</b></summary>

<br>

Fetches community-submitted titles to tone down exaggerated and clickbait titles.

- **Title cleanup**
- **DeArrow thumbnails:** uses the cleaner thumbnail and falls back to the original if it fails to load

Both are off by default.

</details>

<details>
<summary><b>👎 Return YouTube Dislike</b></summary>

<br>

Shows the estimated dislike count in the top right while the player controls are visible. On by default. The video ID is sent to the [Return YouTube Dislike](https://returnyoutubedislike.com) service.

</details>

<details>
<summary><b>🎬 Video player</b></summary>

<br>

- **Default quality:** Auto, 2160p (4K), 1440p, 1080p, 720p, 480p, 360p
- **Codec preference:** Auto, H.264 / AVC (smoothest), VP9 (balanced), AV1 (newer devices)
- **Playback speed:** 0.25x, 0.5x, 0.75x, 1x, 1.25x, 1.5x, 1.75x, 2x, 2.5x, 3x
- **Video loop:** Restarts the video when it ends
- **Audio normalization:** evens out sudden loud spikes (off by default)
- **Hide end screen cards**
- Press **OK** on the player's "Speed" row to quickly cycle the speed
- A soft gradient layer improves readability while the controls are visible

> 💡 If video freezes on an older or weaker TV, set the codec to **H.264**.

</details>

<details>
<summary><b>💬 Subtitles</b></summary>

<br>

- **Language:** Off, Turkish, English, German, French, Spanish, Auto
- **Size:** Small, Normal, Large, Extra large

</details>

<details>
<summary><b>🎨 Interface</b></summary>

<br>

- HD (high resolution) video thumbnails
- Hide Shorts, live and Mix shelves (live and Mix shelves are detected by their title)
- Clock overlay
- Screen dimmer: 0%, 15, 30, 45, 60, 70
- Light animation mode (for low-end devices)
- Start page: Home, Subscriptions, Library, Music

</details>

<details>
<summary><b>🧰 Misc</b></summary>

<br>

- **Device identity:** Android TV Chrome, Samsung Tizen, LG webOS or the default WebView. This only changes the identity reported to YouTube, it does not make the app run on Samsung/LG TVs
- **Sleep timer:** closes the app after 15, 30, 60 or 90 minutes
- **Close after video ends:** closes the app when the current video finishes
- Clear cache and reload the page
- Reset all settings in one step
- Export settings to a JSON file and restore them
- Sign out of your account

</details>

<details>
<summary><b>🔄 Auto updater</b></summary>

<br>

- Checks GitHub Releases for a new version on launch
- Downloads it on the TV with a progress indicator
- Opens the installer as soon as the download finishes
- Old APK files are cleaned up automatically
- The update dialog shows **What's new** from the release notes
- Choose the **Stable** or **Beta** channel. Beta looks for the latest release, including pre-releases
- You can turn off the launch check and update manually instead

</details>

<details>
<summary><b>📺 TV experience</b></summary>

<br>

- Shows up in the Android TV launcher (Leanback) with its own banner
- No touchscreen needed, it is controlled entirely with the remote
- Runs in landscape and full screen. The display is kept on only while a video is playing
- If the connection drops, an **Offline** dialog with a **Retry** button appears. If the player crashes, it is rebuilt automatically and returns to where you were
- The WebView can only visit YouTube and Google domains. The LiteTube bridge only works on `youtube.com` pages
- All settings live in YouTube TV's **Settings** screen under a **LiteTube** category. The quick panel opened with the remote's **Menu** key holds the basic settings

</details>

---

## 📺 Compatible devices

LiteTube TV is an **Android app**, so it only installs on Android-based devices.

> [!WARNING]
> **It does not work on Samsung (Tizen) or LG (webOS) TVs.** These TVs don't run Android and cannot install an APK. You can plug an Android TV / Google TV stick or box into your TV's HDMI port instead.

| Device | Status |
|---|:---:|
| Google TV, Chromecast with Google TV | 🟢 |
| Android TV (Sony, Philips, TCL, Xiaomi, Nvidia Shield…) | 🟢 |
| Android TV boxes and sticks (Mi Box, TV Stick…) | 🟢 |
| Amazon Fire TV (Fire OS 6 and later) | 🟡 |
| Android phone / tablet | 🟡 |
| Samsung TV (Tizen) | 🔴 |
| LG TV (webOS) | 🔴 |
| Apple TV, Roku | 🔴 |

🟢 Expected to work · 🟡 Untested or limited · 🔴 Not supported

The table is based on the app's requirements (Android 7.0+). If you've tried it on your own device, report it under [Issues](https://github.com/hasanbkaylan/LiteTube-TV/issues) and we'll update the table.

---

## 📲 Installation

> **Requirements:** An Android TV / Google TV device running Android 7.0 (API 24) or later.

### 1️⃣ Easiest: with Downloader

1. Install the **Downloader** app on your TV
2. Allow **installing from unknown sources** in settings
3. Enter this address in Downloader:
   ```
   github.com/hasanbkaylan/LiteTube-TV/releases/latest
   ```
4. Download and install the latest **`LiteTubeTV-v….apk`**

### 2️⃣ With a USB drive

1. Download the APK from the [Releases](https://github.com/hasanbkaylan/LiteTube-TV/releases/latest) page on a computer
2. Copy it to a USB drive and plug it into the TV
3. Open the APK with a file manager and install it

### 3️⃣ With ADB

```bash
adb connect YOUR_TV_IP:5555
adb install LiteTubeTV-v1.13.0.apk
```

### 📷 Quick share

Scan it with your phone to open the download page. Handy for showing family and friends.

<div align="center">
  <img src="assets/qr-download.svg" alt="Download page QR code" width="180">
</div>

<details>
<summary><b>🔁 How do I update?</b></summary>

<br>

The app finds new versions on its own and asks before installing. To try it manually, press **Menu** on your remote and choose the **Updater** row.

The first time, your TV may ask for the **install unknown apps** permission.

The update dialog shows the new version's notes. To try beta releases, set **Settings → LiteTube → Update Channel** to **Beta**.

</details>

---

## 🎮 Remote shortcuts

| Key | Action |
|---|---|
| **Menu / Settings / Info** | Open or close the LiteTube quick settings panel |
| **Yellow / Blue / Bookmark** | Open the LiteTube quick settings panel |
| **OK** (on the player's *Speed* row) | Cycle playback speed |
| **OK** (SponsorBlock *Ask* mode) | Skip the segment in the notification |
| **Back** | Go back one step, or up one level in the panel |
| **D-pad** | Navigate |

---

## ⚙️ How it works

LiteTube TV opens the `youtube.com/tv` interface inside a WebView and injects a small script before the page loads.

```mermaid
flowchart TD
    A["📱 Android TV app<br/>Kotlin + WebView"] --> B["🌐 youtube.com/tv"]
    A --> C["💉 tvtube.js<br/>injected at page start"]
    C --> D["🧹 Ad and Shorts<br/>response cleanup"]
    C --> E["⏭️ SponsorBlock · DeArrow<br/>👎 Return YouTube Dislike"]
    C --> F["🎛️ Quality · Codec<br/>Speed · Subtitles"]
```

- Settings are added to YouTube TV's own settings screen as a native-looking category
- Settings are stored on the device and are never written to your account
- Codec preference filters the formats the browser reports as supported, which reduces freezes
- The WebView can only visit YouTube and Google domains. The LiteTube bridge only works on `youtube.com` pages

---

## 🛠️ Build it yourself

You don't need to set anything up on your computer. **GitHub Actions** produces the APK.

1. **Fork** the repository
2. Open the **Actions** tab and pick the *Build LiteTube TV APK* workflow
3. Press **Run workflow**. The APK is available in the workflow's **Artifacts**
4. To publish an official release, push a tag:
   ```bash
   git tag v1.13.0
   git push origin v1.13.0
   ```
   The APK is attached to **Releases** automatically. The version number is taken from the tag

Pushes to `main` also build, but they **don't publish a release**. Changes to `.md` files, `assets/` and the issue templates don't trigger a build.

| | |
|---|---|
| JDK | 17 (Temurin) |
| Gradle | 8.7 |
| Android Gradle Plugin | 8.5.2 |
| Kotlin | 1.9.24 |
| compileSdk / targetSdk | 34 |
| minSdk | 24 |

---

## 🚀 Roadmap

**✅ Done**

- [x] Ad blocking
- [x] SponsorBlock and DeArrow
- [x] Codec, quality and speed control
- [x] Subtitle settings
- [x] Auto updater
- [x] Return YouTube Dislike
- [x] SponsorBlock modes: skip, show, ask
- [x] DeArrow thumbnails
- [x] "What's new" in the update dialog
- [x] Stable / beta update channel
- [x] Settings export/import
- [x] Offline screen and crash recovery
- [x] Domain restriction and bridge protection
- [x] Screen kept on only during playback

**🔜 Planned**

- [ ] English interface and automatic language selection
- [ ] Settings profiles ("Low-end device", "Maximum quality")
- [ ] Undo for SponsorBlock skips

See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/hasanbkaylan/LiteTube-TV/releases) page for all changes. Got an idea? Open a [feature request](https://github.com/hasanbkaylan/LiteTube-TV/issues/new/choose).

---

## ❓ FAQ

<details>
<summary><b>Does it work on my Samsung or LG TV?</b></summary>

<br>

No. Samsung (Tizen) and LG (webOS) TVs don't run Android, so an APK can't be installed. You can plug an Android TV / Google TV stick (for example Chromecast with Google TV or Mi TV Stick) into your TV's HDMI port and use it there.

</details>

<details>
<summary><b>Where do I find the settings?</b></summary>

<br>

Open the **LiteTube** category on YouTube TV's **Settings** (gear) screen. The quick panel opened with the remote's **Menu** key holds the basic settings.

</details>

<details>
<summary><b>How do I move my settings to another TV?</b></summary>

<br>

Back them up with **LiteTube → Export Settings (JSON)**. The file is saved to `Android/data/com.litetubetv/files/litetube-settings.json`. Copy it to the same folder on the new TV and choose **Import Settings (JSON)**.

To move it with ADB:

```bash
adb pull /sdcard/Android/data/com.litetubetv/files/litetube-settings.json
adb push litetube-settings.json /sdcard/Android/data/com.litetubetv/files/
```

</details>

<details>
<summary><b>Can I sign in with my Google account?</b></summary>

<br>

Yes. Sign-in happens on YouTube TV's own screen and cookies stay on your device. You can sign out via **Misc Settings → Sign out**.

</details>

<details>
<summary><b>Video freezes or stutters</b></summary>

<br>

Go to **Video Player Settings → Video Codec Preference** and choose **H.264**. If needed, enable **Light Animation Mode** and lower the default quality to 1080p or 720p.

</details>

<details>
<summary><b>What language is the app in?</b></summary>

<br>

LiteTube's own settings are in Turkish. The YouTube TV interface follows your account and device language.

</details>

<details>
<summary><b>Does it work on phones or tablets?</b></summary>

<br>

The target device is Android TV. The app opens in landscape and is designed for a remote, so the experience on phones is limited.

</details>

<details>
<summary><b>An ad or sponsor wasn't skipped</b></summary>

<br>

YouTube changes its interface from time to time. If you run into trouble, update the app and report it under **Issues** with your version number and device model.

</details>

---

## 🔒 Privacy

- There is **no** custom server, analytics or tracking component
- The app's network requests are limited to:
  - `youtube.com`: the YouTube TV interface
  - `sponsor.ajay.app`: SponsorBlock and DeArrow data (the video ID is sent)
  - `dearrow-thumb.ajay.app`: DeArrow thumbnails (when enabled)
  - `returnyoutubedislikeapi.com`: dislike counts (when enabled, the video ID is sent)
  - `api.github.com`: update checks
- Your settings stay on your device only

---

## ⚠️ Disclaimer

LiteTube TV is **not an official YouTube or Google product** and is not affiliated with those companies. YouTube, Google and Android are trademarks of their respective owners.

Ad blocking and similar features may conflict with YouTube's Terms of Service. You use it at your own responsibility. The software is provided "as is".

---

## 🙏 Credits

- [SponsorBlock](https://sponsor.ajay.app) and [DeArrow](https://dearrow.ajay.app) by Ajay Ramachandran and the community
- The [Return YouTube Dislike](https://returnyoutubedislike.com) project and its volunteers
- The teams behind the YouTube TV interface and its playback stack
- Everyone who tests, reports bugs and shares ideas

---

<div align="center">

### ⭐ If you like it, don't forget to star

[![Star History](https://api.star-history.com/svg?repos=hasanbkaylan/LiteTube-TV&type=Date)](https://star-history.com/#hasanbkaylan/LiteTube-TV&Date)

<img src="assets/logo.svg" alt="LiteTube TV" width="64">

**LiteTube TV** · Made with love

[⬆️ Back to top](#)

</div>

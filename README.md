<div align="center">
  <img src="./assets/logo.png" alt="TeleVault Logo" width="112" />
  <h1>TeleVault</h1>
  <p><strong>Android Personal Cloud File Manager Powered by Unlimited Private Telegram Storage</strong></p>

  <p>
    <strong>English</strong> ·
    <a href="./README.ar.md">العربية</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
    <img src="https://img.shields.io/badge/Java_11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 11" />
    <img src="https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot API" />
    <img src="https://img.shields.io/badge/Min_SDK_24-0F172A?style=for-the-badge" alt="Min SDK 24" />
  </p>
</div>

---

## Screenshots

<p align="center">
  <img src="./assets/1.jpg" width="150" alt="TeleVault Screenshot 1" />
  <img src="./assets/2.jpeg" width="150" alt="TeleVault Screenshot 2" />
  <img src="./assets/3.jpg" width="150" alt="TeleVault Screenshot 3" />
  <img src="./assets/4.jpg" width="150" alt="TeleVault Screenshot 4" />
</p>

<p align="center">
  <img src="./assets/5.jpg" width="150" alt="TeleVault Screenshot 5" />
  <img src="./assets/6.jpg" width="150" alt="TeleVault Screenshot 6" />
  <img src="./assets/7.jpg" width="150" alt="TeleVault Screenshot 7" />
</p>

---

## Overview

**TeleVault** turns a private Telegram channel into a personal cloud file manager on Android. Rather than manually searching through chat history, TeleVault communicates directly with the **Telegram Bot API** and maintains a persistent local file index (`Documents/TeleVault/televault_files.txt`) so you can upload, preview, categorize, share, download, and permanently delete files with zero third-party backend servers.

---

## Key Features

- **In-App Bot Configuration:** Enter your Telegram `BOT_TOKEN` and private `CHAT_ID` directly in Settings with built-in connection testing — no source edits required.
- **Trilingual UI:** Full support for English, Arabic (العربية), and French (Français) with instant in-app locale switching.
- **File Uploads & Cancellation:** Upload any file up to the Telegram Bot API limit (50 MB) in background threads with live upload status and cancellation support.
- **Built-in Media Preview:** Full-screen zoomable image viewer (`PhotoView`), thumbnail previews (`Glide`), and temporary streaming/playback for videos.
- **Storage Dashboard & Category Filters:** Live summary of total files, storage usage, and category cards (`Images`, `Videos`, `PDFs`, `Other`) for instant filtering.
- **Download, Native Share & Permanent Deletion:** Save files to `Documents/TeleVault/Download`, share natively via Android `FileProvider`, or permanently remove files from both the local index and Telegram channel.
- **Uninstall-Resilient Local Index:** File metadata persists in `Documents/TeleVault/televault_files.txt`.
- **Privacy First:** Files remain exclusively inside your own private Telegram channel managed by your own bot.

---

## How It Works

1. **Upload:** `TelegramUploader` posts `multipart/form-data` payloads to `/sendDocument`.
2. **Indexing:** Returned `file_id`, `message_id`, and file metadata are appended to `televault_files.txt`.
3. **Download:** `TelegramDownloader` resolves a temporary file path via `/getFile` and downloads the file locally.
4. **Deletion:** `TelegramDeleter` invokes `/deleteMessage` with the stored `message_id` to purge the file from the channel.

---

## Setup Guide

### 1. Create a Telegram Bot
1. Open Telegram and message **`@BotFather`**.
2. Send `/newbot`, choose a bot name and a username ending in `bot`.
3. Copy the generated **`BOT_TOKEN`**.

### 2. Create a Private Channel
1. Create a new **Private Channel** in Telegram.
2. Add your bot as an **Administrator** with **Post Messages** and **Delete Messages** permissions.

### 3. Retrieve Your Channel `CHAT_ID`
1. Forward any message from the private channel to **`@userinfobot`**.
2. Copy the negative channel ID (e.g., `-1001234567890`).

### 4. Configure & Run TeleVault
1. Build and install via Android Studio (`./gradlew assembleDebug`) or download an APK from [Releases](https://github.com/abderrahmane-abt/TeleVault/releases).
2. Open **Settings**, paste your `BOT_TOKEN` and `CHAT_ID`, tap **Check Connection**, and save.

---

## Project Structure

```text
TeleVault/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── ic_launcher-playstore.png
│       ├── java/com/moorixlabs/televault/
│       │   ├── MainActivity.java            # Dashboard, storage metrics & recent files
│       │   ├── FilteredFilesActivity.java   # Category-filtered file browser
│       │   ├── ImageViewerActivity.java     # Zoomable PhotoView media viewer
│       │   ├── SettingsActivity.java        # Bot credentials, connection test & language
│       │   ├── TelegramUploader.java        # Multipart upload worker
│       │   ├── TelegramDownloader.java      # Download & temp playback worker
│       │   ├── TelegramDeleter.java         # Remote channel message deletion
│       │   ├── TelegramTester.java          # Bot/channel connectivity verifier
│       │   ├── FileAdapter.java             # RecyclerView adapter with Glide thumbnails
│       │   ├── CloudFile.java               # File metadata model
│       │   ├── FileUtils.java               # Local persistence & FileProvider utilities
│       │   ├── LocaleHelper.java            # Runtime multi-language switching
│       │   └── SettingsUtils.java           # SharedPreferences helper
│       └── res/                             # Layouts, drawables & EN/AR/FR strings
├── assets/                                  # Logo and app screenshots
├── build.gradle.kts
├── settings.gradle.kts
└── LICENSE.txt
```

---

## Technical Details

- **Language & SDK:** Java 11 · `minSdk 24` · `compileSdk / targetSdk 36`
- **UI & Media:** Material Components, `RecyclerView`, `CardView`, Glide (`4.16.0`), PhotoView
- **Networking & Storage:** `HttpURLConnection` background workers, `FileProvider`, `MANAGE_EXTERNAL_STORAGE` (Android 11+)

---

## License

Distributed under the **MIT License** — see [`LICENSE.txt`](./LICENSE.txt).

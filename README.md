# Mai Chat - My AI Chat - Android App for Gemini/Gemma API

<p align="center">
  <img src="assets/icon.png" alt="Mai Chat icon" width="128" />
</p>

**Mai Chat** is a minimalist Android chat application built with Capacitor that allows you to interact with the Google Gemini and Gemma APIs directly from your device. It supports sending text, voice input, and images, renders rich text responses, speaks replies with Text-to-Speech (TTS), and maintains local conversation history.

## Prerequisites

- **Node.js & npm** — For managing Capacitor dependencies
- **Android SDK / Gradle** — For compiling the Android APK
- **ADB** — For installing the APK on a connected Android device
- **Python 3** with ffmpeg, convert (ImageMagick), or Pillow — For generating app icon densities

## Installation

### Clone and sync Capacitor

```bash
git clone https://github.com/fcalheiros/maichat.git
cd maichat
npm install
npx cap sync android
```

### Build and install APK (Debug)

```bash
cd android
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Obtaining the API Key

1. Visit the Google Cloud Console.
2. Create or select a project.
3. Go to “APIs & Services → Credentials”.
4. Click “Create credentials → API key”.
5. Copy the generated key.

## Usage

1. Open **Mai Chat** on your Android device.
2. Tap **Settings (⚙)** to configure:
   - **Models base URL** (default: `https://generativelanguage.googleapis.com/v1beta/models/`)
   - **API Key** (stored locally on the device)
   - **Voice language (TTS / Mic)** (BCP-47 code, e.g., pt-PT, pt-BR, en-US)
3. Tap **Save settings**.
4. Select a model from the top bar (e.g., gemini-2.5-flash-lite, gemma-3-27b-it) or choose **Custom model...**.
5. Type your prompt, use voice input (🎙), or attach an image (🖼), then tap **Send (➤)**.

## Features & Controls

- **Chats (☰)** — History drawer to switch conversations, create a new chat (+), or delete chats (×).
- **Refresh models (↻)** — Fetches available models supporting generateContent.
- **Settings (⚙)** — Base URL, API key, voice language, device TTS languages, and **About** modal.
- **Rich Text Rendering** — Supports **bold**, *italic*, inline code, and fenced code blocks.
- **Text-to-Speech (🔊 / ⏹)** — Strips Markdown syntax before playback.
- **About Modal** — Shows version info and links to this repository.

## Conversation History

Stored locally in WebView localStorage (`mai_chats_v1` and `mai_active_chat_v1`). Only the last **20 messages** are sent to the model.

## App Icon

Source icon: `assets/icon.png`
Generated launcher icons: `android/app/src/main/res/mipmap-*/`

## Releases

Signed APKs and release notes are published on the [GitHub Releases](https://github.com/fcalheiros/maichat/releases) page. If you previously installed a debug build, uninstall it before installing a signed release APK.

## Privacy

See [PRIVACY.md](PRIVACY.md) for details on local storage, permissions, and direct HTTPS requests to the API endpoint you configure.

## Contributing

Contributions are welcome. Feel free to open issues or submit pull requests.

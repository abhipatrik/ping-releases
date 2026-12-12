# Ping — Private Neumorphic Messenger

**Ping** is a modern, tactile Android messaging and voice-calling application crafted with a bespoke **Neumorphic UI engine**, **local-first message persistence**, **16kHz wideband voice calling**, and an **inbuilt smart keyboard**.

---

## Key Features

- **Bespoke Neumorphic Interface:** 135-degree dual-opposing soft shadows, recessed input wells, customizable Light/Dark themes, global metallic accent palettes, and clean rounded sans-serif typography.
- **Local-First Chat Vault:** Instant message hydration on app launch and notification taps with zero blank bubbles, full offline persistence, hidden chats vault, and swipe gestures (bubble-scoped reply/delete and thread-wide timestamp reveal).
- **16kHz Natural Voice Calling:** Real-time wideband voice calls with continuous ADPCM audio streaming, hardware proximity sensor screen blackout, lock-screen foreground microphone continuity, and quick-reject message presets.
- **Inbuilt Smart Keyboard:** Zero-latency custom neumorphic keyboard with smart word suggestions, spacebar cursor scrubbing, adjustable key height, independent key haptics, and custom key sound effects.
- **Interactive Rich Notifications:** Clean message notifications with inline reply directly from the notification shade and one-tap **Mark as Read** receipt updates without opening the app.
- **In-App OTA Updates:** Built-in release checker and background APK downloader under **Settings → About**.

---

## Tech Stack

- **Language:** Kotlin
- **UI Framework:** Jetpack Compose (Material 3 + Custom Canvas Neumorphic Engine)
- **Backend & Sync:** Firebase Cloud Firestore
- **Audio & Sensors:** Android `AudioRecord` / `AudioTrack` (16kHz PCM + Continuous IMA-ADPCM), `SoundPool`, Hardware Proximity Sensor

---

## Releases & Updates

Official signed release APKs for **Ping** are hosted in the **Releases** section of this repository and delivered directly through the in-app updater.
<div align="center">

# TechsOneAI Studio (Beta)

**Visual UI Editor & Live Two-Way Sync Studio for Jetpack Compose and Kotlin Multiplatform (KMP)**

[![Release](https://img.shields.io/badge/TechsOneAI%20Studio-v1.0.0--beta-6366F1?style=for-the-badge&logo=github)](https://github.com/TechsOneAi/TechsOneAI-Studio/releases/latest)
[![Companion Plugin](https://img.shields.io/badge/ComposeLintAI%20Pro-v1.2.5-10B981?style=for-the-badge&logo=androidstudio&logoColor=white)](https://github.com/TechsOneAi/ComposeLintAI)
[![Windows](https://img.shields.io/badge/Windows-MSI%20Installer-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/TechsOneAi/TechsOneAI-Studio/releases/latest)
[![Android](https://img.shields.io/badge/Android-TOA%20Studio%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/TechsOneAi/TechsOneAI-Studio/releases/latest)

[![Kotlin](https://img.shields.io/badge/Kotlin-Multiplatform-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-UI-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Database](https://img.shields.io/badge/Auto%20Schema-Room%20%26%20DataStore-F59E0B?style=flat-square)](#key-features)
[![License](https://img.shields.io/badge/License-Proprietary-EF4444?style=flat-square)](./LICENSE)
[![Demo Video](https://img.shields.io/badge/Watch%20Demo-YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/shorts/W_3NWFafqkc?feature=share)

</div>

---

**TechsOneAI Studio** is a visual UI editor for **Jetpack Compose** and **Kotlin Multiplatform (KMP)** available on **Windows Desktop** and **Android (`TOA Studio`)**. Design multi-screen apps visually, auto-generate **Room** and **Preferences DataStore** schemas, export standalone Gradle projects, or live-sync directly to **Android Studio** alongside the **ComposeLintAI Pro v1.2.5+** plugin.

> **Beta Notice:** TechsOneAI Studio is currently in **Beta**. Always review synced changes inside Android Studio's **Changes → Designer Files** tab before clicking **Approve**.

---

## Studio Preview & Live Demo

Watch a complete Android app built visually on a phone, QR-synced to Android Studio in under 3 minutes, approved, and launched on-device:

<table>
  <tr>
    <th width="50%">🖥️ Studio Preview (Desktop & Blueprints)</th>
    <th width="50%">📱 2-Min Live Demo (Phone → Android Studio)</th>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/studio-desktop-preview.png" alt="TechsOneAI Studio Desktop — Live Sync & Blueprints" width="100%" />
    </td>
    <td align="center">
      <a href="https://youtube.com/shorts/W_3NWFafqkc?feature=share">
        <img src="https://img.youtube.com/vi/W_3NWFafqkc/hqdefault.jpg" alt="Built a Full Android App on My Phone & QR-Synced to Android Studio in 2 Min!" width="100%" />
      </a>
    </td>
  </tr>
</table>

**[Watch on YouTube (Shorts)](https://youtube.com/shorts/W_3NWFafqkc?feature=share)** · **[Standard Player Link](https://www.youtube.com/watch?v=W_3NWFafqkc)**
**Demo Walkthrough:**
- **00:00** — Designing `LoginScreen` with drag-and-drop fields, login button, and live property customization.
- **00:26** — Switching to `HomeScreen` and styling the `TopBar` and `BottomBar` in **Chrome Studio** (Modern style).
- **00:40** — Building `HomeScreen` with an Identity Card, Stats header, and a `Stats_Trio` template with live text/color edits.
- **01:06** — Designing `Settings` using built-in templates (Privacy & Security, Notification Alerts, Sign Out).
- **01:31** — Exporting **29 project files** across 3 screens with automatic schema inference (**2 Room Entities + 3 DataStore Keys**) and scanning the QR code to live-sync to Android Studio on port `8714`.
- **01:46** — Receiving the bundle inside **ComposeLintAI Pro**, reviewing `NEW` & `MODIFIED` files in **Changes → Designer Files**, clicking **Approve All**, and running the app.
- **02:21** — Launching the compiled Jetpack Compose app directly on the phone with a 100% design match.

---

## Download (`v1.0.0-beta`)

Get the latest binaries from the [**Releases**](https://github.com/TechsOneAi/TechsOneAI-Studio/releases/latest) page:

| Platform | File | Notes |
| :--- | :--- | :--- |
| **Windows (Desktop)** | `TechsOneAI.Studio-1.0.0.msi` | Windows 10/11 (64-bit) · Standalone MSI installer with persistent upgrade support |
| **Android (Mobile)** | `TOA-Studio-1.0.0.apk` | Android 8.0+ · Signed & R8-optimized APK (`2.18 MB`) |
| **Android Studio Plugin** | `ComposeLintAI Pro v1.2.5+` | Required for live sync · See [TechsOneAi/ComposeLintAI](https://github.com/TechsOneAi/ComposeLintAI) |

> **Windows SmartScreen Note:** Because the Beta installer is not yet signed with a commercial Authenticode certificate, Windows may show a SmartScreen prompt. Click **More info → Run anyway** to continue installation.

---

## Key Features

- **Visual Compose & KMP Design:** Drag-and-drop layout editor with live spacing, color, typography, navigation actions, and **Chrome Studio** (`TopBar` / `BottomBar`) customization.
- **Built-In Blueprints & Templates:** Ready-made starter screens and UI sections (Identity Cards, `Stats_Trio`, Settings cards) for rapid prototyping.
- **Automatic Data Layer Inference:** Automatically infers and generates **Room Entities** and **Preferences DataStore Keys** directly from your UI fields and controls.
- **Two-Way Live Sync (`Pull ↓` / `Sync ↑` & Mobile QR):** Sync directly with **ComposeLintAI Pro v1.2.5+** inside Android Studio over the local bridge (Desktop) or a single **QR scan** on port `8714` (Android).
- **Standalone ZIP Export:** Export complete, build-ready Jetpack Compose & KMP projects with Gradle Wrapper included—no plugin required to compile.
- **Human-in-the-Loop & SHA-256 Protection:** Every synced file is reviewed in **Changes → Designer Files** with `EXTERNAL_MODIFICATION_DETECTED` SHA-256 conflict checks and safe rollback so manual developer edits are never silently overwritten.

---

## Documentation & Workflow

For the complete step-by-step guide covering installation, visual design, Chrome Studio, Room/DataStore generation, Desktop & QR sync, safety gates, and troubleshooting, read the full guide:

**[Read the Complete Workflow Guide → `WORKFLOW.md`](./WORKFLOW.md)**

---

## Feedback & Bug Reports

Found a bug or have a suggestion for the Beta? Open an issue in the [**Issues**](https://github.com/TechsOneAi/TechsOneAI-Studio/issues) tab with your OS/device, Android Studio version, and steps to reproduce.

---

## License & Distribution

**Copyright © 2026 TechsOneAI. All rights reserved.**

TechsOneAI Studio is proprietary software distributed in binary form through this repository's Releases. Redistribution, decompilation, or reverse engineering without explicit written permission from TechsOneAI is prohibited. See [`LICENSE`](./LICENSE) for full terms.

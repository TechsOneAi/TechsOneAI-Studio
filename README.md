# TechsOneAI Studio (Beta)

**TechsOneAI Studio** is a standalone visual UI editor for **Jetpack Compose** and **Kotlin Multiplatform (KMP)**, built to work seamlessly alongside the **ComposeLintAI Pro** plugin for Android Studio.

> **Beta Notice:** TechsOneAI Studio is currently in **Beta**. Always review synced changes in Android Studio's **Designer Files / Changes** tab before approving.

---

## Download

Get the latest installers directly from the [**Releases**](https://github.com/TechsOneAi/TechsOneAI-Studio/releases/latest) page:

- **Windows (Desktop):** `TechsOneAI Studio-1.4.0.msi`
- **Android (TOA Studio):** *Coming soon in Releases*

> **Windows SmartScreen Note:** Because the Beta installer is not yet signed with a commercial Authenticode certificate, Windows may display a SmartScreen prompt. Click **More info → Run anyway** to proceed with installation.

---

## Key Features

- **Visual Compose & KMP Design:** Build, arrange, and edit responsive Jetpack Compose layouts visually with live layout controls.
- **Two-Way Android Studio Sync (`Pull ↓` / `Sync ↑`):** Connect directly to **ComposeLintAI Pro v1.2.5+** inside Android Studio to pull live UI trees and sync surgical Kotlin edits back safely.
- **Standalone Project Export (`Export ZIP`):** Export complete, build-ready KMP/Compose projects (Desktop & Android) with Gradle Wrapper included—no plugin required to build.
- **Conflict Protection:** Built-in SHA-256 external modification detection ensures your manual edits in Android Studio are never silently overwritten.

---

## Quick Start (Connecting to Android Studio)

1. Install **ComposeLintAI Pro v1.2.5** (or later) in Android Studio — see the companion repository: [TechsOneAi/ComposeLintAI](https://github.com/TechsOneAi/ComposeLintAI).
2. Download and install **TechsOneAI Studio** from [Releases](https://github.com/TechsOneAi/TechsOneAI-Studio/releases/latest).
3. Open your Compose / KMP project in Android Studio and ensure the local bridge is active.
4. Launch **TechsOneAI Studio**, choose **Yes, Link Android Studio Project**, and click **Pull Live UI & Open Editor**.

---

## Feedback & Bug Reports

Found an issue or have a feature request for the Beta? Open an issue in the [**Issues**](https://github.com/TechsOneAi/TechsOneAI-Studio/issues) tab with your OS version, Android Studio version, and steps to reproduce.

---

## License & Distribution

**Copyright © 2026 TechsOneAI. All rights reserved.**

TechsOneAI Studio is proprietary software distributed in binary form through this repository's Releases. Redistribution, decompilation, or reverse engineering without explicit written permission from TechsOneAI is prohibited.

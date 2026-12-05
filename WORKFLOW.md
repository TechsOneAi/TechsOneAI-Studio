# TechsOneAI Studio — Complete Workflow Guide

This guide explains the exact end-to-end workflow for designing Jetpack Compose & Kotlin Multiplatform (KMP) apps in **TechsOneAI Studio** (Windows Desktop & Android `TOA Studio`) and syncing them safely with **ComposeLintAI Pro v1.2.5+** in Android Studio.

> **Watch the workflow in action:** [Live 2-Minute Demo on YouTube](https://youtube.com/shorts/W_3NWFafqkc?feature=share) ([Standard link](https://www.youtube.com/watch?v=W_3NWFafqkc))

---

## End-to-End Architecture

```mermaid
flowchart LR
    A["TechsOneAI Studio<br/>(Windows Desktop / Android TOA Studio)"]
    B["Export & Schema Engine<br/>(Compose UI + Room + DataStore)"]
    C["Local Bridge / QR Sync<br/>(127.0.0.1:8713 & LAN:8714)"]
    D["ComposeLintAI Pro v1.2.5+<br/>(Android Studio Plugin)"]
    E["Safety Gates<br/>(Changes -> Designer Files<br/>+ SHA-256 Conflict Check)"]
    F["Compiled Jetpack Compose App<br/>(Run on Device / Desktop)"]

    A --> B
    B -->|"Standalone ZIP"| F
    B -->|"Desktop Sync / Mobile QR Scan"| C
    C --> D
    D -->|"Pull Live UI Tree"| A
    D --> E
    E -->|"Approve All / Reject"| F

```

---

## Step 1 — Setup & Prerequisites

1. **Install the Companion Plugin in Android Studio:**
* Install **ComposeLintAI Pro v1.2.5** (or later) in Android Studio (`Settings → Plugins`).
* Open your Jetpack Compose / KMP project and verify that the local bridge is active in the **ComposeLintAI Pro** tool window.


2. **Install TechsOneAI Studio:**
* **Windows Desktop:** Download and run `TechsOneAI.Studio-1.0.0.msi` from [Releases](https://www.google.com/url?sa=E&source=gmail&q=https://github.com/TechsOneAi/TechsOneAI-Studio/releases/latest). If Windows SmartScreen appears, click **More info → Run anyway**.
* **Android (`TOA Studio`):** Download and install `TOA-Studio-1.0.0.apk` on your Android device (Android 8.0+; enable *Install unknown apps* if prompted).



---

## Step 2 — Visual Design Workflow

1. **Create or Open a Project:**
* Start from a blank workspace or choose a starter template pack.
* Manage multiple screens (e.g., `LoginScreen`, `HomeScreen`, `Settings`) from the screen switcher.


2. **Build Screens Visually:**
* Drag and drop Compose components (inputs, buttons, cards, headers, lists) onto the canvas.
* Use built-in **Blueprints / Templates** (such as Identity Cards, `Stats_Trio`, and Settings groups) to assemble structured layouts rapidly.
* Customize properties in real time: colors, dimensions, padding, typography, icons, and navigation actions (`NavigateTo` / `NavigateBack`).


3. **Configure App Chrome (`Chrome Studio`):**
* Open **Chrome Studio** to customize the persistent `TopBar` and `BottomBar` (e.g., Modern style, titles, navigation items, and active states) across your screens.



---

## Step 3 — Export & Automatic Data Schema Inference

Open the **Export** panel when your screens are ready. TechsOneAI Studio analyzes your UI components and automatically infers the data layer before generating Kotlin code:

* **Automatic Room & DataStore Inference:**
* Structured data fields and forms are mapped to **Room Entities** (plus DAO/database boilerplate).
* Toggle switches, preferences, and lightweight settings are mapped to **Preferences DataStore Keys**.


* **Two Output Modes:**
1. **Standalone ZIP Export (`Save .zip` / `Share .zip`):** Generates a complete, self-contained Compose / KMP project with Gradle Wrapper ready to open and build independently—no plugin required.
2. **Live Sync to Android Studio:** Sends the generated UI, navigation, Room, and DataStore files directly to your open project in Android Studio.



---

## Step 4 — Live Two-Way Sync (Desktop & Mobile QR)

### Option A: Windows Desktop (`Pull ↓` / `Sync ↑`)

1. Ensure your project is open in Android Studio with **ComposeLintAI Pro** bridge active (`127.0.0.1:8713`).
2. Launch **TechsOneAI Studio** on Windows and choose **Yes, Link Android Studio Project**.
3. Click **`Pull ↓`** (**Pull Live UI & Open Editor**) to inspect and edit your existing Compose layout tree.
4. Make your visual edits, then click **`Sync ↑`** to send surgical Kotlin updates back to Android Studio.

### Option B: Android Mobile (`TOA Studio` — QR Sync on Port `8714`)

1. Connect your phone and computer to the **same local Wi-Fi network** (or use USB/manual token).
2. In Android Studio, open the **ComposeLintAI Pro** tool window and display the **QR Sync** code (listening on port `8714`).
3. In **TOA Studio** on your phone, open **Export**, verify the generated file count and inferred Room/DataStore schema, and tap **Scan QR & Sync to Studio**.
4. Point the camera at the QR code to transfer the full project bundle directly into Android Studio.

---

## Step 5 — Human-in-the-Loop Review, Safety Gates & Run

TechsOneAI Studio never silently overwrites your source files. Every synced bundle passes through **ComposeLintAI Pro's** protection layer:

1. **Review in Android Studio:**
* Open the **ComposeLintAI Pro** tool window → **`Changes → Designer Files`**.
* Inspect every incoming file clearly labeled as **`NEW`** or **`MODIFIED`** with side-by-side diffs.


2. **Built-In Safety Guarantees:**
* **SHA-256 Conflict Protection (`EXTERNAL_MODIFICATION_DETECTED`):** If you manually edited a file in Android Studio after pulling it, the plugin detects the hash mismatch and blocks silent overwrites.
* **Surgical Delete Safeguards & Safe Rollback:** Protects surrounding business logic and allows clean rollback if you reject a change.


3. **Approve & Launch:**
* Approve individual files or click **`Approve All`** (or **`Reject`** to discard).
* Click **Run** in Android Studio to compile and launch your native Jetpack Compose app on your phone or emulator.



---

## Quick Troubleshooting

| Issue | Likely Cause | Solution |
| --- | --- | --- |
| **QR Sync fails to connect (Port `8714`)** | Phone and PC are on different networks, or Windows Firewall is blocking port `8714`. | Confirm both devices are on the same Wi-Fi, allow Android Studio / JVM through Windows Defender Firewall on private networks, or use the manual/USB token option. |
| **`EXTERNAL_MODIFICATION_DETECTED` error on Sync** | The target `.kt` file was modified manually in Android Studio after the last `Pull ↓`. | Review your manual edits in Android Studio, then run **`Pull ↓`** in TechsOneAI Studio to refresh the baseline before syncing again. |
| **Windows SmartScreen warning on `.msi**` | Beta installer is not yet signed with a commercial Authenticode certificate. | Click **More info → Run anyway** to install `TechsOneAI.Studio-1.0.0.msi`. |
| **Synced files not visible in `Changes**` | Bridge was stopped or the wrong project window is focused in Android Studio. | Verify **Bridge Running** in the ComposeLintAI Pro header bar and check **`Changes → Designer Files`**. |

```

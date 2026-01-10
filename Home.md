Welcome to the sound2text wiki!

# Sound2Text Architecture: Why the Modules Are Structured This Way

Sound2Text uses four Kotlin Multiplatform modules — core, ui-shared, desktop-ui, and android-ui — each with a specific purpose. This structure wasn’t arbitrary. It emerged from real constraints in Kotlin Multiplatform (KMP), Compose, and the Android toolchain. This page explains why the modules are arranged this way and what problems this layout solves.

## 1. core — Platform‑Independent Logic Only

core contains all shared business logic and data structures. It intentionally avoids any platform‑specific source sets such as:

- androidMain
- androidTest
- desktopMain

### Why this restriction exists

KMP does not allow Android source sets inside a module unless that module is configured as an Android target. Attempting to add androidMain to core causes:

- Gradle sync failures
- IDE errors
- broken source‑set resolution

To keep core stable and portable, it contains:

- commonMain → shared logic
- jvmMain → JVM‑only logic (e.g., Vosk Java API)
- no Android source sets

This ensures the module compiles cleanly across all platforms.

## 2. ui-shared — Shared UI + Desktop‑Only Compose Features

ui-shared contains UI components shared between desktop and Android, but it also uses desktop‑only Compose features such as:

- NoteEditor
- NoteProvider

These APIs are available earlier in Desktop Compose than in Android Compose, and they require a newer Compose compiler than the one bundled with Android Studio.

### Why this matters

- ui-shared can use a newer Compose compiler
- desktop-ui must stay aligned with JetBrains Compose versions
- Android Studio Panda removed the JetBrains Kotlin plugin, so development continued on Android Studio Otter

This separation allows you to use advanced Compose features without breaking Android builds.

## 3. desktop-ui — Desktop Application Layer

This module contains:

- Desktop Compose UI
- JVM‑only integrations (e.g., Vosk Java API)
- Desktop windowing and file dialogs

It depends on:

- core for logic
- ui-shared for shared UI components

Because JetBrains Compose has its own release cadence, desktop-ui must stay on the Compose version supported by the desktop toolchain.

## 4. android-ui — Android Application Layer

This module contains:

- Android Compose UI
- Android lifecycle integration
- Permissions and microphone access

### Why Dokka and KSP were removed

Android Studio Otter supports the JetBrains Kotlin plugin; Panda does not. Dokka and KSP triggered plugin resolution issues under Otter, so they were removed from android-ui to keep the build stable.

This keeps Android builds clean and avoids Gradle sync failures caused by mismatched toolchains.

## Summary of the Architecture

| Module       | Purpose                     | Platform Code | Notes                                      |
|--------------|------------------------------|----------------|--------------------------------------------|
| core         | Shared logic                 | JVM‑only       | No Android source sets; pure logic         |
| ui-shared    | Shared UI + advanced Compose | Desktop-only   | Uses newer Compose compiler                |
| desktop-ui   | Desktop app                  | JVM            | Must match JetBrains Compose version       |
| android-ui   | Android app                  | Android        | Dokka/KSP removed for stability            |

This structure reflects the realities of KMP, Compose, and Android Studio — not arbitrary design. Documenting it ensures the reasoning stays clear as the project evolves.


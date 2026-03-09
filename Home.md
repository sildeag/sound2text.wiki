# Sound2Text Wiki

Welcome to the Sound2Text wiki — the technical companion to the main README.  
This page provides a deep, structured overview of the project’s architecture, design decisions, and the reasoning behind its Kotlin Multiplatform layout.

---

## 📑 Table of Contents

- [Overview](#overview)  
- [1. `core` — Platform‑Independent Logic Only](#1-core--platform-independent-logic-only) 
- [2. `ui-common` — UI Common and Desktop Only Compose Features](#2-ui-common--ui-common-and-desktop‑only-compose-features) 
- [3. `ui-desktop` — Desktop Application Layer](#3-ui-desktop--desktop-application-layer)  
- [4. `ui-android` — Android Application Layer](#4-ui-android--android-application-layer)  
- [Architecture Summary Table](#architecture-summary-table)  
- [Why This Structure Matters](#why-this-structure-matters)
- [Configuration System Overview](#configuration-system-overview)
---

## Overview

Sound2Text uses six Kotlin Multiplatform (KMP) modules — `config`, `core`, `di`, `ui-common`, `ui-desktop`, and `stt` — each with a specific purpose.  Two modules `ui-desktop` and `stt` are Compose Multiplatform (CMP) and (KMP).  Two modules `ui-android` and `stt-android` are Android.  

This structure wasn’t arbitrary. It emerged from real constraints in Kotlin Multiplatform (KMP), Compose, and the Android toolchain.

This page explains:

- why the modules are arranged this way  
- what problems this layout solves  
- how it keeps the project stable across platforms  
- how it supports modern tooling and future growth  

---

## 1. `core` — Platform Independent Logic Only

`core` contains all shared business logic and data structures.  
It intentionally avoids any platform‑specific source sets such as:

- `androidMain`  
- `androidTest`  
- `desktopMain`  

### Why this restriction exists

KMP does not allow Android source sets inside a module unless that module is configured as an Android target.  
Attempting to add `androidMain` to `core` causes:

- Gradle sync failures  
- IDE errors  
- broken source‑set resolution  

### What `core` contains

- `commonMain` → shared logic  
- `jvmMain` → JVM‑only logic (e.g., Vosk Java API)  
- `androidMain` **restricted Android source sets**  

This ensures the module compiles cleanly across all platforms.

---

## 2. `ui-common` — UI Common and Desktop Only Compose Features

`ui-common` contains UI components shared between desktop and Android, but it also uses desktop‑only Compose features such as:

- `NoteEditor`  
- `NoteProvider`  

These APIs are available earlier in Desktop Compose than in Android Compose, and they require a newer Compose compiler than the one bundled with Android Studio.

### Why this matters

- `ui-common` can use a newer Compose compiler KMP  
- `ui-desktop` must stay aligned with JetBrains Compose versions KMP and CMP  
- Android Studio Panda removed the JetBrains Kotlin plugin  
- Development continued on Android Studio Otter  

This separation allows you to use advanced Compose features **without breaking Android builds**.

---

## 3. `ui-desktop` — Desktop Application Layer

This module contains:

- Desktop Compose UI KMP and CMP  
- JVM‑only integrations (e.g., Vosk Java API)  
- Desktop windowing and file dialogs  

### Dependencies

`ui-desktop` depends on:

- `core` for logic  
- `ui-common` for shared UI components  

Because JetBrains Compose has its own release cadence, `ui-desktop` and `stt` must stay on the Compose version supported by the desktop toolchain.

---

## 4. `ui-android` — Android Application Layer

This module contains:

- Android Compose UI  
- Android lifecycle integration  
- Permissions and microphone access  

### Why Dokka and KSP were removed

Android Studio Otter supports the JetBrains Kotlin plugin; Panda does not.  
Dokka and KSP triggered plugin resolution issues under Otter, so they were removed from `android-ui` to keep the build stable.

This avoids Gradle sync failures caused by mismatched toolchains.

---

## Architecture Summary Table

| Module       | Purpose                         | Platform Code | Notes                                      |
|--------------|---------------------------------|---------------|--------------------------------------------|
| `core`       | Shared logic                    | JVM‑only      | No Android source sets; pure logic         |
| `ui-common`  | Shared UI + advanced Compose    | Desktop-only  | Uses newer Compose compiler                |
| `ui-desktop` | Desktop app                     | JVM           | Must match JetBrains Compose version       |
| `ui-android` | Android app                     | Android       | Dokka/KSP removed for stability            |

---

## Why This Structure Matters

This layout reflects the realities of:

- Kotlin Multiplatform  
- Compose Multiplatform  
- Android Studio toolchain differences  
- version alignment across platforms  
- compiler compatibility  
- plugin availability  

It is not arbitrary — it is the result of real constraints, real experimentation, and real architectural reasoning.

Documenting it ensures the reasoning stays clear as the project evolves.

## Configuration System Overview
Sound2Text uses a unified configuration model designed to support
multiple
speech-to-text engines (Vosk, Whisper, Azure, Google), multiple audio
sources
(file, microphone, FFmpeg), and both desktop and Android platforms.
## Single Source of Truth
All user-visible settings live in `config.json`. This includes:
- audio input settings
- sample rate, channels, bit depth
- normalization and preprocessing options
- STT engine selection
- per-engine configuration (Vosk, Whisper, Azure, Google)
- FFmpeg decoding and resampling options
`config.json` is the only configuration file the user edits.
## Typed Access
`AppSettings.kt` provides a strongly-typed Kotlin representation of
the JSON.
This ensures:
- compile-time safety
- IDE autocompletion
- clear separation between global config and platform-specific
defaults
## Platform-Specific Defaults
Desktop-only or Android-only audio parameters (Java Sound,
AudioRecord, etc.)
are not stored in `config.json`. They live in code, because they are
not
user-visible and not cross-platform.
## Extensibility
Adding a new STT engine or audio source requires:
1. Adding a block to `config.json`
2. Adding a matching data class in `AppSettings.kt`
3. Extending the factory that selects the engine or audio source
No existing configuration needs to be changed.
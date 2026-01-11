# Sound2Text Wiki

Welcome to the Sound2Text wiki — the technical companion to the main README.  
This page provides a deep, structured overview of the project’s architecture, design decisions, and the reasoning behind its Kotlin Multiplatform layout.

---

## 📑 Table of Contents

- [Overview](#overview)  
- [1. `core` — Platform‑Independent Logic Only](#1-core--platform-independent-logic-only)  
- [2. `ui-shared` — Shared UI + Desktop‑Only Compose Features](#2-ui-shared--shared-ui--desktop-only-compose-features)  
- [3. `desktop-ui` — Desktop Application Layer](#3-desktop-ui--desktop-application-layer)  
- [4. `android-ui` — Android Application Layer](#4-android-ui--android-application-layer)  
- [Architecture Summary Table](#architecture-summary-table)  
- [Why This Structure Matters](#why-this-structure-matters)

---

## Overview

Sound2Text uses four Kotlin Multiplatform modules — `core`, `ui-shared`, `desktop-ui`, and `android-ui` — each with a specific purpose.  
This structure wasn’t arbitrary. It emerged from real constraints in Kotlin Multiplatform (KMP), Compose, and the Android toolchain.

This page explains:

- why the modules are arranged this way  
- what problems this layout solves  
- how it keeps the project stable across platforms  
- how it supports modern tooling and future growth  

---

## 1. `core` — Platform‑Independent Logic Only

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
- **no Android source sets**  

This ensures the module compiles cleanly across all platforms.

---

## 2. `ui-shared` — Shared UI + Desktop‑Only Compose Features

`ui-shared` contains UI components shared between desktop and Android, but it also uses desktop‑only Compose features such as:

- `NoteEditor`  
- `NoteProvider`  

These APIs are available earlier in Desktop Compose than in Android Compose, and they require a newer Compose compiler than the one bundled with Android Studio.

### Why this matters

- `ui-shared` can use a newer Compose compiler  
- `desktop-ui` must stay aligned with JetBrains Compose versions  
- Android Studio Panda removed the JetBrains Kotlin plugin  
- Development continued on Android
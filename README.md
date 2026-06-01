# ☕ Onyx JRE Releases

[![Platform: Android](https://img.shields.io/badge/Platform-Android-brightgreen.svg?style=flat-square)](https://developer.android.com)
[![Architecture: ARM64 / ARMv7](https://img.shields.io/badge/Architecture-ARM64%20%7C%20ARMv7-blue.svg?style=flat-square)](https://github.com/studio-basecode/onyx-jre-releases)
[![License: Open Source](https://img.shields.io/badge/License-Open%20Source-orange.svg?style=flat-square)](https://github.com/studio-basecode/onyx-jre-releases)

An upstream repository hosting highly optimized, pre-compiled **Java Runtime Environments (JRE)** specifically tailored for **OnyxLauncher**—a next-generation mobile Minecraft launcher for Android.

---

## 📌 Project Overview

Running modern Minecraft on mobile architectures requires fine-tuned Java environments. The **onyx-jre-releases** ecosystem provides automated binaries built with Android NDK toolchains, targeting specific hardware constraints to squeeze every drop of performance out of mobile SoCs (Snapdragon, Dimensity, Exynos).

### 🚀 Key Enhancements
* **Android OS Native Optimization:** Custom patches applied to threads management and low-level memory allocation.
* **Architecture Agnostic:** Optimized builds for both standard `ARM64 (aarch64)` and legacy `ARMv7` devices.
* **Graphics Translation Compatibility:** Fully compatible with modern mobile graphics wrappers and renderers (`Vulkan`, `Holy Light`, `Glean`, and `Gl4es`).
* **Thermal & Battery Efficiency:** Compiled with specific compiler flags to reduce overhead, preventing thermal throttling during intense rendering.

---

## 📂 Compatibility Matrix

OnyxLauncher must dynamically map the user's selected Minecraft version to the corresponding target JRE version:

| Java Version | Target Architecture | Supported Minecraft Range | Notes & Recommendations |
| :---: | :---: | :---: | :--- |
| **Java 8** | `arm64-v8a` / `armeabi-v7a` | `1.7.10` – `1.16.5` | Highly stable. Recommended for classic versions and legacy modpacks (Forge/Fabric). |
| **Java 16** | `arm64-v8a` | `1.17` – `1.17.1` | Transitional runtime required specifically for the Caves & Cliffs Update (Part 1). |
| **Java 17** | `arm64-v8a` | `1.18` – `1.20.4` | Modern baseline. Includes enhanced garbage collection profiles suitable for mid-range devices. |
| **Java 21** | `arm64-v8a` | `1.20.5` + (Latest) | Current LTS standard. Required for all recent vanilla versions, snapshots, and modern modding APIs. |

---

## ⚙️ JRE Package Structure

Releases are distributed as compressed archives (`.tar.gz` / `.zip`). Once extracted by the launcher into the internal app storage, the runtime must mirror the layout below:

```text
onyx-jre-root/
├── bin/
│   ├── java          <-- Main executable binary
│   └── keytool
├── lib/
│   ├── server/
│   │   └── libjvm.so <-- Core Java Virtual Machine library
│   └── ... (auxiliary runtime dependencies)
└── release           <-- Release metadata file

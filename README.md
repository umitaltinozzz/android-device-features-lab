# Android Device Features Lab

**Android Java coursework project demonstrating Bluetooth, Wi-Fi, and camera/video feature screens.**

[![Android](https://img.shields.io/badge/Android-Java-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Gradle](https://img.shields.io/badge/Gradle-Kotlin_DSL-02303A?style=for-the-badge&logo=gradle&logoColor=white)](https://gradle.org/)
[![Java](https://img.shields.io/badge/Java-8-007396?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Coursework-blue?style=for-the-badge)]()

---

## Overview

Android Device Features Lab is a small native Android project built for a mobile programming assignment. It demonstrates navigation between feature screens and basic usage of Bluetooth, Wi-Fi, camera photo capture, and video capture APIs.

## Features

- Main menu with navigation to Bluetooth, Wi-Fi, and camera screens
- Bluetooth enable/disable, discoverable mode, and paired-device listing flow
- Wi-Fi toggle screen
- Camera photo capture preview
- Video capture and playback preview
- Java-based Android activity structure

## Project Status

Completed coursework project. The repository is kept public as a portfolio reference for basic Android Java device API usage.

## Tech Stack

| Layer | Technology |
|---|---|
| Platform | Android |
| Language | Java |
| Build | Gradle Kotlin DSL |
| UI | XML layouts, AppCompat, Material Components |

## Local Development

Open the project in Android Studio and run the `app` configuration on an emulator or physical Android device.

Command-line build:

```bash
./gradlew assembleDebug
```

## Notes

Some Android device APIs, especially Bluetooth and Wi-Fi state changes, may behave differently depending on Android version, permissions, and device manufacturer restrictions.

## License

MIT License. See [LICENSE](LICENSE).

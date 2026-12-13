<div align="center">
  <img src="assets/logo.png" alt="Cyber-Hygiene logo" width="180" />

  # Cyber-Hygiene

  **A personal cybersecurity companion for understanding and improving your digital hygiene.**

  [![License: MIT](https://img.shields.io/badge/License-MIT-6C63FF.svg)](LICENSE)
  [![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
  [![Platform: Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](#supported-platforms)

  [Features](#features) • [Getting Started](#getting-started) • [Usage](#usage) • [Contributing](CONTRIBUTING.md) • [Security](SECURITY.md)
</div>

> [!IMPORTANT]
> Cyber-Hygiene is a local security-awareness tool. Its results are indicative, not a substitute for an antivirus, a professional security audit, or malware-removal software.

## Overview

Cyber-Hygiene provides a simple dashboard for reviewing your device's security posture. It calculates a hygiene score, highlights potentially suspicious installed applications, and gives quick access to practical security tools.

## Features

| Tool | Description |
| --- | --- |
| **Hygiene audit** | Runs an on-device check of installed applications and generates a score with improvement advice. |
| **Spyware hunter** | Lists installed apps and flags applications matching the built-in suspicious-app rules. |
| **Permission audit** | Opens links to installed applications so permissions can be reviewed in Android system settings. |
| **Data breach check** | Demonstrates breach-check behavior with local, simulated results. |
| **Password generator** | Creates configurable passwords with uppercase letters, numbers, symbols, and clipboard copy support. |
| **Theme settings** | Supports light and dark application themes. |

## Supported Platforms

The codebase includes generated Flutter runners for Android, iOS, Linux, macOS, and Windows. Android features that inspect installed applications and open app settings are implemented with `device_apps`; these experiences require Android or compatible platform support and have not necessarily been validated on every desktop and iOS target.

The breach checker is currently a demonstration: only `pwned@test.com` is treated as a breach example, and no email address is sent to a third-party breach service.

## Screenshots

Screenshots are welcome contributions. Add app captures to `docs/screenshots/` and update this section with links for a richer project preview.

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) 3.10 or newer
- Dart SDK (included with Flutter)
- Android Studio or a configured Android emulator/device for Android features
- Git

Verify your environment:

```bash
flutter --version
flutter doctor
```

### Installation

```bash
git clone https://github.com/Maliseni1/Cyber-Hygiene.git
cd Cyber-Hygiene
flutter pub get
flutter run
```

To launch on a specific connected device:

```bash
flutter devices
flutter run -d <device-id>
```

## Usage

1. Open the app and choose **START AUDIT**.
2. Review the hygiene score and improvement advice.
3. Use **Spyware Hunter** to inspect installed applications.
4. Use **Permission Audit** to open Android app settings and review permissions.
5. Generate a password, adjust its options, and copy it with the clipboard button.
6. Test the breach-check demo using `pwned@test.com` or enter another valid email for the safe demo result.

## Development

### Analyze and test

```bash
flutter analyze
flutter test
```

### Run a platform build

```bash
flutter build apk --release
flutter build appbundle --release
```

For other targets, use the relevant Flutter build command, for example `flutter build linux`, `flutter build windows`, or `flutter build web`.

## Project Structure

```text
lib/
├── main.dart                 # Application entry point and themes
├── models/                   # Domain models
├── screens/                  # Dashboard and feature screens
├── services/                 # Scanning, storage, and update services
├── utils/                    # Shared constants and theme management
└── widgets/                  # Reusable UI components
```

## Privacy

Cyber-Hygiene uses shared preferences for local application data and performs no real-time breach lookup in the current implementation. Before distributing or modifying the app, review platform permissions and every network or device API you enable.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a change, and open an issue for major features or architectural changes.

## Security

If you discover a vulnerability, please follow the responsible disclosure process in [SECURITY.md](SECURITY.md). Do not publish sensitive details in a public issue.

## License

This project is licensed under the [MIT License](LICENSE). Copyright © 2025 Maliseni Chavula.
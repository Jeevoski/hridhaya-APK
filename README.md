# HridHaya APK

## Project Overview
HridHaya is a healthcare hackathon prototype mobile application focused on emergency-first workflows, patient support utilities, and practical on-device experience for rapid demo scenarios.

This repository is dedicated to distributable Android build artifacts (APK) and deployment notes.

## Tech Stack & Tools
- Flutter (Dart)
- Android Gradle Tooling (via Flutter build pipeline)
- VS Code
- Git and GitHub
- PowerShell (build/release automation)

## Repository Structure
- `releases/hridhaya-v1.0.0-release.apk` - Signed release APK generated from Flutter build pipeline.

## Installation / Setup Instructions
### Option 1: Install directly from this repository release artifact
1. Download `releases/hridhaya-v1.0.0-release.apk`.
2. Transfer it to your Android device.
3. Enable installation from unknown sources (if prompted).
4. Open the APK and complete installation.

### Option 2: Build from source project
1. Clone the source app repository/project.
2. Install Flutter SDK and Android toolchain.
3. Run:
   ```bash
   flutter pub get
   flutter build apk --release
   ```
4. Use output APK at:
   `build/app/outputs/flutter-apk/app-release.apk`

## Features
- Emergency-flow oriented UX for quick action scenarios
- Healthcare-focused prototype module structure
- Cross-platform Flutter foundation for fast iteration
- Production-style Android release build output

## Technical Workflow
1. Source code prepared in Flutter project workspace.
2. Dependencies resolved with `flutter pub get`.
3. Release binary generated with `flutter build apk --release`.
4. APK copied into this repository under `releases/`.
5. Versioned artifacts committed and pushed to GitHub for distribution.

## Notes
- This is a prototype build intended for hackathon demonstration.
- Future iterations may include CI/CD-based automated APK generation and semantic versioning for artifacts.

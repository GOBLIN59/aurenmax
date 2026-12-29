# AurenMax

A Flutter app for Android that helps you build a skincare routine and compare progress photos over time. The main workflow runs on the device, so you can use it without creating a social profile or uploading photos to a server.

## A typical week

1. **Set a routine.** Choose habits during onboarding, open the daily plan and set reminders for tasks you tend to forget.
2. **Take a reference photo.** Follow the framing guide. The app checks the camera input and lets you retry before saving.
3. **Track consistency.** Check off daily habits and see how completed tasks contribute to your rank.
4. **Compare progress.** Take a follow-up photo under similar lighting and compare it with the first one. Changes in light, angle and expression can affect the result.

The scan report offers visual observations and styling suggestions. It cannot diagnose a skin condition. Community and premium screens are previews. This build does not provide a live social network or process payments.

## How it works

| Component | Responsibility |
| --- | --- |
| Flutter, Dart and Riverpod | Screens, state and daily routines |
| CameraX and ML Kit | Guided capture and on-device face detection |
| Drift and secure storage | Local records and key management for encrypted data |
| Local notifications | Scheduled habit reminders |

Start in [lib/features](lib/features) for user flows, [lib/core/database](lib/core/database) for persistence and [android/app](android/app) for camera integration. The optional AI tools are separate from the basic tracking workflow.

## Run the internal build

Use a Flutter SDK with Dart 3.13.5 or a compatible newer 3.x release, JDK 17 and Android SDK 37. Select an Android device with a camera. The internal flavor uses a separate application ID and debug signing.

```sh
flutter doctor
flutter pub get
flutter gen-l10n
flutter run --flavor internal
```

## Check changes

```sh
flutter analyze
flutter test
flutter build apk --flavor internal --debug
```

Test camera permissions, retries and reminders on a physical device. Use sample data in shared reports. Never commit photos, database exports, signing keys or local configuration. Production signing is intentionally separate from the internal build.

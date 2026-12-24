# HamChess

A free chess app for Android and iOS, built with Flutter. Glass interface, 407 bots, coaches, game review, daily puzzles, a local account with rewards, first-launch onboarding and a built-in update check.

Version: 1.9.0 (build 14). Package: `com.hamchess.hamchess`. Min Android 8.0 (API 26), target API 36.

## Download

| File | Size | SHA-256 |
| --- | --- | --- |
| `HamChess-1.9.0-arm64-v8a.apk` | 58,479,111 bytes | `51864ea8130f804c99a3e9451e1c86e0c2baa8981a9a4c67e236671727a658f1` |
| `HamChess-1.9.0-armeabi-v7a.apk` | 55,027,417 bytes | `d62acadb9cba2853d5eb6028b87e29a2b5f3023c8e314bdaa697a4f99f00b011` |

## What is in 1.9.0

- Removed Diddy and Epstein bots.
- New Witty Alien bot with an animated head and bundled voice clips; new Mittens? bot from the reference GIF.
- First-launch welcome screen: link Chess.com and Lichess by public username, or skip. No password is ever asked.
- Custom profile photos and linked Chess.com profile sync.
- Coconut SMP Discord banner on Home.
- Settings > About > Check for updates reads this repository's latest GitHub release.
- The cheat function is removed. Pepito still uses a generated avatar until his real photo is added.

## Not completed yet

- Take Take Take piece set and sounds: no piece or sound files were in the References repository.
- "E.T." victory song: copyrighted music, no licensed asset.
- Real online multiplayer: needs a real-time backend account and keys.
- Learn section, coach intelligence upgrades, game review speed work and the full glass redesign.

## Build

Requires Flutter 3.50.x (Dart 3.14), JDK 17, Android SDK platform 36 + build-tools 36, NDK 28.2.13676358, CMake 3.22.1.

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release --split-per-abi --target-platform android-arm,android-arm64
```

See `docs/PUBLISHING.md` for how to push the source and publish a release.

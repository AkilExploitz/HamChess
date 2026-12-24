# HamChess

A free chess app for Android and iOS, built with Flutter. Glass interface, 407 bots, coaches, game review, daily puzzles, a local account with rewards, first-launch onboarding and a built-in update check.

Version: 1.9.0 (build 15). Package: `com.hamchess.hamchess`. Min Android 8.0 (API 26), target API 36.

**This repository holds docs only right now.** It has `LICENSE`, this short `README.md` and `docs/PUBLISHING.md`. The source code and the full docs are not pushed yet. See `docs/PUBLISHING.md` for the commands to push the source and to publish a release. The build machine has no git credentials for this account, so it cannot push.

## Download

| File | Size | SHA-256 |
| --- | --- | --- |
| `HamChess-1.9.0-arm64-v8a.apk` | 59,243,551 bytes | `e6035f29ff874d0ba8b17f3b80392a93749327bf7c0008479883203cfaa96076` |
| `HamChess-1.9.0-armeabi-v7a.apk` | 55,791,857 bytes | `12474fe03dc8817635b8f47936cb46e9b4b39d2c998f7f5b7f8250bc6d6feb28` |

- Split APK version codes: arm64 = 2015, arm32 = 1015.
- The APKs are signed with the debug key from the Flutter template. This is fine for sideloading.
- No release is published yet, so the APKs are not on this repository. Settings > About > Check for updates reports that no releases exist until one is published.

## What is in 1.9.0

- Removed the Diddy and Epstein bots.
- New Witty Alien bot with an animated head. All 52 bundled `alien_*.mp3` clips were made again with the Witty Alien Fish Audio model `993ca5783023414db241a43dc384d07b` (public community model, `licensed: false`). The clips are valid MP3 files but were not heard here.
- New Mittens? bot from the reference GIF.
- First-launch welcome screen: link Chess.com and Lichess by public username, or skip. No password is ever asked.
- Custom profile photos and linked Chess.com profile sync.
- Coconut SMP Discord banner on Home.
- Settings > About > Check for updates reads this repository's latest GitHub release.
- The cheat function is removed. Pepito still uses a generated avatar until his real photo is added.

Full notes, checks and the file list are in `docs/CHANGELOG.md` and the long `README.md` in the local project. They travel with the source push.

## Not completed yet

- Take Take Take piece set and sounds: no piece or sound files were in the References repository.
- "E.T." victory song: copyrighted music, no licensed asset.
- Real online multiplayer: needs a real-time backend account and keys.
- Learn section, coach intelligence upgrades, game review speed work and the full glass redesign.
- Source code push and the first GitHub release.

## Build

Requires Flutter 3.50.x (Dart 3.14), JDK 17, Android SDK platform 36 + build-tools 36, NDK 28.2.13676358, CMake 3.22.1.

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release --split-per-abi --target-platform android-arm,android-arm64
```

See `docs/PUBLISHING.md` for how to push the source and publish a release.

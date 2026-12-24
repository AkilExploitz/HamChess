# Publishing HamChess to GitHub

Repository: https://github.com/AkilExploitz/HamChess

## What the repository holds now

The repository was created on 2026-12-24. It holds docs only:

- `LICENSE` (GNU GPL v3)
- `README.md` (the short version, with the current APK sizes and hashes)
- `docs/PUBLISHING.md` (this file)

The source code (`lib/`, `assets/`, `android/`, `ios/`, `test/`, `scripts_build/`, `tools/`, `shaders/`, `pubspec.yaml`, `pubspec.lock`) is **not pushed there yet**. The build machine has no git credentials for the GitHub account, so it cannot push. The local project folder is the source of truth. The local `README.md` and `docs/PUBLISHING.md` state the same repository contents and APK hashes as the repository copies.

These local docs are not in the repository yet because they come with the source push:

- `README.md` (the full version)
- `docs/CHANGELOG.md`
- `docs/IOS_BUILD.md`
- `docs/BOT_LIST.md`
- `docs/BOT_ARCHIVE_REPORT.md`
- `docs/REFERENCE_REVIEW.md`

Do not add `build/`, `dist/`, `.dart_tool/`, `.env` files, API keys or `FISH_AUDIO_API_KEY` to git. The `.gitignore` already excludes `build/`, `.dart_tool/` and key files. The release APKs belong in a GitHub Release, not in the source tree.

## Push the full source

Run these commands in the project folder on your computer:

```bash
git init
git add .
git commit -m "HamChess v1.9.0"
git branch -M main
git remote add origin https://github.com/AkilExploitz/HamChess.git
git pull --rebase origin main
git push -u origin main
```

The `git pull --rebase origin main` step keeps the docs commit that is already on GitHub. Resolve any doc conflict in favour of the local files, which are newer. Use a GitHub personal access token or the GitHub CLI (`gh auth login`) when git asks for a password.

## Publish a release (needed for the in-app update check)

The app reads `https://api.github.com/repos/AkilExploitz/HamChess/releases/latest`.

1. Open https://github.com/AkilExploitz/HamChess/releases/new.
2. Tag: `v1.9.0` (the app reads the numbers from the tag).
3. Title: `HamChess 1.9.0`.
4. Paste the 1.9.0 notes from `docs/CHANGELOG.md`.
5. Attach `dist/HamChess-1.9.0-arm64-v8a.apk` and `dist/HamChess-1.9.0-armeabi-v7a.apk`.
6. Publish the release.

The sizes and SHA-256 hashes of the current APKs are in `README.md` and `docs/CHANGELOG.md`. Check the hashes before upload.

Until a release is published, Settings > About > Check for updates says that no releases exist yet.

## Required secrets and services

- **Fish Audio** (optional live coach voice and live bot voice): the user enters the key in Settings; it is kept in the device secure store. Nothing is bundled. To regenerate bundled clips on the build machine, save `FISH_AUDIO_API_KEY` in project Secrets and run `python3 scripts_build/fetch_fish_voices.py --voices <voice> [--force]`.
- **Claude API** (optional moves for the Claude bots): the user enters the key in Settings; Stockfish plays when no key is set or a call fails.
- **Online multiplayer**: not implemented. It needs a real-time backend account, keys and server-side move validation. See the project report.

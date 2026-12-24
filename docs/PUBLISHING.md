# Publishing HamChess

## Push the full source

```bash
git init
git add .
git commit -m "HamChess v1.9.0"
git branch -M main
git remote add origin https://github.com/AkilExploitz/HamChess.git
git push -u origin main
```

Use a GitHub personal access token or `gh auth login`. Never commit API keys or `.env` files.

## Publish a release (needed for the in-app update check)

The app reads `https://api.github.com/repos/AkilExploitz/HamChess/releases/latest`.

1. Open https://github.com/AkilExploitz/HamChess/releases/new.
2. Tag `v1.9.0`. Title `HamChess 1.9.0`.
3. Paste the 1.9.0 notes.
4. Attach both 1.9.0 split APKs.
5. Publish.

Until a release exists, Check for updates reports that no releases are published yet.

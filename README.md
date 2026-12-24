# Notes

<p align="center">
  <img src="app_icon.png" width="120" alt="Notes app icon">
</p>

A minimal notes/brainstorm app. Jot an idea, mark it done, delete it. No structure, no accounts.

## Features

- Free-form idea input
- Mark done / undo done, delete items
- Data saved in browser `localStorage`
- Dark theme, responsive
- Android APK via WebView wrapper (full-screen, immersive)

## Tech

- Vanilla HTML / CSS / JavaScript — single `assets/index.html`
- Android: WebView (`com.brainstorm.ide`), minSdk 24, targetSdk 35

## Run

- Web: open `index.html` in a browser, or deploy via GitHub Pages.
- Android: `gradle :app:assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`.

## Deploy (GitHub Pages)

`.github/workflows/pages.yml` — auto-deploys on push to `main`.

## Architecture

```mermaid
flowchart LR
  A[assets/index.html] --> B[localStorage<br>key: brainstormIde]
  B --> C[render list<br>done / undo / delete]
  C --> D[add / mark done / delete]
  D --> B
  E[WebView MainActivity] --> A
  F[.github/workflows/pages.yml] --> G[GitHub Pages]
```

- `assets/index.html` — the only web asset; markup + CSS + JS.
- Data (items + done flag) in `localStorage` key `brainstormIde`.
- Android app is a full-screen WebView shell around the same file.

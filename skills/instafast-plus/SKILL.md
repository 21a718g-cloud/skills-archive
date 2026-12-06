---
name: instafast-plus
description: Rust desktop client for Instagram with per-account browser sessions and an encrypted SQLCipher vault. Use when Instagram on desktop with privacy features (Ghost Mode, anti-delete DMs, media downloads) is wanted.
---

# InstaFast Plus

Rust desktop client for Instagram. Per-account browser sessions (WebKitGTK 6.0 on Linux, WebView2 on Windows, WKWebView on macOS) with an encrypted SQLCipher vault.

- Upstream: https://github.com/lucasapolinarioo/instafast-plus (MIT)
- Fork: https://github.com/21a718g-cloud/instafast-plus (forked 6 Dec 2026)

## Features
- Ghost Mode: blocks story-seen, DM read receipts, typing and presence signals; manual double-check mark-as-read
- Direct Anti-Delete: archives incoming DMs and media in the encrypted vault so unsent messages stay visible; view-once capture
- Inline media and full-carousel downloads, story audio muxing via ffmpeg, long-press HD profile pictures
- Unfollow Tracker with paced batch unfollowing; block vs deleted account checker
- Ctrl/Cmd+K live profile search, inline translation, per-account proxy and session isolation
- App Lock / per-chat lock; encrypted .ifbackup export/import (AES-256-GCM)

## Install and run
- Linux: download instafast-plus-v0.1.0-linux-x86_64.tar.gz from Releases, extract, run ./instafast-plus (needs gtk4, webkitgtk-6.0, GStreamer plugins; ffmpeg optional)
- Windows/macOS: download the ZIP from Releases (Windows needs the WebView2 runtime)
- Arch Linux: AUR packaging under packaging/aur/instafast-plus-bin (`makepkg -si`)
- From source: cargo build --release --locked (Rust 1.98+)

## CLI options
- `--demo`: offline interactive sandbox
- `--account <ID>`: launch with a specific isolated profile
- `--safe-mode`: disable Linux WebView mods
- `--disable-dmabuf`, `--reset-lock`

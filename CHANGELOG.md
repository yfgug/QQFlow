# Changelog

All notable changes to QQFlow are documented here.

## [Unreleased]

- Added MIT license.
- Documented the known limitation where QQ installed outside the C: drive, or
  chat data outside the default Documents folder, may not be detected
  ([#1](https://github.com/yfgug/QQFlow/issues/1)). Custom install/data path
  support is planned.

## [1.1.5] - 2026-05-24

First public release. A Rust rewrite (Tauri 2 + React + Rust) of the original
Electron + Python version. All data is processed locally; nothing is uploaded.

### Added

- Automatic SQLCipher key extraction via the Windows Debug API.
- Scanning of local QQ NT account databases.
- Chat database decryption with streaming copy and disk cache
  (handles 190 MB+ databases).
- Export of group and private chats to TXT and CSV, with selective export.
- Chat analysis: group/contact lists, 24h distribution, message-type charts,
  member rankings, frequent phrases, and search filtering.
- Per-account key persistence, so keys do not need to be re-extracted.
- Light/dark theme switching.
- Windows installers (MSI / NSIS) via the Tauri CLI, ~10 MB package size.

# Privacy

What Pawse stores on your device, what it never sends, and how the source code and app configuration back up the no-network claim.

## Summary

Pawse does not use the network. It has no accounts, no analytics and no telemetry. Everything it stores stays in one folder on your computer.

## What is stored locally

- `settings.json`, your settings.
- `moods.jsonl`, a timestamp and one of `happy`, `meh` or `skipped` for each finished break.
- Optional `dogclips/` you add yourself.

Paths are listed in [Configuration](configuration.md).

## What the code shows

These points were checked against the source in the repository:

- The Rust dependencies are `tauri`, `tauri-plugin-single-instance`, `tauri-plugin-autostart`, `serde`, `serde_json`, `chrono` and, on macOS only, `objc2`. There is no HTTP client crate and no Tauri HTTP plugin.
- The window capability file grants only core defaults plus closing, showing and focusing windows.
- The content security policy in `src-tauri/tauri.conf.json` limits `connect-src` to Tauri's internal IPC (`ipc:` and `http://ipc.localhost`) and allows scripts only from the app itself.
- The UI scripts contain no `fetch`, `XMLHttpRequest` or remote URLs. The three.js library is bundled in `ui/vendor/`, and sounds are synthesized in the app.
- Reading and writing files happens only in the config folder.

Other side effects: if you turn on **Launch at login**, the app registers itself with the operating system's login mechanism. The operating system itself may do its own checks when you first open an unsigned download; that is not Pawse.

## What Pawse does not collect

Names, email addresses, usage statistics, crash reports, screen contents, keystrokes or locations. The break window swallows keystrokes so they do not reach other apps, but it stores none of them.

## Deleting your data

Delete the config folder. With Homebrew, `brew uninstall --zap --cask pawse` removes it.

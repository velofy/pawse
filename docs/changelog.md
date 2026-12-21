# Changelog

Release history for Pawse from v0.2.0 to v0.2.6, taken from the GitHub release notes, with dates and the notable change in each version.

Full notes and downloads are at https://github.com/velofy/pawse/releases.

## v0.2.6 (2026-09-30)

A documentation and metadata release. The app is the same as v0.2.5.

- Documentation moved to https://velofy.co/pawse/. The old GitHub Pages site forwards there.
- README: the Homebrew tap is now `velofy/tap`, and the multi-monitor claim was corrected to primary display only.
- Package metadata points at the new docs and at github.com/velofy/pawse.
- Added `CHANGELOG.md` to the repository.
- The release workflow text now names the right dog and gives the current macOS first-launch steps.
- Assets: `Pawse_0.2.6_universal.dmg` and `Pawse_0.2.6_x64-setup.exe`, ad-hoc signed only and not notarised.
- The Homebrew cask was updated to 0.2.6 and no longer sets a Catalina minimum, which current Homebrew rejects.

## v0.2.5 (2026-07-07)

- macOS no longer reports the app as "damaged" for browser downloads: the app bundle is now ad-hoc signed. Older downloads can use Homebrew or `xattr -cr /Applications/Pawse.app`.
- A break takes over the primary display only, as one window. This removes stacked bubbles and a black overlay seen on a second monitor.
- The Control Panel hides during a break and returns afterwards.
- Assets: universal DMG and Windows x64 setup `.exe`.

## v0.2.4 (2026-07-07)

- Fixed the dog appearing to zoom in and be cropped. The source footage had a slow camera push-in, so the clips were rebuilt from frames where the dog keeps a constant size.

## v0.2.3 (2026-07-07)

- Removed the dog bob and zoom.
- The Control Panel opens on launch and from the menu bar (Open Control Panel).

## v0.2.2 (2026-07-07)

- Fixed the dog being clipped at the bottom during the idle bob.
- Shrank the thought box, countdown ring and dots in the app.

## v0.2.1 (2026-07-06)

- New dog: a real pomeranian (CC BY footage, matted to transparent video), with a livelier idle.

## v0.2.0 (2026-07-06)

- First release, with a golden retriever as the real-dog footage and a procedural 3D dog as fallback.
- Translucent break overlay with a thought bubble, custom intervals or fixed daily times, an ESC-hold escape, and a local-only mood log.

# Pawse

Pawse is a Tauri desktop app that interrupts your work with a pomeranian, a short countdown, and one question, on a schedule you choose.

Pawse is a break reminder for macOS and Windows. It lives in the menu bar or system tray. On your schedule, a pomeranian named Biscuit (you can rename him) covers your primary display, shows a message, and counts down a short break. When the countdown ends he asks "are you happy?", reacts to your answer, and leaves.

The dog is real footage of a pomeranian with the background removed, played as transparent video. A procedural 3D dog is built in as an alternative. Both are described in [Using Pawse](using-pawse.md).

## Who it is for

People who sit for hours and forget to stand up. There is no account, no sync and no dashboard. It is a timer with a dog.

## A minimal start

On macOS with Homebrew:

```sh
brew tap velofy/tap
brew trust velofy/tap
brew install --cask pawse
```

Open Pawse. The Control Panel opens on launch, and the first break arrives after 45 minutes (the default). To see a break immediately, click **Try a break now** in the Control Panel, or choose **Take a break now** from the tray menu.

Other install routes are in [Installation](installation.md).

## What it does

- Shows a break on a repeating interval (1 to 720 minutes) or at fixed times of day.
- Blocks the primary display for a countdown of 5 to 600 seconds (30 by default) and swallows keyboard input while it runs.
- Lets you skip by holding ESC, unless you turn that off ("hard mode").
- Asks whether you are happy afterwards and keeps a local mood log.
- Lets you change the messages, dog name, coat colour, sound, and dog style.
- Runs from the tray: take a break now, pause for one hour, resume, open the Control Panel, quit.

## What it does not do

- It has no network access. See [Privacy](privacy.md).
- It does not cover secondary monitors. Since v0.2.5 a break takes over the primary display only.
- It does not resist force-quit. It is a reminder, not a lock.
- It is not signed with a paid developer certificate, so first launch may show an OS warning. See [Installation](installation.md) and [Troubleshooting](troubleshooting.md).
- Only macOS and Windows installers are built. There is no Linux release.

## Where to go next

- [Installation](installation.md) for every install route.
- [First run](first-run.md) for what to expect when you first open it.
- [Using Pawse](using-pawse.md) for how a break works and what each setting does.
- [Configuration](configuration.md) for the settings file and its limits.
- [Custom dog](custom-dog.md) to put your own dog on screen.
- [Privacy](privacy.md), [Troubleshooting](troubleshooting.md), [Credits and licences](credits.md), [Changelog](changelog.md).

Source code: https://github.com/velofy/pawse (MIT).

## Pages

- [Installation](installation.md) — Install Pawse on macOS or Windows from Homebrew or a release download, or build it from source with Rust, Node.js and the Tauri toolchain.
- [First run](first-run.md) — What happens the first time you open Pawse: the Control Panel, the tray or menu bar icon, the default schedule, and the operating system prompts to expect.
- [Using Pawse](using-pawse.md) — How a Pawse break runs from arrival to leaving, how to skip one, what the tray and Control Panel offer, and what each setting does.
- [Configuration](configuration.md) — Where Pawse stores settings.json, the mood log and custom dog clips on macOS and Windows, with every setting key, its default and its allowed range.
- [Custom dog](custom-dog.md) — Replace the bundled pomeranian with your own dog by packing three transparent clips and dropping them in Pawse's config folder, or switch to the 3D dog.
- [Privacy](privacy.md) — What Pawse stores on your device, what it never sends, and how the source code and app configuration back up the no-network claim.
- [Troubleshooting](troubleshooting.md) — Fixes for the macOS damaged-app message, the Windows SmartScreen warning, and notes on the primary-display break window and skipping a break.
- [Credits and licences](credits.md) — Pawse is MIT licensed. This page gives the attribution for the bundled pomeranian footage and the licences of the icon, 3D dog, sounds and three.js.
- [Changelog](changelog.md) — Release history for Pawse from v0.2.0 to v0.2.6, taken from the GitHub release notes, with dates and the notable change in each version.

# Troubleshooting

Fixes for the macOS damaged-app message, the Windows SmartScreen warning, and notes on the primary-display break window and skipping a break.

## macOS says "Pawse is damaged and can't be opened"

This is Gatekeeper reacting to the quarantine flag on an app that is not notarized. The app is not actually damaged. Since v0.2.5 the bundle is ad-hoc signed, which avoids the message for most fresh downloads. If you still see it, for example on an older download, use one of these:

- Install with Homebrew, which removes the quarantine flag:

  ```sh
  brew tap velofy/tap
  brew trust velofy/tap
  brew install --cask pawse
  ```

- After moving Pawse to Applications, run this once in Terminal, then open it normally:

  ```sh
  xattr -cr /Applications/Pawse.app
  ```

- Or open System Settings, then Privacy and Security, scroll down and choose **Open Anyway**.

Earlier release notes also suggested right-click, then Open, on first launch.

## Windows says "Windows protected your PC"

The installer is not signed with a paid certificate. Choose **More info**, then **Run anyway**.

## The break only covers one screen

That is intended since v0.2.5. The break takes over the primary display only. Covering every monitor caused stray black overlays and stacked bubbles on secondary screens. An earlier README described all-monitor coverage, which no longer applies.

## I cannot get out of a break

Hold `ESC` for the configured time (3 seconds by default). If you disabled **Emergency escape**, edit or delete `settings.json` from another session, or force-quit Pawse from Activity Monitor or Task Manager. See [Configuration](configuration.md).

## Nothing happens after launch

Pawse runs from the tray or menu bar and has no Dock icon on macOS. The Control Panel opens on launch; if you closed it, choose **Open Control Panel** from the tray menu. A break also does not start while paused. The panel header shows "Paused until ...".

## My custom dog does not appear

All three files, `idle.mp4`, `happy.mp4` and `sad.mp4`, must be in the `dogclips/` folder. If one is missing Pawse uses the bundled clips. Also check that **Style** is not set to 3D. See [Custom dog](custom-dog.md).

If none of this helps, open an issue at https://github.com/velofy/pawse/issues.

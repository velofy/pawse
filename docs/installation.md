# Installation

Install Pawse on macOS or Windows from Homebrew or a release download, or build it from source with Rust, Node.js and the Tauri toolchain.

## Release downloads

Installers are attached to each release at https://github.com/velofy/pawse/releases. The release workflow builds two of them:

- **macOS**: `Pawse_x.y.z_universal.dmg`, one build for Intel and Apple Silicon. The bundle declares a minimum macOS of 10.15.
- **Windows**: `Pawse_x.y.z_x64-setup.exe`, an NSIS installer that installs for the current user only.

There is no Linux installer and no macOS-only or Windows-only portable archive.

Neither build is signed with a paid developer certificate. The macOS app bundle is ad-hoc signed (since v0.2.5), which stops the "damaged" error for most browser downloads. Windows may still show SmartScreen.

### macOS

1. Open the DMG and drag Pawse to Applications.
2. Open it. If macOS blocks it, see [Troubleshooting](troubleshooting.md).

### Windows

1. Run the `.exe` installer.
2. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**.

## Homebrew (macOS)

A cask named `pawse` exists in the `velofy/homebrew-tap` repository (https://github.com/velofy/homebrew-tap). It installs the universal DMG from the matching GitHub release and clears the download quarantine attribute for you, so no Gatekeeper warning appears.

```sh
brew tap velofy/tap
brew trust velofy/tap
brew install --cask pawse
```

The cask sets no minimum of its own beyond what Homebrew supports, which today is macOS 11 (Big Sur) or later. Uninstalling with `brew uninstall --cask pawse` quits the app; `brew uninstall --zap --cask pawse` also removes its settings folder and saved state.

## Build from source

You need [Rust](https://rustup.rs) and Node.js 20 or newer. The release workflow builds with Node 22 and stable Rust. Tauri 2 also needs its platform prerequisites (Xcode command line tools on macOS, the WebView2 runtime and MSVC build tools on Windows); see the Tauri documentation for your system.

```sh
git clone https://github.com/velofy/pawse
cd pawse
npm install
npm run dev     # run in development mode
npm run build   # build the installer for your OS
```

`npm run build` runs `tauri build`. Bundle targets are set to all in `src-tauri/tauri.conf.json`, so output depends on your operating system.

Run the Rust tests, which cover the schedule calculation:

```sh
cargo test --manifest-path src-tauri/Cargo.toml
```

On Linux the tests need the WebKitGTK development packages that the CI workflow installs (`libwebkit2gtk-4.1-dev`, `libappindicator3-dev`, `librsvg2-dev`, `patchelf`).

## Uninstall

Remove the app the usual way for your system. Settings and the mood log remain in the [configuration folder](configuration.md) unless you delete them or use the Homebrew zap option above.

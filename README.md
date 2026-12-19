# Arkerderacker Signer

SwiftUI (iOS 17+) IPA manager and sideloading utility with a red "liquid glass" theme.
Plug in your own zsign / ldid bridge via `Services/ZSignBridge.swift`.

## Get the IPA (no Mac needed)

1. Create a new **empty** repository on github.com (public repos get free macOS minutes; private repos use your monthly quota at a 10x multiplier for macOS).
2. Upload the contents of this folder to the repo root (drag and drop on the "Add file -> Upload files" page, or use git). The root must contain `project.yml`, `Config/`, `ArkerderackerSigner/` and the hidden `.github/` folder.
   - If you upload from a phone or browser and the hidden `.github` folder doesn't come along, create the file manually: Add file -> Create new file -> name it `.github/workflows/build-ipa.yml` and paste the workflow contents.
3. Open the **Actions** tab. If asked, click "I understand my workflows, go ahead and enable them".
4. The workflow runs automatically on every push to `main`/`master`. You can also run it manually: Actions -> "Build ArkerderackerSigner IPA" -> **Run workflow**.
5. Wait about 5-10 minutes for the green check.
6. Open the finished run and scroll to **Artifacts**. Download **ArkerderackerSigner-ipa** (a zip containing `ArkerderackerSigner.ipa`). Unzip it.
7. If the run fails, download the `build-log` artifact (or open the "Build" step) and read the first `error:` line.

## Install the unsigned IPA

The IPA is unsigned on purpose (`CODE_SIGNING_ALLOWED=NO`). Sign/install it with the tool you already use (your own certificate, AltStore, Sideloadly, etc.).

## Plug in zsign / ldid

1. Add your bridge sources to `ArkerderackerSigner/Bridge/` (create the folder).
2. Create `ArkerderackerSigner/Bridge/ArkerderackerSigner-Bridging-Header.h` importing your wrapper header.
3. In `project.yml`, uncomment `SWIFT_OBJC_BRIDGING_HEADER`.
4. In `ArkerderackerSignerApp.init()`, assign `ZSignBridge.shared.handler` (a full example is in the comment block at the top of `Services/ZSignBridge.swift`).

Until a handler is assigned, the "Signing with Cert" step stops with a clear message; every other step (unzip, Info.plist patch, icon swap, dylib/.deb injection, repackaging) works.

## Layout

```
project.yml                         XcodeGen spec (ZIPFoundation via SwiftPM)
Config/Info.plist
.github/workflows/build-ipa.yml     macos-latest build -> ArkerderackerSigner.ipa artifact
ArkerderackerSigner/
  ArkerderackerSignerApp.swift
  Theme/LiquidGlassModifiers.swift
  Models/        IPAItem, CertificateProfile, SigningModels
  ViewModels/    SignerViewModel, SettingsViewModel
  Views/         RootView, SignerView, AppCustomizeSheet, ImportURLSheet,
                 SigningProgressView, SettingsView, Components
  Services/      SigningEngineProtocol, DefaultSigningEngine, ZSignBridge,
                 IPAMetadataReader, IPADownloader, DebExtractor,
                 CertificateInspector, KeychainStore, AppPaths, FileTypes, ImageTools
```

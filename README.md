# AGO — Automatic Gate Opener (열어줘)

> A downloaded Mac app won't open? One drag and it's ready to launch.
>
> [한국어](README.ko.md) · [Releases](https://github.com/BoraSarang/AGO/releases) · [Website](https://borasarang.github.io/AGO/)

[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-black?logo=apple&logoColor=white)](https://github.com/BoraSarang/AGO)
[![Swift 6](https://img.shields.io/badge/Swift-6.0-F05138?logo=swift&logoColor=white)](https://github.com/BoraSarang/AGO)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-blue?logo=swift&logoColor=white)](https://github.com/BoraSarang/AGO)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

![AGO app window](site/images/ago-hero-en.png)

---

## Background

A `.app` downloaded from the internet (browser, messenger) carries the quarantine attribute
(`com.apple.quarantine`) and won't open directly. You have to go to System Settings →
Privacy &amp; Security and click "Open Anyway". AGO does that for you in a single drag.

## Use Cases

- Opening `.dmg` / `.pkg` / `.app` files that refuse to launch right after download or unzip
- Quickly clearing cases where the problem is the **quarantine flag**, not a damaged app
- Showing a warning for **tampered signatures** before allowing execution — never silently

## Usage

1. Drop an `.app` / `.dmg` / `.pkg` onto the AGO window, or press `⌘O` to pick it.
2. The pipeline runs automatically: inspect → unquarantine → verify → sign → assess.
   - `.dmg`: clear stamps → mount → extract inner `.app` (or `.pkg` fallback for installer DMGs) → hand off to the app/package pipeline
   - `.pkg`: clear stamps → `pkgutil` / `spctl -t install` checks → open the installer
3. After verification it asks **"Sign this app?"**. Signing grants the app your own developer identity; skipping continues the inspection.
4. The **Run button** becomes active based on the result. Press it yourself — there is no auto-launch.

On first launch the **Help sheet opens once** (seven sections: why it exists, the steps, what each file type does, ready vs. warning, what a warning means, what it never does, common problems). Close it and it stays closed; reopen anytime with `⌘/`, the drop-zone link, or the bottom bar.

## Message Reference

| Message | Meaning | Follow-up |
|---|---|---|
| `quarantine removed` | Quarantine flag cleared successfully | Continue as-is |
| `signature valid` + `Gatekeeper accepted` | All checks passed | Press Run |
| `tampering suspected: N files added/modified` | Files don't match the signature (e.g. dylib injection) | Read the red warning card → reinstall from the official source is recommended. To run anyway, tick the checkbox, then press Run |
| `development signature` | Signed with a development certificate, not for distribution. Not malware | Check the warning card → tick the checkbox, then press Run |
| `signing identity found` → `signed` | App signed with your own developer identity | Gatekeeper is still assessed separately. Check the warning card → tick the checkbox, then press Run |
| `Gatekeeper refused` | Assessment failed with tampering evidence | Warning card + checkbox after stamps are cleared — tick and run (Terminal delegate) |
| `failed to remove quarantine` | Permission problem (usually inside `/Applications`) | Move the app elsewhere (e.g. `~/Downloads`) and retry |

## Security Policy

- No anonymous re-signing (adhoc `codesign --force --sign -`) — it would overwrite tampering evidence
- Only **your own developer identity (Apple Development)** can be applied, always after your confirmation (v0.2.0+). Identities are auto-detected from the keychain; if none, you're guided to sign in to Xcode or can skip
- Pre-signing inspection results stay in the log and warning card, so signing never hides tampering evidence
- No automatic `sudo` escalation
- No launching without user confirmation
- `.pkg` is opened in the installer only — never re-signed

## Known Limitations

- **AGO does not make unsigned apps runnable automatically.** On arm64 macOS an app without a code signature is terminated at launch. AGO clears quarantine and inspects the signature, but signing is only done with your own developer identity after your confirmation.
- In 0.3.x the Run button is still enabled for unsigned apps. Pressing it may just let macOS terminate the app; v0.4.0 will show "Not signed — cannot run" and disable Run (`docs/plans/PLAN_v1.2_macos.md`).
- An Apple Development signature is not Gatekeeper approval. The confirmation checkbox is still required, and the green "Ready" state only appears for notarized Developer ID apps.
- Terminal-delegated launch requires macOS automation permission. If it is denied, allow AGO in `System Settings > Privacy & Security > Automation`, or use the direct-launch guidance in the log.
- AGO never applies an ad-hoc signature on your behalf.

## Install

1. Download `AGO-<version>-macos.dmg` from [Releases](https://github.com/BoraSarang/AGO/releases)
2. Open it and drag `AGO.app` to `/Applications`
3. If macOS blocks the first launch, click **`Done`**. Do not click `Move to Trash` — that deletes the app.
4. Go to System Settings → Privacy & Security → Security → **`Open Anyway`** → confirm `Open` → enter your administrator password
5. Launch the app again. macOS will not block it after this.

> On **macOS 14 or earlier**, skip steps 3–4 and **Control-click → Open** the app. macOS 15 Sequoia removed that shortcut, so the steps above are required.

| First-launch block | Privacy & Security |
| --- | --- |
| ![First-launch block](docs/images/first-launch-blocked.en.png) | ![Open Anyway](docs/images/open-anyway-settings.en.png) |

> AGO itself ships ad-hoc signed, so this one-time procedure applies to AGO too. When AGO helps with another app, it either handles it directly or walks you through the same steps, depending on that app's signature state.

## Build from Source

Requires: Xcode 26+, [xcodegen](https://github.com/yonaskolb/XcodeGen) (`brew install xcodegen`)

```bash
xcodegen generate
./build_and_run.sh build macos   # installs to ~/Applications/AGO.app
./build_and_run.sh test macos unit
./build_and_run.sh package macos # → dist/AGO-<version>-macos.dmg (override with VERSION=0.3.3)
```

> `Sources/AGO/Info.plist` is generated by xcodegen. Do not edit it directly —
> declare keys in `project.yml` under `info.properties`.

## Project Docs

- `docs/plans/PLAN_v1.0_macos.md` — specification
- `docs/DESIGN.md` — design (custom content + native chrome)
- `docs/TODO.md` — task list
- `docs/CHANGELOG.md` — changelog

## Author & Contact

- By BoRaSaRang (`leeborasarang@gmail.com`)
- Bugs &amp; questions: [Issues](https://github.com/BoraSarang/AGO/issues)

## License

MIT — see [LICENSE](LICENSE).

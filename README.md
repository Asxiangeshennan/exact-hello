# Exact Hello — Apple builds in the cloud

This repository is the `hello` app from [expo/exact](https://github.com/expo/exact)
plus a GitHub Actions workflow that builds it for **iOS** and **macOS** on a
GitHub-hosted Apple silicon macOS runner (`macos-26`, Xcode 26.6).

No Mac is needed locally: push a change (or run the workflow manually from the
Actions tab) and download the artifacts when the run finishes.

## What the workflow produces

| Artifact | Contents | Use |
| --- | --- | --- |
| `ios-ipa` | `Hello.ipa` (unsigned, `--profile app-drop`) | Upload to <https://appdrop.app/> to install on an iPhone |
| `macos-app` | `Hello-macos.zip` containing `Hello.app` (ad hoc signed, Apple silicon) | Unzip on a Mac, remove the quarantine flag, open it |

To install the macOS build on another Mac:

```sh
ditto -x -k Hello-macos.zip .
xattr -dr com.apple.quarantine Hello.app
open Hello.app
```

For an iOS build signed for your own iPhone, or a Developer ID signed and
notarized macOS release, add Apple signing secrets/certificates to the
workflow — see <https://exact.expo.dev/docs/modules/build-for-a-phone>.

## Pinned Exact revision

`EXACT_REF` in `.github/workflows/build-apple.yml` pins the expo/exact commit
used to build the CLI and the Apple host pack. It is the 2026-12-15 19:11 PST
revision: newer `main` requires the Xcode 27 / iOS 27 SDK, which the standard
`macos-26` runner does not provide yet. The workflow then applies
`.github/patches/exact-sdk-cancel-swift6.patch` (the Dec 21 upstream fix for a
Swift 6 data-race error that Xcode 26 reports). Update the pin and patches when
you move to a newer Exact.

## Local files

- `app.contract` — the UI (Hello world)
- `app.json` — app identity and host settings
- `data/` — the app's data source workspace

Built with [Exact](https://exact.expo.dev/docs) from Expo.

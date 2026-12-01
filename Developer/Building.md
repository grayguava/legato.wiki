# Building

## Debug and release

`assembleDebug` builds the app a developer runs. It installs under its own id, `com.grayguava.legato.debug`, so a debug build and a published release can sit on the same phone, and it reports version 0.0.1 so every release reads as newer. That is what makes the updater testable without publishing anything.

A debug build accepts a release apk and skips the signing comparison it cannot win, but Android still refuses to install a release-signed apk over it. The app reports that refusal as the signature error. It is expected, not a bug.

`assembleRelease` shrinks unused code and resources and renames nothing, because stream resolution reaches NewPipe, Rhino and Ktor by reflection. The rules are in `legato/app/proguard-rules.pro`.

## One apk per architecture

The app build splits by ABI. Each variant produces `arm64-v8a`, `armeabi-v7a`, `x86_64` and `universal`. `-PuniversalOnly=true` builds only the universal apk, which is what you want for a quick sideload or an emulator without ABI matching.

The Windows script renames what it copies, so `bin\debug\` holds `arm64-v8a.apk`, `armeabi-v7a.apk`, `x86_64.apk` and `universal.apk` — no build-type suffix.

## Signing

Release builds read the key from the environment:

- `LEGATO_KEYSTORE` — path to the keystore.
- `LEGATO_KEYSTORE_PASSWORD`
- `LEGATO_KEY_ALIAS`
- `LEGATO_KEY_PASSWORD`

Without them, `assembleRelease` falls back to the debug key. That apk installs, but it cannot update a published release, and a release apk cannot update it.

The key is not in the repository. CI decodes it from repository secrets in `.github/scripts/release/sign-env.sh`.

## The version

`version` at the root holds three numbers. The `versionCode` is derived from them: `major * 10000 + minor * 100 + patch`, so `1.1.0` is `10100`, and a later version is always a higher code. 0.0.0 is the development version, and the release workflow refuses it.

## Releasing

Bump `version` and push to `main`. `.github/workflows/release.yml` runs the unit tests, signs and builds, then leaves a **draft** release with `legato_<version>_<arch>.apk` next to one `<apk>.sha256` per asset. The release only becomes what `/releases/latest` serves when a person publishes the draft, and that endpoint is what the in-app updater reads.

`.github/scripts/release/assets.sh` collects and names the assets, and `verify-checksums.sh` checks them. Run the second one locally after a release build if you want to see what the updater will compare against.

# Installing and updating

## Which apk

Every release publishes four apks. They are the same app, built for different chips.

| File | Use it for |
| --- | --- |
| `legato_<version>_arm64-v8a.apk` | Most phones from around 2016 on. |
| `legato_<version>_armeabi-v7a.apk` | Older 32-bit phones. |
| `legato_<version>_x86_64.apk` | Emulators and Intel devices. |
| `legato_<version>_universal.apk` | Any device, when you are not sure. Larger. |

Installing over an older Legato updates it. Settings, likes, playlists, downloads and the cache stay.

## Checksums

Each apk has a `legato_<version>_<arch>.apk.sha256` beside it in the release, holding that apk's SHA-256 and nothing else.

On Linux or macOS:

```
sha256sum -c legato_1.1.0_arm64-v8a.apk.sha256
```

On Windows:

```
Get-FileHash -Algorithm SHA256 .\legato_1.1.0_arm64-v8a.apk
```

The app does the same check on anything it downloads, so this is only for files you fetched by hand.

## Updating from the app

Settings, About, Updates. The page shows the installed version and one action for the state it is in.

- **Check for updates** asks GitHub for the latest published release.
- **Download vX** fetches the apk for the phone's architecture, or the universal build when nothing matches. Bytes, a percentage and a bar show progress.
- **Install vX** hands the downloaded file to Android's package installer.
- **Clear APK cache** gives the downloaded file back and changes nothing else.

The startup switch on the same page runs a check when the app opens, at most every 15 minutes. A failed startup check stays silent; only a manual check puts an error on screen.

When a newer release is known, Home offers it once, with the size and what installing keeps. **Later** puts that version off; a newer one asks again. The account button on Home, Explore and Library wears a dot while an update is known, and **See update** opens the Updates page directly.

There is no separate update server and no manifest file. The GitHub release is the feed.

## What a download checks

The file streams into a `.part` file and is hashed as it arrives. It only takes the update's real name when all of these agree:

- the release's SHA-256 matches the bytes on disk;
- the package is the one the installed app expects;
- the version is newer than the installed one;
- the signing key matches the installed app.

A file that fails any of these is deleted, and the page says which check failed.

## Debug builds

A debug build installs as a separate app with package `com.grayguava.legato.debug`, so it can sit beside a release install. It reports version 0.0.1, so every published release looks newer and the whole flow can be walked without publishing a version.

A debug build accepts the release apk and skips the signing comparison it cannot win, but Android still refuses to install it over the debug build: the keys differ. That refusal is expected, and the app reports it as a signature mismatch.

## If Android blocks the install

Android asks for permission the first time. Allow **Install unknown apps** for the app you downloaded with, or for Legato itself when the download came from the updater.

If the install still fails, see [Troubleshooting](Troubleshooting).

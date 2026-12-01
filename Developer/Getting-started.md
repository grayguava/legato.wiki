# Getting started

## What you need

- JDK 17 or newer. The build compiles for Java 17.
- The Android SDK with platform 37, which the app compiles against. It runs on Android 8.0 (API 26) and up.
- Git, and a phone or an emulator with Android 8.0 or newer.

## Build and run

```
git clone https://github.com/grayguava/legato.git
cd legato
./gradlew :legato:app:assembleDebug
```

On Windows, the project has a script that builds the debug apks and copies them into `bin\debug\`:

```
.\.localscripts\buildDebug.bat
```

`bin\debug\arm64-v8a.apk` is the one for most phones. The other files are the same app for other architectures, plus a universal build. Install it with:

```
adb install bin\debug\arm64-v8a.apk
```

The first build downloads Gradle 8.11.1 and the dependencies, so it takes a few minutes. Later builds are incremental.

## The SDK path

The build finds the Android SDK through `ANDROID_HOME`, or through `local.properties` with `sdk.dir=` pointing at it. Gradle itself arrives with the wrapper; you do not install it.

## Where to look first

Ten modules. `app` is the shell: manifest, activity, widget. If you want to know what a listener sees, start in `ui`. The rest is what that screen is built on:

- `ui` — every screen, the settings pages and the navigation between them.
- `uicore` — the design system: glass and its materials, icons, shared components.
- `player` — the player's panes, queue, lyrics view and gestures.
- `audio` — the playback service, audio effects, the song cache and the stream resolver's output.
- `library` — local music, playlists, accounts, listening history.
- `source` — the YouTube Music catalogue, its requests and the cover sources.
- `lyrics` — fetching, syncing and romanizing lyrics.
- `settings` — the settings model, its defaults and how it is saved.
- `base` — the pieces everything else uses: logging, HTTP, update parsing.

Dependencies point one way, downward: `settings`, `source` and `base` sit at the bottom, `ui` and `player` near the top. A new dependency that points back up is the thing to avoid.

## A version of your own

The app's version comes from the `version` file at the root. To build a version without touching it, pass one in:

```
LEGATO_VERSION=1.0.5 ./gradlew :legato:app:assembleDebug
```

The Windows script takes the same override as `buildDebug.bat -Version 1.0.5`.

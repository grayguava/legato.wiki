A music player for the YouTube Music catalogue. No ads, no account required, no telemetry.

![The artist page, lyrics and player side by side](https://raw.githubusercontent.com/grayguava/legato/main/assets/mockups/main_demo.webp)

## Install

1. Open [Releases](https://github.com/grayguava/legato/releases).
2. Download `legato_<version>_arm64-v8a.apk` for most phones. Take `armeabi-v7a` for older 32-bit phones, `x86_64` for emulators, or `universal` if you are not sure.
3. Open the file and let Android install it.

[Installing and updating](Installing-and-Updates) covers the other apks, checksums and the updater built into the app.

## Using it

| You want | Go to |
| --- | --- |
| Your likes, playlists and recent music | Library, in the bottom dock |
| Moods, genres, charts and new releases | Home |
| Search the catalogue | The search button beside the dock, or in the rail on wide screens |
| A setting | Settings, then the search box under the title |
| The player | Pull the mini player up |
| Your profile or a Google account | The account button on Home or Library |
| A newer version of the app | Settings, About, Updates |

## Home and Library

Home carries **Find your mood**, your top artists, new albums and singles, genres and charts; **Show all** on a row opens the rest. Browsing lives there now, so there is no separate Explore tab.

Library holds your own music. Plain rows under the title lead to **Replay**, **On this phone**, **Cached songs** and **Downloaded songs**; below the second line are playlists — **New playlist** first, then the pink **Liked Music** card, then yours — shown as cards or rows, switched by the **Grid** / **List** control beside the heading.

A song joins a playlist from its own menu (**Add to playlist**); there is no in-playlist add-songs browser. **New playlist** can also **Import**: paste a YouTube Music playlist link and a copy is made on this phone, songs in order, opened for you. A playlist that lives only here has no share entry until it is on YouTube Music.

Downloads live in Library too: keep a song from its menu or a whole playlist from its page, and it plays with no connection. **Settings, Audio quality** sets the quality per network and how many songs fetch together; a playlist's download button pauses and resumes the lot.

**Liked Music** is one page. Signed in, **Local** and **YouTube Music** switch between this phone's likes and the account's, and **Sync to YouTube Music** moves a like across once the account has it. With sync off, each tab keeps its own list: turning it off never copies the account's likes into Local, and songs from local files never leave Local.

## Building it

Legato is GPL-3.0 and builds with Gradle. [CONTRIBUTING.md](https://github.com/grayguava/legato/blob/main/CONTRIBUTING.md) has the setup, the tests and the commit rules; [docs/](https://github.com/grayguava/legato/tree/main/docs) has the module layout and the release process.

## Help

Start with [Troubleshooting](Troubleshooting). If that does not cover it, open an issue on [GitHub](https://github.com/grayguava/legato/issues) and attach the log from Settings, About, Export diagnostics.

## License

GPL-3.0. Legato is not affiliated with or endorsed by YouTube, Google or any artist or label.

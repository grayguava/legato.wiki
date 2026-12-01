# Privacy and FAQ

## Privacy

No ads, no account required, no telemetry. Legato ships no analytics SDK, no crash reporter and no usage counter, and there is no switch that turns one on later. Nothing about your listening is collected, and there is no Legato server in the path.

Signing in is optional and only reaches your own likes and playlists. Streams and artwork come from the catalogue, so that traffic is between you and YouTube, as with any player.

What leaves the phone, and only when it needs to:

- Streaming audio, artwork and catalogue answers from YouTube and the lyric and cover providers you have enabled.
- A request to `api.github.com` when the app checks for a release, and a download from GitHub when you accept one.
- Nothing else.

The local profile, settings, history and caches stay in the app's own storage. The updater checks the downloaded apk against the release's SHA-256, its package name, its version and the signing key before Android is asked to install it.

## Permissions

| Permission | Why |
| --- | --- |
| Internet, network state | Streaming, lyrics, artwork, the service check and the updater. |
| Foreground service, media playback, notifications, wake lock | Playing in the background with a media notification. |
| Read audio, read external storage (Android 12 and older) | The local music library. |
| Write settings | Setting a ringtone. |
| Request ignore battery optimizations | Opening Android's battery screen so playback survives aggressive power saving. |
| Vibrate | Haptics. |
| Modify audio settings | Audio effects and output routing. |
| Request install packages | Installing a downloaded update. |
| Write external storage (Android 9 and older) | Saving files on older versions. |

Legato does not ask for location, contacts, camera or microphone.

## FAQ

**Is an account required?** No. Sign in only if you want your own likes and playlists.

**Does Legato host or provide music?** No. It plays the catalogue's streams, the public ones or the ones your signed-in account can reach. It hosts nothing and uploads nothing.

**Does it work offline?** Music stored on the phone plays without a connection. The song cache keeps tracks you have played so replaying them does not fetch them again; it is a cache, not a download manager.

**Will I lose my data when updating?** No. An update installs over the old app with the same signing key and keeps settings, likes, playlists and the cache.

**Why does the app say version 0.0.1?** That is a debug build. Release builds show the version from the release.

**Can a debug build and a release install coexist?** Yes. They are separate apps with separate packages and data.

**Why does an update check happen without asking?** If **Check for updates on startup** is on, the app asks GitHub at most every 15 minutes. A failure is silent; only a manual check shows an error.

**How do I report a bug?** Open an issue on [GitHub](https://github.com/grayguava/legato/issues) with what you did, what you expected, and the log from Settings, About, Export diagnostics.

## License and disclaimer

Legato is licensed under GPL-3.0. Libraries, fonts and data from other projects are listed in `THIRD_PARTY_NOTICES.md` in the repository.

Legato is not affiliated with or endorsed by YouTube, Google or any artist or label. Cover art, names and recordings belong to their owners.

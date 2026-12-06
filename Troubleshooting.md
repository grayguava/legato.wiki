# Troubleshooting

## Updating

Settings, About, Updates reports what went wrong in the row it failed on. The messages below are the app's own words.

| Message | What happened | What to do |
| --- | --- | --- |
| Couldn't reach GitHub. Check the connection and try again. | No answer from the release API. | Check the connection, try [IPv4 only](Network), then check again. |
| GitHub has answered this network too many times this hour. Try again a little later. | The unauthenticated GitHub API limit is spent for this address. | Wait up to an hour, or try another network. |
| No release has been published yet. | The newest release is still a draft. | Wait until it is published. |
| The release has no apk for this phone. | No asset matched the architecture and no universal apk was published. | Install the apk from the release page by hand. |
| The release published no checksum for its apk, so it wasn't kept. | The release has no `.sha256` and no listing. | Report it, or verify the apk yourself and install it by hand. |
| The release's checksum file couldn't be downloaded. Check the connection and try again. | The checksum asset itself did not answer. | Retry. If it keeps failing, download and verify by hand. |
| The download didn't match the release's checksum, so it was deleted. Try again. | The bytes changed in transit or the published hash is wrong. | Retry once. If it repeats, do not install that file. |
| The transfer stopped partway. Try again. | The connection dropped during the download. | Retry on a stable connection. |
| This phone doesn't have room for the download. | Not enough free space for the apk. | Free space or use **Clear update cache** on the Updates page, then retry. |
| The release's file is not newer than this build. Nothing was changed. | The installed version is the same or newer. | Nothing to do. |
| The release is for the installed Legato, not this build. Install a release build to update it. | The installed package is not the one the release ships. | Install the release apk by hand. |
| This build is signed with a different key than the release. Install it from the release page instead. | The installed copy was not signed with this project's release key. | Keep it, or uninstall it first. Uninstalling removes app data. |
| Android didn't install it. Check that installs from this app are allowed and try again. | The package installer refused. | Allow **Install unknown apps** for Legato, then install again. |

## Installing by hand

- **Android blocks the file**: allow installs from the browser or file manager you used.
- **Play Protect warns about an unknown app**: it has not seen this build before. Installing is your call; the apk is the one from this repository's releases.
- **"App not installed" after an update**: the new apk is signed with a different key. Uninstalling the old app removes its settings, likes and cache.
- **"There was a problem parsing the package"**: the download is incomplete. Download the apk again.

## Playback

- Music stops when the screen is off: open Settings, App behavior, Background playback, and let Android stop optimising Legato's battery.
- No sound with a DAC or headphones: check Settings, Output. **Prefer USB DAC** is on by default; **Bit-perfect USB output** is off.
- A song plays at the wrong rate or silently: try another output precision under Settings, Output, or turn system audio effects off under Settings, Tone.

## Lyrics and covers

- Run the [service check](Network) when lyrics or covers stop loading. It shows which provider answered.
- A provider can be disabled or moved in Settings, Lyrics, Lyrics sources and Settings, Player, Cover sources.
- Lyrics that sit slightly ahead or behind can be shifted per song from the player's menu.

## Signing in

The page's Done button appears only when the session can sign in, so finish any Google verification page first. Adding a second account goes through Google's add-session page on purpose; it will not hand back the account already signed in.

The [IPv4 only](Network) switch does not apply to the sign-in page, which resolves inside Chromium.

## Logs

Settings, About, Export diagnostics shares the app's recent log through Android's share sheet. Attach it to a GitHub issue; it holds no listening history and no account data.

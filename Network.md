# Network

Settings, App, Network.

## Connection

The row shows the transport in use (Wi-Fi, mobile data, Ethernet or VPN), whether it is metered, and whether Private DNS is active and which server it names. Private DNS is read from Android; Legato does not change it.

## IPv4 only

On networks whose IPv6 does not actually connect, name resolution can hang. **IPv4 only** makes the app resolve and connect over IPv4.

It applies to streaming, lyrics, artwork and the updater. It does not apply to the sign-in page, which resolves inside Chromium.

## Service check

**Run check** probes every host the app uses and prints one table, grouped by purpose:

- **Audio sources**: the YouTube Music API, the audio redirect, thumbnails and artist images.
- **Lyrics sources**: the providers you have enabled, in your order.
- **Cover art sources**: the providers you have enabled.
- **Updates**: the GitHub release feed, the download page and the release assets.
- **Miscellaneous**: Google accounts, Google sign-in, SponsorBlock and the lyrics translation endpoint.

Each line shows the target, its host, the HTTP status and the result. The summary counts how many hosts were reachable.

A red line means nothing answered: no address, a timeout, or a blocked answer. A grey 403 or 404 means the host answered and refused that particular request, which some endpoints do to a bare probe and is not a connection failure.

Use it when lyrics or covers fail but playback works. It separates a dead provider from a broken connection.

Results only describe the moment you ran the check. Nothing is stored.

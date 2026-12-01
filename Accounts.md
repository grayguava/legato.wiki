# Accounts

Legato works without an account. Signing in is only for your own likes, playlists and the items Google keeps for you.

Settings, Accounts and services holds both kinds of identity: the local profile at the top, Google accounts below it.

## Your Legato profile

The local profile is a name and a photo that stand in for a Google profile across the app.

- **Change photo** picks an image. It is copied into the app's own storage, so it keeps showing if the original file moves or the permission goes away.
- **Remove photo** (red) drops the image and leaves the name.
- **Edit name** turns the row into a text field. A tick, or a tap anywhere else on the page, saves it.
- **Don't show account name** keeps the photo and leaves the name off the home screen. It hides the Google name too.
- **Use Google Account details instead** hands the header back to the signed-in Google profile. It only appears when an account is signed in.
- **Reset local account** removes the name and photo behind a confirmation. Google accounts stay signed in.

## Google accounts

Signing in happens on Google's own page inside the app. Only the session cookies are kept on the phone; your password never reaches Legato.

- **Sign in** starts at Google's sign-in page.
- **Add another account** opens Google's add-session page, so the account already signed in is not handed back.
- Each saved row shows its photo, name and address. Tap a row to switch to it; the active one carries a tick.
- Each row has its own red **Sign out**. Signing out of one account leaves the others and the local profile alone.
- Accounts are told apart by the cookies that name their session, so two sign-ins do not overwrite each other.

The sign-in page is a web view that resolves names inside Chromium, so the [IPv4 only](Network) switch does not apply to it.

## Listening history

Replay, Wrapped and Recents are built from what you play. Their page is Settings, Listening history.

- **Sync listening history** sends plays to the signed-in account.
- **Pause account sync** stops sending without losing local history.
- **Clear listening history** removes Recents, Replay and Wrapped from the phone. Likes, playlists and downloads stay.

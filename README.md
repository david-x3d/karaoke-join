# Karaoke Join

Karaoke Join is the guest song request page for the [Karaoke project](https://github.com/david-x3d/karaoke). Guests can request songs from their phones and follow the live queue during a session. The page is available in English and German.

## Request a song

1. Scan the QR code on the karaoke stage to join the current session.
2. Enter your name and search by song title or artist.
3. Tap **Add** next to the song you want to sing.

The live queue shows the current song, upcoming songs, and who requested them. Song requests open when the host launches Karaoke and connects Spotify. If the session has ended, scan the current QR code on the stage.

## Run locally

From the repository directory, start a static web server with Python 3.

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000>. Without an active session link, the page prompts you to scan the stage QR code. Song search, requests, and the live queue require a valid session and a reachable Karaoke backend.

## Hosting and integration

The frontend uses HTML, CSS, and JavaScript and runs on GitHub Pages without a build step. The invitation link carries the session address in its URL fragment. The Karaoke backend can also serve the page directly at `/join/<session>/`.

The page sends searches and song requests to the session's `api` endpoint via `POST`. It refreshes the live queue from the `queue` endpoint via `GET` while the page is visible.

[Open Karaoke Join on GitHub Pages](https://david-x3d.github.io/karaoke-join/)

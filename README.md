# Building a RadioPit client

[RadioPit](https://radiopit.fm) is a free internet-radio player. You keep your own
library of stations, organised into playlists, and it stays in sync across the
web player, the Android app and anything else signed in with the same key.

This repository is the guide for writing **your own client**: a desktop tray
player, a command-line tool, a plugin for some media centre, a Raspberry Pi
box with no screen. It covers everything the official apps use, in the order
you will probably need it:

| | Read this | When you want to… |
|---|---|---|
| 1 | [Accounts and keys](docs/01-accounts-and-keys.md) | sign a user in |
| 2 | [Library API](docs/02-library.md) | read and edit stations and playlists |
| 3 | [Live sync](docs/03-live-sync.md) | see changes made on other devices as they happen |
| 4 | [Remote control](docs/04-remote-control.md) | appear in "Playing on…", or control other players |
| 5 | [Playback](docs/05-playback.md) | actually play a stream, show the song title and cover art |
| 6 | [Song history](docs/06-history.md) | write to and read the user's "recently heard" list |
| 7 | [Station directory](docs/07-directory.md) | search ~60 000 stations to add new ones |
| 8 | [Being a good client](docs/08-good-client.md) | rate limits, what will never change, privacy, security |

There is also a [quick start](#quick-start) below and a
[reference card](docs/reference.md) listing every endpoint on one page.

## The two hosts

| Host | What lives there |
|---|---|
| `https://api.radiopit.fm` | the REST API, the WebSocket, the station directory, M3U playlists |
| `https://radiopit.fm` | the website, plus the stream proxies (`/proxy`, `/hls-proxy`) |

Use these two names. You may come across `radiopit-api.drulle.lv` and
`radiopit.drulle.lv` in old builds and old posts: they are the previous names
of the same servers and still work, but a new client has no reason to use them.

## Quick start

All you need is the user's **key** — a UUID they find in the web player under
**⋮ → Your Key** (or in the Android app's settings).

```sh
KEY="00000000-0000-0000-0000-000000000000"   # the user's key

# Is the key good? Returns the account id you will need for the WebSocket.
curl -H "x-api-key: $KEY" https://api.radiopit.fm/api/auth/validate
# {"valid":true,"userId":"65f0c0ffee...","playlistToken":"..."}

# The library: playlists, and stations (each says which playlist it is in).
curl -H "x-api-key: $KEY" https://api.radiopit.fm/api/playlists
curl -H "x-api-key: $KEY" https://api.radiopit.fm/api/stations

# What is playing on a station right now.
curl "https://api.radiopit.fm/api/icy-meta?url=https%3A%2F%2Fstream.radioparadise.com%2Fmp3-192"
# {"title":"Artist - Song","stationName":"...","bitrate":"192","format":"MP3"}
```

Play the station's `url` with any audio library that speaks HTTP streams and
HLS, and you have a working client. Everything after this is about doing it well.

## Existing independent clients

- [radiopittray](https://github.com/idovitz/radiopittray) — a Linux system-tray
  player in Rust (GStreamer), with remote control in both directions.

Built one? Open a pull request adding it here.

## Questions, mistakes, missing pieces

Open an issue or a pull request in this repository. If something in here does
not match what the server actually does, the server is not necessarily right —
tell us.

## Status

The API has no version number. What this guide promises instead is set out in
[Being a good client → What will not change](docs/08-good-client.md#what-will-not-change):
the parts marked **stable** are the ones the official Android app has compiled
in, and they are kept working for as long as those builds exist.

## License

This guide is licensed under [CC BY 4.0](LICENSE): copy, adapt and reuse it —
code snippets included — with credit to this repository.

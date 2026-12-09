# 3. Live sync (WebSocket)

When the user adds a station on their phone, the web player shows it a moment
later without a refresh. That is one WebSocket per open client, on which the
server pushes every library change. The same socket also carries
[remote control](04-remote-control.md).

## Connecting

```
wss://api.radiopit.fm
```

The root of the API host, no path. Plain WebSocket (not Socket.IO), text
frames, one JSON object per frame. Frames larger than 64 KiB close the socket.

Every message in either direction has the shape:

```json
{ "type": "SOME_TYPE", "payload": … }
```

## Signing in

Right after the connection opens, send:

```json
{ "type": "AUTH", "apiKey": "<key>", "userId": "<userId from /api/auth/validate>" }
```

The server answers:

| Reply | Meaning |
|---|---|
| `{ "type": "AUTH_OK", "protocol": 1 }` | signed in with the key. Library updates will arrive, and you may use [remote control](04-remote-control.md) |
| `{ "type": "AUTH_OK" }` (no `protocol`) | the key was **not** accepted, and remote control will not work. Treat it as a problem with the key: ask the user for it again |
| `{ "type": "AUTH_FAILED" }` | no usable key or id at all |

Until `AUTH_OK` arrives, the server ignores everything else you send.

`protocol` is the version of the remote-control protocol. It is `1` today; a
higher number will only ever add things. Check for `>= 1`, not `== 1`.

## Library updates

After `AUTH_OK` you receive a message whenever **any** device of this account —
including your own — changes the library:

| `type` | `payload` |
|---|---|
| `STATION_ADDED` | the full [station](02-library.md#station) |
| `STATION_UPDATED` | the full station |
| `STATION_DELETED` | `{ "id": "…" }` |
| `STATIONS_REORDERED` | `[ { "id": "…", "order": 3 }, … ]` |
| `PLAYLIST_ADDED` | the full [playlist](02-library.md#playlist) |
| `PLAYLIST_UPDATED` | the full playlist |
| `PLAYLIST_DELETED` | `{ "id": "…" }` — its stations now have `playlistId: null`; no separate message is sent for them |
| `PLAYLISTS_REORDERED` | `[ { "id": "…", "order": 0 }, … ]` |

Importing a shared playlist sends one `PLAYLIST_ADDED` and then a
`STATION_ADDED` per station.

Your own changes come back to you too. Applying an update should therefore be
idempotent: "insert or replace by `_id`", "delete if present".

**Simplest correct approach**: on any of these messages, re-fetch
`/api/playlists` and `/api/stations` (debounced by a second or so, because an
import sends a burst). Applying each message in place is nicer but optional.

Ignore message types you do not recognise — new ones will be added.

## Staying connected

- **Reconnect** when the socket closes, with backoff (e.g. 1 s, 2 s, 4 s … up
  to a minute, with some jitter). Re-send `AUTH` on every new connection.
- **Re-fetch the library after reconnecting.** Nothing is queued for you while
  you were away; changes made in the gap are only visible through the REST API.
- **Keep it alive.** Proxies and NAT routers drop idle connections. If you use
  remote control, the `PING` it requires (every ~25 s) does this. If you only
  listen for library updates, a WebSocket-level ping every 30–60 s is enough.

## What the socket does not carry

- Playback position, now-playing titles or history — fetch those over HTTP
  ([Playback](05-playback.md), [History](06-history.md)).
- Settings changes (`/api/user/settings`).

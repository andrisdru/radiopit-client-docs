# 2. Library API

A user's library is two flat lists:

- **playlists** — named folders, in a user-chosen order;
- **stations** — each with a stream URL, and the id of the playlist it is in
  (or `null`, which the apps show as "Uncategorized").

A station is in at most one playlist. There is no nesting.

All requests below go to `https://api.radiopit.fm`, need the
[`x-api-key` header](01-accounts-and-keys.md), and send/receive JSON
(`Content-Type: application/json` on request bodies).

Every change you make here is pushed to the user's other devices over the
[WebSocket](03-live-sync.md), so you don't need to tell anyone else.

## Objects

### Station

```json
{
  "_id": "6650aa…",
  "userId": "65f0c0…",
  "playlistId": "6650a9…",
  "name": "Radio Paradise – Main Mix",
  "url": "https://stream.radioparadise.com/aac-320",
  "iconUrl": "https://api.radiopit.fm/station-icon/….png",
  "order": 0,
  "codec": "AAC",
  "bitrate": 320,
  "lossless": false,
  "streamInfoSource": "catalogue",
  "streamCheckedAt": null,
  "createdAt": "2026-05-24T10:12:03.000Z",
  "__v": 0
}
```

| Field | |
|---|---|
| `_id` | the station's id (a 24-char hex string) |
| `playlistId` | id of its playlist, or `null` |
| `name`, `url` | always present. `url` is whatever the user saved: an MP3/AAC/Ogg stream, an HLS `.m3u8`, sometimes a `.pls`/`.m3u` link |
| `iconUrl` | a logo URL. `GET /api/stations` always fills it in (falling back to the RadioPit logo); other responses may give `null` |
| `order` | sort key within the whole library; lower first. Not guaranteed to be contiguous |
| `codec`, `bitrate`, `lossless` | what the stream is, if known — for display only. `bitrate` in kbit/s. All may be `null`/`false` |
| `streamInfoSource` | `"catalogue"` (from the station directory), `"stream"` (reported by a player that connected to it) or `null` |
| `autoAdded` | usually absent. `true` on a station the web player saved for a new visitor, until a `PUT /api/stations/:id` edits it. Don't send it yourself: a station marked this way does not keep an idle account from being [deleted](01-accounts-and-keys.md#creating-an-account-post-apiauthgenerate) |

Ignore fields you do not know, and do not fail on missing optional ones: new
fields appear from time to time. `userId` and `__v` are internal.

### Playlist

```json
{
  "_id": "6650a9…",
  "userId": "65f0c0…",
  "name": "Top Picks",
  "order": 0,
  "isPublic": false,
  "shareToken": "…",
  "createdAt": "2026-05-24T10:12:03.000Z"
}
```

`isPublic` and `shareToken` belong to [sharing](#sharing-a-playlist); `shareToken`
is only present once the playlist has been shared at least once.

## Reading

| | |
|---|---|
| `GET /api/playlists` | all playlists, sorted by `order` |
| `GET /api/stations` | all stations, sorted by `order` |

To build the usual view, fetch both (in parallel), put each station under the
playlist whose `_id` equals its `playlistId`, and put the rest — `null`, or an id
you did not get back — under "Uncategorized". Sort each group by `order`.

## Writing stations

| Request | Body | Returns |
|---|---|---|
| `POST /api/stations` | `{ name, url, playlistId?, iconUrl? }` | `201` + the station. Added at the end |
| `PUT /api/stations/:id` | `{ name, url, playlistId, iconUrl? }` | `200` + the station |
| `DELETE /api/stations/:id` | — | `{ "success": true }` |
| `PUT /api/stations/reorder` | `{ "items": [ { "id": "…", "order": 0 }, … ] }` | `{ "success": true }` |
| `PUT /api/stations/:id/stream-info` | see below | `200` + the station |

Notes:

- `POST` needs `name` and `url` (`400` otherwise). When adding from the
  [station directory](07-directory.md) you may also send the directory record's
  `codec` and `bitrate` (and `lossless: true` if you know it is), and the
  station starts with that stream info. Values that don't look right are
  silently dropped.
- `PUT /api/stations/:id` **replaces** `name`, `url` and `playlistId` — send all
  three, or the missing ones are cleared. Leave `iconUrl` out to keep the logo,
  send `null` to remove it. Changing the `url` clears the stored stream info.
- `reorder`: send the stations whose `order` changed (sending all of them is
  fine). Moving a station to another playlist is a `PUT` with the new
  `playlistId`, not a reorder.
- Unknown or foreign ids get `404`.

### Reporting stream info

If your player learns what a stream actually is after connecting — from the
`icy-br` header, the HLS bandwidth, the decoder — you may report it so the
other apps can show it:

```
PUT /api/stations/:id/stream-info
{ "codec": "MP3", "bitrate": 128, "lossless": false }
```

`codec` is a short upper-case name (`MP3`, `AAC`, `OGG`, `OPUS`, `FLAC`…),
`bitrate` an integer in kbit/s. Nothing is written if the values match what is
stored. This is optional — skip it if you don't have reliable values; a wrong
report is worse than none.

## Writing playlists

| Request | Body | Returns |
|---|---|---|
| `POST /api/playlists` | `{ name }` | `201` + the playlist. Added at the end |
| `PUT /api/playlists/:id` | `{ name }` | `200` + the playlist |
| `DELETE /api/playlists/:id` | — | `{ "success": true }`. Its stations are **not** deleted; they move to Uncategorized |
| `PUT /api/playlists/reorder` | `{ "items": [ { "id": "…", "order": 0 }, … ] }` | `{ "success": true }` |

## Sharing a playlist

A user can publish a playlist as a link; anyone can then view it or copy it
into their own library.

| Request | Auth | |
|---|---|---|
| `PUT /api/playlists/:id/share` | key | **toggles** `isPublic`. The first time it is switched on, a `shareToken` is created; it stays the same if sharing is switched off and on again. Returns the playlist |
| `GET /api/playlists/public/:shareToken` | none | `{ _id, name, stations: [ { _id, name, url, order, iconUrl } ] }`, or `404` if not public |
| `POST /api/playlists/import/:shareToken` | key | copies it into the caller's library as a new playlist. `201` + `{ playlist, stations }` |

The web player's share link has the form `https://radiopit.fm/share/<shareToken>`.

## M3U playlist

Every account also has a read-only M3U file of all its stations, for players
that cannot talk to the API at all (VLC, foobar2000, Kodi, mpv…):

```
GET https://api.radiopit.fm/playlist/<playlistToken>
GET https://api.radiopit.fm/playlist/<playlistToken>.m3u
```

No key needed — the `playlistToken` from
[`/api/auth/validate`](01-accounts-and-keys.md#get-apiauthvalidate) is the
secret. Returns `audio/mpegurl`:

```
#EXTM3U
#EXTINF:-1,Radio Paradise – Main Mix
https://stream.radioparadise.com/aac-320
…
```

Stations are in `order`; playlists are not represented.

## User settings

The web player keeps a few preferences on the account. You will rarely need
them; the one that matters to other clients is `saveHistory`.

```
GET /api/user/settings
→ { "vizMode": "bars", "theme": "dark", "saveHistory": true }

PUT /api/user/settings
{ "saveHistory": false }          # send only the fields you change
```

`vizMode` ∈ `bars | line | off`, `theme` ∈ `light | dark | system`,
`saveHistory` a boolean. Anything else is `400`.

## Errors

Every error is a status code with `{ "error": "…" }`:

| | |
|---|---|
| `400` | a required field is missing or invalid |
| `401` | no key, or an unknown one |
| `404` | no such object in **this** account |
| `429` | rate-limited (today only account creation and [Ask AI](07-directory.md#ask-ai-search-by-describing)) |
| `500` | server trouble; retry later with backoff |

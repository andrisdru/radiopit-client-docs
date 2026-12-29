# Reference card

`K` = needs the `x-api-key` header. Base: `https://api.radiopit.fm` unless noted.

## Account — [chapter 1](01-accounts-and-keys.md)

| | | |
|---|---|---|
| `GET` | `/api/auth/validate` | K → `{ valid, userId, playlistToken }` |
| `POST` | `/api/auth/generate` | → `201 { apiKey, userId, playlistToken }`. Rate-limited |

No request deletes an account
([what to tell users](01-accounts-and-keys.md#deleting-an-account)).

## Library — [chapter 2](02-library.md)

| | | |
|---|---|---|
| `GET` | `/api/stations` | K → stations, by `order` |
| `POST` | `/api/stations` | K `{ name, url, playlistId?, iconUrl?, codec?, bitrate?, lossless? }` |
| `PUT` | `/api/stations/reorder` | K `{ items: [{ id, order }] }` |
| `PUT` | `/api/stations/:id` | K `{ name, url, playlistId, iconUrl? }` |
| `PUT` | `/api/stations/:id/stream-info` | K `{ codec, bitrate, lossless }` |
| `DELETE` | `/api/stations/:id` | K |
| `GET` | `/api/playlists` | K → playlists, by `order` |
| `POST` | `/api/playlists` | K `{ name }` |
| `PUT` | `/api/playlists/reorder` | K `{ items: [{ id, order }] }` |
| `PUT` | `/api/playlists/:id` | K `{ name }` |
| `DELETE` | `/api/playlists/:id` | K — stations move to Uncategorized |
| `PUT` | `/api/playlists/:id/share` | K — toggles `isPublic` |
| `GET` | `/api/playlists/public/:shareToken` | → `{ _id, name, stations }` |
| `POST` | `/api/playlists/import/:shareToken` | K → `201 { playlist, stations }` |
| `GET` | `/playlist/:playlistToken[.m3u]` | → M3U of all stations |
| `GET` | `/api/user/settings` | K → `{ vizMode, theme, saveHistory }` |
| `PUT` | `/api/user/settings` | K — any subset of the three |

A station may carry `autoAdded: true` (saved by the web player for a new
visitor, not edited since). Don't send it yourself
([why](02-library.md#station)).

## WebSocket `wss://api.radiopit.fm` — [chapters 3](03-live-sync.md), [4](04-remote-control.md)

| Direction | `type` | `payload` |
|---|---|---|
| → | `AUTH` | *(top level)* `apiKey`, `userId` |
| ← | `AUTH_OK` | *(top level)* `protocol: 1` |
| ← | `AUTH_FAILED` | — |
| ← | `STATION_ADDED` / `_UPDATED` | station |
| ← | `STATION_DELETED` | `{ id }` |
| ← | `STATIONS_REORDERED` | `[{ id, order }]` |
| ← | `PLAYLIST_ADDED` / `_UPDATED` | playlist |
| ← | `PLAYLIST_DELETED` | `{ id }` |
| ← | `PLAYLISTS_REORDERED` | `[{ id, order }]` |
| → | `DEVICE_HELLO` | `{ deviceId, name, kind, canPlay }` |
| → | `DEVICE_STATE` | `{ state, stationId?, volume?, output?, mode? }` |
| → | `COMMAND` | `{ to, action, params }` |
| → | `PING` | — |
| ← | `DEVICES` | `[{ deviceId, name, kind, canPlay, state }]` |
| ← | `DEVICE_STATE` | `{ deviceId, state, stationId?, volume?, output?, mode? }` |
| ← | `COMMAND` | `{ from, action, params }` |
| ← | `PONG` | `{ registered }` |
| ← | `ERROR` | `{ code }` — `bad_device`, `too_many_devices`, `not_registered`, `unknown_target`, `bad_command` |

Actions: `PLAY`, `PAUSE`, `SET_VOLUME {volume}`, `SET_STATION {stationId}`,
`SET_EQ {gains[10], on}`, `SET_MODE {mode}`, `SET_OUTPUT {output}`.

## Playback — [chapter 5](05-playback.md)

| | | |
|---|---|---|
| `GET` | `/api/icy-meta?url=` | → `{ title, stationName, bitrate, format }`. Poll ≤ every 15 s |
| `GET` | `https://radiopit.fm/proxy?url=` | stream relay — fallback only. `application/octet-stream` can still be audio: detect the format from the data |
| `GET` | `https://radiopit.fm/hls-proxy?url=` | HLS relay — fallback only |

## History — [chapter 6](06-history.md)

| | | |
|---|---|---|
| `GET` | `/api/history` | K → ≤ 200 entries, newest first |
| `POST` | `/api/history` | K `{ stationId?, stationName, stationUrl, title }` |
| `PATCH` | `/api/history/:id/art` | K `{ artworkUrl }` — `*.mzstatic.com` only |
| `DELETE` | `/api/history` | K — clears all |

## Directory — [chapter 7](07-directory.md)

radio-browser compatible, under `/json`: `stations/search`, `stations/topvote/:n`,
`stations/topclick/:n`, `stations/bytag[exact]/:tag`,
`stations/bycountryexact/:c`, `stations/bylanguageexact/:l`,
`stations/byuuid/:uuid`, `stations/byurl?url=`, `tags`, `countries`,
`languages`, `stats`.

Common tags match under several spellings (`hiphop` = `hip hop`), so a result's
`tags` may show another one than you asked for.

A search for one common genre in `tagList` by votes, with `hidebroken=true`,
`limit=30` and no other filter, comes ordered by how well stations fit the genre
and ends after about 300 at most; another `limit` gives the plain vote order
([details](07-directory.md#where-it-differs-from-radio-browser)).

## Ask AI (optional) — [chapter 7](07-directory.md#ask-ai-search-by-describing)

| | | |
|---|---|---|
| `GET` | `/api/ai-search/status` | → `{ enabled }`. Hide the feature unless `true` |
| `POST` | `/api/ai-search` | K `{ query, client: "other", web?, max? }` → Server-Sent Events. Limited per day |

Events: `progress { text }`, then one `result { picks, message, finish }` or
`error { error }`. A pick is a directory record plus `ai_source` (`catalogue` or
`web`) and `ai_why`. Refused before the stream: JSON `{ error, code? }`.

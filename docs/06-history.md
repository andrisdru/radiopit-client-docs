# 6. Song history

The web player and the Android app keep a shared "recently heard" list: one row
per song, kept for **7 days**, newest first. Your client can read it, add to
it, or both. It is optional — a client that never touches it is perfectly fine.

All requests need the [`x-api-key`](01-accounts-and-keys.md) header.

## Respect the user's setting first

Users can switch history off. Before writing, check:

```
GET /api/user/settings   →   { …, "saveHistory": false }
```

If `saveHistory` is `false`, do not write rows. (Check it at start-up and when
the user opens your settings; it rarely changes.)

## Entry

```json
{
  "_id": "6751b2…",
  "stationId": "6650aa…",
  "stationName": "Radio Paradise – Main Mix",
  "stationUrl": "https://stream.radioparadise.com/aac-320",
  "title": "Massive Attack - Teardrop",
  "artworkUrl": "https://is1-ssl.mzstatic.com/image/thumb/…/300x300bb.jpg",
  "source": "web",
  "playedAt": "2026-12-08T19:41:07.000Z"
}
```

`artworkUrl` may be missing. `stationId` may be `null` (a station that is not in
the library, or no longer is). Ignore other fields.

## Requests

| Request | Body | |
|---|---|---|
| `GET /api/history` | — | up to 200 entries, newest first |
| `POST /api/history` | `{ stationId?, stationName, stationUrl, title, source? }` | add a row. `201` + entry, or `200` + the refreshed previous entry (see below) |
| `PATCH /api/history/:id/art` | `{ "artworkUrl": "https://…mzstatic.com/…" }` | attach cover art to a row |
| `DELETE /api/history` | — | clear the whole history. Ask the user first |

### Writing rows

- Post when the **title changes**, not on every poll. If the new row has the
  same `stationUrl` and `title` as the newest existing row, the server refreshes
  that row instead of adding one — so a repeat is harmless, but still wasteful.
- `stationName`, `stationUrl` and `title` are required (`400` otherwise).
- `source` is one of `web`, `android`; it defaults to `web`. There is no value
  for third-party clients yet, so leave it out.
- Only post real song titles. Skip empty ones, and the station's own name or
  slogan if the stream repeats it between songs.

### Cover art

`artworkUrl` must be an `https` URL on Apple's artwork CDN (`*.mzstatic.com`) —
i.e. the result of the [iTunes lookup](05-playback.md#cover-art). Anything else
is refused with `400`. The usual flow: `POST` the row, run the iTunes lookup in
parallel, then `PATCH` the art onto the `_id` you got back.

## Not for you

`/api/history/cast-ticket`, `/api/history/cast` and `/api/history/cast/:id/art`
exist for the Chromecast receiver, which cannot hold the user's key. A client
that has the key has no use for them.

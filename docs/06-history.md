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

## Casting (only if your client is a Chromecast sender)

`/api/history/cast` and `/api/history/cast/:id/art` are called by RadioPit's own Chromecast receiver
(`https://radiopit.fm/cast-receiver.html`), never by a client. A client that casts to that receiver can however let the TV
keep recording songs after the sender is closed:

1. `POST /api/history/cast-ticket` with the user's key (body `{}`) returns `{ "ticket": "…", "expiresAt": "…" }`. The ticket can
   only add history rows and expires on its own (about a day).
2. Put it on the Cast **LOAD request**'s `customData` (not on `media.customData`, which is echoed to every sender that joins the
   session): `{ "history": { "ticket", "stationId", "stationName", "stationUrl" } }`.
3. Without a ticket the receiver plays normally and records nothing. Only send one when the user has history saving on.

A sender that cannot reach the request object of its Cast library (RadioPit Desktop's Sharpcaster `LoadAsync` builds the
request itself) has to send the LOAD message through the library's raw send. Otherwise it simply plays without a ticket.

Other things the receiver expects, shared by the web player and the Android app: the LOAD's `contentId` is the station id,
`contentUrl` is the stream, and https is required. Plain `http` streams, and HLS in general, go through the
`/proxy`, `/hls-proxy`, `/aac-stream` and `/fmp4-stream` endpoints of `radiopit.fm` (successful replies all carry `Access-Control-Allow-Origin: *`).
The receiver application id is `CD1939E5`; a third-party client should register its own receiver, with Google's Default Media
Receiver (`CC1AD845`) as the fallback.

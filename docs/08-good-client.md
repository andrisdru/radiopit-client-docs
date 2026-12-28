# 8. Being a good client

RadioPit is a free service run on one small server. Please build your client
so that it is kind to that server and to your users.

## Identify yourself

Send a `User-Agent` naming your client and its version, with a link if you
have one:

```
User-Agent: radiopittray/0.4.0 (+https://github.com/idovitz/radiopittray)
```

When something goes wrong — a bug that hammers an endpoint, a changed response
your parser trips over — this is how we can tell it is your client and get in
touch, rather than block an anonymous address.

## Rate limits

| | Limit |
|---|---|
| `POST /api/auth/generate` | 10 accounts per hour per IP address, plus an overall hourly cap. `429` when exceeded |
| `POST /api/ai-search` | a limited number of searches per day for each user, and a capacity everyone shares. `429` or `503` when exceeded |
| everything else | no hard limit today. Please stay within the request rates below, so it can stay that way |

Reasonable rates:

| | |
|---|---|
| library (`/api/stations`, `/api/playlists`) | at start-up, after a WebSocket reconnect, on a WebSocket update, and on user request. **Don't poll it** — the WebSocket tells you when it changed |
| `/api/icy-meta` | every 15 s, only while playing, only for the playing station |
| `PING` on the WebSocket | every 25 s |
| `/json` directory | on user action |
| `/api/ai-search` | only when a person asks, one at a time, never retried automatically ([more](07-directory.md#before-you-add-it)) |
| retries after an error | exponential backoff, starting at 1 s, capped at a minute or more |

## What will not change

These are compiled into Android app builds that can never be updated, so they
are kept working, with their current paths and response shapes, for as long as
those builds are in use. Build on them with confidence:

- **stable**: `GET /api/auth/validate`, `POST /api/auth/generate`
- **stable**: `GET/POST/PUT/DELETE` on `/api/stations` and `/api/playlists`,
  including `reorder`, sharing and import
- **stable**: the WebSocket `AUTH` handshake and the eight library update
  messages
- **stable**: `/playlist/<token>` (M3U), `/api/icy-meta`, `/api/history`
- **stable**: `/json/…` (radio-browser compatible), including `byurl`
- **stable**: `https://radiopit.fm/proxy` and `/hls-proxy`

Will change, but only by **adding**: new fields on objects, new WebSocket
message types, new remote-control actions, a higher `protocol` number. A
client that ignores what it doesn't know will keep working.

[Ask AI](07-directory.md#ask-ai-search-by-describing) is not on the stable list on
purpose: it may change or be switched off. Check its status first, and work
without it.

Remote control is the youngest part and the most likely to grow. Anything
removed or changed incompatibly will be announced in this repository first.

## Security checklist

- [ ] The key is stored readable by the user only, never logged, never in a URL
- [ ] The key is sent only to `api.radiopit.fm` over `https`, and not carried
      across redirects to other hosts
- [ ] Station URLs and logo URLs are checked before fetching: `http(s)` only,
      no local or private addresses, at every redirect
      ([why](05-playback.md#security-the-url-is-untrusted))
- [ ] Song titles, station names, playlist names and everything Ask AI returns
      are shown as plain text, never interpreted as HTML or markup
- [ ] Remote commands are validated again on your side, and unknown ones ignored
- [ ] The user can turn incoming remote control off

Found a security problem in RadioPit itself? Please report it privately (see
[SECURITY.md](../SECURITY.md)) rather than in a public issue.

## Privacy

What RadioPit's servers record when your client talks to them is described in
the [privacy policy](https://radiopit.fm/privacy/); it applies to your users
exactly as it does to users of the official apps. Link to it from your own
documentation.

Your client may talk to others too — the radio stations themselves (who see
the listener's IP address, as with any radio player) and Apple, if you look up
cover art. Tell your users which ones.

If your client takes part in [remote control](04-remote-control.md), RadioPit
records its connections and the commands it sends, with the IP address, for 90
days. The privacy policy describes this under "Connected devices".

If you offer Ask AI, say so before the user types: their words go to an AI
provider, and a record is kept for 90 days
([what to tell them](07-directory.md#before-you-add-it)).

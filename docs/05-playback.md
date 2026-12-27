# 5. Playback

RadioPit does not host any audio. A station's `url` points at the
broadcaster's own server, and your client plays it directly. This chapter is
about the parts around that: the streams that misbehave, the song title, and
the cover art.

## Playing a station

Hand the station's `url` to an audio library that understands:

- **progressive HTTP streams** — MP3, AAC/AAC+, Ogg Vorbis/Opus, FLAC. Most
  stations. Often served by Icecast/SHOUTcast, sometimes as `ICY 200 OK`
  instead of `HTTP/1.1 200 OK`;
- **HLS** — URLs ending in `.m3u8`. A growing share, including big public
  broadcasters;
- **playlist links** — `.pls` and `.m3u` files that contain the real stream URL.
  Some libraries open these themselves; otherwise download the file and take
  the first `File1=` (PLS) or the first non-`#` line (M3U).

GStreamer's `playbin`, libmpv/mpv, VLC/libVLC, FFmpeg and ExoPlayer all handle
these. Expect a share of stations in any library to be dead or flaky —
broadcasters move their streams without telling anyone. Show an error and let
the user pick another station; don't retry in a tight loop.

### Security: the URL is untrusted

The station URL was typed in by a user or copied from a public directory, and a
shared playlist can carry anyone's URLs into your user's library. Before
fetching it:

- allow only `http` and `https` (no `file:`, no `rtsp:` you did not plan for);
- refuse addresses on the local network — loopback, RFC 1918, link-local,
  CGNAT, IPv6 ULA — both for the URL and for each redirect it follows.

Otherwise a station entry can make your client probe the user's router or
local services. The same applies to `iconUrl`.

Most audio libraries follow redirects on their own, where you cannot check
them. So resolve the URL yourself first: request it with your own HTTP client,
follow redirects manually (checking each hop as above), unwrap `.pls`/`.m3u`
files, and hand the library only the final URL.

## The stream proxy

When a stream cannot be played directly — the user's network blocks the port
(many stations use 8000, 8080…), the host only speaks plain `http`, a firewall
dislikes `ICY 200` — the official apps fall back to RadioPit's proxy:

```
https://radiopit.fm/proxy?url=<URL-encoded stream url>
```

It fetches the stream on the server and relays it as an ordinary `https`
response with `Access-Control-Allow-Origin: *`. Listeners of the same station
share one upstream connection. ICY metadata is removed from the audio (use
[Now playing](#now-playing-the-song-title) for titles); the `icy-br` header is
passed through. No key needed.

```
https://radiopit.fm/hls-proxy?url=<URL-encoded .m3u8 url>
```

The same for HLS: it rewrites the playlist so that every segment and
sub-playlist also goes through the proxy.

Don't choose a decoder by the `Content-Type` of a proxied stream or segment.
Both endpoints pass on the broadcaster's label when it is a known audio, video
or playlist type. Any other label (some stations send good audio as
`text/plain`) arrives as `application/octet-stream`. Such a stream can be
perfectly playable: let your audio library detect the format from the data
instead of refusing it.

**Use the proxy as a fallback, not by default.** It is one small server paying
for every byte you pull through it. Try the direct URL first; switch to the
proxy when that fails, and remember per station that it needed it. Local or
private addresses are refused (`403`), as are a few other unsuitable targets.

## Now playing (the song title)

Most stations send the current song inside the stream (ICY `StreamTitle`). If
your audio library exposes it, use that. If it does not — or you play through
the proxy — ask the API:

```
GET https://api.radiopit.fm/api/icy-meta?url=<URL-encoded stream url>
```

No key needed.

```json
{ "title": "Massive Attack - Teardrop", "stationName": "Radio Paradise", "bitrate": "192", "format": "MP3" }
```

| Field | |
|---|---|
| `title` | the current `StreamTitle`, cleaned of control characters and capped at 200 characters; `null` if unknown |
| `stationName` | the stream's own name for itself (`icy-name`), may be `null` |
| `bitrate` | from `icy-br`, a **number** in kbit/s, may be `null` |
| `format` | `MP3`, `AAC`, `OGG`, `Opus`, `FLAC` or `null` |

How to use it:

- The server starts watching a stream on its first request, so **the first
  answer is often all `null`**. Poll every **15 seconds** while playing — no
  faster; a song lasts minutes.
- Stop polling when playback stops. After three empty answers in a row the
  station probably has no titles: stop and show just the station name.
- HLS streams usually have no ICY titles; this endpoint returns nothing useful
  for them.
- Ogg and FLAC streams carry their titles inside the audio (Vorbis comments,
  sent again at each song change), not as ICY metadata. This endpoint returns
  their `stationName`, `bitrate` and `format`, but `title` stays `null`. If you
  want titles for them, read the tags your decoder reports.
- `title` is text from a third party. Display it as plain text, never as
  markup.
- `403 { "error": "Blocked target" }` means the URL points somewhere not allowed.

`title` is usually `Artist - Song`, but nothing enforces it. Splitting on the
first `" - "` is a reasonable guess for display; keep the whole string for
lookups.

## Cover art

RadioPit itself stores no cover art. The official apps look it up from the
song title on Apple's public iTunes Search API:

```
GET https://itunes.apple.com/search?term=<title, " - " replaced by " ", ≤80 chars>&media=music&limit=1
```

Take `results[0].artworkUrl100` and replace `100x100bb` with `300x300bb` for a
larger image. Fall back to the station logo when nothing is found.

This sends the song title to Apple. Say so in your documentation and give
users a switch to turn it off.

## Station logos

`iconUrl` on a station is the logo. Many point at
`https://api.radiopit.fm/station-icon/…` — a copy RadioPit keeps of directory
logos, because the originals disappear. Others point at the broadcaster's own
site, can be `http`, and can be missing or broken: be ready to show a
placeholder.

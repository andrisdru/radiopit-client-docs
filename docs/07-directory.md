# 7. Station directory

To let users find new stations, RadioPit serves a searchable catalogue of
about 60 000 stations, refreshed nightly from the community-run
[radio-browser.info](https://www.radio-browser.info/) plus some stations added
by hand. It speaks **radio-browser's own API**: same paths, same parameters, same
37-field station records. If you have used radio-browser before, change the
base URL and you are done; its own
[API documentation](https://api.radio-browser.info/) applies.

```
https://api.radiopit.fm/json
```

No key needed.

Users who would rather describe what they want than fill in a search form can
use [Ask AI](#ask-ai-search-by-describing), at the end of this chapter.

## The endpoints

```
GET /json/stations/search?name=&tag=&tagList=&country=&countrycode=&language=&codec=
                          &bitrateMin=&bitrateMax=&hidebroken=&order=&reverse=&limit=&offset=
                          (also nameExact, tagExact, countryExact, languageExact)
GET /json/stations/topvote/:n
GET /json/stations/topclick/:n
GET /json/stations/bytag/:tag              GET /json/stations/bytagexact/:tag
GET /json/stations/bycountryexact/:country GET /json/stations/bylanguageexact/:language
GET /json/stations/byuuid/:uuid
GET /json/stations/byurl?url=<stream url>
GET /json/tags        GET /json/countries        GET /json/languages
                      (order=stationcount, reverse, hidebroken, limit)
GET /json/stats
```

Examples:

```sh
# Jazz stations in Germany, best first
curl 'https://api.radiopit.fm/json/stations/search?tag=jazz&countrycode=DE&hidebroken=true&order=votes&reverse=true&limit=20'

# Details for a saved station, looked up by its stream URL
curl 'https://api.radiopit.fm/json/stations/byurl?url=https%3A%2F%2Fstream.radioparadise.com%2Fmp3-192'
```

## Where it differs from radio-browser

- **Multi-word names match word by word.** `name=paradise radio` finds "Radio
  Paradise": each word must appear somewhere in the name, in any order.
- **Common tags match under several spellings.** `hiphop`, `hip-hop` and
  `hip hop` find the same stations; so do `80s` and `1980s`, `lofi` and `lo-fi`,
  `dnb` and `drum and bass`, and a few more. This holds for `tag`, `tagList`,
  `bytag` and `bytagexact`. A station's own `tags` field may therefore show
  another spelling than the one you asked for, so don't filter the results by
  that tag again. `/json/tags` still lists and counts each spelling by itself.
- **A `lossless` tag.** `/json/stations/bytagexact/lossless` lists stations
  judged lossless (FLAC, or high-bitrate Ogg/FLAC); the tag appears in
  `/json/tags` but not in each station's own `tags` field.
- **One search does not come in vote order.** `stations/search` with
  `order=votes&reverse=true&hidebroken=true&limit=30`, one common genre in
  `tagList` (such as `jazz`, `pop` or `80s`) and nothing else but an `offset`
  gives the list behind the genre picker in RadioPit's own apps. Stations that
  fit the genre best come first (for `news`, those in English before equally
  good ones in other languages), Christmas channels and second qualities of the
  same station are left out, and the list ends after about 300 stations at most.
  For all stations in plain vote order, use another `limit`, such as 50.
- **`byurl` looks at both addresses**: an exact match on the station's `url` or
  its `url_resolved`, where radio-browser compares only `url`. `400` if `url` is
  empty or over 2048 characters.
- **Read-only.** Voting, click counting and adding stations do not exist here.
  Do those on radio-browser itself, if at all.
- `/json/stats` has an extra `last_sync` field.

## Adding a result to the library

Take `name`, `url_resolved` (fall back to `url`) and `favicon`, and
[`POST /api/stations`](02-library.md#writing-stations):

```json
{ "name": "…", "url": "<url_resolved>", "iconUrl": "<favicon>",
  "codec": "<codec>", "bitrate": <bitrate>, "playlistId": "<optional>" }
```

## Please

- Search on submit, or debounce typing by ~300 ms. Don't fire a request per
  keystroke.
- Always pass a `limit` (the apps use 30–100) and page with `offset`.
- Cache the `tags`/`countries`/`languages` lists; they change once a day.

## Ask AI: search by describing

The user writes what they want to hear in their own words ("smooth jazz for a
rainy evening") and gets a handful of stations, each with a short reason. It is
optional: it can be switched off or change, so your client must work without it.

### Is it on?

```
GET https://api.radiopit.fm/api/ai-search/status
→ { "enabled": true }
```

No key needed. Ask once, at start-up or when your search screen opens, and hide
the feature unless `enabled` is `true`.

### Asking

```sh
curl -N https://api.radiopit.fm/api/ai-search \
  -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  -d '{ "query": "smooth jazz for a rainy evening", "client": "other" }'
```

| Field | |
|---|---|
| `query` | required: the user's words, 1–200 characters |
| `client` | which app is asking. Send `"other"`; the other names belong to RadioPit's own apps |
| `web` | `false` searches the station directory only. Leave it out, and the web may be searched too when the directory comes up short |
| `max` | the most stations you want back: 8 if left out, 16 at most. Getting fewer is normal |

### Reading the answer

The answer is a stream of Server-Sent Events. It usually takes a few seconds,
sometimes up to a minute or so:

```
event: progress
data: {"text":"Searching the catalogue…"}

: ping

event: result
data: {"picks":[ … ],"message":"","finish":"results"}
```

| Event | Data | |
|---|---|---|
| `progress` | `{ text }` | any number of them; show `text` while the user waits |
| `result` | `{ picks, message, finish }` | the answer; the stream ends |
| `error` | `{ error }` | it failed; show `error`. The stream ends |

- **`200` does not mean it worked**: a search can still fail after the stream
  has started. Only a `result` event is an answer. If the stream ends without
  a `result` or an `error`, treat that as a failure too.
- **`EventSource` will not do**: it can neither `POST` nor send the key. Read the
  response body as it arrives and split it at blank lines. A chunk can end
  anywhere, even in the middle of a character.
- Skip lines starting with `:`. One arrives every 15 seconds to keep the
  connection open, so set your read timeout well above that. Skip events you do
  not know.

### The picks

A pick is a station record like the directory's, with two more fields:

```json
{ "stationuuid": "…", "name": "…", "url": "…", "url_resolved": "…",
  "favicon": "…", "codec": "MP3", "bitrate": 128, …,
  "ai_source": "catalogue", "ai_why": "Slow, mellow jazz without talk." }
```

- `ai_source` is `"catalogue"` (from the directory) or `"web"` (found on the web;
  the stream answered as audio when it was checked). A web pick has an empty
  `stationuuid`, only the basic fields, and most of those are empty.
- `ai_why` is the reason, and may be empty.
- When `picks` is empty, show `message`. That can be empty as well, so have a
  "nothing found, try other words" of your own.
- `finish` is a short word for how the search ended: `results` when there are
  picks, something else when there are none. You rarely need it.

Suggestions can be wrong, so let the user listen and choose. Save the ones they
pick like [any other result](#adding-a-result-to-the-library).

### When it says no

Before the stream starts, a refusal is ordinary JSON: `{ "error": "…" }`, often
with a `code` naming the reason.

| | |
|---|---|
| `400` | `query` is empty or too long |
| `401` | no key, or an unknown one |
| `429` | too many searches from this user or their network, or the service is busy |
| `503` | switched off, or not available right now |

`error` is written for the user (in English, like `text`), so show it.
`Retry-After` gives the seconds to wait, when that is known. Do not retry by
yourself; let the user ask again.

### Before you add it

- **Run it only when a person asks**: on a button or Enter. Never automatically,
  in the background or per keystroke. Each user has a limited number of searches
  per day, and everyone shares the same capacity.
- **Close the connection when the user leaves** or cancels. That stops the
  search on the server. It still counts as one of theirs.
- **Tell users before they type** that their words are sent to an AI provider
  (Anthropic), and that RadioPit keeps a record of the request, tied to their
  account, for 90 days. Link to the [privacy policy](https://radiopit.fm/privacy/),
  and ask them not to type anything personal. Send only what they typed.
- **Treat `ai_why`, `message` and station names as untrusted text**: show them as
  plain text, never as HTML or markup. Check the stream URLs
  [like any other](05-playback.md#security-the-url-is-untrusted).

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
- **A `lossless` tag.** `/json/stations/bytagexact/lossless` lists stations
  judged lossless (FLAC, or high-bitrate Ogg/FLAC); the tag appears in
  `/json/tags` but not in each station's own `tags` field.
- **`byurl`** is RadioPit's addition: exact match on the station's `url` or
  `url_resolved`. `400` if `url` is empty or over 2048 characters.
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

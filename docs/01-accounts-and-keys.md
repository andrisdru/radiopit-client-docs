# 1. Accounts and keys

## There are no passwords

A RadioPit account is identified by a single secret: the **key** (`apiKey`), a
UUID. Whoever holds the key *is* the account — it reads and edits the library,
and controls the account's players. There is no username, no password, no
e-mail and no way to reset a lost key.

Users find their key in the web player under **⋮ → Your Key**, and can paste it
into another device to get the same library there. That is the sign-in flow
your client should offer: a field to paste the key into.

Treat the key like a password:

- Store it where other users of the machine cannot read it (e.g. a config file
  with mode `0600`, or the platform's keychain).
- Never put it in a URL, a log line or a crash report.
- Only ever send it over `https`, and only to `api.radiopit.fm`. If your HTTP
  library follows redirects, make sure it does not carry the `x-api-key` header
  to another host — most libraries strip `Authorization` on a cross-host
  redirect but not custom headers.

## Using the key

Every authenticated request carries it in a header:

```
x-api-key: 00000000-0000-0000-0000-000000000000
```

A missing or unknown key gets `401` with `{ "error": "API key required" }` or
`{ "error": "Invalid API key" }`.

## `GET /api/auth/validate`

Checks a key and tells you two things you need later.

```
GET https://api.radiopit.fm/api/auth/validate
x-api-key: <key>
```

| Status | Body |
|---|---|
| `200` | `{ "valid": true, "userId": "65f0...", "playlistToken": "9b1d..." }` |
| `401` | `{ "valid": false }` |
| `400` | `{ "error": "API key required" }` — no header at all |

- `userId` — the account's internal id. The [WebSocket](03-live-sync.md) wants it.
  It is not a secret in the way the key is, but there is no reason to show it.
- `playlistToken` — the token behind the user's M3U link (see
  [Library → M3U](02-library.md#m3u-playlist)). Anyone holding it can read the
  station list, so treat it as private too.

Call this once when the user enters a key, and again at start-up. A `401` means
the key is wrong (or the account was deleted): ask for a new one rather than
retrying.

## Creating an account: `POST /api/auth/generate`

```
POST https://api.radiopit.fm/api/auth/generate
```

No body, no key. Returns `201`:

```json
{ "apiKey": "…", "userId": "…", "playlistToken": "…" }
```

The new account comes with a "Top Picks" playlist of a few starter stations.

**Most clients should not call this.** The simplest and friendliest flow is to
ask for an existing key, and to send new users to <https://radiopit.fm> to get
one. If you do offer "create a new account":

- Call it only on an explicit user action, never automatically at start-up and
  never as a retry after some other error.
- Show the new key to the user and tell them to keep it — it is the only way
  back into that library.
- Expect `429` (see [rate limits](08-good-client.md#rate-limits)). It is
  limited to a handful of accounts per address per hour.

An account that has not been used for two months and holds nothing but what
RadioPit put there is deleted. That means the starter stations, and any the web
player saved for a new visitor that were never edited since (see
[`autoAdded`](02-library.md#station)). So a throwaway test account you make
while developing may disappear. Add one station of your own and it stays.

## Signing out

There is nothing to tell the server: forget the key locally and close the
WebSocket. A key cannot be revoked or rotated, so "sign out on all devices"
does not exist.

## Deleting an account

There is no request for this, so do not offer a button that claims to do it.
Send users who ask to
[Delete Your Account](https://radiopit.fm/privacy/#delete-account) in the
privacy policy, which says how to ask RadioPit and what is deleted. They need
their key for it, so let them see and copy it in your client. The account is
shared by every client they use, and deleting it cannot be undone.

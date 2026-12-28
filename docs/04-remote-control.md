# 4. Remote control

Every RadioPit app can show a **"Playing on…"** list of the account's players
and drive one of them: start and stop it, change station, change its volume.
Your client can take part in either role, or both:

- a **player** — shows up in the other apps' lists and obeys their commands;
- a **controller** — lists the other players and sends them commands.

It all happens on the [WebSocket](03-live-sync.md), after an `AUTH_OK` that
carries `protocol >= 1`. Devices are not saved in the account: a device exists
for exactly as long as its socket is open and pinging.

RadioPit does keep a record, for 90 days, of when a device registers and
disconnects and which commands it sends. The record is tied to the account and
includes the IP address, but not the device's name or what is played
([more about privacy](08-good-client.md#privacy)).

## Overview

```
 controller                     server                       player
     │  DEVICE_HELLO ─────────────▶ │ ◀───────────── DEVICE_HELLO │
     │ ◀──────────── DEVICES [...] ─┼─ DEVICES [...] ───────────▶ │
     │                              │ ◀──────────── DEVICE_STATE  │
     │ ◀──────────── DEVICE_STATE ──┤                             │
     │  COMMAND {to, action} ─────▶ │ ── COMMAND {from, action} ▶ │
     │                              │ ◀──────────── DEVICE_STATE  │  (its new state)
     │ ◀──────────── DEVICE_STATE ──┤                             │
     │  PING ────────────────────▶  │                             │
     │ ◀──────────── PONG ──────────┤                             │
```

## 1. Register: `DEVICE_HELLO`

Both roles start here. Until you send it you receive none of the messages below.

```json
{ "type": "DEVICE_HELLO",
  "payload": { "deviceId": "k3J9xQ2mT8vL0aZp", "name": "Tray (living-room-pc)",
               "kind": "headless", "canPlay": true } }
```

| Field | Rule |
|---|---|
| `deviceId` | 8–64 characters of `A–Z a–z 0–9 _ -`. **Generate it once and save it**; reuse it on every start. A reconnect with the same id replaces the old entry instead of adding a ghost |
| `name` | 1–40 characters, shown in the list. Make it recognisable: app name plus host name works well |
| `kind` | `web`, `android` or `headless`. `web` and `android` are the official apps; **every other client uses `headless`**, whether or not it has a window of its own |
| `canPlay` | `true` if you are a player. `false` for a controller-only client — you will not appear as a target |

The server answers with `DEVICES` (below), or with
`{ "type": "ERROR", "payload": { "code": "bad_device" } }` if a field breaks a
rule, or `too_many_devices` if the account already has 10 devices online.

One socket is one device. A second `DEVICE_HELLO` on the same socket replaces
the first.

## 2. Keep alive: `PING`

```json
{ "type": "PING" }
```

Send it every **25 seconds**. A device not heard from for 60 seconds is dropped
from everyone's list. The answer:

```json
{ "type": "PONG", "payload": { "registered": true } }
```

`registered: false` means the server no longer knows this socket as a device
(e.g. it was dropped as stale while your machine slept): send `DEVICE_HELLO`
again.

## 3. The device list: `DEVICES`

Sent to every registered device of the account whenever a device joins or
leaves.

```json
{ "type": "DEVICES",
  "payload": [
    { "deviceId": "k3J9xQ2mT8vL0aZp", "name": "Tray (living-room-pc)", "kind": "headless",
      "canPlay": true, "state": { "state": "playing", "stationId": "6650aa…", "volume": 80 } },
    { "deviceId": "a81Fh2…", "name": "Web (Firefox on Linux)", "kind": "web",
      "canPlay": true, "state": null }
  ] }
```

The list includes **you** — filter out your own `deviceId`. `state` is the last
`DEVICE_STATE` that device sent, or `null` if it has not sent one. Each message
is the complete list: replace yours, don't merge.

## 4. As a player: report your state

Send `DEVICE_STATE` whenever your state changes — and right after
`DEVICE_HELLO`, so controllers have something to show:

```json
{ "type": "DEVICE_STATE",
  "payload": { "state": "playing", "stationId": "6650aa…", "volume": 80 } }
```

| Field | |
|---|---|
| `state` | **required**: `playing`, `paused`, `stopped`, `connecting` or `error` |
| `stationId` | the `_id` of the station from the user's library, if one is loaded |
| `volume` | 0–100 |
| `output` | optional, ≤120 characters: the audio device, e.g. `"USB DAC"` |
| `mode` | optional, `normal` or `bitperfect`. Leave it out unless you really play bit-perfect (no software volume or EQ) |

The whole payload is dropped if any field breaks its rule, so validate before
sending. Each message replaces the previous state completely: always send every
field you have, not just the one that changed. Throttle volume changes from a
dragged slider (the official apps send at most one every 100 ms).

Use `error` when a command could not be carried out — an unknown station, a
stream that would not start — so the controller can show it.

## 5. As a player: obey commands

```json
{ "type": "COMMAND",
  "payload": { "from": "a81Fh2…", "action": "SET_STATION", "params": { "stationId": "6650aa…" } } }
```

| `action` | `params` | What the official players do |
|---|---|---|
| `PLAY` | `{}` | resume the current station; if none, play the first station in the library |
| `PAUSE` | `{}` | stop playing (live radio has nothing to pause; stopping is fine) |
| `SET_VOLUME` | `{ "volume": 0–100 }` | set volume for this session only — don't overwrite the user's saved volume |
| `SET_STATION` | `{ "stationId": "…" }` | play that station from the library; report `error` if you don't have it |
| `SET_EQ` | `{ "gains": [10 numbers, ±12 dB], "on": true }` | 10-band equalizer. Ignore it if you have none |
| `SET_MODE` | `{ "mode": "normal" \| "bitperfect" }` | ignore unless you support bit-perfect output |
| `SET_OUTPUT` | `{ "output": "…" }` | switch audio device by name. Ignore if you don't support it |

The official web player ignores commands while it is itself controlling
another device (its "Playing on…" is set to something other than "This
browser"). It still appears in `DEVICES` with `canPlay: true` then, so a
command you send it can be relayed and have no effect — if its state does
not change, that is the likely reason.

The server checks `params` before relaying, but check them again yourself —
the sender is another client, not the server. Ignore actions you do not
support or recognise. After acting, send a fresh `DEVICE_STATE`.

**A command means the user is somewhere else.** Do not pop up windows or
notifications because of one, and do not persist anything it changes beyond
what playback naturally changes (e.g. "last played station" is fine).

Offer the user a way to switch the incoming direction off. The simplest:
register with `canPlay: false` — you then disappear from other devices' lists
but can still control them.

## 6. As a controller: send commands

```json
{ "type": "COMMAND",
  "payload": { "to": "k3J9xQ2mT8vL0aZp", "action": "SET_VOLUME", "params": { "volume": 40 } } }
```

`to` must be a `deviceId` from the current `DEVICES` list with `canPlay: true`.
You only ever reach devices of your own account. Refusals come back as `ERROR`:

| `code` | |
|---|---|
| `not_registered` | send `DEVICE_HELLO` first |
| `unknown_target` | that device is gone or cannot play |
| `bad_command` | unknown action or invalid params |

There is no acknowledgement on success. You see the effect in the target's next
`DEVICE_STATE`:

```json
{ "type": "DEVICE_STATE",
  "payload": { "deviceId": "k3J9xQ2mT8vL0aZp", "state": "playing", "stationId": "6650aa…", "volume": 40 } }
```

(Incoming `DEVICE_STATE` carries the `deviceId`; the one you send does not.)

To show the station name and logo, look up `stationId` in your own copy of the
library — it is the same account, so you have it.

If the target reports `mode: "bitperfect"`, the official apps grey out volume
and EQ: those commands would be ignored.

## Checklist

- [ ] `deviceId` generated once and persisted
- [ ] `DEVICE_HELLO` after every `AUTH_OK` with `protocol >= 1`
- [ ] `PING` every 25 s; re-hello on `registered: false`
- [ ] own device filtered out of `DEVICES`
- [ ] player: `DEVICE_STATE` after hello and after every change, all fields each time
- [ ] player: unknown actions and bad params ignored, never crash
- [ ] a setting to turn incoming control off

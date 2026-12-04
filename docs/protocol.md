# Pureplay Accessory API

Version 1.1 - early access. Revised 2026-11-24.

By using the Pureplay Accessory API you agree to the Pureplay Accessory API Terms in TERMS.md.

> **Status: early access.** Version 1 ships in Pureplay's early-access builds. Until Pureplay leaves
> early access it can still change in ways that break existing apps; every such change is listed in
> [`CHANGELOG.md`](../CHANGELOG.md) with the date of the game update that carries it. See
> [Implementation status](#implementation-status) for what works today.

## What it is

Pureplay Accessory lets your app see what is happening in a round of golf as it happens, and optionally
expose typical game controls but not inject launch data.

It is a WebSocket you connect to and JSON messages you exchange. If you can use a WebSocket, you
can build for Pureplay.

Things we expect people to build:

- stream overlays, scoreboards and shot tracers
- physical button boxes, tournament consoles and bay hardware
- accessibility controllers
- shot loggers, coaching dashboards and practice tools

## Why a WebSocket

We looked at plain HTTP polling, server-sent events, a raw TCP socket and a few other options.
WebSocket won because it is the only one that is browser-native, push-based and bidirectional at
the same time. Overlays need to run in a browser with no shim, hardware needs low latency, and both
events and commands need to share one connection.

Version 1 is WebSocket only. If you need something other than a network socket, talk to us.

## Before you start

In Pureplay, open **Settings > Accessories**. Three switches matter:

- **Allow apps from** - *Nowhere* (off), *This PC* (loopback only) or *Your network* (every
  interface). The tab shows the address apps should connect to, on port **9770** by default.
- **Ask about new apps** - when off, new apps are turned away and only previously approved apps
  connect.
- **Let Apps Change Aim and Club** - the master switch for commands. When off, every app is
  read-only whatever it was granted.

Changes take effect when the player presses Apply or Save. Changing *Allow apps from* drops every
connection; approved apps reconnect with their saved token.

If your app runs on the same PC as the game, use `localhost` with *This PC*. If it runs on a phone,
tablet or a second PC, the player must choose *Your network* and you use the game PC's address. UDP
multicast is a possible expansion in a later version.

> **IPv4 only.** Pureplay listens on IPv4 (`127.0.0.1` for *This PC*, every IPv4 interface for
> *Your network*). On some platforms `localhost` resolves to the IPv6 address `::1` first, and a
> client that does not fall back to IPv4 reports **connection refused** even though the game is
> listening. If you see that, connect to `127.0.0.1` instead of `localhost`.

---

## Quick start

A complete working client. Paste into an HTML file and open it while the game is running.

```html
<pre id="log"></pre>
<script>
// Two things are required by the transport:
//   1. ask for the "binary" subprotocol - it is the only one the server offers, and the
//      handshake response echoes it (Sec-WebSocket-Protocol: binary);
//   2. read frames as binary - the server never sends text frames, so decode before parsing.
const ws = new WebSocket("ws://localhost:9770/", "binary");
ws.binaryType = "arraybuffer";

ws.onopen = () => {
  // Say who you are. Send back the token we were given last time, if we have one.
  ws.send(JSON.stringify({ type: "pair", data: {
    client: "My First Overlay",
    token: localStorage.getItem("ppaccessory_token")
  }}));
};

ws.onmessage = (e) => {
  const text = (typeof e.data === "string")
    ? e.data
    : new TextDecoder("utf-8").decode(e.data);
  const msg = JSON.parse(text);

  if (msg.type === "pairing.pending") {
    log("Check the game - approve the connection request.");
  }

  if (msg.type === "paired") {
    // Save the token so next time we connect without a prompt.
    localStorage.setItem("ppaccessory_token", msg.data.token);
    ws.send(JSON.stringify({ type: "subscribe", data: { snapshot: true } }));
    log("Connected.");
  }

  if (msg.type === "event") {
    log(msg.event + " " + JSON.stringify(msg.data));
  }
};

function log(s) { document.getElementById("log").textContent += s + "\n"; }
</script>
```

The first time you run it, Pureplay asks the player to approve your app. After that it connects
silently.

---

## Connecting

### 1. Open the socket

```
ws://<host>:9770/
```

The server immediately sends a `hello`:

```json
{ "type": "hello", "data": {
    "protocol": "ppaccessory",
    "version": 1,
    "minorVersion": 1,
    "game": "Pureplay",
    "gameVersion": "1.4.2",
    "paired": false,
    "connectionId": "c-8f21a3c0d4e5",
    "serverInstanceId": "s-3b90f1e2a7b8",
    "capabilities": {
      "events": ["state.snapshot", "context.invalidated", "session.mode_changed",
                 "launch_monitor.connected", "launch_monitor.disconnected",
                 "launch_monitor.ready_changed", "launch_monitor.armed", "launch_monitor.disarmed",
                 "match.started", "match.ended", "match.paused", "match.resumed",
                 "match.settings_changed", "wagers.updated",
                 "hole.started", "hole.completed", "turn.changed", "phase.changed",
                 "player.joined", "player.left", "player.changed",
                 "player.club_changed", "player.aim_changed",
                 "player.bag_changed",
                 "shot.initialized", "shot.launched", "shot.impact", "shot.completed",
                 "shot.cancelled", "shot.replayed", "shot.ready_changed",
                 "replay.started", "replay.ended",
                 "lie.changed", "ruling.required", "ruling.resolved", "score.updated"],
      "commands": ["aim.nudge", "aim.set", "aim.reset",
                   "club.set", "club.next", "club.prev", "club.reset"],
      "snapshotSections": ["session", "launchMonitor", "settings", "course", "hole", "turn",
                           "players", "scorecard", "wagers", "shot", "readiness", "lie", "ruling"]
    }
} }
```

Check `version` is one you support; `minorVersion` tells you which additions the game has (see
[Version 1.1 additions](#version-11-additions)). A game from before 1.1 sends no `minorVersion`. **Ignore any field you do not recognise**, in this and every
other message - we add fields over time and that must not break your app.

`capabilities` lists exactly what this build supports, so you can degrade gracefully against older
or newer versions instead of hard-coding assumptions. `events` lists **exact event names**, never
families: an event that is not listed is never sent. Match them with the same rule as a
subscription filter. `gameVersion` is an opaque string (development builds report
`"LocalDevBuild"`). `paired` is always `false` here, because `hello` arrives before you pair.

`serverInstanceId` changes when Pureplay restarts. `connectionId` changes on every socket. Compare
them to tell a dropped socket apart from a game restart. Both are opaque strings.

### 2. Pair

Send this as your first message, always:

```json
{ "type": "pair", "data": {
    "client": "My First Overlay",
    "version": "1.0",
    "token": null
} }
```

- `client` is the name shown to the player in the approval prompt. Use something recognisable.
- `token` is `null` the first time. After that, send the token you saved.

There is no password to copy and no config file to edit. If you have no token, the game shows an
approval prompt and you get:

```json
{ "type": "pairing.pending", "data": { "expiresInSec": 60 } }
```

Show the user something like "Approve the connection in Pureplay", then wait.

`pairing.pending` is sent when your request reaches the front of the queue, and that is when its
countdown starts; a request behind another one waits silently first. The rules around the prompt:

- One pending request per device address. A second `pair` from the same address while one is
  waiting gets `bad_request`, as does a second `pair` on the socket that is already waiting, and a
  `pair` without a token on a socket that is already paired ("Already paired.").
- After a request from your address is **denied, times out, or its app is removed** in Pureplay,
  further `pair` messages from that address are answered `rate_limited` with `retryAfterMs` (two
  minutes by default) and the socket then closes `4429`. No prompt is shown. Honour
  `retryAfterMs` before trying again.
- A valid saved token is never subject to the queue or the cooldown.
- If the player has turned off **Ask about new apps**, `pair` without a valid token is answered
  `forbidden_scope` and the socket closes `4403`. Tell the user to turn it back on in Settings >
  Accessories; do not retry automatically.
- Pureplay accepts a limited number of connections (eight by default). Beyond that a socket is
  closed `4429` without a `hello`.

Every refusal of a `pair` that closes the socket is a `response` first (`unauthorised`,
`forbidden_scope` or `rate_limited`, carrying your `pair` message's `id`), then the close frame with
the code from the table below.

On success, whether by prompt or by a valid saved token:

```json
{ "type": "paired", "data": {
    "token": "PPA-6F1C2A9B3D4E4F50A1B2C3D4E5F60718",
    "clientId": "B1E7B0C2-9A3F-4C1D-8E2B-5F6A7B8C9D0E",
    "scopes": ["read", "control"]
} }
```

`token` and `clientId` are opaque strings of up to 64 characters. Store them, compare them, never
parse them.

**Save the token.** Send it on every future connection and the player is never prompted again.

`scopes` tells you what you were granted. `read` means events and state. `control` means you may
also send commands. The player chooses at the prompt, so **do not assume you have `control`** -
check for it and hide your control UI if it is absent.

The player can see every paired app in Settings > Accessories and remove any of them at any time.
Removing an app sends it an `unauthorised` response and closes its connection with `4401`. That
response answers nothing you sent, so its `id` is `null`.

The game knows your app only by its token. The name and address are labels for the player. An app
that loses its token and pairs again is a new app: the player is asked again, and the old entry stays
in Settings until they remove it.

### 3. Subscribe

```json
{ "type": "subscribe", "id": "sub-1", "data": {
    "events": ["shot.*", "turn.changed", "hole.*"],
    "snapshot": true
} }
```

- `events` accepts exact names or a **trailing family wildcard** such as `shot.*`. Patterns like
  `*.changed` are not supported. Omit `events`, or send an empty list, to receive everything. Note
  that `shot.*` includes `shot.ready_changed`.
- A name that matches no event is accepted without error and simply never matches, so check
  spelling against `hello.capabilities.events`.
- Subscribing again replaces your filter; it does not add to it.
- `snapshot: true` sends the full current state immediately. Recommended.

**You receive no events until you subscribe.** Before that, a paired connection gets only
responses and the snapshots it asks for with `state.get`. `subscribe` is acknowledged with
`{ "type": "response", "id": "sub-1", "ok": true, "data": {} }` before the snapshot.

**Ordering guarantee.** When you subscribe with `snapshot: true`, Pureplay activates the
subscription and captures the snapshot in the same step, then sends the snapshot before any live
event. The snapshot carries a `seq`, and every event after it has a higher `seq`. You will never
receive an event that is already reflected in the snapshot you were given, and you will never miss
one that is not.

---

## Message envelope

Every event looks like this:

```json
{ "type": "event",
  "event": "shot.completed",
  "seq": 128,
  "time": "2026-07-27T14:03:11.123Z",
  "data": { } }
```

- `seq` counts **only `type: "event"` messages**, on this connection, starting at 1 and increasing
  by exactly one. Responses and other message types do not consume a sequence number.
- `time` is the time Pureplay raised the event, in UTC. Not the time you received it.
- `data` holds the payload documented below.
- Entity identifiers (`matchId`, `shotId`, `playerId`, `rulingId`) always live **inside `data`**,
  never in the envelope.

**Names are case-insensitive; field names are not.** Pureplay matches message types' event and
command names (`club.next`, a subscription's `shot.*`) without regard to case, and always sends them
in lower case. JSON property names must be spelled exactly as documented.

**`id` is optional.** Any message you send may carry an `id` of up to 64 characters, and the
`response` to it echoes it back. A message without one is still answered, with `"id": null`. A
response the game sends unprompted (your app was removed) also has `"id": null`.

If `seq` jumps, you missed something. Request a fresh snapshot (see below).

### Payloads are complete objects, not deltas

Every event payload is a **complete, self-contained object** for the thing it describes. We do not
send partial patches. Change events additionally carry `previous` and `current` where a before and
after is meaningful.

- A field that is **absent** was not applicable to this event.
- A field that is **`null`** is known to be empty or unavailable right now.
- Property names are `lowerCamelCase` everywhere.

### Resynchronising

`state.get` is a **request, not a command** - it needs only the `read` scope.

```json
{ "type": "state.get", "id": "s-17" }
```

You get back a normal snapshot event tagged with your request id:

```json
{ "type": "event", "event": "state.snapshot", "requestId": "s-17",
  "seq": 129, "time": "...", "data": { } }
```

---

## Readiness: when is it safe to act

This is the signal to build on, for both UI state and physical hardware. Do not try to work
readiness out yourself from `phase` and `turn` - it depends on conditions we do not all expose
individually, so Pureplay computes it for you.

```json
{ "type": "event", "event": "shot.ready_changed", "seq": 130, "time": "...", "data": {
    "shotId": "shot-42",
    "playerId": 1,
    "ready": true,
    "controllable": true,
    "allowedCommands": ["aim.nudge", "aim.set", "aim.reset",
                        "club.set", "club.next", "club.prev", "club.reset"],
    "blockers": []
} }
```

When something is in the way:

```json
{ "shotId": "shot-42", "playerId": 1,
  "ready": false, "controllable": false,
  "allowedCommands": [],
  "blockers": ["awaiting_decision"] }
```

- **`ready`** - the game is genuinely waiting for this shot to be played.
- **`controllable`** - the game will accept commands for this player right now from an app that
  holds the `control` scope. It is the same for every connected app: a read-only app sees it too, and
  still may not send commands. Scope says whether you are authorised at all, `controllable` says
  whether the game currently permits it.
- **`allowedCommands`** - the commands the game accepts **right now**: a subset of
  `hello.capabilities.commands`, which is everything this build knows. It is empty when
  `controllable` is false. Inside a training drill that aims for the player there are no `aim.*`
  commands, and `club.reset` is absent when Pureplay's club suggestion is off for the match or the
  player. A command outside this list is answered `not_allowed`. Drive your UI from it rather than
  hard-coding our rules.
- **`blockers`** - why not, when `ready` or `controllable` is false.
- **`shotId`** is the shot waiting to be played, and `null` when there is none (between one shot
  being recorded and the next being set up). **`playerId`** is the player who is up, `null` when
  nobody is.

Blocker values:

| Blocker | Meaning |
|---|---|
| `not_in_play` | No round in progress, or still loading |
| `interrupted` | The match is paused, or the game is between phases |
| `not_your_turn` | No player is up, or the player who is up is seated on another machine |
| `shot_in_progress` | The ball is moving or the shot is still being resolved |
| `awaiting_decision` | The game is waiting on the player for a ruling that blocks play |
| `controls_disabled` | The player has turned off **Let Apps Change Aim and Club** in Settings > Accessories |

More than one can be present. An empty list with `ready: true` means go. `controls_disabled` is
the one blocker that does not affect `ready`: you can see `ready: true, controllable: false,
blockers: ["controls_disabled"]`, meaning the shot is waiting but apps may not steer it.

These say **why you cannot act**, not what the game is doing. If you need the detail - which menu,
which ruling, why play stopped - read `phase`, `ruling` and the match events. We deliberately keep
this list short and stable so your control logic does not have to track our internal states.

The event fires on **both** transitions - entering and leaving readiness, and only when something
in the object actually changed. The same object appears in the snapshot as `readiness`, so a
client that connects late is never out of step: read it from the snapshot, do not wait for the
event.

Rate limiting is deliberately **not** a blocker. It is a property of your connection, not of the
golf shot, and it surfaces in the command response instead.

---

## Event reference

Example ids below (`match-123`, `shot-42`, `ruling-9`) are illustrative. Real `matchId` and
`shotId` values are UUID strings; `rulingId` is `ruling-<n>`. Treat all of them as opaque.

### Lifecycle, in order

- Loading a course with no round in play: `context.invalidated { reason: "loading" }`.
- The first hole begins: `match.started`, then `hole.started`. (`phase.changed` to `InitHole`
  comes just before both: the phase is published first, and its arrival is what starts the round.)
- Every later hole: `hole.started`.
- The round finishes: `match.ended { reason: "completed" }`. The results stay on screen.
- The player leaves those results (to the menu or another course): `context.invalidated
  { reason: "ended" }`.
- The player quits to the menu mid-round: `match.ended { reason: "abandoned" }`, then
  `context.invalidated { reason: "ended" }`.
- A practice restart mid-round: `match.ended { reason: "abandoned" }`, then
  `context.invalidated { reason: "reset" }`.

When a round is abandoned, a shot that was set up and not hit is closed first with `shot.cancelled`.
No `player.left` is sent for the players of the abandoned round: `match.ended` lists them in
`standings`, and `context.invalidated` ends everything you knew about the match.

`match.started` is sent once, when the round starts. A client that connects mid-round never sees
it; its snapshot has everything it needs. `match.paused`, `match.resumed` and `match.ended` go to
every subscriber while a round is in progress, including one that connected mid-round. The current
pause state is `session.paused` in the snapshot.

### Multiplayer

The API is meant to run on the machine that is **hosting** the round. On a machine that joined
someone else's round, readiness is approximate (it may never report `shot_in_progress`), and the
shot family (`shot.*`), `hole.completed` and the answers in `ruling.resolved` are not sent.
`lie.changed` is sent there, once per shot when the host's resting position arrives, with `shotId`
`null` and never with reason `teed`. `handedness`, `profileId` and the club in `shot.initialized`
are known only for players seated on the connected machine.

### Match

**`match.started`**
```json
{ "matchId": "match-123", "courseId": "StAndrews", "courseName": "St Andrews",
  "holeCount": 18, "totalPar": 72, "scoringModel": "Stroke",
  "isTeamGame": false, "playerIds": [1, 2] }
```
`scoringModel` is one of `Stroke`, `Stableford`, `MatchPlay`.

**`match.ended`**
```json
{ "matchId": "match-123", "reason": "completed",
  "standings": [ { "playerId": 1, "rank": 1, "totalStrokes": 71, "toPar": -1 },
                 { "playerId": 2, "rank": 2, "totalStrokes": 76, "toPar": 4 } ] }
```
`reason` is one of `completed`, `abandoned`. `rank` is `null` when the round was abandoned before it
was scored. `toPar` is `null` unless the scoring model is `Stroke`.

**`match.paused`** / **`match.resumed`**
```json
{ "matchId": "match-123" }
```
Sent when the game pauses and resumes. While paused, readiness carries the `interrupted` blocker.
**Current builds have no in-round menu that pauses the game, so these events are not sent yet** and
`session.paused` stays `false`. Handle them anyway: they will arrive when a pause returns.

**`context.invalidated`**
```json
{ "reason": "loading", "matchId": null }
```
Raised when previous shot, lie and player context can no longer be trusted - course loading, a
round reset, or a return to the main menu. **If you drive physical hardware, treat this as a
command to return to a safe neutral state.** `reason` is one of `loading`, `reset`, `ended`.

### Hole

**`hole.started`**
```json
{ "matchId": "match-123", "holeNumber": 7, "par": 4, "strokeIndex": 3,
  "yards": 410, "pin": [420.0, 91.0, 4.1], "playerIds": [1, 2] }
```
`pin` is the cup in play, [restricted to approved apps](#restricted-to-approved-apps). This event is sent before the game picks who tees off, so `yards` is
measured from the tee all the players share. It is `null` when the players are on different tees, and
when the course has no yardage for the shared tee. Read `hole.yards` from the snapshot once a turn
has started to get the yardage from the active player's tee.

**`hole.completed`**
```json
{ "matchId": "match-123", "holeNumber": 7,
  "results": [ { "playerId": 1, "holeStrokes": 3, "grossToPar": -1,
                 "netToPar": -2, "holeResult": "Birdie", "holedOut": true },
               { "playerId": 2, "holeStrokes": 5, "grossToPar": 1,
                 "netToPar": 1, "holeResult": "Bogey", "holedOut": true } ] }
```

### Turn and phase

**`turn.changed`**
```json
{ "matchId": "match-123", "previousPlayerId": 2, "currentPlayerId": 1,
  "holeNumber": 7, "reason": "next_player" }
```
`reason` is one of `new_hole`, `next_player`. `previousPlayerId` is `null` for the first turn of a
round. The event is not sent when the turn simply clears at the end of a hole (the snapshot shows
`turn.activeShooterId` as `null`), nor when the same player is selected again on the same hole.

**`phase.changed`**
```json
{ "matchId": "match-123", "previous": "ResolveShot", "current": "AwaitShot" }
```
Phases: `InitMatch`, `InitHole`, `TurnSelect`, `AwaitShot`, `ResolveShot`, `HoleScoring`,
`MatchEnd`. For deciding whether to act, prefer `shot.ready_changed` over this.

### Players

**`player.joined`** - the complete player object (see the snapshot for its shape).

**`player.left`**
```json
{ "playerId": 3 }
```

**`player.changed`** - a player's identity changed; carries the complete current object plus a
reason.
```json
{ "playerId": 1, "current": { }, "reason": "handedness_changed" }
```
`reason` is one of `name_changed`, `team_changed`, `handicap_changed`, `local_changed`,
`finished_changed`, `handedness_changed`, `profile_changed`. Scores, ball, aim and club are not
reported here; they have their own events.

**`player.club_changed`**
```json
{ "playerId": 1, "shotId": "shot-42",
  "previous": "Iron7", "current": "Iron8",
  "previousClubId": "9b1c0000-0000-0000-0000-000000000001",
  "currentClubId": "9b1c0000-0000-0000-0000-000000000002",
  "reason": "user_selected" }
```
`reason` is one of `user_selected`, `api_command`, `auto` (Pureplay's own suggestion, or the club
carried over, at the start of a turn). `previous` is the club held before the change, carried over
from the previous turn when this is the first change of a turn; it is `null` only when Pureplay has
not seen a club for that player yet. Sent for players seated on the connected machine.
`previousClubId` / `currentClubId` are bag ids (see *The bag*); `null` when the held club is not a
bag entry.

**`player.aim_changed`**
```json
{ "playerId": 1, "shotId": "shot-42",
  "previous": [418.0, 90.0, 4.1], "current": [420.0, 91.0, 4.1],
  "reason": "api_command" }
```
`previous` and `current` are the aim positions,
[restricted to approved apps](#restricted-to-approved-apps): the event still tells you the aim moved.
For an approved app either is `null` when the aim marker is hidden (on the green, or close enough to
aim straight at the cup). `reason` has the same values as `player.club_changed`: `user_selected`,
`api_command` or `auto`.

**`player.bag_changed`** - the player's bag changed (a club added, removed or edited, or another bag
made active). Carries the complete bag; replace your copy.
```json
{ "playerId": 1, "bag": [ ... ] }
```
`bag` has the shape documented under *The bag* and is `null` for a player seated on another machine.
A `clubId` you were holding may no longer exist after this event.

### Shot

Every shot gets a **stable `shotId`** when `shot.initialized` fires. It appears on every event
belonging to that shot and is never reused within a match. A mulligan or re-hit creates a **new**
`shotId` that points back at the original.

**`shot.initialized`**
```json
{ "shotId": "shot-42", "matchId": "match-123", "playerId": 1,
  "holeNumber": 7, "strokeNumber": 2,
  "ballLocation": [141.0, 92.7, 3.9], "club": "Iron7",
  "clubId": "9b1c0000-0000-0000-0000-000000000001",
  "distanceToHoleM": 152.0, "replacesShotId": null }
```
`club` and `clubId` are `null` for a player seated on another machine.

`shot.initialized` is sent once Pureplay has finished setting the shot up, so `club` is the club
suggested for this shot and `ballLocation` is where it will be played from
([restricted to approved apps](#restricted-to-approved-apps)). The events that follow
it, in order: `player.aim_changed` and `player.club_changed` with reason `auto` (when the aim or
club differs from the last shot's), then one `lie.changed` for the ball's lie along the new aim.

**`shot.launched`**
```json
{ "shotId": "shot-42", "playerId": 1,
  "ballSpeedMs": 61.2, "launchAngleDeg": 18.4, "directionDeg": -1.5,
  "backSpinRpm": 5200, "sideSpinRpm": -240 }
```
These are the values the ball actually flew with, after any lie penalty or power adjustment, so a
tracer drawn from them matches the flight. `directionDeg` is positive to the right of the target
line. Spin comes from the launch monitor when one reported it, otherwise it is derived from the
total spin and axis.

**`shot.completed`**
```json
{ "shotId": "shot-42", "matchId": "match-123", "playerId": 1,
  "holeNumber": 7, "strokeNumber": 2,
  "outcome": "Green", "penaltyStrokes": 0, "isPutt": false,
  "carryM": 138.4, "totalM": 145.1, "apexM": 24.6,
  "startDistToHoleM": 152.0, "endDistToHoleM": 7.4,
  "start": [12.4, 88.1, 3.2], "end": [141.0, 92.7, 3.9],
  "lie": "Green", "holeStrokes": 2 }
```
`outcome` is one of `InPlay`, `Green`, `Holed`, `OB`, `Water`, `Lost`, `Unplayable`,
`PenaltyOnly`, `Gimme`, `AutoPutt`. `lie` is the surface the ball stopped on, before any ruling moves
it; a ball in a water hazard reads `Hazard`, as the `lie.changed` after it does.

**`shot.cancelled`**
```json
{ "shotId": "shot-42", "playerId": 1, "reason": "discarded" }
```
`reason` is one of `discarded` (a played shot the game dropped, for example a scramble candidate the
team did not pick) or `superseded` (a shot that was set up but never played: a skipped turn, a
withdrawal, a reset). A superseded shot is cancelled as soon as play moves past it: when the turn
passes to someone else, the hole or round ends, or the course unloads (before `match.ended` and
`context.invalidated`). A mulligan never cancels anything; see `shot.replayed`.

**`shot.replayed`**
```json
{ "shotId": "shot-51", "replacesShotId": "shot-42",
  "playerId": 1, "reason": "mulligan" }
```
`reason` is one of `mulligan`, `rehit`. Sent straight after the replacement's `shot.initialized`.
This is a shot played again; a replay shown on screen is `replay.started`.
A mulligan replays at once: the same player is straight back up. A re-hit comes the next time that
player is up; an out-of-bounds re-hit is automatic and needs no ruling. What a mulligan costs depends
on the round's rules (free, one stroke, or stroke and distance), so do not count it yourself: read
the `score.updated` that follows.

**`replay.started`** / **`replay.ended`**
```json
{ "matchId": "match-123", "shotId": "shot-42", "playerId": 1,
  "holeNumber": 7, "strokeNumber": 2 }
```
A replay of a shot is being shown on the connected machine (the Replay button after a shot, or a
saved replay). `replay.started` is sent when the view cuts to the replay, just before the ball
moves; `replay.ended` when the live view returns, whether the replay ran to its end or was stopped.
`replay.ended` carries `matchId`, `shotId` and `playerId` only. Nothing else is sent for the
replayed flight: no `shot.launched`, `shot.impact` or `shot.completed`. A saved replay from another
round carries that round's `shotId`, which you will not have seen. Replays are per machine: one
shown on another player's machine is not reported here.

**`lie.changed`**
```json
{ "shotId": "shot-42", "playerId": 1,
  "surface": "Fairway",
  "normalWorld": [0.02, -0.05, 0.998],
  "slopeUpDownDeg": 1.2,
  "slopeLeftRightDeg": -0.4,
  "slopeFrame": "target_line",
  "reason": "ball_at_rest" }
```
`reason` is one of `teed` (the ball is on the tee), `ball_at_rest` (it came to rest somewhere new,
a drop included) or `aim_changed` (the ball did not move but the target line did, so the slopes
changed). Only the active player's lie is tracked. While the ball is in the air or not yet placed,
`normalWorld` and the two slopes are `null` and `surface` is the last known value or `null`. Values
are rounded before comparison, so a resting ball does not produce a stream of events.

See the lie conventions section below - the signs are defined precisely and you should read them
before acting on these values.

### Ruling and score

A ruling is a decision Pureplay is waiting on. Some block play (`blocksPlay: true`) and add the
`awaiting_decision` blocker; others are offers the player may ignore by simply playing on. The
rulings Pureplay raises in Version 1:

| Ruling | `outcome` | `allowedActions` | `blocksPlay` |
|---|---|---|---|
| Hazard relief | `Water` | `AcceptShot`, `TakeDrop`, and `Mulligan` when allowed | `false` |
| Unplayable ball, drop needed | `Unplayable` | `TakeDrop`, `AcceptShot` | `false` |
| Choose how many putts to hole out | `Green` | `AcceptShot` | `true` |
| Team ball selection (scramble) | `null`, `playerId` `null` | `AcceptShot` | `true` |

**`ruling.required`**
```json
{ "rulingId": "ruling-9", "shotId": "shot-42", "playerId": 1,
  "outcome": "Water", "reason": "Shot finished in a hazard; relief has been taken",
  "allowedActions": ["AcceptShot", "TakeDrop"],
  "blocksPlay": false }
```

**`ruling.resolved`**
```json
{ "rulingId": "ruling-9", "shotId": "shot-42", "playerId": 1,
  "outcome": "Water", "selectedAction": "TakeDrop",
  "penaltyStrokes": 1, "dropLocation": [130.2, 90.4, 3.8], "resolved": true }
```
`selectedAction` is one of `AcceptShot`, `RehitWithPenalty`, `TakeDrop`, `ConcedeHole`,
`ApplyGimme`, `Discard`, `Mulligan`. `dropLocation` is [restricted to approved apps](#restricted-to-approved-apps); for an approved app it
is `null` when the answer involved no drop.
When a ruling is withdrawn rather than answered (the turn moved on, a reset, or this machine is not
hosting the round) `resolved` is `false`, `selectedAction` and `dropLocation` are `null` and
`penaltyStrokes` is `0`.

`outcome` is why the ruling was raised (`Water` for hazard relief), not the result of a later shot.
A ruling with `blocksPlay` `false` (hazard relief, a drop offer) stays open while the player may
still answer it. Playing the next shot accepts it: `ruling.resolved` then arrives with
`selectedAction` `AcceptShot` and `resolved` `true`, once that shot has come to rest, just ahead of
its `shot.completed`. It is not sent at launch, because a swing that does not count (a lost ball)
leaves the offer open.

**`score.updated`**
```json
{ "matchId": "match-123", "shotId": "shot-42",
  "holeNumber": 7, "playerId": 1, "teamIndex": null,
  "holeStrokes": 3, "totalStrokes": 32,
  "grossToPar": -1, "netToPar": -2,
  "holeResult": "Birdie", "holedOut": true,
  "final": true, "reason": "hole_completed" }
```
`reason` is one of `shot_completed`, `ruling_resolved`, `hole_completed`, `corrected` (a change
with no single cause, such as a score recomputed). `final` is `true` only with reason
`hole_completed`: until then a mulligan can still undo a hole-out. `holeResult` is one of `Eagle`,
`Birdie`, `Par`, `Bogey`, `DoubleBogey`, clamped at both ends (an albatross reports `Eagle`, a
triple bogey reports `DoubleBogey`).

`grossToPar`, `netToPar` and `holeResult` are `null` before the player's first stroke on the hole.
`netToPar` is also `null` in match play. `holedOut` is `false` for a conceded hole. In team games `teamIndex` is
populated; one event is still sent per player, never per team.

Pureplay publishes the interpreted result so you never have to reimplement our scoring rules.

---

## The state snapshot

Everything at once. Most overlays need only this plus `turn.changed` and `shot.completed`.

```json
{ "session": { "apiVersion": 1, "matchId": "match-123", "phase": "AwaitShot",
               "isTeamGame": false, "scoringModel": "Stroke", "matchActive": true,
               "paused": false },
  "course":  { "courseId": "StAndrews", "displayName": "St Andrews",
               "holeCount": 18, "totalPar": 72 },
  "hole":    { "number": 7, "par": 4, "strokeIndex": 3, "yards": 410,
               "pin": [420.0, 91.0, 4.1] },
  "turn":    { "activeShooterId": 1, "remainingPlayerIds": [1, 2] },
  "players": [ { "playerId": 1,
                 "profileId": "p-77c1",
                 "name": "Joe",
                 "handedness": "RH",
                 "isLocal": true,
                 "teamIndex": 0,
                 "handicap": 8.0,
                 "totalStrokes": 31,
                 "toPar": 2,
                 "finished": false,
                 "hole": { "strokes": 2, "putts": 0, "holedOut": false,
                           "onGreen": true, "handicapStrokes": 1 },
                 "ball": [141.0, 92.7, 3.9],
                 "aim": [420.0, 91.0, 4.1],
                 "club": "Iron7",
                 "clubId": "9b1c0000-0000-0000-0000-000000000001",
                 "lie": "Green",
                 "distanceToHoleM": 7.4,
                 "bag": [
                   { "clubId": "3f2a0000-0000-0000-0000-000000000002", "type": "Driver", "name": "Driver" },
                   { "clubId": "9b1c0000-0000-0000-0000-000000000001", "type": "Iron7", "name": "7 Iron" } ] } ],
  "shot":    { "shotId": "shot-42", "playerId": 1, "holeNumber": 7,
               "strokeNumber": 2, "state": "AwaitingLaunch" },
  "readiness": { "shotId": "shot-42", "playerId": 1,
                 "ready": true, "controllable": true,
                 "allowedCommands": ["aim.nudge", "aim.set", "aim.reset",
                                     "club.set", "club.next", "club.prev", "club.reset"],
                 "blockers": [] },
  "lie":     { "surface": "Green",
               "normalWorld": [0.02, -0.05, 0.998],
               "slopeUpDownDeg": 1.2,
               "slopeLeftRightDeg": -0.4,
               "slopeFrame": "target_line" },
  "ruling":  null }
```

- `session.scoringModel` is one of `Stroke`, `Stableford`, `MatchPlay`, and `null` in the main menu.
- `session.paused` is `true` while the game is paused (between `match.paused` and
  `match.resumed`). Current builds never pause a round, so it is always `false` for now.
- `players[].ball` and `players[].aim` are `null` when the ball is not placed yet or the aim marker
  is hidden.
- `shot` is the shot waiting to be played or in flight. `shot.state` is `AwaitingLaunch` while the
  game waits for the shot, else `Resolving`. Once the shot is recorded, `shot` is `null` until the
  next one is set up.
- `players[].toPar` is **gross** strokes over par across the holes that player has completed.
- `players[].lie` and `lie.surface` are the course's own surface names, not a closed list. Common
  values: `Tee`, `Fairway`, `Fringe`, `Semi`, `Rough`, `DeepRough`, `Bunker`, `Green`, `Water`,
  `Hazard`. Expect others on some courses, and `null` when unknown.
- `ruling` is the active player's pending ruling, else the first one that blocks play. A ruling
  that is only an offer (hazard relief, an unplayable drop) is shown here without the
  `awaiting_decision` blocker.
- `hole.yards` is measured from the active player's tee, and is `null` when the course has no
  yardage for that tee.

### The bag

`players[].bag` is the player's active bag in the order Pureplay shows it, or `null` for a player on
another machine. Each entry:

| Field | Meaning |
|---|---|
| `clubId` | Opaque id, the value `club.set` takes. Stable while the club stays in the bag |
| `type` | One of `Driver`, `Wood2` to `Wood9`, `Hybrid2` to `Hybrid9`, `Iron1` to `Iron9`, `PitchingWedge`, `GapWedge`, `SandWedge`, `LobWedge`, `Putter` |
| `name` | The club's display name, as the player sees it in Pureplay |

That is the whole entry: no loft, make or model. A bag can hold two clubs of the same `type` (two sand
wedges, say), which is why `club.set` takes an id and not a type; tell them apart by `name`. `players[].clubId` is the held club's id. It is `null` when the
player is holding a club that is not in the bag, and for a player seated on another machine.

### Empty and transitional states

The snapshot is always valid, whatever the game is doing. Sections that do not currently apply are
**`null`** - never missing, never stale, never a placeholder you have to detect.

| Situation | What the snapshot looks like |
|---|---|
| Main menu | `session.matchActive` false, `session.matchId` and `session.scoringModel` `null`; `course`, `hole`, `turn`, `shot`, `lie`, `ruling` all `null`; `players` empty |
| Match loading | `session.matchActive` false, `course` populated, `hole`, `turn`, `shot`, `lie`, `ruling` `null`, `readiness.blockers` contains `not_in_play`. `players` may already list the players as they join |
| No active player | `turn.activeShooterId` `null`, `shot` `null` |
| Between shots (the result is showing, or a ruling is pending) | `shot` `null`, `readiness.shotId` `null`; `turn` still shows who just played |
| Ball not yet placed | `shot` populated, `lie` `null` |
| Player holed out | player's `hole.holedOut` true, `shot` `null` until the next turn |
| Ruling pending | `ruling` populated; `readiness.blockers` contains `awaiting_decision` when it blocks play |
| Match ended, results showing | `session.matchActive` false, `course` and `players` retained, `shot` and `lie` `null` |

### Restricted to approved apps

World-space positions and the `aim.set` command are available to **approved apps only**. Contact
Pureplay Golf for further information.

- These fields are `null` for an app that is not approved:
  - `hole.pin` (snapshot and `hole.started`)
  - `players[].ball` and `players[].aim` (snapshot, `player.joined`, `player.changed`)
  - `shot.initialized.ballLocation`
  - `shot.completed.start` and `end`
  - `ruling.resolved.dropLocation`
  - `player.aim_changed.previous` and `current`
  - `aim` in the response to an aim command
- An approved app receives each as an `[x, y, z]` array in metres, world space. The examples in this
  document show that form, and show `aim.set` in `allowedCommands`.
- `player.aim_changed` still fires when the aim moves.
- For an app that is not approved, `aim.set` is answered `forbidden_scope` and is not in
  `readiness.allowedCommands`. It stays in `hello.capabilities.commands`. `aim.nudge` and `aim.reset`
  work as before.
- Distances, elevations, slopes and `normalWorld` are not restricted.

### Units and conventions

- Distances are **metres**, speeds **metres per second**, angles **degrees**, spin **RPM**.
- Positions are `[x, y, z]` arrays in metres, world space, `z` up. They are
  [restricted to approved apps](#restricted-to-approved-apps); every other app receives `null`.
- Enumerated values are always **strings** (`"AwaitShot"`, `"Iron7"`, `"Fairway"`), never numbers.
- `playerId` is a number, stable for the whole round. Match players between messages on it.
- `profileId` is optional, may be `null`, and is stable across rounds. It identifies a profile
  slot on the game PC (`"local-3"`), so it is set for players seated on the machine you are
  connected to and `null` for players on another machine. It carries no account information.
- `handedness` is `"RH"`, `"LH"` or `"Unknown"`. It is known for players seated on the connected
  machine only; others report `"Unknown"`.
- Ids (`matchId`, `shotId`, `rulingId`, `clientId`, `connectionId`, `serverInstanceId`, tokens)
  are opaque strings. Compare them; never parse them or depend on their format.
- Times are ISO-8601 UTC.
- `club` fields (`players[].club`, `shot.initialized.club`, `player.club_changed`, command replies) use the same vocabulary as a bag entry's `type`.

### Lie coordinate and slope conventions

Read this before driving anything physical from these numbers.

- **`normalWorld`** is the surface normal as a normalised vector in **world space**.
- **`slopeUpDownDeg`** and **`slopeLeftRightDeg`** are expressed relative to the active player's
  **target line** - the line from the ball to the aim marker, or to the cup when no marker is set.
  That is what `slopeFrame: "target_line"` means. `slopeFrame` is present on every lie payload so a
  future frame can be added without ambiguity.
- **`slopeUpDownDeg` greater than zero means uphill toward the target.**
- **`slopeLeftRightDeg` greater than zero means the ground rises to the right of the target line**,
  seen from behind the ball looking at the target. For a right-handed player that is "ball above
  the feet"; for a left-handed player it is "ball below the feet".
- **Handedness does not invert these.** The geometry above is fixed. Apply handedness yourself if
  your device needs it.
- **To label them**: `slopeUpDownDeg` above zero is UPHILL, below zero DOWNHILL.
  `slopeLeftRightDeg` above zero means the ground falls away to the LEFT (it is higher on the
  right), below zero to the RIGHT. Pureplay's own lie panel shows the unsigned angle with an arrow
  pointing downhill, so a positive `slopeLeftRightDeg` reads "Left" in game.

A caution on precision: these values come from sampling the ground around the ball, and are
intended for display, feedback and coarse platform positioning. They are not a survey-grade
measurement of the surface. If you are driving a moving floor, treat them as an input to your own
smoothing and limits rather than as an absolute target.

---

## Version 1.1 additions

Everything in this section arrived with protocol 1.1 (`hello.minorVersion` is `1`). A game on 1.0
sends none of it. The examples earlier in this document show the 1.0 shape; these fields sit beside
them.

### Version numbers

`hello` carries `version` (major) and `minorVersion`; the snapshot carries `session.apiVersion` and
`session.apiMinorVersion`. A missing minor means 1.0.

### Replays

`replay.started` and `replay.ended` report a shot replay being shown on screen. They are described
with the other shot events, under [Shot](#shot).

### Course table and round par

`course` in the snapshot, and `match.started`, carry the whole course:

```json
"course": { "courseId": "StAndrews", "displayName": "St Andrews",
            "holeCount": 18, "totalPar": 72, "roundPar": 36,
            "holes": [ { "number": 1, "par": 4, "strokeIndex": 11, "inPlay": true,
                         "yardages": [ { "tee": "Championship", "yards": 376 },
                                       { "tee": "Standard", "yards": 355 } ] } ] }
```

- `holes` has one entry per hole of the course. Do not assume 18.
- `totalPar` is the whole course at its own par. `roundPar` is the round being played: only the
  holes with `inPlay: true`, each at the par this round plays it (a par-3 or putting tee plays its
  own par). Use `roundPar` for a scoreboard, `totalPar` to describe the course.
- `par` on a hole is the round's par for it. `yardages` are whole yards per tee; a player's tee is
  `players[].tee`.
- In `match.started` the same data is flat: `roundPar` and `holes` beside `totalPar`.
- `course` is `null` wherever no course is loaded.

### Scorecard

The snapshot has a top-level `scorecard`: every player's finished holes.

```json
"scorecard": [ { "playerId": 1,
                 "holes": [ { "holeNumber": 1, "par": 4, "strokes": 5, "netStrokes": 4,
                              "putts": 2, "gimme": true, "autoPuttStrokes": 0,
                              "conceded": false, "holedOut": true,
                              "fairwayInRegulation": "Left", "greenInRegulation": "Made" } ] } ]
```

- A hole appears when that player finishes it, so the number of rows is the holes they have played.
  A mulligan that reopens a holed-out hole removes its row until it is finished again.
- `putts` counts every putt on the card, **including a gimme's stroke** and auto-putt strokes.
  `gimme` says the last one was given; `autoPuttStrokes` is how many the auto-putt ring added.
- `fairwayInRegulation` (FIR) is the tee shot on a par 4 or longer: `Fairway`, `Left`, `Right`, or `NotApplicable`.
- `greenInRegulation` (GIR) is the green in regulation: `Made`, or where the miss finished (`Long`, `Short`, `Left`,
  `Right`), or `NotApplicable`.
- `conceded` is `true` when the hole ended without the ball in the cup: the player conceded, the
  round's stroke limit ended it, or a match-play hole was already decided and the ball was picked
  up. (A conceded putt is a gimme, not this.) `holedOut` is
  `false` for a conceded hole. The same `conceded` flag is on `players[].hole`, `score.updated` and
  each `hole.completed.results[]` row, so a concede never has to be inferred.
- In Scramble, Shamble and Alternate Shot the team plays one ball, and each member's row is the
  team's. `strokes` is the team score; `netStrokes`, `putts`, `gimme`, `autoPuttStrokes`,
  `fairwayInRegulation` and `greenInRegulation` are `null`.
- Between snapshots, `hole.completed.results[]` and `score.updated` carry the same `putts`, `gimme`,
  `fairwayInRegulation` and `greenInRegulation` for the hole in play, and `players[].hole.gimme` joins `players[].hole.putts`.
- `shot.completed.concededStrokes` is the strokes that shot holed out without a swing: `1` for a
  gimme, 1 to 3 for an auto-putt, else `0`.

`players[].totalStrokes`, `score.updated.totalStrokes` and the standings' `totalStrokes` are gross
strokes over the holes that player has **finished**, the same holes `toPar` covers. In the three
team formats above they are the team's.

### What the ball hit

`shot.impact` is sent each time the ball in flight strikes something:

```json
{ "shotId": "shot-42", "playerId": 1, "kind": "ground", "surface": "Concrete", "bounced": true }
```

- `kind` is one of `ground`, `trunk`, `leaves`, `water`, `cup`.
- `surface` is the course's own surface name, the same vocabulary as `lie.surface` (`Fairway`,
  `Rough`, `Bunker`, `Concrete`...). For `trunk` it is the tree's trunk surface, for `water` it is
  `Water`, and for `leaves` and `cup` it is `null`.
- **Leaves** are the ball entering a tree's canopy. It passes through them, so there is no surface,
  and never the ground underneath. One event per canopy entered.
- **Water**: `bounced: true` is a skip (the ball left the water again and flies on, so more impacts
  can follow); `bounced: false` means it sank. A sunk ball striking the bed sends nothing more.
- **Ground**: one event per landing, so a shot that lands and bounces twice sends three. `bounced`
  is `false` when the ball landed and stayed down. Nothing is sent while the ball rolls.
- **Cup**: the ball struck the hole's rim or wall. A ball rattles in the cup several times on the way
  down, so `cup` is sent once per visit: another is sent only after the ball has hit something else.
  A holed shot sends one `cup` and then `shot.completed` with outcome `Holed`. A **lip-out** is a
  `cup` on a shot that does not finish `Holed`; the small hop the ball takes coming out usually follows
  as a `ground` impact on `Green`.
- A putt that never touches the cup sends nothing while it rolls on the green. If it drops into a
  bunker or runs off into the rough, that landing is sent with its surface.
- That is all it carries, on purpose: no position, speed or lie detail. The lie the ball ends on is
  `lie.changed` and `shot.completed`.
- Like the rest of the shot family, it is sent by the machine running the round.

### Wagers and side contests

The snapshot has a top-level `wagers` section, and `wagers.updated { matchId, changedHoles, wagers }`
sends it whole whenever anything in it changes: a skin won or carried, a new nearest the pin or
longest drive, a total or a leader moving. Subscribe to that one event to follow the contests live.

```json
"wagers": { "enabled": true,
            "skins": { "atStake": 2,
                       "totals": [ { "playerId": 1, "teamIndex": null, "skins": 3, "rank": 1 },
                                   { "playerId": 2, "teamIndex": null, "skins": 0, "rank": 2 } ] },
            "holes": [ { "holeNumber": 1,
                         "skins": { "winnerPlayerId": 1, "winnerTeamIndex": null, "awarded": 3, "carried": false },
                         "nearestThePin": null,
                         "longestDrive": { "playerId": 1, "distanceM": 251.4 },
                         "longestDriveAnyLie": { "playerId": 2, "distanceM": 263.0 } },
                       { "holeNumber": 2,
                         "skins": { "winnerPlayerId": null, "winnerTeamIndex": null, "awarded": 0, "carried": true },
                         "nearestThePin": { "playerId": 2, "distanceM": 1.52 },
                         "longestDrive": null, "longestDriveAnyLie": null } ],
            "leaders": { "nearestThePinPar3": { "playerId": 2, "distanceM": 1.52, "holeNumber": 2 },
                         "nearestThePinPar4": null, "nearestThePinPar5": null,
                         "longestDrive": { "playerId": 1, "distanceM": 251.4, "holeNumber": 1 },
                         "longestDriveAnyLie": { "playerId": 2, "distanceM": 263.0, "holeNumber": 1 } } }
```

- **Units, not money.** Everything here is skins and metres. The stakes are in `settings.wagers`;
  multiply if you want amounts. `enabled` says whether money is riding on the round; the contests
  are tracked either way.
- `skins` is `null`, here and on every hole, when the round does not play skins.
- `skins.atStake` is what the next undecided hole is worth: one skin plus every skin carried into it.
- A hole's skin: a winner and `awarded` (carried skins included) when it was won; `carried: true`
  with no winner when it was tied and rolled over; no winner with `awarded` above zero when the
  carry cap paid the carried skins out between the tied players; no winner and `awarded: 0` when it
  was tied with carry-overs off.
- The skin's winner is a player in individual play (`winnerPlayerId`) and a team in a team game
  (`winnerTeamIndex`). `totals` follows the same rule. Nearest the pin and longest drive always name
  a player.
- `longestDrive` is the contest: a par-4 or par-5 tee shot at rest in the fairway. `longestDriveAnyLie`
  accepts any lie still in play and is a stat only.
- `leaders` are the round's current holders: nearest the pin per par class, and each longest drive.
- `changedHoles` lists the holes whose own result changed; it is empty when only totals or leaders
  moved. The results are rebuilt as scores change, so a mulligan or a ruling can change a hole
  already listed.
- `wagers` is `null` until a round is set up, and `wagers.updated` is sent in a round only.

### Before the shot: lie penalty and elevation

`lie` in the snapshot, and `lie.changed`, gain:

```json
"powerMinPct": 85, "powerMaxPct": 95, "spinMinPct": 60, "spinMaxPct": 80,
"elevationToAimM": 3.2, "elevationToPinM": -1.4
```

- The four percentages are what the lie leaves of a full shot, as a range, exactly as the in-game
  panel shows it before the swing. `100` and `100` is no penalty. The game picks the value inside
  the range at impact; `shot.launched` then carries the one applied, as `powerPct` and `spinPct`.
- `elevationToAimM` and `elevationToPinM` are the height of the aim marker and of the pin above the
  ball, in metres. Positive is uphill. With no aim marker placed the shot is aimed at the pin, so
  `elevationToAimM` then equals `elevationToPinM` (`players[].aim` is `null` when no marker is
  placed). Both are `null` when there is no pin.
- `normalWorld` now always agrees with the two slope angles.

### Wind and the round's settings

The snapshot has a `settings` section, `match.started` carries the same object, and
`match.settings_changed { matchId, settings }` sends it whole whenever anything in it changes.
`settings` is `null` until a round has been set up. It holds the round as configured: `format`,
`scoringModel`, `teamStructure`, `holes` (the hole numbers in play), `pinSet`, `defaultTee`, and the
blocks `putting`, `conditions`, `mulligans`, `concede`, `wagers`, `teams`, plus `stableford`,
`matchPlay`, `scramble`, `shamble`, `alternateShot` and `tournament`, each `null` unless it applies.

```json
"conditions": { "weather": "Clear", "wind": "ModerateBreeze",
                "windSpeedMs": 4.6, "windTowardDeg": 225.0,
                "greenSpeedStimp": 10.5, "greenFirmness": "Normal", "greenFirmnessLevel": null,
                "fairwayFirmness": "Normal", "fairwayFirmnessLevel": null, "elevationM": 12.0 },
"putting":    { "mode": "SimPutting", "gimme": true, "gimmeRadiusM": 1.5,
                "onePuttRadiusM": null, "twoPuttRadiusM": null }
```

- `windSpeedMs` and `windTowardDeg` are the wind blowing now, including a change the player makes
  mid-round. `windTowardDeg` is the compass bearing the wind blows **toward**: `0` is north, `90`
  east. It is not relative to the shot.
- `players[].tee`, `players[].color` and `players[].colorName` join the player object.

**Colours.** A colour is always sent twice: `color` is the hex code (`"#RRGGBB"`) and `colorName` is
the game's own word for it (`"Red"`, `"Blue"`...). In a team game `settings.teams` lists each team:

```json
"teams": [ { "teamIndex": 0, "name": "Team Red",  "color": "#D32F2F", "colorName": "Red" },
           { "teamIndex": 1, "name": "Team Blue", "color": "#1976D2", "colorName": "Blue" } ]
```

- `players[].color` / `colorName` are that player's team colour, the colour the game shows them in.
  In individual play each player has their own.
- `colorName` is display text: it comes in the game's language, so match on `color` and show
  `colorName`. It is `null` for a colour the game has no word for.
- `teams` is empty outside a team game. `name` is the team's name as the players set it.

### Launch monitor

The snapshot has a `launchMonitor` section, always an object:

```json
"launchMonitor": { "name": "Square Omni", "connection": "Connected", "connected": true,
                   "readyState": "BallDetected", "ballDetection": true, "ballDetected": true,
                   "armed": true }
```

Five events carry that same object: `launch_monitor.connected`, `launch_monitor.disconnected`,
`launch_monitor.ready_changed`, `launch_monitor.armed` and `launch_monitor.disarmed`.

- **`armed` is the "ready to hit" signal**: the monitor is connected and will take a swing now.
  `launch_monitor.armed` and `launch_monitor.disarmed` fire on its edges, after whichever of the
  other three explains the change. Trigger on these rather than decoding `readyState`.
- `readyState` is `NotReady`, `Ready`, `BallDetected` or `Processing`, as the device reports it.
- `ballDetected` is `null` unless `ballDetection` is `true`: some devices cannot sense the ball and
  only report that they are armed.
- `name` is `null` with no launch monitor selected.

### Session mode

`session.mode` is `Round`, `CoursePractice`, `DrivingRange` or `Training` (`null` in the menu), and
`session.drill` names the Training Center drill (`Target`, `ShotShaping`, `Ladder`, `WedgeMatrix`,
`BagMapping`, `FreePractice`), else `null`. `session.mode_changed { matchId, mode, drill }` follows
them. `match.*` and `hole.*` events are sent in a round only.

### Launch monitor and club data on a shot

`shot.launched` and `shot.completed` gain two objects, and `shot.launched` a third:

```json
"measured":  { "ballSpeedMs": 64.1, "launchAngleDeg": 17.9, "directionDeg": -1.5,
               "totalSpinRpm": 6100, "spinAxisDeg": -2.6, "backSpinRpm": 6094, "sideSpinRpm": -277 },
"club":      { "headSpeedMs": 38.2, "smashFactor": 1.41, "attackAngleDeg": -3.1,
               "pathDeg": 1.2, "faceAngleDeg": -0.4, "dynamicLoftDeg": 21.5,
               "impactPointXMm": 6.5, "impactPointYMm": -3.0 },
"projected": { "carryM": 151.3, "apexM": 27.0, "offlineM": -3.8, "curveM": 0.2,
               "descentAngleDeg": 46.1 }
```

- `measured` is the strike as it was read, before the lie penalty and any power boost. The
  top-level `ballSpeedMs`, `launchAngleDeg`, `backSpinRpm` and `sideSpinRpm` remain what the ball
  flew with. `measured` is `null` when the game holds no reading.
- `club` is the launch monitor's club data, `null` when it sent none. **It often arrives after the
  ball data**, so expect `null` on `shot.launched` and read it from `shot.completed`.
- `club.impactPointXMm` and `impactPointYMm` are where on the club face the ball was struck, in
  millimetres from the sweet spot: positive X is toward the toe, positive Y is above centre. Both
  are `0` when the launch monitor does not measure it, so `0, 0` alone does not mean a centred
  strike.
- `projected` (on `shot.launched`) is the flight that strike would have on flat ground at sea level
  with no wind: the game's "raw" carry, apex and offline. `null` for a putt.
- `shot.completed` also gains `offlineM` (where the ball finished off the aim line, positive to the
  right, `null` with no aim) and `descentAngleDeg` (`null` when the ball never landed).
- Positive `directionDeg`, `spinAxisDeg`, `sideSpinRpm` and `offlineM` are to the right. Nothing is
  mirrored for a left-handed player.

---

## Sending commands

Only if you were granted the `control` scope **and** `readiness.controllable` is true, and only
the commands in `readiness.allowedCommands`.

```json
{ "type": "command", "id": "c-17", "command": "club.set",
  "data": { "playerId": 1, "clubId": "9b1c0000-0000-0000-0000-000000000001" } }
```

You always get a reply with the same `id`. Successful replies **return the resulting state**,
because Pureplay may clamp, snap or normalise what you asked for. Every successful reply carries
`playerId`, the resulting `club` and `clubId` (`null` when the held club is not a bag entry); aim commands add the resulting `aim` (`null` when the marker
is hidden), and `aim.nudge` adds the `deltaDeg` actually applied after clamping:

```json
{ "type": "response", "id": "c-17", "ok": true,
  "data": { "playerId": 1, "club": "Iron7", "clubId": "9b1c0000-0000-0000-0000-000000000001" } }
```
```json
{ "type": "response", "id": "c-18", "ok": true,
  "data": { "playerId": 1, "club": "Iron7", "clubId": "9b1c0000-0000-0000-0000-000000000001", "aim": [420.0, 91.0, 4.1], "deltaDeg": 5 } }
```
```json
{ "type": "response", "id": "c-17", "ok": false,
  "error": { "code": "not_ready",
             "message": "Not accepting commands.",
             "blockers": ["shot_in_progress"] } }
```

| Command | Data | What it does |
|---|---|---|
| `aim.nudge` | `{ playerId?, deltaDeg }` | Turn the aim left (negative) or right (positive) |
| `aim.set` | `{ playerId?, target: [x,y,z] }` | Aim at a world position. [Restricted to approved apps](#restricted-to-approved-apps): refused with `forbidden_scope` otherwise |
| `aim.reset` | `{ playerId? }` | Apply Pureplay's default aim for the ball where it lies |
| `club.set` | `{ playerId?, clubId }` | Select a club from the player's bag |
| `club.next` / `club.prev` | `{ playerId? }` | Step through the player's bag |
| `club.reset` | `{ playerId? }` | Select Pureplay's suggested club for the ball where it lies |

`command` is required; a `command` message without one is refused with `bad_request`.
`playerId` is optional and defaults to the active player. A `playerId` that is not in the round is
refused with `bad_request`; a real player who is not up is refused with `not_ready`.

**`aim.nudge`** rotates the current aim point about the ball by `deltaDeg`. If no aim is set yet it
starts from Pureplay's default aim for the shot. It is a one-shot delta, not the held-key nudge the
player has on screen, so the two do not move in lockstep.

**`club.set`** installs the bag club with that `clubId`, fitting included. An id that is not in the
active bag (including one that was removed after you read it) is refused with `bad_request`.

**What the reset commands do.** They are stateless: neither remembers anything about earlier
commands, yours or anyone else's.

- `aim.reset` applies **Pureplay's default aim** for the ball where it lies, the same aim the game
  sets at the start of a turn and the player's own reset key applies. It discards any aim placed
  before, by your app, another app or the player. Where no aim marker applies (on the green, or close
  enough to aim straight at the cup) the marker is hidden and the reply's `aim` is `null`.
- `club.reset` selects **Pureplay's suggested club** for the ball where it lies (the putter on the
  green, else the club for the distance), from the player's own bag. It is only available where the
  round and the player have club suggestion turned on; elsewhere it is absent from
  `allowedCommands` and refused with `not_allowed`.
- Aim and club are independent: resetting one leaves the other alone.

Give your users a way to reach these. Any app that changes aim or club should be able to hand
control back - it matters most for accessibility controllers and button boxes, where a player can
otherwise be left lined up somewhere they did not intend.

That is the entire control surface. There is deliberately **no command to play a shot**. Your app
can help the player line up. It cannot swing for them.

### Validation and limits

- `id` must be unique among your **pending** commands. Reusing an id after its response has
  arrived is fine.
- `id` maximum 64 characters. `client` name maximum 64 characters. Longer values are refused with
  `bad_request`.
- `deltaDeg` is clamped to plus or minus 45 degrees per call. The reply reports the value applied.
- `aim.set` (approved apps only) accepts any three finite numbers today. Rejecting targets outside the playable area is
  planned (see Implementation status).
- Rate limits are **per connection**: 20 commands per second, burst 40. The allowance starts empty
  when you connect and fills at 20 per second, so a command sent in the first few milliseconds of a
  connection can be rate limited. Commands refused for scope, readiness, an unknown or wrong
  player, or `not_allowed` do not consume the allowance; a command refused for a bad argument does.

A rate-limited response tells you when to try again:

```json
{ "type": "response", "id": "c-18", "ok": false,
  "error": { "code": "rate_limited", "message": "Slow down.", "retryAfterMs": 50 } }
```

### Why a command gets rejected

Drive your UI from `readiness` and most rejections disappear. The codes:

| Code | Meaning |
|---|---|
| `unauthorised` | Not paired yet; or your token is dead, your request was denied, timed out, or the app was removed (the socket then closes with the matching code below) |
| `forbidden_scope` | You were granted read-only, the command is [restricted to approved apps](#restricted-to-approved-apps) (`aim.set`), the player has turned off **Let Apps Change Aim and Club**, or (on `pair`, which then closes `4403`) the player has turned off **Ask about new apps** |
| `not_ready` | The game will not accept that right now - see `blockers` on the response |
| `not_allowed` | The game is ready, but not for this command: it is not in `readiness.allowedCommands` (a drill that aims for the player, club suggestion off), or the game refused the placement |
| `rate_limited` | Slow down, see `retryAfterMs` - also sent to `pair` during the pairing cooldown |
| `unknown_command` | Check spelling, or the game is older than your app |
| `bad_request` | Malformed JSON, unknown message type, a missing `command`, a value out of range, `id` or `client` too long, an unknown club or player, a second pairing request while one is waiting, or a `pair` without a token on a connection that is already paired |

A `not_ready` response caused by readiness repeats the current blockers so you do not have to go
looking. A `not_ready` for a `playerId` that is not the active player, or when no round is running,
carries a message only.

### Connection close codes

Each of these is preceded by a `response` (`unauthorised`, `forbidden_scope` when new apps are
turned off, or `rate_limited` for the cooldown) so your client can log the reason before the socket
goes. The one exception is `4429` for too many connections, which closes the socket before `hello`
with no response.

| Code | Meaning | What to do |
|---|---|---|
| `4401` | Token rejected, or the player removed your app | Delete your saved token and pair again |
| `4403` | The player denied your request (including *Stop asking*), or has turned off new apps | Tell the user, do not retry automatically |
| `4408` | Approval timed out | Offer a retry button |
| `4429` | Too many pairing attempts (see `retryAfterMs`), or too many connections (no `hello` was sent) | Back off before retrying |

When the player changes **Allow Apps From** or turns accessories off, Pureplay restarts its server
and drops every connection without a close frame. Your client sees `1006` (abnormal closure), the
same as when the game exits. Your token is still valid: reconnect with backoff and send it in `pair`.
If the player turned accessories off, the reconnect is refused until they turn them back on.

---

## Reconnecting

Sequence numbers are **per connection**. They cannot tell you what you missed while you were away.
Version 1 does not replay missed events. The contract:

- `seq` restarts at 1 on every new connection.
- On reconnect you must request a snapshot - subscribe with `snapshot: true`.
- The snapshot is authoritative current state.
- **Events that occurred while you were disconnected are not replayed.** A shot may have been
  played, a hole completed, a penalty applied. You will see the result, not the events.
- Because of that, be careful about firing one-shot automation (a celebration, a light cue, a
  sound) from differences you infer between an old cached state and a fresh snapshot.

Compare `serverInstanceId` from `hello` against the one you saw before. If it changed, Pureplay
restarted and you should discard all cached state rather than diffing against it.

Reconnect with a backoff: 1s, 2s, 4s, up to about 30s. Do not hammer it.

---

## Versioning

`version` in `hello` is the major version and `minorVersion` the minor (absent means 0). We add
fields and events by bumping the minor only, so:

- ignore fields you do not recognise
- ignore event types you do not recognise
- check `capabilities` rather than assuming a feature exists

Breaking changes bump the major version, and the old one keeps working for a deprecation period.

---

## Security and network exposure

Be aware of what this is before you deploy it in a venue:

- With **Allow apps from** set to *Your network*, Pureplay listens on every interface, not just
  loopback, and any device that can reach the port can attempt to pair. *This PC* keeps it to
  loopback.
- Pairing requires a person to approve the request on screen, so nothing is served to an unapproved
  client - it receives only `hello` and may send only `pair`.
- The connection is **`ws://`, not encrypted.** On an untrusted network, pairing tokens and game
  data are visible to anyone able to observe the traffic. Treat LAN mode as a trusted-network
  feature.
- Tokens are bound to the paired client entry, not to an origin or IP. Store yours somewhere your
  users would consider reasonable.
- The player can remove any app at any time, which closes its connection immediately.
- Pureplay stores only a hash of your token, never the token itself.

---

## Tips

**Always save the token.** If you lose it the player gets prompted again, which gets annoying fast.

**Handle read-only.** Check `scopes` and hide any control UI you cannot use.

**Drive UI from `readiness`, not from `phase`.** It is the only authoritative answer, and it tells
you *why* when the answer is no.

**Do not poll.** Events are pushed. Take a snapshot when you connect, then keep up with events.

**Handle `context.invalidated`.** Especially if you control hardware - it is your signal to return
to a safe neutral state.

**Be honest in your client name.** It is what the player sees when deciding whether to trust you.

**Test the unhappy paths.** Reconnects, pauses, rulings, mulligans and the main menu are where
integrations break, not the ordinary shot.

---

## Feedback wanted

This is a preview. Specific things we would like opinions on:

1. **Is the event list right now?** What is still missing, and what would you never use?
2. **Is `readiness` sufficient?** Are there blockers you need that are not listed?
3. **Are the lie slope conventions usable** for the hardware you are building?
4. **Is the command set too small?** Tell us what you cannot build, and why that should change.
5. **Snapshot shape** - is anything awkward to consume, or missing for a scoreboard?
6. **WebSocket only** - does having no HTTP interface cause you a real problem?

Start a thread in
[Discussions](https://github.com/PureplayGolf/pureplay-accessory/discussions). If you are
connecting over something other than a network socket, or you want an event that does not exist
yet, tell us - the event list will grow based on what people actually ask for. Use
[Issues](https://github.com/PureplayGolf/pureplay-accessory/issues) for mistakes in this document
or the examples.

---

## Changes

Every change to the API is listed, newest first, in [`CHANGELOG.md`](../CHANGELOG.md), dated by the
Pureplay update that carries it. `session.apiVersion` stays `1` through early access; check the
changelog when a Pureplay update lands.

## Implementation status

Version 1 ships in Pureplay's early-access builds. **Verified** means it has been exercised end to end against a live game.
**Built** means the code is in place, with the in-game pass still to run. **Planned** means
designed, not built. This table is updated as parts land.

| Area | Status | Notes |
|---|---|---|
| WebSocket transport, `binary` subprotocol, binary frames | Verified | |
| `hello` with `gameVersion`, `serverInstanceId`, `connectionId` and `capabilities` | Verified | `capabilities.events` lists exact names |
| Pairing: approval prompt, `pairing.pending`, saved tokens | Verified | |
| Settings > Accessories: turning the API on, removing an app, the three switches | Verified | |
| Pairing cooldown, connection limit, close codes `4401`, `4403`, `4408`, `4429` | Verified | |
| `pair` refused with new apps turned off closes `4403`; "Already paired." | Verified | |
| `subscribe`, event filters, `snapshot: true`, `state.get`, envelope and `seq` | Verified | |
| Case-insensitive event and command names; `id: null` on responses with no id to echo | Verified | |
| The 26 version 1.0 events with the payloads in this document | Built | Lifecycle, shot, turn, hole and score events verified in a single-player round |
| `match.paused`, `match.resumed` | Built | Not sent by current builds: nothing pauses a round |
| `lie.changed` on joined machines, once per shot after the host's rest | Built | |
| `hole.started.yards` from the shared tee, `null` for mixed tees | Verified | |
| Snapshot with `null` sections and every documented field, `session.paused`, `shot` `null` between shots | Verified | The between-shots state lasts only a few frames |
| `aim.set`, `aim.nudge`, `club.next` | Verified | Replies carry the resulting club and `clubId` |
| `aim.reset` and `club.reset` as Pureplay's defaults; `allowedCommands` reflecting drills and club suggestion; `not_allowed` | Verified | |
| `club.set` by `clubId`, `club.prev`, aim replies carrying the resulting `aim`, `id` and `client` length limits | Built | |
| Rate limit of 20 per second, burst 40; `deltaDeg` clamp | Verified | |
| Rejection codes | Verified | |
| Rejecting `aim.set` targets outside the playable area | Planned | Only non-numeric targets are rejected today |
| `players[].bag`, `player.bag_changed` | Built | |
| 1.1: `minorVersion`, `session.mode` and `session.mode_changed`, `players[].tee` and `color` | Built | |
| 1.1: `settings`, `match.settings_changed`, live wind | Built | |
| 1.1: `launchMonitor`, `launch_monitor.*` including `armed` / `disarmed` | Built | What "ready" means varies by device; not yet checked on hardware |
| 1.1: `course.holes`, `course.roundPar` | Built | |
| 1.1: `scorecard`, with putts, gimmes, concedes, fairway and green in regulation | Built | |
| 1.1: `totalStrokes` over finished holes | Built | Read `0` in individual play before 1.1 |
| 1.1: lie power and spin range, elevation to aim and pin | Built | |
| 1.1: `measured`, `club` and `projected` on shots; `offlineM`, `descentAngleDeg`, `concededStrokes` | Built | |
| 1.1: `shot.impact`, including `cup` | Verified | Single machine: ground, trunk, leaves, water, bunker from the green, cup and lip-out |
| 1.1: `replay.started`, `replay.ended` | Verified | Single machine |
| 1.1: `wagers`, `wagers.updated` | Built | |
| The shot family, `hole.completed` and ruling answers on a joined machine in a networked round | Planned | Sent on the machine hosting the round today |

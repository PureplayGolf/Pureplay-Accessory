# Changelog

Changes to the Pureplay Accessory API, newest first. Each entry is dated by the Pureplay update that
carries it; check this list when an update lands. The specification is
[`docs/protocol.md`](docs/protocol.md).

`session.apiVersion` stays `1` through early access. `hello.minorVersion` and
`session.apiMinorVersion` tell you which additions a game has.

## 2026-12-04

Breaking:

- **World positions are restricted to approved apps.** `hole.pin`, `players[].ball` and `aim`,
  `shot.initialized.ballLocation`, `shot.completed.start` and `end`, `ruling.resolved.dropLocation`,
  `player.aim_changed.previous` and `current`, and `aim` in the response to an aim command are now
  `null`. `player.aim_changed` still fires when the aim moves.
- **`aim.set` is restricted to approved apps.** It is answered `forbidden_scope` and is no longer in
  `readiness.allowedCommands`. `aim.nudge` and `aim.reset` are unchanged.

Contact Pureplay Golf for further information. See
[Restricted to approved apps](docs/protocol.md#restricted-to-approved-apps).

## 2026-11-24 (protocol 1.1)

Breaking:

- `shot.launched.backSpinRpm` and `sideSpinRpm` are now the spin the ball flew with, after the lie
  penalty, like `ballSpeedMs` beside them. They used to be the launch monitor's own values when one
  reported them; those are now in `shot.launched.measured`.
- `totalStrokes` (players, `score.updated`, standings) used to read `0` in individual play. It is
  now gross strokes over the holes the player has finished.
- `course` is `null` where no course is loaded. Some screens used to report a placeholder course
  with par 72.

Added (details in [Version 1.1 additions](docs/protocol.md#version-11-additions)):

- **Version reporting**: `hello.minorVersion` and `session.apiMinorVersion`.
- **Session mode**: `session.mode` and `drill`, and the `session.mode_changed` event.
- **Match settings**: a `settings` snapshot section (format, holes in play, putting mode, gimme
  radius, teams, conditions) and the `match.settings_changed` event.
- **Wind**: live `windSpeedMs` and `windTowardDeg` in `settings.conditions`.
- **Course**: `course.holes[]` with par, stroke index, yardage per tee and `inPlay` for every hole,
  and `course.roundPar` beside `totalPar`. Also on `match.started`.
- **Scorecard**: a `scorecard` snapshot section, one row per finished hole per player, with strokes,
  net strokes, putts, `gimme`, `autoPuttStrokes`, `conceded`, `holedOut`, `fairwayInRegulation` and
  `greenInRegulation`.
- **Score events**: `putts`, `gimme`, `conceded`, `fairwayInRegulation` and `greenInRegulation` on
  `score.updated`, `hole.completed.results[]` and `players[].hole`.
- **Before the shot**: on `lie`, the power and spin range for the lie (`powerMinPct`, `powerMaxPct`,
  `spinMinPct`, `spinMaxPct`) and `elevationToAimM` / `elevationToPinM`.
- **Shot data**: `measured` (what the launch monitor reported), `club` (clubhead data, including
  where on the face the ball was struck: `impactPointXMm`, `impactPointYMm`) and
  `projected` on `shot.launched` and `shot.completed`; `powerPct` and `spinPct` on `shot.launched`;
  `offlineM`, `descentAngleDeg` and `concededStrokes` on `shot.completed`.
- **What the ball hit**: the `shot.impact` event (ground, trunk, leaves, water, cup). A `cup` impact
  on a shot that is not holed is a lip-out.
- **Launch monitor**: a `launchMonitor` snapshot section and the events `launch_monitor.connected`,
  `disconnected`, `ready_changed`, `armed` and `disarmed`.
- **Wagers**: a `wagers` snapshot section (skins, nearest the pin, longest drive) and the
  `wagers.updated` event.
- **Players**: `players[].tee`, `color` and `colorName`; `colorName` on `settings.teams[]`.
- **Replays**: the `replay.started` and `replay.ended` events, for a shot replay shown on screen.

Fixed:

- Fixed `shot.completed.endDistToHoleM` always reading `0`.
- Fixed `shot.initialized.ballLocation` always reading `[0, 0, 0]`.
- Fixed `shot.initialized.club` naming the last shot's club instead of the one suggested for this
  shot. `player.aim_changed`, `player.club_changed` and `lie.changed` now follow it.
- Fixed two `lie.changed` events at the start of a shot, the first measured along the last shot's
  aim.
- Fixed the lie's slopes pointing the wrong way when no aim marker is placed. They are measured
  toward the pin.
- Fixed the lie on a new hole's tee naming the surface the last hole finished on.
- Fixed `score.updated` sending a half-scored hole ahead of `shot.completed`. One follows the shot,
  with reason `shot_completed`.
- Fixed `aim.nudge` with no aim marker placing the aim far off the course. It turns the line to the
  pin.
- Fixed `shot.completed.lie` naming the ground under the water for a ball in a hazard. It reads
  `Hazard`.
- Fixed a relief offer the player ignored by playing on reading as withdrawn. `ruling.resolved`
  carries `AcceptShot`.
- Fixed quitting a round: `match.ended` comes before any player leaves and carries the standings,
  and nothing for the old match follows `context.invalidated`.

## 2026-11-10

Breaking:

- Absent values are `null` instead of a placeholder: readiness `shotId` (was `""`) and `playerId`
  (was `-1`), in the snapshot and `shot.ready_changed`; `players[].ball` and `aim` (were
  `[0, 0, 0]`); `session.scoringModel` at the main menu (was `""`); `id` on a response with no request
  id to echo (was `""`).
- The snapshot's `shot` is `null` between shots, from `shot.completed` until the next
  `shot.initialized`.
- `hole.started.yards` is measured from the tee all players share, and is `null` when they are on
  different tees. It used to follow the round's default tee.
- `aim.reset` and `club.reset` apply Pureplay's default aim and suggested club. They used to undo
  what your app had changed during the shot.
- New error code `not_allowed`, for a command that is not in `readiness.allowedCommands` or that the
  game refuses. `allowedCommands` now leaves out what the current drill or match does not accept.
- A `playerId` that is not in the match is `bad_request` "Unknown player." (was `not_ready`).
- `context.invalidated` is `ended` when leaving after a completed round (was `loading`), and a single
  `ended` when quitting mid-round (was `reset` then `loading`).

Other changes:

- `pair` while new apps are turned off is answered `forbidden_scope` and then closed `4403`. The
  socket used to stay open.
- `pair` without a token on a connection that is already paired is `bad_request` "Already paired.".
- A `command` message with a missing or non-string `command` is `bad_request`.
- Event and command names are case-insensitive.
- `shot.cancelled` with `superseded` is sent as soon as play moves past an unplayed shot.
- On joined machines, `lie.changed` is sent once per shot, after the host's ball comes to rest.
- New snapshot field `session.paused`.

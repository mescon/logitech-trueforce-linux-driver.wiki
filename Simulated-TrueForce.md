# Simulated TrueForce

Quick reminder of the difference: **force feedback** is the physical force you
feel through the wheel (weight, road pull, kerbs), and it works with no setup.
**TrueForce** is Logitech's extra layer of fine, fast vibration and texture on
top; some games build it in, and this page is about adding it to the games
that do not. Full explainer in [[Force Feedback in Games]].

TrueForce is normally provided by the game itself through Logitech's
TrueForce support (see [[Force Feedback in Games]]). For titles with **no
built-in TrueForce**, this project ships `logi-tf-sim`: a small background
helper that builds engine haptics from the game's own live data (engine RPM,
speed, throttle, sent over the local network) and plays them through the
wheel's real TrueForce audio path. That same live data drives the wheel's
rev-light strip as a live RPM display.

On the **G923** this is the only TrueForce there is: Logitech's own
TrueForce files do not work for it on Linux (see [[G923]]), so the helper is
the supported path. It finds a G923 automatically and streams to the wheel's
own TrueForce interface, mirroring the live force-feedback output into the
stream so haptics and force feedback agree instead of fighting.

## What you feel

An engine note through the wheel rim: a fundamental tone at the engine's
firing rate plus harmonics, louder with throttle, present at idle, silent
when the engine is off. The rev LEDs fill with RPM (on the RS50 using your
active LIGHTSYNC slot's colors, drawn center-out; on a real G PRO rim the
onboard profile owns the colors). On a G923 the helper drives the
five LED pairs of the strip directly (they are also standard Linux LEDs,
see [[G923]]). On the Xbox edition the LED path is implemented but not yet
confirmed in a game.

## Supported games

Any game that broadcasts its live data in one of these formats:

| Format | Default port | Games |
|---|---|---|
| Codemasters / EA float array | 20777 | DiRT Rally 2.0, DiRT 4 and the classic Codemasters format titles |
| Project CARS 2 | 5606 | Project CARS 2, Automobilista 2 |
| Modern EA F1 | 20777 | F1 22 through F1 25 |
| EA Sports WRC | 20777 | EA Sports WRC |
| OutGauge | 4444 | BeamNG.drive |

The helper listens on all of those at once, quietly, and detects the game
from the packets themselves; every port can be changed. It also accepts a
small relay protocol (port 20780) for the sims that publish telemetry into
Windows shared memory instead of broadcasting it: iRacing, RaceRoom, Assetto
Corsa, Competizione, EVO, rFactor 2 and Le Mans Ultimate. Those need
`logi-tf-relay` running inside the game's Proton prefix to feed it; it is
attached to each release as a download, and `logi-launch` stages it into the
prefix for you. See [[Simulated TrueForce Internals]] and
`docs/SHARED_MEMORY_RELAY.md`.

Two of those, Competizione and EVO, have TrueForce of their own that
reaches a direct-drive wheel through the shim. On an RS50 or G PRO the
helper never synthesises haptics for them, whatever the strength says,
since that would double the real thing; it runs beside the game for the
rev lights and the screen only, fed by the relay, which is what puts rev
lights and a dashboard into ACC on those wheels. On a G923, which cannot
receive the game's own TrueForce, the simulated kind is the whole recipe.

Euro Truck Simulator 2 and American Truck Simulator are a third case: they
publish through a plugin interface, so a native Linux plugin
(`liblogi_tf_scs.so`, also a release download) forwards their telemetry. No
Wine involved.

Playing something else that sends UDP telemetry? See [[Add a Game]] for how
to capture it and help get it added.

## Enabling it, per game

1. Open the **Setup** page in logi-wheel-gui or logi-wheel (see
   [[Configuring the Wheel]]) and find the **Simulated TrueForce** panel:
   master switch, helper start/stop, and a per-game list with individual
   enables and intensities.
2. Switch on the game's own telemetry setting. Examples:
   - **DiRT Rally 2.0**: `hardware_settings_config.xml`, set `<udp enabled="true" extradata="3" ...>` (`extradata="3"` is required, the default 0 is too short to synthesise from)
     (the stock port 20777 is the default here too).
   - **Automobilista 2 / Project CARS 2**: System settings, UDP frequency to
     a nonzero value, protocol "Project CARS 2".
3. Race. The helper stays silent until the game's data arrives and stops when
   it goes quiet.

## The knobs

Configuration lives in `~/.config/logi-wheel/tf-sim.conf` (or
`$XDG_CONFIG_HOME/logi-wheel/` if you set that; plain `key=value`, and the
Setup page edits it for you):

| Key | Meaning | Default |
|---|---|---|
| `enabled` | master switch | on |
| `follow_game_gain` | scale the haptics by the running game's own force-feedback strength, so its slider governs these too; a game at zero is silent | on |
| `intensity` | master intensity, 0-100 | 30 |
| `pitch` | felt rev rate, 10-200 percent. 100 puts the fundamental at the crank rate (rpm/60 Hz); lower feels like a slower, heavier engine | 35 |
| `cylinders` | cylinder count, used to derive the firing rate the note is built from | 4 |
| `effects` | mix in the haptic layers beyond the engine note (kerbs, surface, rev limiter and the rest); off is engine-only | on |
| `leds` | drive the rev-light display from telemetry RPM | on |
| `wheel` | which attached wheel to drive: `auto`, `dd` (RS50 or G PRO) or `g923`. `rs50`, `gpro` and `923` are accepted too | auto |
| `port.codemasters` (also serves F1 and EA Sports WRC), `port.pcars`, `port.beamng`, `port.relay` | the ports it listens on | 20777 / 5606 / 4444 / 20780 |
| `game.<id>.enabled`, `game.<id>.intensity` | per-game override, applied on top of the master | on / 100 |
| `screen` | RS50 and G PRO: show the car on the base's screen while a session runs, from the same telemetry as the rev lights | off |
| `screen.template` | what the screen shows: a `wheel_oled` frame with `{gear}`, `{speed}`, `{speed_mph}`, `{rpm}`, `{rpm_pct}`, `{throttle_pct}` and `{brake_pct}` filled in from the game. Both apps' screen editor writes this for you | `G|{gear}|{speed}` |
| `g923.ffb_invert` | G923 only: sign of the mirrored force-feedback value in the stream (hardware-calibrated; leave alone unless forces and haptics visibly disagree) | 1 |

**The game's own slider counts too.** A game's force-feedback strength
reaches the wheel as a standard gain, and the helper scales itself by it,
so turning force feedback down in a game turns the engine note down with
it and zero means silence. That matters most in titles with no TrueForce
of their own, where the game's own TrueForce setting does nothing here:
its force-feedback slider is the one that reaches this. `follow_game_gain=0`
restores the older behaviour, where only the settings below applied.

**Intensity** is master x per-game, so you can set a global comfort level and
trim individual games. **Pitch** is the one to play with if the engine feel
reads too frantic or too lazy: it scales the fundamental frequency without
touching amplitude.

**Wheel** only matters with more than one wheel plugged in. With a single
wheel, `auto` picks it. With a G923 and a direct-drive wheel together, `auto`
picks the G923, so set this to `dd` or `g923` to say which one you want
driven. Both apps offer it on the Setup page, so you should not need to edit
the file by hand.

For a one-off run without changing your configuration, `LOGI_TF_SIM_WHEEL`
takes the same values and wins over the file.

**The screen as a dashboard.** On an RS50 or G PRO, `screen=1` puts the
car on the base's small display for as long as a session runs: gear and
speed by default, or whatever `screen.template` says, and the screen goes
back to the wheel's own menu when the session ends. The easiest way to
set it is the screen editor in either app (LIGHTSYNC page, "Choose what
to show...", then "Use during games"), which writes both keys. It works
in the lights-only mode too: an intensity of zero gives rev lights and a
dashboard with no haptics at all. The G923 has no screen.

## Trying it without a game

The Setup page (and `logi-tf-sim --sweep` from a terminal) offers a
consent-gated test sweep: a synthetic RPM run-up so you can feel the effect
and calibrate intensity with no game running. Hold the rim first; it is a
direct-drive wheel.

If something is already streaming to that wheel (the helper itself with a
game running, or a second sweep), the sweep refuses and names what has it,
rather than taking turns with it on an endpoint that only one program can
own. It asks for the wheel **before** the countdown, so a refusal arrives
before you have been told to hold the rim.

## Good to know

- Simulated TrueForce and games with built-in TrueForce do not fight: the
  helper only plays while the game's data is flowing, and games with native
  TrueForce support stream their own effects directly without using the
  simulation.
- **One streamer per wheel.** The wheel's TrueForce endpoint carries one
  packet per millisecond in total, so two programs writing it take turns
  rather than sharing, and the motor ends up buzzing at a fixed 500 Hz
  instead of playing either one (see [[Troubleshooting]]). Whoever streams
  therefore takes a lease on that wheel first: a lock file under the runtime
  directory with the holder's name in it, released by the kernel if the
  holder dies, so nothing has to be cleaned up after a crash. It is per
  wheel, so a second wheel is unaffected, and advisory: a program that knows
  nothing about it still streams, and a system with nowhere to put the file
  carries on as before.
- **Both readers of the relay port get the telemetry.** A unicast datagram
  goes to exactly one socket whatever options the listeners set, so
  `logi-tf-sim` and `logi-rpm-bridge` cannot both read port 20780 directly.
  They do not have to: whichever has the port forwards every datagram to
  the fan-out ports behind it (20782 to 20784), and whichever arrives second
  reads one of those. It also takes 20780 back if the first one exits, so
  the survivor keeps receiving telemetry sent where every producer sends it.
  You do not have to stop either program, and nothing needs a different
  port; `LOGI_RPM_PORT` and `port.relay` still move the whole block if a
  producer of yours needs a different one.
- **How far behind the engine it can get is bounded by time, not by buffer
  size.** The stream holds at most 128 ms of samples and drops the oldest
  beyond that (counted, and reported), so a moment of system load costs you
  a fraction of a second of engine note rather than putting the note a
  second behind the car for the rest of the session. Measured on the wire
  after fifteen seconds of continuous streaming, a change in engine speed
  starts coming out of the wheel 15 ms later and has fully taken over the
  note by 90 ms.
- The rev-light feeder runs at G HUB's own cadence (~60 Hz), writing only
  when the level actually changes, so a rev sweep keeps up with the engine;
  see [[Simulated TrueForce Internals]]. It drives the strip of the wheel it
  is streaming to, and stands aside entirely while `logi-rpm-bridge` is
  feeding that strip during a native-TrueForce session, so the two never
  write different mappings over each other.
- The helper plays through [[libtrueforce]], the project's own version of
  Logitech's TrueForce support.

For how it works inside (parsers, synthesis, the watchdog loop), see
[[Simulated TrueForce Internals]].

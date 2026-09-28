# Force Feedback in Games

## The one line that does it for you

Put this in a racing game's Steam launch options and it works out the rest:

```
logi-launch %command%
```

It applies what that game needs on the wheel you have attached: the raw-HID
setting only where that wheel wants it, the SDK forwarder for games with
built-in TrueForce, the `logi-ffb` proxy for DirectInput games, the
simulated-TrueForce daemon, the telemetry bridge and texture merge behind
AC EVO's engine buzz and rev lights, and the telemetry relay inside the
game's Proton prefix for the sims that need one. It tears everything down
when the game exits, and a game that needs none of that starts none of it.

A game with its own TrueForce keeps it. On a direct-drive wheel, Assetto
Corsa Competizione gets the real thing through the shim and nothing is
layered on top. Assetto Corsa EVO drives its force through the same SDK but
produces no texture on any platform; the kernel driver builds its engine
buzz from the game's own telemetry, the same way G HUB does on Windows, and
the same telemetry runs the rev lights (see the notes below the table). On
a G923, where the SDK path cannot arrive, those titles get the simulated
kind instead.

It knows 28 titles by Steam appid. See every one, and what each resolves to
on your wheel, with:

```
logi-wheel --launch-plan --list
```

**Two wheels of different kinds plugged in?** It stops guessing, because the
game chooses which wheel it uses in its own settings and never tells us, and
guessing wrong costs a G923 its force feedback. Name one:

```
logi-launch --wheel dd %command%      # RS50 or G PRO
logi-launch --wheel g923 %command%    # G923
```

That also aims `logi-tf-sim` at the same wheel, so the game and the haptics
cannot end up on different ones. One wheel, or several of the same kind,
needs none of this.

**A game it does not recognise**, or one added as a non-Steam shortcut
(whose appid Steam makes up locally), can be named instead:

```
logi-launch --game dirt-4 %command%
```

Or described once in `~/.config/logi-wheel/games.conf`:

```
# appid    settings
1234567    ffb=proxy tfsim=0
```

with `hidraw=1|0`, `ffb=proxy`, `relay=<decoder>|none` and `tfsim=1|0`. Your
line wins over the built-in answer, so it also overrides one that is wrong
for your setup. See [[Simulated TrueForce]] and the repository's
`docs/LAUNCH_OPTIONS.md`.

The per-game detail below still applies if you would rather set things by
hand, or need to work out what went wrong.

With the driver installed ([[Installation]]), games see a standard Linux
wheel. This page explains what works out of the box, and the two per-game
setups: TrueForce for games with built-in support, and `logi-ffb` for games
that use the older DirectInput force-feedback method.

> **G923 owners**: `PROTON_ENABLE_HIDRAW=1` and the TrueForce file install on
> this page are for the **direct-drive RS50 and G PRO only**. On a G923 that
> variable kills force feedback and enables nothing. `logi-launch` never sets
> it on your wheel, which is the simplest way not to get this wrong. TrueForce
> on a G923 comes from the simulated helper. See [[G923]].

## Force feedback vs TrueForce, in plain English

These are two different things, and most people mix them up. Here is the
short version:

- **Force feedback** is the physical force you feel through the wheel: the
  weight of the car, the pull of the road, the jolt of a kerb or an impact.
  Every game with wheel support has it, and on this driver it works with no
  setup.
- **TrueForce** is Logitech's extra layer on top: fine, fast vibration and
  texture driven by the game's engine and the road surface, the growl of the
  motor, tyre scrub, the feel of the tarmac under you. Only some games build
  it in. For games that do not, this project can simulate it from the game's
  live data.

The upshot: you always get force feedback, no setup needed. TrueForce is a
bonus, either **built into the game** or **simulated by a background helper**
from the game's live data.

## Force feedback: works out of the box

Plain force feedback (the physical forces - car weight, road pull, kerbs,
crashes) needs no setup in any game with wheel support, native Linux or
Proton. The wheel behaves like a normal Linux force-feedback wheel, with the
full effect set (constant, spring, damper, friction, inertia, ramp, periodic,
rumble). Bind your controls in game and drive.

That covers force feedback. **TrueForce is separate** - the extra fine
vibration layer - and getting it needs a one-time setup, or (for games
without built-in TrueForce) the simulated version. Keep reading if you want
TrueForce; if you only care about force feedback, you are already done.

## TrueForce haptics (games with built-in support, under Proton)

**RS50 / G PRO only.** On a G923, Logitech's TrueForce files do not work
(they delegate the haptics to G HUB, which Proton does not provide); use
[[Simulated TrueForce]] instead, and skip this whole section.

TrueForce is the high-frequency haptic texture layer on top of normal force
feedback. In the big sims it is delivered by Logitech's own TrueForce files
running unchanged inside Proton. Those files are not ours to redistribute, so
you set them up once from any Windows G HUB installation (a Windows machine,
or G HUB unpacked into a throwaway Wine folder).

### 1. Set up Logitech's TrueForce files (one time)

Four files, in Logitech's own `Logi/...` layout:

```
Logi/Trueforce/1_3_11/trueforce_sdk_x64.dll
Logi/Trueforce/1_3_11/trueforce_sdk_x86.dll
Logi/wheel_sdk/9_1_0/logi_steering_wheel_x64.dll
Logi/wheel_sdk/9_1_0/logi_steering_wheel_x86.dll
```

**In the desktop app**: open **Setup**, and in the "TrueForce SDK folder"
box pick the folder that contains this `Logi/` tree (or drop the files into
the folder the box already shows). The app confirms in green when it finds
them, and uses that folder when you install TrueForce into a game.

**From the command line** (manual path): the installer looks for the `Logi/`
tree in this order and uses the first it finds - a folder you pass with
`--sdk-dir <path>`, then `$LOGITECH_TRUEFORCE_SDK_DIR`, then the project's
`sdk/` folder if you cloned the source, then the default
`~/.local/share/logitech-trueforce/sdk/`.

Then install them into your Steam games' Proton folders (as your normal user,
not sudo):

```bash
# from a git checkout:
./tools/install-tf-shim.sh --all-steam
# installed from a package (command is on your PATH):
logi-shim --all-steam
```

Games installed later: re-run that command (safe to repeat), or use
`--prefix /path/to/pfx` for non-Steam Proton folders (Heroic, Lutris). The
Setup page in logi-wheel-gui / logi-wheel manages this per game too; see
[[Configuring the Wheel]].

### 2. Per-game Steam setup

`logi-launch %command%` does all of this (and stages the SDK forwarder) for
you; the steps below are the by-hand fallback. For each game, in Steam:

1. Right-click the game, Properties, **Launch Options**:
   ```
   PROTON_ENABLE_HIDRAW=1 %command%
   ```
   Required: Logitech's TrueForce files only find the wheel when this is set.
   (RS50 / G PRO only. Never set this on a G923: it kills that wheel's force
   feedback.) **Only with something answering the SDK's rotation
   question**: `logi-launch` stages a proxy that does, and by hand
   `tools/install-tf-shim.sh --proxy` puts one in front of Logitech's
   library. With the stock library alone the game's steering and force
   feedback stop the moment you are on track, and `logi-launch` refuses
   to set this in that state.
2. Properties, **Controller**: set **Disable Steam Input** for this game, so
   the game sees the wheel directly instead of a virtual gamepad.

RS50 owners: TrueForce works with the wheel's normal identity (`046d:c276`),
so no mode switch is needed, and that unlocks the full 2700° range. If a
particular game does not turn on TrueForce that way, switch the wheel to
"G PRO compatibility" via its OLED menu as a fallback and please open an issue
naming the game.

## Games that use DirectInput

Some games use the older DirectInput force-feedback method (Le Mans Ultimate,
rFactor 2, iRacing, RaceRoom) instead of Logitech's TrueForce support. You do
not need a different launch line for them: **`logi-launch %command%`** is
still all you set. The launcher sees it is a DirectInput title and runs the
`logi-ffb` proxy for you, alongside the telemetry relay for the rev lights and
the screen.
```
logi-launch %command%
```
(If you want only the DirectInput force and none of the telemetry, `logi-ffb
%command%` on its own also works, but `logi-launch` is the one line that does
everything.)
This creates a stand-in force-feedback wheel that catches the DirectInput
effects and passes them to the real one, and it sets up the hidraw path for
you (you do not set `PROTON_ENABLE_HIDRAW` yourself). The stand-in appears as
"logi-ffb Virtual Wheel" (its own name, not the real wheel's), so a game may
need a one-time manual binding to it.

Without the proxy, these games instead need `PROTON_ENABLE_HIDRAW=0`, so force
feedback works the normal Linux way through the real wheel.

`logi-ffb` is tested on hardware but wants more in-game testers; if you play a
DirectInput game, reports are very welcome. Technical details in [[logi-ffb]].

## Games without TrueForce: simulate it

For games with no built-in TrueForce that broadcast their live data (engine
RPM, speed, throttle) over the local network (DiRT Rally 2.0 and the other
Codemasters-format titles, Automobilista 2, Project CARS 2, the modern EA F1
games, EA Sports WRC, BeamNG.drive), `logi-tf-sim` builds engine haptics from
live RPM and throttle, and drives the rev LEDs to match. See
[[Simulated TrueForce]].

## On a G923, the same launch option, a different recipe

Use `logi-launch %command%` and turn off Steam Input, exactly as on the other
wheels. What it resolves to differs: it never sets `PROTON_ENABLE_HIDRAW`, and
TrueForce comes from the simulated helper rather than Logitech's files, which
this wheel's SDK path cannot deliver.

**`logi-ffb` is needed on a G923** for DirectInput sims (Le Mans Ultimate,
rFactor 2, iRacing, RaceRoom), just as on a direct-drive wheel: that proxy is
about how the game asks for force feedback, not about which wheel is plugged
in. Every other sim needs no launch options for plain force feedback. The
full story is on [[G923]]. In the table below, only the "Simulated TrueForce"
column applies to a G923.

That includes **Assetto Corsa Competizione and EVO**. They have real
TrueForce, but it travels through a Logitech SDK this wheel does not answer,
so it never reaches a G923. Their telemetry is instead read from the game's
shared memory by `logi-tf-relay` and synthesized into an engine note.
Confirmed on hardware.

## Game compatibility

**Assetto Corsa Competizione** and **Assetto Corsa EVO** are verified end to
end under Proton: steering, full force feedback, TrueForce and (in EVO)
telemetry rev lights all at once, with `logi-launch %command%` and Steam
Input disabled.

The rev lights come in two styles, chosen in the app (the Setup page's
game card in the window, the `b` key in the terminal) and stored in
`~/.config/logi-wheel/launch.conf`:

- **Full bar** (the default): the first LED lights as soon as the engine
  turns and the strip fills to all ten at the limiter.
- **Dashboard band**: dark until the car's own first shift light, then
  filling to the limiter, which is what the car's dashboard does and what
  G HUB shows on Windows. The thresholds come live from the game, per car,
  so nothing is configured per title. Native TrueForce works end to end (a registry
fix plus a range-answering SDK forwarder). Other games with
built-in TrueForce (Le Mans Ultimate and the rest) use the same files and are
expected to work; a confirmation for any of them is welcome, good or bad.

How sure we are, per game:

- ✅ verified by the project on real hardware
- 🟢 expected to work (documented, or shares a tested path)
- ❓ unconfirmed

For the columns: **Force feedback** is either automatic (works out of the box)
or DirectInput (needs the `logi-ffb` setup above). **Native TrueForce** is
whether the game itself has built-in TrueForce. **Simulated TrueForce** is
whether the `logi-tf-sim` helper can add engine haptics from the game's live
data. Notes for the starred and blocked rows are below the table.

| Game | Runs on Linux | Force feedback | Native TrueForce | Simulated TrueForce | What to do |
|---|---|---|---|---|---|
| ✅ Assetto Corsa Competizione | Proton | Automatic | Yes | Not needed | Install Logitech's TrueForce files; launch with `logi-launch %command%`; turn off Steam Input |
| ✅ Assetto Corsa EVO | Proton | Automatic | Yes* | Not needed | Install Logitech's TrueForce files; launch with `logi-launch %command%`; turn off Steam Input |
| 🟢 Assetto Corsa (original) | Proton | Automatic | No | No | Just drive; force feedback works out of the box. Turn off Steam Input |
| 🟢 Automobilista 2 | Proton | Automatic | No | Yes | Turn on the game's telemetry (Project CARS 2 format) to 127.0.0.1; run Simulated TrueForce. Turn off Steam Input |
| 🟢 Project CARS 2 | Proton | Automatic | No | Yes | Turn on the game's telemetry (Project CARS 2 format); run Simulated TrueForce. Turn off Steam Input |
| ✅ Le Mans Ultimate | Proton | DirectInput | No | Unlikely | `logi-launch %command%` (it runs the logi-ffb proxy and the telemetry relay for you); turn off Steam Input |
| 🟢 rFactor 2 | Proton | DirectInput | No | Unlikely | `logi-launch %command%` (it runs the logi-ffb proxy and the telemetry relay for you); turn off Steam Input |
| 🟢 iRacing | Proton | DirectInput | No | Unlikely | `logi-launch %command%` (it runs the logi-ffb proxy and the telemetry relay for you); turn off Steam Input |
| 🟢 RaceRoom | Proton | DirectInput | No | Unlikely | `logi-launch %command%` (it runs the logi-ffb proxy and the telemetry relay for you); turn off Steam Input |
| 🟢 BeamNG.drive | Proton | Automatic | Maybe* | Available | Enable OutGauge telemetry to 127.0.0.1:4444, then turn on Simulated TrueForce for BeamNG in the app's Setup. Turn off Steam Input |
| 🟢 DiRT Rally 2.0 | Proton | Automatic | Claimed* | Yes | Turn on the game's telemetry, off by default: in `hardware_settings_config.xml` set `<udp enabled="true" extradata="3" ...>` (port 20777 as shipped; the daemon needs `extradata="3"`, the default 0 is too short); run Simulated TrueForce; turn off Steam Input. Force feedback under Proton depends on Wine's joystick path presenting the wheel, which some builds do not; the `logi-ffb` proxy route works, confirmed on a G PRO (#105): add `690790 ffb=proxy` to `~/.config/logi-wheel/games.conf`, and because the game keys force feedback on the wheel's USB id, add `<device id="{C2DD046D-0000-0000-0000-504944564944}" name="lg_g29" priority="100" type="wheel" />` to `input/devices/device_defines.xml` in the game folder, next to the other Logitech entries. That id is the proxy's virtual wheel (`046d:c2dd`) on every wheel, not your wheel's own id. Then set the force feedback strength under Options, Controls, this device |
| 🟢 DiRT 4 | Proton | Automatic | No | Yes | Turn on the game's telemetry (Codemasters format); run Simulated TrueForce |
| 🟢 EA Sports WRC | Proton | Automatic | No | Available | Turn on the game's telemetry output (port 20777), then enable Simulated TrueForce for EA WRC in the app's Setup |
| 🟢 EA F1 (F1 22-25) | Proton | Automatic | No | Available | Turn on the game's UDP telemetry (port 20777), then enable Simulated TrueForce for the F1 series in the app's Setup |
| 🟢 Richard Burns Rally | Proton | Automatic | No | Possible later | Just drive; force feedback works out of the box. A telemetry plugin could feed Simulated TrueForce |
| 🟢 Wreckfest | Proton | Automatic | No | No | Just drive; force feedback works out of the box. Turn off Steam Input |
| 🟡 Assetto Corsa Rally (early access) | Proton | Automatic | Yes | Not needed | Install Logitech's TrueForce files; launch with `logi-launch %command%`; turn off Steam Input. Same route as Assetto Corsa EVO: confirmed on a G923 Xbox edition (#83), not yet reported on a direct-drive wheel (#105). On a G PRO a USB capture showed Logitech's library loading and sending the wheel nothing: the route is in place, the game does not drive it (#105) |
| 🟢 Euro Truck Simulator 2 | Native | Automatic | No | Unlikely | Native Linux build; force feedback works out of the box |
| 🟢 American Truck Simulator | Native | Automatic | No | Unlikely | Native Linux build; force feedback works out of the box |
| ❓ KartKraft | Proton | Automatic | No | Possible later | Just drive; force feedback works out of the box |
| 🟢 CarX Drift Racing Online | Proton | Automatic | No | No | Just drive; force feedback works out of the box. Turn off Steam Input |
| 🟢 GRID (2019) | Proton | Automatic | Claimed* | Possible later | Just drive; force feedback works out of the box. TrueForce files worth trying. Turn off Steam Input |
| 🟢 GRID Legends | Proton | Automatic | No | Possible later | Just drive; force feedback works out of the box |
| ❓ Dakar Desert Rally | Proton | Automatic | No | Unknown | Just drive; force feedback works out of the box |
| ❓ Rennsport | Proton | Automatic | No | Unknown | Anti-cheat may block it; check your build |
| 🟢 Forza Motorsport (2023) | No (anti-cheat) | n/a | Windows only | n/a | Not reliably playable on Linux |
| 🟢 Forza Horizon 5 | No (anti-cheat) | n/a | No | n/a | Not reliably playable on Linux |
| 🟢 Gran Turismo 7 | No (PS5 only) | n/a | No | n/a | PS5 only; not a Linux game |

### Notes

- **AC EVO's engine texture (Yes\*).** AC EVO never produces TrueForce
  texture itself on any platform (it never calls the SDK's texture entry
  points); on Windows, G HUB's stack synthesises the engine buzz from the
  game's telemetry and merges it into the stream carrying the game's force.
  The kernel driver performs that same merge (`wheel_tf_merge`),
  validated by feel on an RS50, and the same telemetry (live RPM, first
  shift light and redline, per car) drives the rev-light strip. `logi-launch`
  starts the bridge that feeds both; a leftover `LOGI_ESCAPE_RELAY=0` in
  the launch options starves them.
- **Maybe\* / Claimed\* TrueForce.** BeamNG.drive very likely has built-in
  TrueForce (this driver's TrueForce support was first worked out from BeamNG
  traffic), but it has not been confirmed under Proton yet. DiRT Rally 2.0 and
  GRID (2019) were marketed as TrueForce launch titles, but built-in TrueForce
  has not been confirmed on Linux; for those, the reliable route is Simulated
  TrueForce from telemetry. We do not claim built-in TrueForce for any game we
  have not confirmed has it.
- **iRacing is playable on Linux again.** It moved to a Proton-compatible
  anti-cheat, so it now runs. Its force feedback uses DirectInput, so treat it
  like Le Mans Ultimate. It has no built-in TrueForce (the "TrueForce" figure
  in Windows G HUB is a generic Windows-only layer, not part of the game).
- **The Simulated TrueForce column.** "Yes" means the helper drives that game
  as shipped, either from its network telemetry (DiRT Rally 2.0, DiRT 4,
  Automobilista 2, Project CARS 2, BeamNG.drive, EA F1, EA Sports WRC) or
  through the relay for the shared-memory sims. "Available" means the same
  through a setting you turn on in the game. "Possible later" means the game
  publishes usable data but nothing reads it yet. "Unlikely" means the game
  only exposes its data in a form that is much harder to read on Linux.
- **Blocked titles.** Forza Motorsport (2023) and Forza Horizon 5 are not
  reliably playable on Linux (anti-cheat / Microsoft Store); their TrueForce
  is a Windows-only story. Gran Turismo 7 is PS5-only and is listed only
  because the RS50 is a PlayStation-licensed wheel. Rennsport's anti-cheat may
  block some builds; check per release.
- A couple of game-side behaviors to know about (the rotation-range reset at
  session start, and keeping hands clear during AC EVO map loads) are covered
  in [[Troubleshooting]].

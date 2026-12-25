# Force Feedback in Games

## The one line that does it for you

Put this line in a racing game's Steam launch options. (Launch options are
the command Steam runs to start the game.) The line works out the rest:

```
logi-launch %command%
```

`logi-launch` looks at the wheel you have attached. It then applies what
that game needs on that wheel:

- the raw-HID setting, only where that wheel wants it. Raw HID lets a
  Proton game read the wheel's USB reports directly. Proton is Steam's
  layer for running Windows games.
- the SDK forwarder, for games with built-in TrueForce. The SDK is
  Logitech's TrueForce software library. TrueForce is Logitech's fine, fast
  vibration layer on top of normal force feedback.
- the `logi-ffb` proxy, for DirectInput games. DirectInput is the older
  Windows force-feedback interface.
- the simulated-TrueForce daemon (a background helper).
- the telemetry bridge and texture merge behind AC EVO's engine buzz and
  rev lights. Telemetry is the live data a game publishes about the car.
- the telemetry relay inside the game's Proton prefix, for the sims that
  need one. A prefix is the private Windows-style folder Proton keeps for
  each game.

It tears everything down when the game exits. A game that needs none of
that starts none of it.

A game with its own TrueForce keeps it. On a direct-drive wheel (the RS50
or G PRO, where the motor turns the rim directly), Assetto Corsa
Competizione gets the real thing through the shim. Nothing is layered on
top. (The shim is the small library the project places in front of
Logitech's.) Assetto Corsa EVO drives its force through the same SDK. But
it produces no texture on any platform. So the kernel driver builds its
engine buzz from the game's own telemetry. G HUB, Logitech's Windows
software, does the same on Windows. The same telemetry runs the rev lights
(see the notes below the table). On a G923 the SDK path cannot arrive.
There, those titles get the simulated kind instead.

It knows 28 titles by Steam appid (the number Steam gives each game). This
command lists every one, and what each resolves to on your wheel:

```
logi-wheel --launch-plan --list
```

**Two wheels of different kinds plugged in?** Then it stops guessing. The
game chooses which wheel it uses in its own settings and never tells us. A
wrong guess costs a G923 its force feedback. Name one:

```
logi-launch --wheel dd %command%      # RS50 or G PRO
logi-launch --wheel g923 %command%    # G923
```

That also aims `logi-tf-sim` at the same wheel. So the game and the
haptics cannot end up on different wheels. One wheel, or several of the
same kind, needs none of this.

**A game it does not recognise** can be named instead. The same goes for a
game added as a non-Steam shortcut, because Steam makes up its appid
locally:

```
logi-launch --game dirt-4 %command%
```

Or describe the game once in `~/.config/logi-wheel/games.conf`:

```
# appid    settings
1234567    ffb=proxy tfsim=0
```

The settings are `hidraw=1|0`, `ffb=proxy`, `relay=<decoder>|none` and
`tfsim=1|0`. Your line wins over the built-in answer. So it also overrides
a built-in answer that is wrong for your setup. See [[Simulated TrueForce]]
and the repository's `docs/LAUNCH_OPTIONS.md`.

The per-game detail below still applies in two cases: when you would rather
set things by hand, and when you need to work out what went wrong.

With the driver installed ([[Installation]]), games see a standard Linux
wheel. This page explains what works out of the box. It also explains the
two per-game setups: TrueForce for games with built-in support, and
`logi-ffb` for games that use the older DirectInput force-feedback method.

> **G923 owners**: `PROTON_ENABLE_HIDRAW=1` and the TrueForce file install on
> this page are for the **direct-drive RS50 and G PRO only**. On a G923 that
> variable kills force feedback and enables nothing. `logi-launch` never sets
> it on your wheel. That is the simplest way not to get this wrong. TrueForce
> on a G923 comes from the simulated helper. See [[G923]].

## Force feedback vs TrueForce, in plain English

These are two different things. Most people mix them up. Here is the short
version:

- **Force feedback** is the physical force you feel through the wheel: the
  weight of the car, the pull of the road, the jolt of a kerb or an impact.
  Every game with wheel support has it. On this driver it works with no
  setup.
- **TrueForce** is Logitech's extra layer on top: fine, fast vibration and
  texture. The game's engine and the road surface drive it: the growl of
  the motor, tyre scrub, the feel of the tarmac under you. Only some games
  build it in. For games that do not, this project can simulate it from the
  game's live data.

The upshot: you always get force feedback, with no setup. TrueForce is a
bonus. It is either **built into the game** or **simulated by a background
helper** from the game's live data.

## Force feedback: works out of the box

Plain force feedback (the physical forces - car weight, road pull, kerbs,
crashes) needs no setup. This holds in any game with wheel support, native
Linux or Proton. The wheel behaves like a normal Linux force-feedback wheel.
It has the full effect set (constant, spring, damper, friction, inertia,
ramp, periodic, rumble). Bind your controls in game and drive.

That covers force feedback. **TrueForce is separate.** It is the extra fine
vibration layer. To get it, you do a one-time setup. For games without
built-in TrueForce, you use the simulated version instead. Keep reading if
you want TrueForce. If you only care about force feedback, you are already
done.

## TrueForce haptics (games with built-in support, under Proton)

**RS50 / G PRO only.** On a G923, Logitech's TrueForce files do not work.
They hand the haptics to G HUB, and Proton does not provide G HUB. Use
[[Simulated TrueForce]] instead, and skip this whole section.

TrueForce is the high-frequency haptic texture layer on top of normal force
feedback. In the big sims, Logitech's own TrueForce files deliver it. They
run unchanged inside Proton. Those files are not ours to redistribute. So
you set them up once, from any Windows G HUB installation: a Windows
machine, or G HUB unpacked into a throwaway Wine folder. (Wine is the
software that runs Windows programs on Linux. Proton is built on it.)

### 1. Set up Logitech's TrueForce files (one time)

You need four files, in Logitech's own `Logi/...` layout:

```
Logi/Trueforce/1_3_11/trueforce_sdk_x64.dll
Logi/Trueforce/1_3_11/trueforce_sdk_x86.dll
Logi/wheel_sdk/9_1_0/logi_steering_wheel_x64.dll
Logi/wheel_sdk/9_1_0/logi_steering_wheel_x86.dll
```

**In the desktop app**:

1. Open **Setup**.
2. In the "TrueForce SDK folder" box, pick the folder that contains this
   `Logi/` tree. Or drop the files into the folder the box already shows.
3. Wait for the green confirmation. The app shows it when it finds the
   files. It uses that folder when you install TrueForce into a game.

**From the command line** (manual path): the installer looks for the
`Logi/` tree in this order and uses the first it finds:

1. a folder you pass with `--sdk-dir <path>`;
2. `$LOGITECH_TRUEFORCE_SDK_DIR`;
3. the project's `sdk/` folder, if you cloned the source;
4. the default `~/.local/share/logitech-trueforce/sdk/`.

Then install the files into the Proton folders of the games that use them
(ACC, AC EVO and AC Rally). Run this as your normal user, not with sudo:

```bash
# from a git checkout:
./tools/install-tf-shim.sh --sdk-sims
# installed from a package (command is on your PATH):
logi-shim --sdk-sims
```

`--all-steam` still installs into every Proton folder in the library. The
files do nothing for a game that never loads Logitech's SDK, and each of
those games then shows up on the Setup page as a TrueForce game.

Did you install games later? Re-run that command. It is safe to repeat. For
non-Steam Proton folders (Heroic, Lutris), use `--prefix /path/to/pfx`. The
Setup page in logi-wheel-gui / logi-wheel manages this per game too; see
[[Configuring the Wheel]].

### 2. Per-game Steam setup

`logi-launch %command%` does all of this for you. It also stages the SDK
forwarder. The steps below are the by-hand fallback. For each game, in
Steam:

1. Right-click the game, then **Properties**, then **Launch Options**.
   Enter:
   ```
   PROTON_ENABLE_HIDRAW=1 %command%
   ```
   This is required. Logitech's TrueForce files only find the wheel when
   this is set. (RS50 / G PRO only. Never set this on a G923: it kills that
   wheel's force feedback.) **Set it only with something answering the
   SDK's rotation question.** `logi-launch` stages a proxy that does. By
   hand, `tools/install-tf-shim.sh --proxy` puts one in front of Logitech's
   library. With the stock library alone, the game's steering and force
   feedback stop the moment you are on track. `logi-launch` refuses to set
   this in that state.
2. Open **Properties**, then **Controller**. Set **Disable Steam Input**
   for this game. (Steam Input is Steam's controller layer.) With it off,
   the game sees the wheel directly instead of a virtual gamepad.

RS50 owners: TrueForce works with the wheel's normal identity
(`046d:c276`). No mode switch is needed, and that unlocks the full 2700°
range. Does a particular game not turn on TrueForce that way? Then switch
the wheel to "G PRO compatibility" via its OLED menu as a fallback, and
please open an issue naming the game.

## Games that use DirectInput

Some games use the older DirectInput force-feedback method instead of
Logitech's TrueForce support: Le Mans Ultimate, rFactor 2, iRacing,
RaceRoom. You do not need a different launch line for them.
**`logi-launch %command%`** is still all you set. The launcher sees that it
is a DirectInput title. It then runs the `logi-ffb` proxy for you, alongside
the telemetry relay for the rev lights and the screen.
```
logi-launch %command%
```
Do you want only the DirectInput force and none of the telemetry? Then
`logi-ffb %command%` on its own also works. But `logi-launch` is the one
line that does everything.

The proxy creates a stand-in force-feedback wheel. The stand-in catches the
DirectInput effects and passes them to the real wheel. The launcher also
sets up the hidraw path for you. You do not set `PROTON_ENABLE_HIDRAW`
yourself. The stand-in appears as "logi-ffb Virtual Wheel". That is its own
name, not the real wheel's. So a game may need a one-time manual binding to
it.

Without the proxy, these games instead need `PROTON_ENABLE_HIDRAW=0`. Force
feedback then works the normal Linux way, through the real wheel.

`logi-ffb` is tested on hardware, but it wants more in-game testers. If you
play a DirectInput game, reports are very welcome. Technical details are in
[[logi-ffb]].

## Games without TrueForce: simulate it

Some games have no built-in TrueForce, but broadcast their live data (engine
RPM, speed, throttle) over the local network. These are DiRT Rally 2.0 and
the other Codemasters-format titles, Automobilista 2, Project CARS 2, the
modern EA F1 games, EA Sports WRC and BeamNG.drive. For them, `logi-tf-sim`
builds engine haptics from live RPM and throttle. It also drives the rev
LEDs to match. See [[Simulated TrueForce]].

## On a G923, the same launch option, a different recipe

Use `logi-launch %command%` and turn off Steam Input, exactly as on the
other wheels. What it resolves to differs. It never sets
`PROTON_ENABLE_HIDRAW`. TrueForce comes from the simulated helper rather
than Logitech's files, because this wheel's SDK path cannot deliver them.

**`logi-ffb` is needed on a G923** for DirectInput sims (Le Mans Ultimate,
rFactor 2, iRacing, RaceRoom), just as on a direct-drive wheel. That proxy
is about how the game asks for force feedback, not about which wheel is
plugged in. Every other sim needs no launch options for plain force
feedback. The full story is on [[G923]]. In the table below, only the
"Simulated TrueForce" column applies to a G923.

That includes **Assetto Corsa Competizione and EVO**. They have real
TrueForce. But it travels through a Logitech SDK this wheel does not
answer, so it never reaches a G923. Instead, `logi-tf-relay` reads their
telemetry from the game's shared memory. (Shared memory is a block of
memory the game shares with other programs.) The helper synthesizes an
engine note from it. Confirmed on hardware.

## Game compatibility

**Assetto Corsa Competizione** and **Assetto Corsa EVO** are verified end to
end under Proton: steering, full force feedback, TrueForce and (in EVO)
telemetry rev lights, all at once. This is with `logi-launch %command%` and
Steam Input disabled.

The rev lights come in two styles. You choose the style in the app: the
Setup page's game card in the window, or the `b` key in the terminal. The
choice is stored in `~/.config/logi-wheel/launch.conf`:

- **Full bar** (the default): the first LED lights as soon as the engine
  turns. The strip fills to all ten at the limiter.
- **Dashboard band**: dark until the car's own first shift light, then
  filling to the limiter. This is what the car's dashboard does, and what
  G HUB shows on Windows. The thresholds come live from the game, per car.
  So nothing is configured per title.

These two styles belong to the RS50 and G PRO in these two games. On a
G923, and in games that send UDP telemetry, a different program drives the
lights (`logi-tf-sim`). It has the same two styles, set with `leds.mode`
in `tf-sim.conf`. See [[Simulated TrueForce]].

Native TrueForce works end to end (a registry fix plus a range-answering
SDK forwarder). Other games with built-in TrueForce (Le Mans Ultimate and
the rest) use the same files and are expected to work. A confirmation for
any of them is welcome, good or bad.

How sure we are, per game:

- ✅ verified by the project on real hardware
- 🟢 expected to work (documented, or shares a tested path)
- ❓ unconfirmed
- 🟡 confirmed on one wheel family only; see the row

The columns: **Force feedback** is either automatic (works out of the box)
or DirectInput (needs the `logi-ffb` setup above). **Native TrueForce** says
whether the game itself has built-in TrueForce. **Simulated TrueForce** says
whether the `logi-tf-sim` helper can add engine haptics from the game's live
data. Notes for the starred and blocked rows are below the table.

| Game | Runs on Linux | Force feedback | Native TrueForce | Simulated TrueForce | What to do |
|---|---|---|---|---|---|
| ✅ Assetto Corsa Competizione | Proton | Automatic | Yes | Not needed | 1. Install Logitech's TrueForce files. 2. Launch with `logi-launch %command%`. 3. Turn off Steam Input |
| ✅ Assetto Corsa EVO | Proton | Automatic | Yes* | Not needed | 1. Install Logitech's TrueForce files. 2. Launch with `logi-launch %command%`. 3. Turn off Steam Input |
| 🟢 Assetto Corsa (original) | Proton | Automatic | No | No | Just drive; force feedback works out of the box. Turn off Steam Input |
| 🟢 Automobilista 2 | Proton | Automatic | No | Yes | 1. Turn on the game's telemetry (Project CARS 2 format) to 127.0.0.1. 2. Run Simulated TrueForce. 3. Turn off Steam Input |
| 🟢 Project CARS 2 | Proton | Automatic | No | Yes | 1. Turn on the game's telemetry (Project CARS 2 format). 2. Run Simulated TrueForce. 3. Turn off Steam Input |
| ✅ Le Mans Ultimate | Proton | DirectInput | No | Unlikely | 1. Launch with `logi-launch %command%` (it runs the logi-ffb proxy and the telemetry relay for you). 2. Turn off Steam Input. 3. If the forces push the wrong way since game version 1.5, turn on the game's invert force feedback setting (one report, [#172](https://github.com/mescon/logitech-trueforce-linux-driver/issues/172)) |
| 🟢 rFactor 2 | Proton | DirectInput | No | Unlikely | 1. Launch with `logi-launch %command%` (it runs the logi-ffb proxy and the telemetry relay for you). 2. Turn off Steam Input |
| 🟢 iRacing | Proton | DirectInput | No | Unlikely | 1. Launch with `logi-launch %command%` (it runs the logi-ffb proxy and the telemetry relay for you). 2. Turn off Steam Input |
| 🟢 RaceRoom | Proton | DirectInput | No | Unlikely | 1. Launch with `logi-launch %command%` (it runs the logi-ffb proxy and the telemetry relay for you). 2. Turn off Steam Input |
| 🟢 BeamNG.drive | Proton | Automatic | Maybe* | Available | 1. Enable OutGauge telemetry to 127.0.0.1:4444. 2. Turn on Simulated TrueForce for BeamNG in the app's Setup. 3. Turn off Steam Input |
| 🟢 DiRT Rally 2.0 | Proton | Automatic | Claimed* | Yes | 1. Turn on the game's telemetry (off by default): in `hardware_settings_config.xml` set `<udp enabled="true" extradata="3" ...>` (port 20777 as shipped; the daemon needs `extradata="3"`, the default 0 is too short). 2. Run Simulated TrueForce. 3. Turn off Steam Input. Force feedback under Proton depends on Wine's joystick path presenting the wheel, which some builds do not. The `logi-ffb` proxy route works, confirmed on a G PRO (#105): 4. Add `690790 ffb=proxy` to `~/.config/logi-wheel/games.conf`. 5. The game keys force feedback on the wheel's USB id, so add `<device id="{C2DD046D-0000-0000-0000-504944564944}" name="lg_g29" priority="100" type="wheel" />` to `input/devices/device_defines.xml` in the game folder, next to the other Logitech entries. That id is the proxy's virtual wheel (`046d:c2dd`) on every wheel, not your wheel's own id. 6. Set the force feedback strength under Options, Controls, this device |
| 🟢 DiRT 4 | Proton | Automatic | No | Yes | 1. Turn on the game's telemetry (Codemasters format). 2. Run Simulated TrueForce |
| 🟢 EA Sports WRC | Proton | Automatic | No | Available | 1. Turn on the game's telemetry output (port 20777). 2. Enable Simulated TrueForce for EA WRC in the app's Setup |
| 🟢 EA F1 (F1 22-25) | Proton | Automatic | No | Available | 1. Turn on the game's UDP telemetry (port 20777). 2. Enable Simulated TrueForce for the F1 series in the app's Setup |
| 🟢 Richard Burns Rally | Proton | Automatic | No | Possible later | Just drive; force feedback works out of the box. A telemetry plugin could feed Simulated TrueForce |
| 🟢 Wreckfest | Proton | Automatic | No | No | Just drive; force feedback works out of the box. Turn off Steam Input |
| 🟡 Assetto Corsa Rally (early access) | Proton | Automatic | Yes | Not needed | 1. Install Logitech's TrueForce files. 2. Launch with `logi-launch %command%`. 3. Turn off Steam Input. Same route as Assetto Corsa EVO: confirmed on a G923 Xbox edition (#83), not yet reported on a direct-drive wheel (#105). On a G PRO a USB capture showed Logitech's library loading and sending the wheel nothing: the route is in place, the game does not drive it (#105) |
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
  texture itself, on any platform. It never calls the SDK's texture entry
  points. On Windows, G HUB's stack synthesises the engine buzz from the
  game's telemetry. It merges that buzz into the stream carrying the game's
  force. The kernel driver performs that same merge (`wheel_tf_merge`). It
  was validated by feel on an RS50. The same telemetry (live RPM, first
  shift light and redline, per car) drives the rev-light strip.
  `logi-launch` starts the bridge that feeds both. A leftover
  `LOGI_ESCAPE_RELAY=0` in the launch options starves them.
- **Maybe\* / Claimed\* TrueForce.** BeamNG.drive very likely has built-in
  TrueForce. This driver's TrueForce support was first worked out from
  BeamNG traffic. But it has not been confirmed under Proton yet. DiRT
  Rally 2.0 and GRID (2019) were marketed as TrueForce launch titles.
  Built-in TrueForce has not been confirmed on Linux for them. For those,
  the reliable route is Simulated TrueForce from telemetry. We do not claim
  built-in TrueForce for any game we have not confirmed has it.
- **iRacing is playable on Linux again.** It moved to a Proton-compatible
  anti-cheat, so it now runs. Its force feedback uses DirectInput. Treat it
  like Le Mans Ultimate. It has no built-in TrueForce. (The "TrueForce"
  figure in Windows G HUB is a generic Windows-only layer, not part of the
  game.)
- **The Simulated TrueForce column.** "Yes" means the helper drives that
  game as shipped. It reads either the game's network telemetry (DiRT Rally
  2.0, DiRT 4, Automobilista 2, Project CARS 2, BeamNG.drive, EA F1, EA
  Sports WRC) or the relay for the shared-memory sims. "Available" means
  the same, through a setting you turn on in the game. "Possible later"
  means the game publishes usable data, but nothing reads it yet.
  "Unlikely" means the game only exposes its data in a form that is much
  harder to read on Linux.
- **Blocked titles.** Forza Motorsport (2023) and Forza Horizon 5 are not
  reliably playable on Linux (anti-cheat / Microsoft Store). Their
  TrueForce is a Windows-only story. Gran Turismo 7 is PS5-only. It is
  listed only because the RS50 is a PlayStation-licensed wheel. Rennsport's
  anti-cheat may block some builds; check per release.
- Two game-side behaviours are worth knowing about: the rotation-range
  reset at session start, and keeping hands clear during AC EVO map loads.
  [[Troubleshooting]] covers both.

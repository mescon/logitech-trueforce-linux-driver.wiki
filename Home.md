<img src="images/logo.png" align="right" width="120" alt="logi-wheel logo"/>

# Logitech TrueForce Linux Driver

A Linux kernel driver and userspace tools for three Logitech racing wheels:
the direct-drive **RS50** and **G PRO Racing Wheel**, and the gear-driven
**G923** (both editions). It brings force feedback, TrueForce haptics (built in
where a game supports it, and a simulated version built from a game's live
data for titles without it), a live RPM rev-light display, the base's
screen as a dashboard, LIGHTSYNC LED control, and G HUB-equivalent wheel settings to Linux, including in
Proton/Wine games, all managed from a desktop app (**logi-wheel-gui**) or a
terminal one (**logi-wheel**). Several wheels plugged in at once are each
managed separately.

![logi-wheel-gui settings](images/logi-wheel.png)

## Getting started

Four steps, whichever of these wheels you own.

**1. Install it.** `paru -S logi-wheel-gui` on Arch and friends; see
[[Installation]] for every other distribution.

**2. Plug the wheel in and open Logi Wheel.** It finds the wheel and shows
every setting that wheel supports. Tour: [[Configuring the Wheel]].

**3. Set your games up from its Setup page.** It lists the sims it found
across Steam, Lutris and Heroic, with per-game buttons:

- **Install relay** puts the telemetry relay into that game's Proton folder.
  It is what feeds simulated TrueForce and the rev lights in sims that keep
  their telemetry in shared memory (the Assetto Corsa family, iRacing,
  RaceRoom, rFactor 2, Le Mans Ultimate).
- **Install TrueForce files** puts Logitech's own TrueForce files into that
  game's Proton folder, for sims with TrueForce built in on a **direct-drive
  wheel**. Needs the one-time copy below. A G923 skips this: that wheel does
  not answer Logitech's SDK, and gets TrueForce from the simulated helper
  instead.

> **The one-time copy: Logitech's TrueForce files.** They cannot be
> redistributed, so you supply them from a Windows G HUB installation. Copy
> the whole `Logi` folder to `~/.local/share/logitech-trueforce/sdk`, keeping
> its layout, so you end up with
> `.../sdk/Logi/Trueforce/<version>/trueforce_sdk_x64.dll` and
> `.../sdk/Logi/wheel_sdk/<version>/logi_steering_wheel_x64.dll`. Whatever
> version numbers your G HUB shipped are the right ones. The Setup page's
> **TrueForce files** section shows the folder it is reading and whether it
> found them. Full detail: [[Force Feedback in Games]].

**4. Put one launch option on each sim.** In Steam: Properties, General,
Launch Options.

```
logi-launch %command%
```

That line is the same for every game and every wheel, and for most people it
is the only setup step. `logi-launch` works out what this game needs on the
wheel you have plugged in, and does it: force feedback for older DirectInput
sims, the game's own TrueForce where it supports it, engine texture and live
rev lights from the game's own telemetry in AC EVO, simulated TrueForce and
rev lights everywhere else, and it tears everything down when the game
exits. With two wheels attached it settles on one of them (`--wheel dd` or
`--wheel g923` says which) and everything it starts goes there, so a game on
one wheel cannot disturb a session on the other. The Setup page shows what
it will do for each of your games, which differs by wheel. Details in
[[Force Feedback in Games]].

One thing it cannot do for you: **turn Steam Input off** for the game
(Properties, Controller, "Disable Steam Input"). Left on, it hides the wheel
behind a virtual gamepad and force feedback never arrives.

### Which wheel do I have?

```bash
lsusb | grep -i 046d
```

| Product id | Wheel | Notes |
|---|---|---|
| `c275`, `c276` | RS50 (both editions) | The development hardware; everything is verified on it. The Xbox edition plugs in as `c275` and is switched to `c276` automatically, which needs `usb_modeswitch` installed. |
| `c272` | RS50 in compatibility mode, **or** a G PRO (Xbox/PC) | The two share this id. Logi Wheel names which one it found. |
| `c268` | G PRO Racing Wheel (PS/PC) | Same code path as the RS50. |
| `c266`, `c267` | G923 PlayStation edition | No other Linux driver gives this wheel force feedback at all. See [[G923]]. |
| `c26d`, `c26e` | G923 Xbox edition | Needs `usb_modeswitch` installed. See [[G923]]. |

A wheel that plugs in as `c267`, `c26d` or `c275` is switched to its PC mode
automatically, so a different id after plugging in is expected, not a fault.
On a system without systemd, `sudo logi-wheel-modeswitch` does it by hand.

> If nothing above matches, this driver is not for your wheel. The **G920** is
> already served by the in-tree `hid-logitech-hidpp` driver, and the older
> G25/G27/G29 by `hid-logitech-hidpp` and `hid-lg4ff`.

## What works

The RS50 is the development hardware and is verified directly; the G PRO runs
the same code path and is expected to work, with a few items awaiting an
owner's confirmation.

**Legend:** ✅ verified on hardware · 🟢 shares the verified code path,
expected to work · 🟡 needs a tester

| Capability | RS50 | G PRO |
|---|:--:|:--:|
| Steering, pedals, buttons, D-pad | ✅ | 🟢 |
| Force feedback (works like a normal Linux wheel, full effect suite) | ✅ | 🟢 |
| Force feedback in DirectInput games (the older force-feedback method, via `logi-ffb`) | 🟡 | 🟡 |
| TrueForce haptics (Proton, using Logitech's TrueForce files) | ✅ | 🟢 |
| AC EVO engine texture + rev lights from the game's own telemetry (kernel merge + bridge) | ✅ | 🟢 |
| Rotation range (90 to 2700°), strength, damping, filters | ✅ | 🟢 |
| Pedal response curves, sensitivity, deadzones, combined pedals | ✅ | 🟢 |
| RS Shifter & Handbrake (shift, digital + analog handbrake) | ✅ | 🟢 |
| RS H-Shifter (7 gates + reverse, works on the desktop, hot-plug) | ✅ | 🟢 |
| LIGHTSYNC RGB LEDs (slots, colors, direction; edits apply live) | ✅ (faceplate strip) | 🟡 (rev lights) |
| RPM rev-light display (level fill, center-out) | ✅ | 🟡 |
| The base's screen: presets, your own text, a dashboard fed by the game | ✅ (RS50, G PRO) | no screen |
| Simulated TrueForce from a game's live data (`logi-tf-sim`) | ✅ (sweep-verified) | 🟢 |
| Centre calibration, mode / profile switching, computer-side profiles | ✅ | 🟢 |

The table above is the direct-drive pair. The gear-driven **G923** speaks an
older Logitech protocol and so takes a different path internally, with its own
feature set: full classic force feedback (hardware-verified on both editions),
rev lights, and simulated TrueForce. It has its own page: [[G923]].

Its in-game setup is not different any more. `logi-launch` resolves the recipe
per wheel, so the same launch option is right on a G923 and on an RS50 even
though what it does behind them is opposite. That matters more on this wheel
than any other: `PROTON_ENABLE_HIDRAW=1`, which a direct-drive wheel needs for
TrueForce, **removes** a G923's force feedback, and copying that setting from
someone else's post is the most common way to break it.

## For users

Start here if you own one of these wheels and want it working. Most people
want the desktop app: install `logi-wheel-gui` (it pulls in everything) and do
the rest from the app, no terminal needed beyond one install command.

**New here?** In plain English: **force feedback** is the physical force you
feel through the wheel (the weight of the car, kerbs, impacts); it works with
no setup. **TrueForce** is Logitech's extra layer of fine, fast vibration and
texture on top; some games build it in, and for the rest a background helper
can simulate it. Full explainer in [[Force Feedback in Games]].

- [[Installation]]: the desktop app (recommended), plus per-distro packages,
  from source and atomic distros.
- [[Force Feedback in Games]]: force feedback vs TrueForce explained, out of
  the box, in Proton, the TrueForce setup, and DirectInput games.
- [[Configuring the Wheel]]: a tour of logi-wheel-gui and the logi-wheel terminal
  app.
- [[Simulated TrueForce]]: engine haptics and rev lights for games without
  native TrueForce.
- [[G923]]: everything specific to the gear-driven G923 (both editions).
- [[Add a Game]]: capture a game's telemetry to help add simulated
  TrueForce support for it.
- [[Troubleshooting]]: symptoms, fixes, and how to report a bug.
- [[Button Reference]]: which button index is which physical control.

## For developers

Start here if you want to understand or extend the stack:

- [[Architecture]]: how the kernel driver and the userspace pieces fit
  together.
- [[Sysfs API Reference]]: every `wheel_*` attribute.
- [[Protocol Specification]]: the USB and HID++ protocol, with sub-pages for
  [[Protocol Force Feedback]] and [[Protocol LIGHTSYNC]].
- [[TrueForce Protocol]]: the audio-haptic stream format.
- [[libtrueforce]]: the native C implementation of the TrueForce SDK.
- [[logi-ffb]]: the DirectInput force-feedback proxy.
- [[Simulated TrueForce Internals]]: telemetry parsers, synthesis, rev LEDs.
- [[Building and Contributing]]: building, testing, and contributing captures.

## License

The kernel driver and tooling are **GPL-2.0-only**; **libtrueforce** is
**LGPL-2.1-or-later** so native Linux apps may link it. Logitech's TrueForce
files are not part of this project and are not redistributed; you supply
them from your own Windows G HUB installation.

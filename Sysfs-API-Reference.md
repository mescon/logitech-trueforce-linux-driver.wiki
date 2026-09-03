# Sysfs API Reference

Every setting the `hid-logitech-dd` driver exposes, as sysfs attributes under:

```
/sys/bus/hid/devices/<DEVICE_ID>/
```

`<DEVICE_ID>` is typically `0003:046D:C276.XXXX` (RS50),
`0003:046D:C272.XXXX` (G Pro Xbox/PC or RS50 in compat mode), or
`0003:046D:C268.XXXX` (G Pro PS/PC). To find your device path:

```bash
find /sys/bus/hid/devices -name "*046D*C276*"    # RS50 native
find /sys/bus/hid/devices -name "*046D*C27[28]*" # G Pro / compat
# or, path-stable across models:
H=$(ls -d /sys/class/hidraw/*/device/wheel_range | head -1 | xargs dirname)
```

Most attributes are shared between the RS50 and G Pro; per-model exceptions
are called out inline. The **G923** does not have the `wheel_*` surface at
all: its classic engine exposes five classic-name attributes instead, in
[its own section below](#g923-classic-engine). The friendly way to drive all
of this is [[Configuring the Wheel]]; the wire-level encodings live in the
[[Protocol Specification]].

## Mode and profile

### wheel_mode (RW: `desktop` / `onboard`)

The operating mode. **Desktop** (profile 0): settings controlled by host
software; sensitivity available. **Onboard** (profiles 1-5): settings stored
in wheel profiles; brake force available.

### wheel_profile (RW: `0`-`5`)

The active profile: 0 = desktop mode, 1-5 = onboard slots.

### wheel_profile_names (RW)

The five onboard slots' names, queried live from the wheel:

```bash
cat wheel_profile_names
# 1: RACE
# 2: DRIFT
# 3: PROFILE 3
# ...
echo "3:RACE" > wheel_profile_names   # rename slot 3
```

The wheel persists the name to its own NVM. On an RS50 the name may be up to
**9 characters**, may contain spaces, and is stored **uppercased**. A longer
name is refused by the wheel itself and surfaces as `-EIO`; a bad slot or
empty name gives `-EINVAL`.

## Force feedback

### wheel_range (RW: `90`-`2700` degrees)

Steering rotation range. On the G PRO PID (compat mode included) the write
only takes effect while the wheel is in desktop mode; write `0` to
`wheel_profile` first.

The driver re-reads the true range from the wheel every 20 seconds (paused
while force feedback is actively playing). An external change is logged in
dmesg (`rotation range changed externally`), the attribute is updated to the
real value, and `poll()`ers are notified via `sysfs_notify()`.

### wheel_range_restore (RW: `0`/`1`, default `1`)

Automatic recovery from the launch-time 90° reset: some games' SDK sessions
push an operating range of 90° via a TrueForce interface-2 packet while
their stream is live, invisible to HID++ (the push decode reads the IEEE
float at bytes 6-9; pushes outside a running stream are firmware no-ops,
see [[TrueForce Protocol]]). With this enabled the driver restores the
user's range automatically when a live session pushes one (detection to
restore in under 100 ms once the poll samples the change).

Safety gates: fires only for a silent external push landing exactly on 90
(a game applying its real steering lock is respected); desktop mode only;
the wheel must be stationary; restores only ever widen the range; at most 3
restores per session; an explicit `wheel_range` write supersedes any pending
restore. `0` = detect-and-report only.

### wheel_strength (RW: `0`-`100` %)

Overall force-feedback strength. 100% corresponds to the wheel's maximum
torque (8.0 Nm on the RS50).

### wheel_damping (RW: `0`-`100` %)

Wheel damping (firmware-side resistance when turning).

### wheel_trueforce (RW: `0`-`100` %)

TrueForce haptic intensity. `0` disables.

### wheel_brake_force (RW: `0`-`100` %, onboard mode only)

Brake pedal force threshold (load cell sensitivity). Returns `-EPERM` in
desktop mode.

### wheel_sensitivity (RW: `0`-`100`, writes desktop mode only)

Adjusts the steering response via feature `0x80A4`: a 64-point cubic Bezier
(G HUB's Sensitivity slider). Below 50 softens the response near centre,
above 50 sharpens it, `50` reverts to the wheel's built-in curve. Reads
return the last value written (write-through cache; the wheel has no
read-back for the slider). Writes in onboard mode fail with `-EPERM`.

### wheel_ffb_filter (RW: `1`-`15`)

Force-feedback smoothing level. G HUB's labels: Minimum (1), Low (7),
Medium (11), Maximum (15). Out-of-range values are clamped.

### wheel_ffb_filter_auto (RW: `0`/`1`)

Automatic FFB filter adjustment. The driver splits the wire flag byte across
the two attributes: `wheel_ffb_filter` stamps the "user set this level" bit,
this one toggles only the "auto mode" bit.

### wheel_ffb_constant_sign (RW: `0`/`1`, default `1`)

Whether the driver inverts the sign of every `FF_CONSTANT` level. Wine's
DirectInput-to-evdev translation and native evdev apps disagree on sign by
one flip, and the driver cannot tell them apart at runtime:

- `1` (default): invert. Correct for Wine/Proton games. If centring forces
  push the wheel *away* from centre, the toggle is at the wrong setting.
- `0`: pass-through. Correct for native evdev apps following
  `Documentation/input/ff.rst` (`fftest`, `ffcfstress`, custom tools).

Only affects `FF_CONSTANT`; all other effect types feel identical either
way. Note: strong FFB when reverse-driving is the sim's physics surfacing
through a direct-drive motor (verified identical on Windows), not a sign
error.

### wheel_spring_damping (RW: `0`-`100` %, default `25`)

Synthetic damping applied to emulated `FF_SPRING` effects, as a percentage
of a `FF_DAMPER` running the spring's own coefficient. The driver emulates
condition effects host-side; loop latency on a low-friction direct-drive
motor makes a stiff undamped game spring ring until the wheel's over-torque
failsafe cuts power (observed live with AC EVO's map-load centring spring).
Real wheels damp the spring inside the firmware servo loop; this knob
restores that behaviour. `0` disables.

### wheel_texture_route (RW: `tf` / `kf`, default `tf`)

Where vibration-class effects (`FF_RUMBLE` and periodics at 20 Hz or faster)
are actuated:

- `tf` (default): streamed on the wheel's TrueForce audio-haptic channel,
  the same physical path the Windows SDK uses for texture. Steering-class
  effects stay on the force channel, so rumble does not modulate the
  steering axis.
- `kf`: legacy; everything summed into the single steering force. Kept as a
  fallback and for A/B comparison.

The TrueForce session is brought up lazily on the first texture-class
playback (dmesg: `TrueForce texture channel ready`); if init fails, texture
falls back to the steering channel (degraded feel, never lost). Texture
amplitude respects `FF_GAIN` and `wheel_strength` and is capped at half of
full scale so a synthetic full-scale rumble cannot hijack steering torque.

### wheel_tf_merge (RW: `0`/`1`)

The kernel texture merge: blends a telemetry-driven engine
texture into a game's own live TrueForce stream, stamping the byte-11
sample marker so the wheel renders it (see [[TrueForce Protocol]]). This is
what gives Assetto Corsa EVO its engine buzz: the game drives force through
Logitech's SDK but produces no texture itself on any platform, and on
Windows G HUB's stack synthesises the buzz from the game's telemetry and
merges it into the same stream. The driver performs that same merge,
validated by feel on an RS50. Fed with live RPM via `wheel_texture_rpm`.

### wheel_texture_rpm (RW)

The live engine RPM feeding the merged texture. Normally written by
`logi-rpm-bridge` (started by `logi-launch`) from the game's own telemetry;
`0` means engine off, texture silent.

### wheel_texture_cylinders (RW: `1`-`16`, default `4`)

Cylinder count used to derive the firing rate the merged engine texture is
built from. Treat it as a feel knob rather than a realism setting: a
direct-drive motor's excursion falls as 1/f^2, so high counts put the
fundamental above the feelable band.

### wheel_calibrate (W: `0`-`65535`)

Low-level centre calibration primitive: writes a raw 16-bit encoder value to
adopt as the new centre (HID++ sub-device `0x05`, page `0x812C`). Use
`wheel_calibrate_here` for the common case.

### wheel_calibrate_here (W: any value)

One-shot "use the wheel's current physical position as the new centre";
performs the GET+SET internally, mirroring G HUB's Calibrate button. The
wheel's firmware persists the new centre across power cycles.

## LIGHTSYNC LEDs

The RS50 has 10 RGB LEDs in a strip across the faceplate, with 5 custom
slots (0-4). These attributes exist on the RS50 in both native and compat
enumeration. On a **real G PRO** they are hidden: that rim has level-based
rev lights with no per-LED RGB, exposed as `wheel_rev_level` instead.

Workflow: select a slot, set direction/colors, apply:

```bash
echo 2 > wheel_led_slot
echo 1 > wheel_led_direction
echo "FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000" > wheel_led_colors
echo 1 > wheel_led_apply
```

| Attribute | Access | Values | Notes |
|---|---|---|---|
| `wheel_led_slot` | RW | 0-4 | selects the active custom slot and renders it (on the wire a custom slot IS effect `5 + slot`) |
| `wheel_led_slot_name` | RW | string, max 8 chars | name of the selected slot, stored on the device |
| `wheel_led_slot_brightness` | RW | 0-100 | per-slot brightness |
| `wheel_led_direction` | RW | 0-3 | animation direction: 0 = L to R, 1 = R to L, 2 = inside out, 3 = outside in |
| `wheel_led_colors` | RW | 10 space-separated `RRGGBB` | LED1 is leftmost |
| `wheel_led_brightness` | RW | 0-100 | global brightness; changes made on the wheel's OLED are tracked and `poll()`able |
| `wheel_led_effect` | RW | 1-9 | 1-4 = built-in animations (inside-out, outside-in, R-to-L, L-to-R); 5-9 ARE the five custom slots. External effect changes are tracked |
| `wheel_led_apply` | W | 1 | re-applies the current slot configuration, uploading the colours and activating the slot |

> The four built-in animations (1-4) play a colour pattern stored in the wheel's own firmware. `wheel_led_colors` does not apply to them and nothing reports what they are showing, so their colours can be seen but not read back. Colours are yours only on the custom slots (5-9).
>
> If nothing lights at all, check the active onboard profile: a profile can keep the strip dark while every write here still succeeds.

### wheel_rev_level (RW: `0`-`10`)

Rev-light level: how many LEDs are lit. Available on the real G PRO rim AND
the RS50's strip (on the RS50 the fill renders the selected custom slot's
stored colors, drawn center-out by default: 5 mirrored steps). The
`logi-rpm-bridge` helper (started by `logi-launch`) writes it from the
game's own telemetry: by default LED 1 when the engine is on and 10 at the
limiter, or the car's dash shift-light band with `LOGI_REV_MODE=shift`; the
strip darkens on telemetry loss. Writes return immediately; the driver
coalesces them and flushes only the newest level at G HUB's ~160 ms cadence,
so a fast telemetry feeder always shows the latest value. The wheel reverts
an unrefreshed level after a while; feeders should refresh at ~1 Hz or
faster. Write `wheel_led_effect` to restore the normal idle pattern.

## Pedals and handbrake

Pedal response is a 64-point `0x80A4` curve applied on the **wheel
base**, at axes 1/2/3 for throttle/brake/clutch.

Not on the pedal unit, despite it having its own `0x80A4` store. That store
accepts an upload and reports it back as loaded, but never applies it, so a
curve written there does nothing while reading back plausible values. Curves
therefore go to the base, one axis up. Proven on an RS50 with a step
curve, which an applied curve makes impossible to sweep through: on the
pedal MCU the axis swept straight through it, on base axis 1 the axis
snapped to the plateau exactly.

Each pedal `<p>` in {`throttle`, `brake`, `clutch`} has three attributes. **They all write the single curve the axis
holds, so the last write wins**; to combine a deadzone with a custom curve,
author both as one `_curve` upload (what the logi-wheel editor does).

### wheel_&lt;p&gt;_curve (RW)

The raw curve: `reset` for the built-in linear curve, or 2-64
whitespace-separated `in:out` pairs (0-65535, strictly increasing `in`,
non-decreasing `out`, from `0:0` to `65535:65535`; fewer than 64 pairs are
resampled). Reads back `"<loaded>/<max> points loaded"` from the wheel, the
honest motion-free check.

```bash
echo "0:0 19660:0 65535:65535" > wheel_throttle_curve   # dead until 30%
echo reset > wheel_throttle_curve
```

### wheel_&lt;p&gt;_sensitivity (RW: `0`-`100`, `50` = linear)

G HUB's simple slider; generates the same symmetric-Bezier curve G HUB
uploads. Reads back the last written value.

### wheel_&lt;p&gt;_deadzone (RW: `"<lower> <upper>"` percent)

Dead travel at each end. `lower + upper` must be at most 99; `"0 0"` reverts
to the built-in curve.

### wheel_response_curve (RW)

The steering axis's 64-point curve, same format as the pedal curves; the
store behind G HUB's Sensitivity slider. `wheel_sensitivity` and this
attribute write the same axis-0 curve, so the last one wins. Note the wheel
sends no reports while held still, so an upload appears to do nothing until
the wheel moves; `cat` reads the loaded point count back.

### wheel_accessory_mode (RO)

Which of its three jobs the RS Shifter & Handbrake is currently doing, read
from its `0x1B30` feature: `shifter`, `digital-handbrake` or
`analog-handbrake`. `EOPNOTSUPP` without the accessory.

The apps use it to grey out settings belonging to a different mode. The
settings themselves stay writable in any mode - their values survive a mode
change, so setting one up before flipping the switch works fine.

### wheel_shift_actuation / wheel_handbrake_actuation (RW)

The RS Shifter & Handbrake's two trigger points, `1`-`100` (G HUB refuses
`0`). `EOPNOTSUPP` without the accessory attached.

- `wheel_shift_actuation` - how far the shifter must be pushed before a
  shift registers. G HUB calls it "Shift Sensitivity"; it is a trigger
  point rather than a response curve, hence the name.
- `wheel_handbrake_actuation` - how far the handbrake must be pulled before
  the digital handbrake button fires (digital-handbrake mode only).

```bash
echo 30 > wheel_shift_actuation
echo 70 > wheel_handbrake_actuation
```

G HUB's own handbrake value overflows above about 69% and wraps to a point
shorter than 50%. This driver writes the true value instead, so it stays
monotonic across the full range - above ~69% the two will not match.

### wheel_handbrake_curve / wheel_handbrake_sensitivity (RW)

The same curve controls for the RS Shifter & Handbrake's analog axis (base axis 4,
evdev `ABS_Z`). The handbrake input itself needs no configuration.

### wheel_combined_pedals (RW: `0`/`1`, desktop mode only)

G HUB's "combined pedals": merges throttle and brake into a single centred
axis for legacy games (released = centre, one pedal up, the other down); the
brake's own axis goes silent.

## Identity

## The screen (RS50 and G PRO)

The base's small display is the wheel's Dynamic OLED, feature `0x8130`.
Both attributes read `unsupported` on the G923.

| Attribute | Access | Values | Notes |
|---|---|---|---|
| `wheel_oled` | RW | `<layout>\|<field>\|...` or `off` | puts a frame on the screen, or hands it back to the wheel's own menu. The layout is a letter `A` to `J`; the fields follow in write order. Text wider than its field is refused (`EMSGSIZE`) rather than cut; number fields take 0 to 255 |
| `wheel_oled_layouts` | RO | one line per layout | index, letter, field kinds in write order, then the text widths |

```bash
echo 'G|3|142' > wheel_oled                       # a big 3 with 142 beside it
echo 'J|Lap 12|1:42.7|Best|1:41.9' > wheel_oled   # four centred rows
echo 'C|191' > wheel_oled                         # a gauge three quarters full
echo off > wheel_oled
```

The panel does not hold a frame on its own, so the driver resends the
current one every 50 ms for as long as it is up; reading back gives the
last write, or `off`. Two of the renderer's rules are worth knowing: a
value on a wide large row (H's lower row, I's large rows) draws its first
character pinned left and the rest right-aligned, so `112%` shows as `1`
and `12%` with a gap, and a leading space gives a clean right-aligned
value instead; and layout E's fields are written in a different order than
they are drawn. The full layout table, and the protocol, are in the
repository's `docs/SYSFS_API.md` and `docs/PROTOCOL_SPECIFICATION.md`
section 12.3. Both apps have an editor with presets so nobody has to
write these frames by hand; see [[Configuring the Wheel]].

### wheel_serial (RO)

The wheel's 12-character serial, read from HID++ DeviceInfo at init; matches
the USB `iSerial`.

### wheel_firmware (RO)

Firmware versions read at init: the base's active main firmware and the
motor unit's servo firmware. Include this in bug reports.

```
base: U1 65.03.B0038
motor: SC 02.01.B0042
```

## Oversteer compatibility aliases

Created for every wheel this driver binds, using the de-facto new-lg4ff
attribute names and scales (raw device units, not percent) so Oversteer and
similar tools work unmodified:

| Attribute | Values | Notes |
|---|---|---|
| `range` | 90-2700 | same as `wheel_range` |
| `gain` | 0-65535 | same setting as `wheel_strength`, raw FF_GAIN scale; the two stay in sync |
| `autocenter` | 0-65535 | a real driver-emulated centring spring (also reachable via evdev `FF_AUTOCENTER`); games that write 0 before taking over FFB correctly disable it |
| `spring_level` / `damper_level` / `friction_level` | 0-100, default 100 | global output scales for the emulated effect classes; `damper_level` scales game DAMPER effects, the wheel's own firmware damping is `wheel_damping` |

## G923 (classic engine)

The G923 (PlayStation edition, `046d:c266`/`c267`) is driven by a different
force-feedback engine (ported from new-lg4ff), so it gets the classic
attribute names on its HID device directory instead of the `wheel_*` surface;
none of the attributes above exist on it. Oversteer and similar tools work
unmodified.

| Attribute | Access | Values | Notes |
|---|---|---|---|
| `range` | RW | 40-900 | steering rotation range in degrees |
| `gain` | RW | 0-65535 | master force-feedback gain |
| `autocenter` | RW | 0-65535 | centring spring strength (also reachable via evdev `FF_AUTOCENTER`); `0` disables |
| `combine_pedals` | RW | 0-2 | `0` separate (default), `1` gas + brake on one centred axis, `2` gas + clutch; the driver rewrites the input report, released = centre |
| `ffb_output` | RO | -32768 to 32767 | the engine's live net force (post-gain), `0` when idle; polled by `logi-tf-sim` to mirror force feedback into the TrueForce stream |

The rev LEDs are not sysfs attributes here but standard LED class devices:
five on/off entries under `/sys/class/leds/` named `<device>::RPM1` to
`::RPM5`, one per mirrored pair of the 10-LED strip (`RPM1` the outermost
pair). `logi-tf-sim` writes them directly to run the rev display from a
game's telemetry.

`gain` and `autocenter` keep their raw scale in sysfs. logi-wheel and
logi-wheel-gui present them as percentages in their own UI only, so
Oversteer and anything scripting these files are unaffected.

The Xbox edition (`046d:c26e`) uses the HID++ force-feedback path instead
and exposes none of these. More on both editions: [[G923]].

## Debug

### wheel_hidpp_debug (RW, root only, debug builds)

Raw HID++ command shell for protocol bring-up; only present when the module
is built with `CONFIG_HID_LOGITECH_HIDPP_DEBUG` (`make DEBUG=1`). Write
`feature fn [params...]` in hex, read the last response.

## Error codes

| Error | Meaning |
|-------|---------|
| `-ENODEV` | device not found or driver not ready |
| `-EPERM` | operation not permitted in the current mode |
| `-EINVAL` | invalid value |
| `-ERANGE` | value out of range |
| `-EOPNOTSUPP` | feature not supported by this device/firmware |
| `-EIO` | communication error with the device (including wheel-refused values, like an over-length profile name) |

## Compat-mode notes (G PRO PID)

On `046d:c272` / `046d:c268` (real G PRO and RS50-in-compat), most settings
work via fallback feature paths: `wheel_range`, `wheel_strength`,
`wheel_trueforce`, `wheel_damping`, `wheel_ffb_filter`, `wheel_profile` and
`wheel_calibrate`. LIGHTSYNC works the same as native on an RS50 in compat.
`wheel_brake_force`, `wheel_ffb_filter_auto` and `wheel_sensitivity` are
unsupported by the compat firmware surface and return `-EOPNOTSUPP` once
their mode gating is satisfied; configure those via the wheel's OLED menu.
Remember compat mode boots in onboard mode: write `0` to `wheel_profile`
first for live host settings to take effect.

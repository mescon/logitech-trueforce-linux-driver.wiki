# Protocol: LIGHTSYNC LEDs

The RS50's faceplate strip has **10 individually addressable RGB LEDs**.
The wheel uses them as an engine-RPM / shift indicator. LED control spans
two HID++ features that work as a pair. HID++ is Logitech's configuration
protocol over USB. This page is part of the [[Protocol Specification]]. The
user-facing controls are in the [[Sysfs API Reference]] and
[[Configuring the Wheel]].

> **Rim differences**: this page describes RS50 rim hardware, in both native
> and compat enumeration. (Compat is the RS50's G PRO compatibility mode.
> The rim does not change with the PID, the USB product ID.) The **real
> G PRO rim** uses the same 0x807A feature page for a level-based rev-light
> protocol with no per-LED RGB. The host repeats a bare SHORT fn2 + LONG fn6
> pair. Byte 9 of the fn6 carries a 0-10 "LEDs lit" level. No arming exists;
> see the rev-fill section below. Colors belong to the wheel's onboard
> profile. The RS50 also accepts the level command (hardware-verified). The
> fill renders the selected custom slot's stored colors, drawn center-out by
> default (5 mirrored steps). That is what makes a live RPM display work on
> the RS50 too (`wheel_rev_level`). Caution: bursting level writes starves
> the wheel's shared HID++ command processor. Pace them at G HUB's ~16 ms
> cadence (about 60 Hz, measured in the issue #20 capture). (G HUB is Logitech's Windows configuration app. The driver does
> this coalescing itself.)

## Two-feature architecture

| Feature | Page | Purpose | Functions used |
|---------|------|---------|----------------|
| 0x807A | LIGHTSYNC | effect/slot select and commit | fn2 (get state / rev pair), fn3 (set effect), fn6 (pre-config/commit/rev level), fn7 (enable/refresh) |
| 0x807B | RGBZoneConfig | per-slot RGB data and names | fn2 (set colors), fn1 (get config), fn3 (get name), fn4 (set name) |

The driver discovers feature indices at runtime (typically 0x0B and 0x0C).
fn6/fn7 only exist on 0x807A. Sending them to 0x807B returns error 7
(InvalidFunctionId).

## Things that will waste your evening

Four behaviours of this protocol that make a driver look broken while every
layer reports success.

**A `0x807A fn6` payload carries the rev-display LEVEL (byte 9 in the bare
pair form), not a LED count and not a commit flag.** It is the same command
`wheel_rev_level` sends. Writing a zero there switches every LED off.
Sending exactly that as a "pre-config" immediately before the colour upload
made a lit strip go dark, and the colours never appeared. G HUB sends `0x0a`
once, before it touches colours, and never a zero.

**An uploaded slot must be selected as the rendered effect.** After the
`0x807B fn2` colour upload, the slot is chosen with the `0x807A fn3` effect
value (`0x05` + slot) and committed with `0x807A fn6`. There is no separate
activate call: `0x807B fn3` is GET_NAME, a read, and an earlier driver
mistook it for one. Without the select and commit, the wheel stores the
colours correctly and never displays them. This is why reading a slot back and
re-applying it *did* light the strip. That repaints an already-active slot.

**The colour upload is a VERY LONG 64-byte report** (`usb.data_len == 72` in
a capture). A tshark filter that matches only the 20-byte and 7-byte HID++
reports hides it completely. The wire format then looks invented. Check a
capture's size distribution before you conclude anything from an absence.

**The strip only displays on some onboard profiles.** A profile can keep it
dark, and every LED write still returns success there. If nothing lights,
check the active profile before you suspect the protocol.

## What cannot be read back

The four built-in sweeps (effects 1-4) render a colour pattern held in the
wheel's firmware. It is in no slot. Nothing on the host uploads it, and
nothing reports it. `0x807B fn1` returns a slot's *stored* colours.
`0x807A fn2` returns the current effect number (one byte). G HUB never asks
for the live output either. So you can see those colours but not copy them.
That is why the app previews their motion and not their colours.

`0x807A fn2` is worth knowing about in its own right. It answers with the
effect the wheel is actually showing. That is the only way to seed that
state at probe rather than assume it.

## Effect values (0x807A fn3)

| Value | Effect |
|-------|--------|
| `0x01` | Inside to out animation |
| `0x02` | Outside to in animation |
| `0x03` | Right to left animation |
| `0x04` | Left to right animation |
| `0x05`-`0x09` | The five custom slots: `0x05` = CUSTOM 1 .. `0x09` = CUSTOM 5 |

**Effect values 5-9 ARE the custom slots.** There is no separate "activate
slot" command. Selecting a slot is selecting its effect number. fn3 only
STAGES the effect. The strip repaints on the following zero-parameter fn6
commit. (0x807B fn3 is GET_NAME, a pure read. An earlier driver mistook it
for an activate call.) fn2 GET_STATE returns the current effect. So a value
of 5 or more means custom slot `effect - 5` is selected.

## Set RGB zone config (0x807B fn2, very-long report)

The primary command for colors and animation direction:

```
Byte    Field           Description
----    -----           -----------
0       Report ID       0x12 (very long)
1       Device Index    0xFF
2       Feature Index   [discovered]
3       Function        0x2C
4       Slot Index      0x00-0x04 (CUSTOM 1-5)
5       Direction       0x01-0x04 (wire value, see below)
6-8     LED10 RGB       R, G, B
9-11    LED9 RGB        ...
...
33-35   LED1 RGB
36-63   Padding
```

**LED order is REVERSED on the wire**: LED10 first, LED1 last. A driver must
reverse user-facing LED1-10 to protocol order.

### Direction values (byte 5, hardware-verified)

Byte 5 carries a **1-based wire value**, not the driver's 0-3 enum:

| Wire | Effect | Driver enum |
|------|--------|-------------|
| `0x01` | Inside to Outside (expand) | 2 |
| `0x02` | Outside to Inside (contract) | 3 |
| `0x03` | Left to Right sweep | 0 |
| `0x04` | Right to Left sweep | 1 |

(An earlier driver encoded byte 5 as `enum + 2`. That mislabelled the
sweeps and sent an out-of-range 5 for Outside-In. The firmware NAKs that,
and the write surfaced as `-EIO`. All four values are now hardware-verified
via live rev-fill sweeps.)

### Mirrored pairs

For the two symmetric directions (Inside-Out, Outside-In) G HUB collapses
the 10 LEDs into 5 mirrored pairs (LED1-LED10, LED2-LED9, ...). It sends a
palindrome. This is application behavior, not protocol enforcement. The wire
still carries all 10 colors. But a UI that mirrors these directions (as
G HUB and logi-wheel do) must send a palindrome for the animation to look
right.

## Slot names (0x807B fn3/fn4)

`fn3 [slot]` returns `[slot][len][ASCII name]`. `fn4 [slot][len][name]`
sets it (max 8 characters; defaults "CUSTOM 1" through "CUSTOM 5"). The
device stores the names.

## The update sequence

Every color change runs a 5-step sequence spanning both features:

```
Step  Feature  Function  Purpose
----  -------  --------  ----------------------------------------
1     0x807A   fn3       Select the slot's effect ([0x05 + slot])
2     0x807A   fn6       Pre-config (LONG report)
3     0x807B   fn2       RGB data (64-byte very-long)
4     0x807A   fn6       Commit (LONG report)
5     0x807A   fn7       Enable / refresh display
```

The fn6 pre-config/commit pair is an SW/FW ownership arbitration (software
versus firmware). Logitech's published x8070/x8071 specs (this feature
pair's documented ancestors) define explicit "software takes control"
calls. Re-arbitrating before every update is the officially expected
pattern. That also explains the early bring-up mystery, where the first LED
update worked and later ones silently did not. The firmware reclaims
ownership, and G HUB re-runs the arbitration per change.

Do not run this sequence during a native TrueForce session. (TrueForce is
Logitech's high-rate haptic channel.) In hardware testing, LED traffic in
this form killed the session when sent at init. It killed wheel input when
sent mid-session. The bare rev-level pair (below) is the only LED traffic
validated alongside a live session.

## Events

The wheel broadcasts effect changes (from G HUB-style tools or the wheel
itself) as `12 ff <idx> 00 <effect>` with SW_ID 0. The driver consumes
these, updates `wheel_led_effect`, and notifies `poll()`ers. Brightness
changes made on the wheel's OLED menu broadcast via the x8040
`brightnessChangeEvent`. The driver tracks them the same way.

## Brightness (feature 0x8040)

Global LED brightness is a separate feature (`fn2` SET, 0-100). Note 0x8040
is brightness only. G HUB's steering "Sensitivity" slider is an 0x80A4
response-curve upload, not this feature.

## Rev-level fill (0x807A fn2 + fn6)

The level-based rev-light command (see the rim note at the top). At attach
time the host reads fn0 / fn1 / fn2 / fn0 once (discovery, all GETs). After
that, each level is a bare SHORT fn2 + LONG fn6 pair. The fn6 carries params
`00 01 00 0a 00 LEVEL` (level 0-10, landing at byte 9). fn3, fn4 and fn7
are never used on this path.

**No arming exists.** Earlier revisions of this page described a one-time
arm burst before the level pairs. Hardware testing disproved it. (The G923
editions keep their own separate arming; see [[G923]].) The bare form is
also what makes the display safe alongside a native TrueForce session. The
old arm-style traffic killed the session when sent at init. It killed wheel
input when sent mid-session. With the bare form, force feedback, TrueForce
texture and telemetry rev lights are hardware-validated running together.

Hardware-verified behaviors on the RS50:

- The fill renders the **selected** custom slot's stored colors, drawn
  center-out by default. The 10 LEDs light as 5 mirrored steps. The display
  pattern is separate from the level protocol.
- Mid-session pattern reconfiguration (the 0x807B color path) is untested
  during a TrueForce session. Do not assume it is safe there.

A written level holds until the next write. (The wheel eventually reverts
an unrefreshed level.) Writing `wheel_led_effect` restores the idle
pattern.

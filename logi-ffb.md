# logi-ffb: the DirectInput FFB proxy

`logi-ffb` is a userspace DirectInput force-feedback proxy for the
direct-drive wheels. (Userspace means it runs as a normal program, outside
the kernel. DirectInput is the older Windows force-feedback interface. FFB
is short for force feedback.) It is built from the `logi-ffb` crate in the
`userspace/logi-wheel` workspace. (A crate is a Rust package.) It presents
a **virtual force-feedback wheel** that mirrors the real one. It forwards
effects onto the real wheel's kernel evdev FF interface. (evdev is the
Linux kernel's input-device interface.) User-facing instructions are in
[[Force Feedback in Games]]. This page is the design.

It is a generic DirectInput FFB proxy: constant force, springs, damper,
friction, rumble, periodic waveforms. It is not the TrueForce texture
system. TrueForce rides its own path ([[TrueForce Protocol]]) and is
unaffected.

## Why it exists

The real wheel's HID report descriptor has **no PID collection**. (HID is
the USB standard for input devices. The descriptor is the wheel's own
description of its reports. PID here means the USB "Physical Interface
Device" force-feedback usage pages.) That is fine for the native path. The
kernel driver builds a complete evdev FF interface regardless. Games that
go through Wine's SDL/evdev backend (`PROTON_ENABLE_HIDRAW=0`, the default)
get full force feedback. (Wine runs Windows programs on Linux. Proton is
Steam's version of it.)

The trouble is the other path. Some DirectInput games under Wine/Proton
need `PROTON_ENABLE_HIDRAW=1` for reasons unrelated to force feedback (to
see the full button/axis set, for example). In that mode Wine reads the
HID descriptor directly. It finds no PID collection, and never sends any
FFB. The game runs; the wheel never pushes back.

## How it works

1. **A virtual uhid device.** `logi-ffb` creates a device on `/dev/uhid`.
   (uhid is the kernel interface for a virtual input device.) The device
   has an authored HID descriptor that DOES include a PID collection. It
   enumerates as "logi-ffb Virtual Wheel" (`046d:c2dd`).
2. **Input mirroring.** The real wheel's inputs (steering, pedals on
   `ABS_RX`/`ABS_RY`/`ABS_RZ`, buttons) are mirrored onto the virtual
   device. So the game reads a complete wheel from it.
3. **Effect decoding and forwarding.** The game sends FFB effects to the
   virtual device. `logi-ffb` decodes them and re-issues them on the real
   wheel's kernel evdev FF interface. Both the native path and the proxied
   hidraw path drive the exact same kernel FF code on the same wheel. So
   fidelity is identical either way. No effect type exists on one path and
   not the other.
4. **Enumeration steering.** While wrapping a game, `logi-ffb` steers the
   game away from seeing the real wheel a second time. So the game does
   not enumerate two look-alike devices and bind the force-less one.

When wrapping a game, `logi-ffb` also sets `PROTON_ENABLE_HIDRAW=1` for it
automatically. Wine then takes the hidraw path and drives the virtual
wheel's PID collection. (hidraw is the kernel's raw access to a HID
device.) You do not set that variable yourself when using the proxy.

### The distinct identity

The virtual wheel deliberately uses its own name and product ID. It does
not clone the real wheel's. An earlier design cloned the real VID/PID. The
enumeration steering then hid the real wheel from the game entirely,
including its steering axis. The distinct identity has a cost. Games that
auto-detect wheels by name or PID may treat the virtual device as a
generic joystick. They then need a one-time manual binding.

## Usage

Wrap the game command. This is what the Steam launch options do:

```
logi-ffb %command%
```

The proxy then does three things, in order:

1. It brings the virtual wheel up.
2. It runs the game command to completion.
3. It tears the virtual wheel down when the game exits.

Standalone mode, for testing or non-game setups:

```bash
logi-ffb --daemon    # up until SIGINT/SIGTERM
```

## Requirements

- The `hid-logitech-dd` driver loaded and bound to the wheel.
- Access to `/dev/uhid`. The packaged udev rule grants it to the `input`
  group. (udev is the Linux service that sets device permissions.)
  Otherwise, run as root.

## Building

```bash
cd userspace/logi-wheel
cargo build --release -p logi-ffb
# binary: target/release/logi-ffb
```

## Status

Hardware-validated: effects are forwarded end to end, and pedals are
verified across all three axes. A contributor confirmed it working in Le
Mans Ultimate. More in-game reports from DirectInput sims are welcome; see
[[Building and Contributing]].

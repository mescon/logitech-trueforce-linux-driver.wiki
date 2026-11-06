# Simulated TrueForce Internals

How `logi-tf-sim` works inside. The user-facing guide is
[[Simulated TrueForce]]. The crate (a Rust package) is
`userspace/logi-wheel/crates/logi-tf-sim` (binary `logi-tf-sim`).

## Layering

The crate is deliberately layered, so each piece can be tested as pure
code:

| Module | Role |
|---|---|
| `codemasters`, `pcars`, `f1`, `beamng`, `wrc` | pure `&[u8] -> Option<(game id, Telemetry)>` packet parsers, fixture-tested |
| `relay` | listener for the shared-memory relay protocol (same pipeline, different source) |
| `telemetry` | the normalized sample all parsers decode into |
| `synth` | pure engine-note generator (1 kHz sample stream) |
| `config` | the `~/.config/logi-wheel/tf-sim.conf` key=value store |
| `tf` | safe wrapper over the libtrueforce FFI (stream lifecycle) |
| `leds` | the rev-display feeder (`wheel_rev_level` on a DD wheel, LED classdevs on a G923) |
| `daemon` | the UDP listen / synthesize / watchdog loop |
| `sweep` | the `--sweep` hardware-test mode (synthetic RPM sweep) |
| `capture` | the `capture` mode that records a game's packets for [[Add a Game]] |

## Telemetry parsers

The daemon parses several wire formats. It parses all of them permissively.
A malformed packet is skipped, never fatal:

- **Codemasters / EA float array** (default port 20777): the classic format
  spoken by DiRT Rally 2.0, DiRT 4 and the older Codemasters titles.
- **Modern EA F1** and **EA Sports WRC**: also on port 20777. Their packet
  layout tells them apart from the classic format.
- **Project CARS 2** (default port 5606): also spoken by Automobilista 2.
- **OutGauge** (default port 4444): BeamNG.drive.

All normalize into one `Telemetry` sample:

```rust
pub struct Telemetry {
    pub rpm: f32,        // engine speed
    pub max_rpm: f32,    // redline (> 0 for a valid sample)
    pub throttle: f32,   // 0.0 to 1.0
    pub speed: f32,      // m/s
}
```

The daemon auto-detects the game from the packet format and applies that
game's per-game config (enable, intensity).

## Synthesis

`EngineSynth` generates the 1 kHz sample stream that the wheel's DSP
(digital signal processor) consumes:

- A fundamental at `rpm / 60 * pitch_scale` Hz plus 2x and 3x harmonics at
  falling gains (1, 1/2, 1/4). The gains factor so the summed waveform
  crosses zero exactly twice per fundamental cycle. That keeps the felt
  pitch equal to the engine rate (and makes the spectral unit test exact).
- Amplitude is `idle_floor + throttle * gain` (0.15 + 0.85·throttle). The
  effective intensity (master × per-game) scales everything.
- The generator is stateful only in its oscillator phase, so frequency
  changes are click-free. Frequency is capped below Nyquist (half the
  sample rate).
- `pitch_scale` (0.1-2.0, config `pitch` as percent) scales the felt rev
  rate. The default is 50%. At 100% (crank-rate fundamental) the hardware
  feel test read as an alarmingly fast engine. Half rate feels like an
  engine.

The libtrueforce stream thread does the packetizing (4 samples per 1000 Hz
packet, see [[TrueForce Protocol]]). The synth only produces samples.

## The rev-LED consumer

`leds::RevLeds` mirrors telemetry RPM onto the wheel's rev display. It
picks one of two backends at discovery time:

- **DD wheels** (direct-drive: RS50, real G PRO): the driver's
  `wheel_rev_level` sysfs attribute (0-10 LEDs lit). Sysfs is the kernel's
  settings file tree. On the RS50 the fill uses the active LIGHTSYNC slot's
  colors, drawn center-out. On a real G PRO rim the onboard profile owns
  the colors.
- **G923**: no such attribute. So the feeder writes the five `::RPM1` to
  `::RPM5` LED classdevs directly (RPM1 the outermost pair, RPM5 the
  innermost). It maps the same 0-10 level onto the 5 mirrored pairs. It
  touches each brightness file only when its own on/off state changes.

- Level = `round(10 * rpm / max_rpm)`, clamped 0-10. A missing or zero
  redline reads as 0. So a car that never reported its limiter shows a dark
  strip instead of a division artifact.
- **Pacing**: the feeder rate-limits writes to ~16 ms (~60 Hz, G HUB's
  measured rev cadence). It skips them while the level is unchanged. The
  driver coalesces on its side and enforces its own ~10 ms floor.
- Discovery honors `LOGI_WHEEL_SYSFS_DIR` (the same development override the
  logi-wheel frontends use). It falls back to a scan of
  `/sys/bus/hid/devices/*/wheel_rev_level` and of `/sys/class/leds`.
- Everything is best-effort. A wheel with neither backend, a failed write
  or a missing driver never disturbs the TrueForce stream that rides
  alongside.

## The daemon loop

- Listens on every telemetry port simultaneously. It is idle until data
  arrives.
- On the first valid sample from an enabled game, it ensures a libtrueforce
  session. (The session runs the 68-packet two-pass init, see
  [[TrueForce Protocol]].) Then it starts streaming synthesized samples.
- A watchdog stops the stream when telemetry goes quiet. That releases the
  wheel. The rev display returns to the idle LED pattern.
- The daemon picks up config changes from the Setup page (master switch,
  intensities, pitch, per-game enables) without a restart.

## The test sweep

`logi-tf-sim --sweep` (also reachable from the Setup page) runs a synthetic
RPM run-up. It goes through the exact same synth, stream and LED paths as
real telemetry. So a user can feel and calibrate the effect without a game.
The UIs gate it behind consent, because it moves a strong direct-drive
wheel.

## Testing without hardware

The parsers and synth are pure. Fixture tests cover them
(`crates/logi-tf-sim/tests`). The LED feeder takes an injected clock and an
explicit attribute path, so tests drive it against a temp file. Run the lot
with `cargo test -p logi-tf-sim` in `userspace/logi-wheel`.

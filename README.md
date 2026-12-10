# mos-cia-6526

The MOS 6526 complex interface adapter: the timer, port and clock chip in the
Commodore 64 and 128 and in the 1571 and 1581 drives, as a Rust crate you can
use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-mos-cia-6526`](https://github.com/emu198x/mos-cia-6526/tree/main/crates/emu198x-mos-cia-6526) | [crates.io](https://crates.io/crates/emu198x-mos-cia-6526) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Commodore 64 and 128 machines and their disk
drives use it.

## What it models

The chip exposes its state as public fields and is stepped by the machine on
the master clock. It owns no bus and makes no callbacks: the machine reads and
drives its pins between ticks, the same as every Emu198x chip.

- **Timers:** two interval timers with the 6526's internal pipeline, in
  one-shot and continuous modes, counting the system clock, CNT edges, or
  Timer A underflows.
- **Interrupts:** the interrupt control register, with the delays between a
  flag being set and the IR bit and /IRQ line following.
- **Ports:** ports A and B with their data-direction registers, timer output
  on PB6 and PB7, and the /PC handshake pulse.
- **Serial port:** the shift register, with the SP and CNT pins, in input and
  output modes.
- **Time of day:** the clock and alarm, driven from a divider with a 50 Hz or
  60 Hz setting.

The crate knows nothing about the rest of the machine. The caller supplies
the clock and the pin levels.

`CiaModel` selects the old 6526 or the 6526A. The old chip's interrupt line
rises one cycle after the flag and it has the Timer B interrupt bug. The 6526A
asserts in the same cycle unless the interrupt control register was read in
the previous cycle. The crate does not distinguish any other revisions, and I
have not checked whether any exist that behave differently.

## Using it

```rust
use emu198x_mos_cia_6526::{Cia6526, CiaModel};

let mut cia = Cia6526::new();
cia.set_model(CiaModel::Mos6526A);

cia.write(0x04, 10); // Timer A latch, low byte
cia.write(0x05, 0); // Timer A latch, high byte
cia.write(0x0D, 0x81); // enable the Timer A interrupt
cia.write(0x0E, 0x01); // start Timer A

for _ in 0..20 {
    cia.tick();
}
assert!(cia.irq_active());
```

The [API documentation](https://docs.rs/emu198x-mos-cia-6526) is on docs.rs.

## How it is checked

Each row is a group of tests in
[`src/tests.rs`](https://github.com/emu198x/mos-cia-6526/blob/main/crates/emu198x-mos-cia-6526/src/tests.rs). "VICE" means behaviour compared with the
VICE emulator's CIA core (3.10), which is an implementation, not a
measurement of hardware.

| Area | Checked against |
|---|---|
| Timer start, underflow and reload pipeline; interrupt flag, IR bit and /IRQ delays; old and new chip; Timer B bug | VICE's `ciatimer` and `ciacore` semantics. The test header says they are validated end to end by the Lorenz full-machine suite in the Commodore 64 machine crate, not in this repository |
| Serial port output, input, CNT and SP | The MOS 6526 datasheet, quoted in the test comments |
| /PC handshake pulse | The MOS 6526 datasheet, "Handshaking" |
| Time-of-day tenths at 50 Hz and 60 Hz | Tests in the crate; the test comments name no source |
| Timer counting CNT edges | The C64 MiSTer core's `mos6526.v`, for the edge-to-count latency, per the source comment |

No test here compares the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amos-cia-6526),
where this chip's issues carry the `chip:mos-cia-6526` label. This list was
last checked against it on 10 December 2026.

- **Lorenz suite gaps recorded against the chip.** emu198x#2525 records
  Lorenz CIA-timer and interrupt tests one cycle off, and the C64C not using
  the 6526A. Some of the other items it lists, such as the delay pipeline,
  the serial-port delay and the CNT pin, are already in this crate's source.
  I have not re-run the Lorenz suite, so I don't know whether the one-cycle
  differences remain.
  ([emu198x#2525](https://github.com/emu198x/emu198x/issues/2525))

## Uncertainties

These are places where I don't know that the crate is right.

- **CNT as a timer clock.** The source says VICE leaves this as a TODO. The
  edge-to-count latency here follows the C64 MiSTer core's `mos6526.v`, not
  VICE or a datasheet
  ([`src/lib.rs`](https://github.com/emu198x/mos-cia-6526/blob/main/crates/emu198x-mos-cia-6526/src/lib.rs), near line 41).
- **Hardware evidence.** The timer and interrupt behaviour is a port of VICE.
  The crate cites no measurement from a real chip for it.

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the chip and its revision, include the
program or register sequence, and say what real hardware does and how you
know: a datasheet page, a recording, or a test from a suite such as the
Lorenz suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/mos-cia-6526/blob/main/crates/emu198x-mos-cia-6526/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.

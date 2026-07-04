# Contributing

Thanks for considering a contribution to `ws2812-rmt`. By participating,
you're expected to uphold our [Code of Conduct](CODE_OF_CONDUCT.md).

## Before you start

For anything beyond a small fix (typo, doc tweak, obvious bug), please
open an issue first to discuss the change. This is especially true for
new `Timing` presets or chip support — those need to be justified with
evidence (see below), since a wrong tick period doesn't fail loudly.

## Development setup

You'll need a stable Rust toolchain (`rust-version` in `Cargo.toml` is the
floor) plus the RISC-V targets CI exercises:

```sh
rustup component add rustfmt clippy
rustup target add riscv32imc-unknown-none-elf riscv32imac-unknown-none-elf
```

## Before opening a PR

Run the same checks CI runs, for each chip feature you touched:

```sh
cargo fmt --check
cargo clippy --target riscv32imc-unknown-none-elf --no-default-features --features esp32c3 -- -D warnings
cargo check --target riscv32imc-unknown-none-elf --no-default-features --features esp32c3
cargo clippy --target riscv32imac-unknown-none-elf --no-default-features --features esp32c6 -- -D warnings
cargo check --target riscv32imac-unknown-none-elf --no-default-features --features esp32c6
```

All of the above must pass. `cargo fmt` (without `--check`) will fix
formatting for you. Note there's no host `cargo test` job — this is an
embedded-only, `no_std` driver with no host-testable logic beyond what
`cargo check` already exercises.

## Scope

This crate covers driving a WS2812/NeoPixel strip over `esp-hal`'s RMT
peripheral only, with an explicit reset pulse encoded in the buffer
(see [Why this exists](README.md#why-this-exists) for why that matters).
Please keep contributions focused on that — pulling in a third-party
`smart-leds`/RMT abstraction is out of scope by design.

## Adding new `Timing` presets or chip support

RMT tick period is chip- and clock-configuration-specific, and a wrong
value doesn't fail loudly — it renders as anything from "stuck on one
color" to "completely dark" (see the README's
[RMT clock tick period](README.md#rmt-clock-tick-period-is-chip--and-configuration-specific---verify-it)
section). Because of that, new `Timing` presets need evidence, not just a
datasheet calculation. In your PR description, include one of:

- A logic analyzer capture (or equivalent) from real hardware showing the
  bit timing matches the WS2812/WS2812B spec at your computed tick period.
- A reference to the chip's technical reference manual section confirming
  the RMT clock source and default frequency you're assuming, plus
  confirmation the pattern renders correctly on real hardware.

Unverified additions are welcome as draft PRs for discussion, but won't be
merged without one of the above. New chip *feature flags* that just
forward to `esp-hal`'s own chip features (without a new `Timing` preset)
don't need this — see the [Chip support](README.md#chip-support) table for
which chips are already hardware-verified vs. build-tested only.

## Commit / PR style

- Keep PRs focused on one change.
- Write commit messages that explain *why*, not just *what*.
- Add or update tests for any behavior change.

## Reporting bugs

See the [bug report template](.github/ISSUE_TEMPLATE/bug_report.md) —
opening an issue will offer it automatically.

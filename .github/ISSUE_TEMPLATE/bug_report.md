---
name: Bug report
about: Report incorrect LED output or a driver bug
title: ""
labels: bug
assignees: ""
---

## Description

A clear description of what's wrong.

## Environment

- Crate version:
- Rust toolchain (`rustc --version`):
- Chip / feature flag enabled (e.g. `esp32c6`):
- `esp-hal` version:
- LED strip variant (WS2812 6-pin vs. WS2812B 4-pin, if known):

## Timing configuration

This is almost always the first thing to check for wrong-color or
dark/stuck symptoms — see the README's
[RMT clock tick period](https://github.com/jcmendez/ws2812-rmt#rmt-clock-tick-period-is-chip--and-configuration-specific---verify-it)
section.

- `Timing` constant used (or custom values, if not using a preset):
- `clk_divider` passed to `Ws2812::new`:
- `Rmt::new` frequency:

## Steps to reproduce

Minimal code to reproduce, e.g.:

```rust
let mut led = Ws2812::<{ buffer_len(1) }>::new(
    rmt.channel0,
    peripherals.GPIO1,
    Timing::WS2812_AT_12_5NS_TICK_ESP32C6,
    2,
)?;
led.write(&[RGB8::new(0, 30, 0)])?;
```

## Expected behavior

What you expected to see on the strip.

## Actual behavior

What actually happened — stuck on stale frame, wrong/bled color, dark,
panic, etc. If you have a logic analyzer capture of the RMT output, please
attach it; it's the most useful thing you can give us for timing bugs.

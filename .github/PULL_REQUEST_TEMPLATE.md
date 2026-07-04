## Summary

<!-- What does this change do, and why? -->

## Checklist

- [ ] `cargo fmt --check` passes
- [ ] `cargo clippy --target <target> --no-default-features --features <chip> -- -D warnings` passes for each chip feature touched
- [ ] `cargo check --target <target> --no-default-features --features <chip>` passes for each chip feature touched
- [ ] Tests added/updated for any behavior change

## Evidence (only for new/changed `Timing` presets or chip support)

<!--
If this PR adds or changes RMT tick timing (new Timing preset, new chip
support, changed clk_divider assumptions), include one of:
  - A logic analyzer capture from real hardware showing correct bit timing.
  - A reference to the chip's technical reference manual confirming the
    RMT clock source/frequency assumed, plus confirmation it renders
    correctly on real hardware.

Delete this section if not applicable (e.g. pure refactor, doc fix).
-->

## Related issue

<!-- Closes #... -->

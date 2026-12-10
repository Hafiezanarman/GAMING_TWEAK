# Changelog

All notable changes to GAMING TWEAK are documented here.
The format follows Keep a Changelog, and versions use Semantic Versioning.

## [1.0.0] - 2026-12-10

### Added

- Hardware-aware runtime detection for ARM64 Android 12–17 devices.
- Reversible BALANCED, GAMING, BATTERY, and AUTO profiles.
- Automatic game detection with session logging and thermal-aware backoff.
- Thermal safety engine that never disables throttling or vendor thermal services.
- Verified, journaled backup and restore for every modified parameter.
- Bootloop protection with boot counter and safe mode.
- `action.sh` controls for status, diagnostics, games, logs, restore, and profiles.
- Magisk / KernelSU / KernelSU Next / APatch compatible installer.
- Magisk update notifications through `updateJson`.
- Dark purple glass module WebUI for KernelSU, KernelSU Next, and APatch with
  a local banner, live thermal state, profiles, quick actions, a searchable
  installed-app game picker, and a console.

### Notes

- No FPS benchmark is claimed. Frame-time results depend on the device, game,
  thermal environment, and kernel.
- The module was not flashed onto a production phone during this build.
  Keep a recovery method before flashing.

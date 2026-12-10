# Changelog

All notable changes to GAMING TWEAK are documented here.
The format follows Keep a Changelog, and versions use Semantic Versioning.

## [1.0.3] - 2026-12-10

### Added

- Real device strip under the banner: brand/model, Android release, chipset,
  usable RAM, ABI, and kernel tooltip read from system properties.
- Footer live indicator showing the last successful refresh time.
- Dashboard sections (Live overview, Controls, Games & logs) keep the growing
  WebUI organised on phones and tablets.

### Changed

- Card headers now have a divider and the status tiles use a deeper surface,
  so labels and long values are readable over the glass background.
- `action.sh json` also reports `device_brand`, `device_model`, `android`,
  `sdk`, `soc`, `ram`, `kernel`, and `abi` for the device strip.

## [1.0.2] - 2026-12-10

### Added

- YouTube button in the WebUI title bar linking to
  [`@CJ7xGAM1NG`](https://www.youtube.com/@CJ7xGAM1NG).
- `DAEMON RUNNING` / `DAEMON STOPPED` pill in the Status card, backed by the
  live watcher PID from `action.sh json`.

### Fixed

- Status values (`Active game`, `Session`, `Backups`, `Last session`) are
  brighter and wrap cleanly, so long package names and session filenames stay
  readable on narrow WebViews.
- WebUI status contrast and ellipsis handling for long values.

## [1.0.1] - 2026-12-10

### Fixed

- WebUI status now stays readable on every manager WebView: the sticky header
  is opaque, text contrast is stronger, and the module state pill is no longer
  hidden on narrow phones.
- WebUI status loading is resilient. It accepts every `ksu.exec` callback
  shape (KernelSU/APatch/KsuWebUI and string-only fork builds), waits briefly
  for late-injected bridges, tolerates log noise around the JSON, falls back
  to the `modules_update` path, and shows a visible error with a Retry button
  instead of leaving the dashboard blank.
- WebUI scrolling no longer sticks or stutters. Removed full-screen blurred
  orbs, `background-attachment: fixed`, and `backdrop-filter` layers; the 10s
  poll no longer rebuilds the game chips or the open app list, and polling
  pauses while the page is scrolling.
- `action.sh json` scans each thermal zone once instead of five times per
  poll (about 30% faster refresh on the test device) and still emits one line
  of valid JSON.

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

### Fixed

- WebUI status now stays readable on every manager WebView: the sticky header
  is opaque, text contrast is stronger, and the module state pill is no longer
  hidden on narrow phones.
- WebUI status loading is resilient. It accepts every `ksu.exec` callback
  shape (KernelSU/APatch/KsuWebUI and string-only fork builds), waits briefly
  for late-injected bridges, tolerates log noise around the JSON, falls back
  to the `modules_update` path, and shows a visible error with a Retry button
  instead of leaving the dashboard blank.
- WebUI scrolling no longer sticks or stutters. Removed full-screen blurred
  orbs, `background-attachment: fixed`, and `backdrop-filter` layers; the 10s
  poll no longer rebuilds the game chips or the open app list, and polling
  pauses while the page is scrolling.
- `action.sh json` scans each thermal zone once instead of five times per
  poll (about 30% faster refresh on the test device) and still emits one line
  of valid JSON.

### Notes

- No FPS benchmark is claimed. Frame-time results depend on the device, game,
  thermal environment, and kernel.
- The module was not flashed onto a production phone during this build.
  Keep a recovery method before flashing.

# GAMING TWEAK

**Author:** CJ7xGAMING
**Version:** v1.0.3 (versionCode 103)
**Module ID:** `gaming_tweak`
**License:** GPL-3.0
**Architecture:** ARM64
**Target:** Android 12–17, Magisk / KernelSU / KernelSU Next / APatch

GAMING TWEAK is a hardware-aware, reversible Android gaming performance module.
It focuses on frame-time consistency, scheduling responsiveness, input and
display behaviour, memory pressure handling, and thermal safety.

It does **not** promise or fabricate FPS numbers. Every change is detected at
runtime, applied only when the kernel exposes a supported interface, recorded
in a backup journal, verified after writing, and restored on profile exit,
disable, or uninstall.

---

## 1. Design principles

- **Runtime detection, not assumptions.** CPU topology, governors, EAS,
  UClamp, schedtune, GPU vendor/devfreq, ZRAM, storage type, I/O scheduler,
  touch devices, display modes and thermal zones are all probed at runtime.
- **No forced frequencies.** CPU/GPU min/max frequencies and voltages are never
  written.
- **No blind governor changes.** CPU and GPU governors are only changed if you
  explicitly set them in `config.conf` and the kernel advertises them.
- **Reversible by construction.** Before a value is written, the original is
  saved. Writes are read back and verified. Failure rolls back immediately.
- **No destructive memory tricks.** No process killing, no cache dropping, no
  LMK/minfree edits.
- **Thermal safety first.** The module never disables throttling or touches
  vendor thermal services. It only decides whether to keep the gaming profile
  active, and backs off when surface temperatures are high.
- **Linux/POSIX shell.** Scripts run under Android's `/system/bin/sh` (mksh) and
  are syntax-checked with `dash` and `bash`; no bash-only features are used.

---

## 2. What it does

| Engine | Verified actions |
| --- | --- |
| CPU | Detects cores/clusters/governors/EAS/UClamp/schedtune. Optional UClamp floor, optional schedtune top-app boost, optional opt-in governor. |
| GPU | Detects vendor, model, devfreq, Vulkan, load. Optional opt-in devfreq governor. Optional opt-in SurfaceFlinger latency property. No frequency forcing. |
| Memory | Detects RAM, ZRAM, swappiness, PSI, LMK. Adjusts `vm.swappiness` and (opt-in) `vm.watermark_scale_factor`. Never kills processes. |
| Storage | Detects the real `/data` block device, type, scheduler list, read-ahead. Adjusts read-ahead; optionally switches to an advertised scheduler. |
| Touch/Display | Detects touch input devices, kernel touch-boost nodes, framebuffer/DRM display modes. Enables a documented touch-boost node if present. Never unlocks refresh rates. |
| Thermal | Reads surface and junction sensors. Backs off the gaming profile at configurable surface thresholds. Read-only towards thermal hardware. |
| Gaming mode | Detects the foreground game, switches profiles, logs a session, monitors thermals, restores on exit. One lightweight watcher process. |
| Backup/Restore | Journals every original value; verifies writes; restores on exit/uninstall. |
| Bootloop protection | Boot counter + safe mode after repeated incomplete boots. |

---

## 3. Compatibility

- Android 12 (API 31) through Android 17.
- ARM64 devices only (`aarch64`).
- Magisk Official, KernelSU, KernelSU Next, APatch where compatible.
- AOSP, HyperOS, and vendor ROMs; stock and custom kernels.
- Root is required. The module refuses to install without root.

All vendor-specific interfaces are optional. Missing interfaces are reported as
`[SKIP]` and are never forced.

---

## 4. Installation

### Magisk / KernelSU / APatch app

1. Install the ZIP: `GAMING_TWEAK-v1.0.3.zip`.
2. Reboot.
3. Verify:

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh status'
```

### Recovery (Magisk-compatible)

Flash the ZIP in recovery. The installer prefers Magisk's installer and falls
back to a minimal manual install when only busybox/toybox is available.

The installer:

1. Verifies root and `/data`.
2. Verifies ARM64 and Android 12+.
3. Creates `/data/adb/gaming_tweak/{backups,sessions}`.
4. Validates every script with `sh -n`.
5. Sets module and script permissions.
6. Prints an installation report.

State directory: `/data/adb/gaming_tweak`
Log file: `/data/local/tmp/gaming_tweak.log`

GAMING TWEAK publishes update metadata at
`https://raw.githubusercontent.com/Hafiezanarman/GAMING_TWEAK/main/update.json`.
Magisk, KernelSU, and APatch managers that support `updateJson` will show a
notification when a newer `versionCode` is published. See section 20.

---

## 5. First boot

`post-fs-data.sh` only prepares state and counts boots.

`service.sh` waits for `sys.boot_completed`, reads the capability snapshot,
applies the configured profile, verifies it, resets the boot counter, and starts
the game watcher when `AUTO_MODE=1`.

Inspect the result:

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh doctor'
```

---

## 6. Action commands

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh <command>'
```

| Command | Description |
| --- | --- |
| `status` | Current state, profile, watcher, active game, thermal class. |
| `doctor` | Full diagnostic report (CPU/GPU/memory/storage/touch/thermal/backups/log). |
| `start` / `stop` / `restart` | Control the game watcher. |
| `enable` / `disable` | Resume or suspend the module and restore originals. |
| `profile <name>` | Set `auto`, `balanced`, `gaming`, or `battery` and apply it. |
| `games list` | Show the detection list and the active game. |
| `games add <pkg>` | Add a package (globs allowed, e.g. `com.example.*`). |
| `games remove <pkg>` | Remove a package. |
| `logs [n]` | Tail the module log (default 60 lines). |
| `restore` | Restore every saved original value now. |
| `backups` | List saved original values. |
| `version` | Print the module version. |

Magisk's Action button runs `action.sh` with no arguments, which prints status.

---

## 7. Web interface (KernelSU / KernelSU Next / APatch)

The module ships a WebUI under `webroot/`:

```txt
webroot/
|-- index.html
|-- style.css
|-- app.js
`-- assets/
    `-- banner.png
```

The banner is displayed in a glass frame under the title bar. It is a local
asset; the page still loads no remote content. The title bar also has a
YouTube button linking to
[`@CJ7xGAM1NG`](https://www.youtube.com/@CJ7xGAM1NG); it opens the channel
when tapped and is the only outbound link in the page.

KernelSU, KernelSU Next, and APatch managers detect `webroot/index.html` and
show an **Open** / WebUI button on the module card. Magisk has no WebUI bridge,
so there is nothing to open there; use the Action button or `action.sh`
instead. Opening the page in a normal browser also works visually, but all
controls stay disabled because there is no root bridge.

**What the interface shows**

| Panel | Data |
| --- | --- |
| Device strip | Real brand/model, Android version, chipset, usable RAM, ABI, and kernel tooltip, read from system properties. |
| Thermal ring | Effective surface/junction temperature, thermal class, warning/hot/critical thresholds. |
| Status | Module state (active, disabled, safe mode), daemon running/stopped badge, current profile, watcher PID, active game, session duration, backup count, last session file. |
| Profile | Auto, Balanced, Gaming, and Battery, applied through `action.sh profile`. |
| Quick actions | Start, stop, restart, doctor, logs, backups, restore, enable, disable. |
| Game list | Add, select, and remove package names or glob patterns through `action.sh games`. **Add app** opens a searchable picker of installed user apps. |
| Console | Timestamped stdout/stderr from the same commands, with `[OK]`, `[WARN]`, and `[FAIL]` lines colour-coded. |

**How it works**

- Every refresh runs `sh <module-dir>/action.sh json` through the manager's
  `ksu.exec` bridge. That command emits one line of JSON built from state
  files, config, thermal zones, and the game list. It does not run full
  hardware detection, so polling stays cheap.
- The page refreshes every 10 seconds while visible, pauses when the WebView
  is in the background, and skips a refresh while you are scrolling so the
  list does not hitch. Only the values that changed are redrawn.
- If a refresh fails, the dashboard keeps the last good values and shows a
  notice with a **Retry** button instead of going blank. The loader accepts
  the different `ksu.exec` callback shapes used by KernelSU, APatch, and
  standalone WebUI hosts.
- **Add app** asks the manager for installed user apps through `ksu.pm()` so it
  can show app labels. If that API is unavailable, it falls back to
  `pm list packages -3` and shows package names. Apps already in the list, or
  covered by an existing glob, are marked and cannot be added twice.
- Buttons and profile switches call the exact same `action.sh` commands
  documented in section 6. The WebUI cannot perform any action that the CLI
  cannot.
- If the bridge is unavailable, the page shows a notice and disables the
  controls instead of displaying stale or invented values.
- No remote fonts, images, analytics, or network requests. Everything is
  local and offline.

The WebUI is a convenience layer, not a separate control plane. If a button
misbehaves, the CLI output from the same command is the source of truth.

---

## 8. Profiles

| Profile | Behaviour |
| --- | --- |
| `auto` (default) | Idle in balanced. The watcher applies `gaming` while a known game is in front and returns to balanced when it closes or the screen turns off. |
| `balanced` | Restores all saved originals. Stock Android behaviour, minimal overhead. |
| `gaming` | Applies the detected, supported CPU/GPU/memory/storage/touch optimizations. Withholds tweaks when surface temperature is hot or critical. |
| `battery` | Restores originals and disables a detected touch-boost node to reduce power use. |

Every profile application first restores the previous profile's recorded
originals, so switching is idempotent and leaves no residue.

A fixed profile (`balanced`, `gaming`, `battery`) is not auto-switched by the
watcher; only `auto` switches around games, though the watcher still records
sessions and performs thermal backoff.

---

## 9. Configuration

Edit `/data/adb/gaming_tweak/config.conf`, then reboot or run
`action.sh restart`. Missing keys are added automatically on boot; existing
values are never overwritten.

```conf
PROFILE=auto
AUTO_MODE=1
POLL_INTERVAL=15

GAMING_UCLAMP_MIN=200
GAMING_STUNE_BOOST=10
GAMING_SWAPPINESS=60
GAMING_READ_AHEAD_KB=128
GAMING_SCHEDULER=
GAMING_CPU_GOVERNOR=
GAMING_GPU_GOVERNOR=

ENABLE_SF_PROPS=0
ENABLE_TOUCH_BOOST=1
ENABLE_VM_WATERMARK=0
GAMING_VM_WATERMARK=150

THERMAL_WARN=50
THERMAL_HOT=60
THERMAL_CRITICAL=70
```

| Key | Default | Meaning |
| --- | --- | --- |
| `PROFILE` | `auto` | `auto`, `balanced`, `gaming`, or `battery`. |
| `AUTO_MODE` | `1` | Start the game watcher at boot. |
| `POLL_INTERVAL` | `15` | Foreground detection interval in seconds. |
| `GAMING_UCLAMP_MIN` | `200` | UClamp floor (0–1024) when supported. |
| `GAMING_STUNE_BOOST` | `10` | schedtune top-app boost on EAS kernels. |
| `GAMING_SWAPPINESS` | `60` | `vm.swappiness` value in the gaming profile. |
| `GAMING_READ_AHEAD_KB` | `128` | Read-ahead for the detected internal device. |
| `GAMING_SCHEDULER` | empty | Optional I/O scheduler; applied only if advertised. |
| `GAMING_CPU_GOVERNOR` | empty | Optional CPU governor; applied only if advertised. |
| `GAMING_GPU_GOVERNOR` | empty | Optional GPU devfreq governor; applied only if advertised. |
| `ENABLE_SF_PROPS` | `0` | Opt-in `debug.sf.latch_unsignaled=1` (may cause visual glitches). |
| `ENABLE_TOUCH_BOOST` | `1` | Enable a documented kernel touch-boost node if present. |
| `ENABLE_VM_WATERMARK` | `0` | Opt-in `vm.watermark_scale_factor` change. |
| `GAMING_VM_WATERMARK` | `150` | Watermark scale factor (10–1000) when enabled. |
| `THERMAL_WARN` | `50` | Surface temperature for `[WARN]` (Celsius). |
| `THERMAL_HOT` | `60` | Surface temperature for backoff (Celsius). |
| `THERMAL_CRITICAL` | `70` | Surface temperature that withholds gaming tweaks (Celsius). |

Notes:

- `GAMING_SCHEDULER` is empty by default. Set it (for example `mq-deadline`) only
  if your kernel advertises it; otherwise it is skipped.
- Thresholds apply to **surface** sensors (skin/battery/quiet/display). If no
  surface sensor exists, junction sensors are used with a +35 °C offset so that
  normal 80–90 °C CPU junction readings do not block gaming.
- Invalid or out-of-range values are clamped or skipped, never forced.

---

## 10. Automatic game detection

`/data/adb/gaming_tweak/games.list` contains one package per line. Lines
starting with `#` are ignored. Globs are supported.

```text
com.mobile.legends
com.mobilelegends.mi
com.tencent.tmgp.*
com.supercell.*
```

Defaults include:

- Mobile Legends: `com.mobile.legends`, `com.mobilelegends.mi`, `com.vng.mlbbvn`
- PUBG Mobile: `com.tencent.ig`, `com.pubg.krmobile`, `com.rekoo.pubgm`,
  `com.tencent.tmgp.pubgmhd`
- Call of Duty Mobile: `com.activision.callofduty.shooter`,
  `com.garena.game.codm`, `com.tencent.tmgp.cod`
- Genshin Impact / Honkai: `com.miHoYo.*`, `com.HoYoverse.*`
- Free Fire, Wild Rift, FIFA Mobile, Roblox, Minecraft, Supercell, Epic, and
  more.

Add a game at runtime:

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh games add com.example.game'
```

Detection runs only while the screen is on, uses one bounded
`dumpsys activity activities` call per interval, and sleeps in one-second slices
so it can stop quickly. It does not spawn one process per installed app.

When the game closes or the screen turns off, the watcher ends the session and
restores the idle profile.

---

## 11. Session logging

Sessions are written to `/data/adb/gaming_tweak/sessions/`:

```text
session-<unix-time>.log
```

Each session records the package, start/end timestamps, duration, profile,
thermal class, available memory, GPU load, and the highest current CPU
frequency at start and at periodic samples. The newest 20 sessions are kept.

These are **measurements from the device**, not synthetic scores. No FPS value
is invented: if the platform does not expose a metric, it is not reported.

---

## 12. Logging

Log file: `/data/local/tmp/gaming_tweak.log` (rotated to `.1` at 1 MiB).

Every line uses one of these labels:

- `[OK]` successful operation
- `[INFO]` system information
- `[SKIP]` unsupported or unavailable feature
- `[WARN]` compatibility/thermal warning
- `[FAIL]` operation failed
- `[RESTORE]` original configuration restored

View it:

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh logs 100'
```

---

## 13. Backup, restore and uninstall

Before writing a parameter, the module stores:

- the parameter path,
- the original value,
- a timestamp.

Each record is written under `/data/adb/gaming_tweak/backups/`. Existing records
are validated and never silently overwritten. After a write, the value is read
back; on mismatch the original is restored immediately.

Uninstall (`uninstall.sh`) stops the watcher, restores every record, removes
module-owned state and logs, and leaves unrelated user files untouched. Run it
from the Magisk/KernelSU app; do not delete the module directory manually if you
want a clean restore.

Manual restore at any time:

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh restore'
```

---

## 14. Bootloop protection

`post-fs-data.sh` increments a boot counter. `service.sh` resets it to `0` only
after a completed boot with a successfully applied profile.

If three consecutive boots do not complete, the module enters **safe mode**:

- No tweaks are applied.
- The watcher is not started.
- A `[WARN]` is logged.

Recover and re-enable after fixing the cause:

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh enable'
```

`disable` suspends the module and restores originals without uninstalling:

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh disable'
```

---

## 15. Diagnostics

`action.sh doctor` prints:

- CPU topology, governors, EAS/UClamp/schedtune support
- GPU vendor/model, devfreq governors, Vulkan
- RAM, ZRAM, swappiness, memory pressure, LMK presence
- Storage type, device, scheduler list, read-ahead
- Touch devices, touch-boost node, display modes
- Surface and junction temperatures, thresholds, thermal class
- Active backups and paths
- Recent log lines

All values are read live from the device. Unavailable values are labelled as
such rather than estimated.

---

## 16. What this module intentionally does not do

- It does not force CPU/GPU frequencies, voltages, or overclocking.
- It does not change the CPU governor unless you explicitly opt in.
- It does not disable thermal throttling or vendor thermal services.
- It does not kill background apps or drop caches.
- It does not edit LMK/minfree values.
- It does not unlock refresh rates or invent 120 Hz support.
- It does not modify undocumented GPU nodes.
- It does not claim FPS gains without measurement.

This is a deliberate safety trade-off: unverifiable "magic" tweaks are omitted
rather than shipped and hoped for.

---

## 17. Troubleshooting

**The watcher is not running**

```sh
su -c 'cat /data/adb/gaming_tweak/watcher.pid'
su -c 'sh /data/adb/modules/gaming_tweak/action.sh logs 50'
```

Check `AUTO_MODE=1`, `PROFILE=auto`, and that the log does not show safe mode.

**A game is not detected**

Add its package:

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh games add <package>'
```

You can find the package from the game's Play Store URL or with a package
inspector app. Then run `action.sh restart`.

**Everything shows `[SKIP]`**

Your kernel does not expose that interface, or the module is running without
full root. This is expected on locked-down kernels; nothing is forced.

**Temperatures look high but the class is WARN**

Junction sensors routinely run at 80–90 °C. The class uses surface sensors when
available. See `action.sh doctor` for both values.

**Undo everything**

```sh
su -c 'sh /data/adb/modules/gaming_tweak/action.sh restore'
```

---

## 18. Building the flashable ZIP

From the project directory:

```sh
cd GAMING_TWEAK
zip -r ../GAMING_TWEAK-v1.0.3.zip . \
  -x '*.zip' -x '.git/*'
```

Keep the ZIP root flat (module files at the archive root, not inside an extra
folder). The included `META-INF` files make it flashable. The ZIP also contains
`update.json` and `CHANGELOG.md` for reference; update checks read the copy
published on GitHub, not the copy inside the installed module.

---

## 19. Verification performed for this release

- All shell scripts pass `sh -n` (validated with both `dash` and `bash`).
- Runtime detection was exercised on an ARM64 Android 17 environment
  (8 cores, 3 clusters, Mali GPU, ZRAM, thermal zones) with live sysfs reads.
- Profile flow, thermal withholding, and the backup/verified-write/rollback/
  restore path were exercised with sysfs writes stubbed, so the host device
  was not modified during testing.
- Scheduler token backup/restore was unit-tested with a list-style sysfs node
  (`none mq-deadline kyber [bfq]`).
- Game pattern matching (exact + glob + negative), foreground package
  extraction, and session parsing were unit-tested against current Android
  activity formats.
- Boot counter, safe-mode entry, disabled-module bypass, daemon start,
  single-instance guard, status, and graceful stop were tested.
- The `action.sh json` endpoint was exercised on the live device and returns a
  single valid JSON line consumed by the WebUI.
- `webroot/app.js` passes `node --check`; every DOM id it references exists in
  `webroot/index.html`.
- The installed-app picker was smoke-tested with a DOM harness: existing,
  glob-covered, and new apps render with distinct states, and selecting one
  issues the matching `games add` command.
- ZIP integrity, flat archive layout, required files, executable bits, and
  installer script syntax were verified.

The module was **not** flashed onto a production phone during this build.
Always keep a recovery method (or a second slot/backup) before flashing.
No FPS benchmark is claimed. Frame-time results depend on the device, game,
thermal environment, and kernel. Use the session logs and your own measurements
to judge the effect.

---

## 20. Update notifications and releases

Repository: `https://github.com/Hafiezanarman/GAMING_TWEAK`

Update checks use Magisk's standard `updateJson` mechanism:

```prop
updateJson=https://raw.githubusercontent.com/Hafiezanarman/GAMING_TWEAK/main/update.json
```

The published `update.json` has this shape:

```json
{
  "version": "1.0.3",
  "versionCode": 103,
  "zipUrl": "https://github.com/Hafiezanarman/GAMING_TWEAK/releases/download/v1.0.3/GAMING_TWEAK-v1.0.3.zip",
  "changelog": "https://raw.githubusercontent.com/Hafiezanarman/GAMING_TWEAK/main/CHANGELOG.md"
}
```

How it behaves:

- The manager reads `updateJson` from the installed `module.prop`.
- It downloads `update.json` over HTTPS and compares `versionCode` with the
  installed module's `versionCode`.
- If the published `versionCode` is higher, the manager shows an update
  notification with the changelog link and the `zipUrl` download.
- Same or lower `versionCode` means no notification. `versionCode` must always
  increase by at least 1 for each release.
- Until the first commit is pushed to `main`, the raw URL returns 404 and
  managers simply report no update.
- Modules installed before `updateJson` existed must be updated once manually;
  after that, future versions are detected automatically.

### Release checklist

1. Bump `version` and `versionCode` in `module.prop`.
2. Add the release notes to `CHANGELOG.md`.
3. Build `GAMING_TWEAK-v<version>.zip` as described in section 18.
4. Create a GitHub release with tag `v<version>` and upload the ZIP as an asset.
5. Update `update.json` on `main`:
   - `version` and `versionCode` to the new release
   - `zipUrl` to the new release asset URL
   - `changelog` to the raw `CHANGELOG.md` URL
6. Commit and push `update.json` to `main`.

Steps 4 and 5 are what trigger notifications for users already on an older
version. Pushing only the source code, without updating `update.json`, does not
notify anyone.

The update metadata is data only. GAMING TWEAK does not download or execute
remote scripts at runtime, and the module's tuning logic remains fully local.

---

## 21. License

GPL-3.0. See `LICENSE`.

GAMING TWEAK is provided as-is, without warranty. You are responsible for
testing on your own device. Keep a recovery method available.

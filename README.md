# AERA Recovery builder for Redmi Note 8 Pro (begonia)

Unofficial community build setup and device tree for
[AERA Recovery](https://github.com/AERA-Recovery) R1.0 on the Xiaomi Redmi Note
8 Pro (`begonia`, MediaTek Helio G90T / MT6785), based on Android 16
(`aera-16.0`).

This repository is derived from the public
[methylphetamine/aera-begonia-build](https://github.com/methylphetamine/aera-begonia-build)
project. It keeps the proven build/device configuration and FBE decryption
patch, and fixes the release workflow so a manual build can publish a tagged
GitHub release with checksums.

- AERA source manifest: <https://github.com/AERA-Recovery/android_manifest> (`aera-16.0`)
- Device tree in this repo: `device/xiaomi/begonia`
- Lunch target: `twrp_begonia-bp2a-eng`
- Build target: `adbd recoveryimage`
- Recovery partition budget: 64 MiB (`67108864` bytes)

## Status

The build configuration in this repository is based on the last upstream
begonia configuration that produced a build artifact. Historical CI evidence
from the upstream builder:

| Run | Commit | Outcome |
| --- | --- | --- |
| [41033349305](https://github.com/methylphetamine/aera-begonia-build/actions/runs/41033349305) | `be28558` | Green build; recovery artifact uploaded |
| [49074478450](https://github.com/methylphetamine/aera-begonia-build/actions/runs/49074478450) | `be28558` | Built `recovery.img` and the flashable zip; failed only at the release step because no tag was supplied |

The known image from those runs was 67,108,864 bytes with SHA-256
`15265e2a7e55dd9f4b194a5e022f465c39364fcf3ba7e5aa7846e1ea50aed1fd`.

**Hardware status.** No physical begonia device was available to the
maintainers while this repository was prepared, so CI verifies source and image
contents only. A user tested an earlier (pre-Wi-Fi-fix) AERA R1.0 build on a
physical begonia and reported that `/data` decryption worked (the exact FBE
generation was not recorded) but Wi-Fi did not. The Wi-Fi and default USB ADB
fixes in this tree have not yet been confirmed on hardware; display fit, touch,
MTP/sideload and dynamic-partition behaviour are also unconfirmed. See
[Testing status](docs/TESTING.md).

An earlier image was reported to show the AERA UI off-screen / larger than the
1080x2340 panel. The earliest green upstream artifact (`41024972572`, commit
`353c726`) predates upstream commit `6cd56c4`, which enabled adaptive
resolution; this tree carries `AERA_UI_ADAPTIVE_RESOLUTION := 1` with
`AERA_SCREEN_H := 2340`. The public AERA `aera-16.0` branch used by the
workflow also contains the upstream scaled-framebuffer ownership fix
`ecc59bbb` (2026-11-11), so a rebuilt image includes both changes. The report
has not been reproduced or confirmed fixed on hardware here.

## Build with GitHub Actions

1. Open **Actions → AERA build (begonia) → Run workflow**.
2. Leave the defaults unless you need a different manifest branch or target.
3. Set `publish_release` to `true` if you want a GitHub Release in addition to
   the workflow artifact.

The workflow:

- frees disk space and configures zram/swap for the 16 GB runner;
- syncs the AERA Android 16 manifest;
- patches `system/vold/FsCrypt.cpp` for runtime FBE v1/v2 decryption and fails
  the build if the expected anchors disappear;
- statically verifies the WLAN service/socket configuration, required WLAN
  scripts/firmware, default USB ADB markers and removal of the legacy OrangeFox
  dashboard helpers;
- builds `twrp_begonia-bp2a-eng` with `adbd recoveryimage`;
- verifies the staged `$OUT/recovery/root` and the packed
  `ramdisk-recovery.img` (cpio contents, executable modes, `prop.default`,
  init rc markers and WLAN configs);
- normalizes the output files and writes `SHA256SUMS`;
- uploads the workflow artifact `aera-begonia-recovery`;
- optionally uploads the installer ZIP to GoFile (best effort);
- sends a build-completion Telegram message when `TELEGRAM_BOT_TOKEN` and
  `TELEGRAM_CHAT_ID` repository secrets are configured (best effort);
- optionally creates a GitHub Release.

### Release tags

On a manual run with `publish_release` enabled, the workflow creates a tag and
release automatically:

- default tag: `aera-begonia-r<run_number>`
- optional override: the `release_tag` dispatch input

Pushing a tag matching `v*` also builds and publishes under that tag. Manual
releases are marked as prereleases because these are unofficial beta builds;
reruns update the release for the same tag instead of failing with
`GitHub Releases requires a tag`.

Release assets:

- `AERA-R1.0-Beta-Unofficial-begonia.img` — recovery image
- `AERA-R1.0-Beta-Unofficial-begonia.zip` — signed flashable installer
- `SHA256SUMS` — SHA-256 checksums for both files

## Decryption

Decryption mirrors the inherited OrangeFox begonia bring-up. Before compiling,
the workflow runs `scripts/patch_vold_dynamic_fbe.py` on `system/vold/FsCrypt.cpp`
so vold:

- prefers the installed ROM's `/etc/additional.fstab` for the `/data` crypto
  options instead of the recovery fallback fstab;
- reads the policy actually installed on `/data/misc` and normalizes the
  kernel value (FBE v1 is `0` in the kernel UAPI but `1` in vold);
- refuses hardware-wrapped keys and `IV_INO_LBLK_32` for v1 data, including
  the wrapped-key retry path;
- creates `/data/misc` and `/data/misc/vold` before `user_keys`, which recovery
  needs because init has not created those parents when vold starts.

The build fails if the expected source anchors move upstream, so an image is
never silently produced without the patch. A user reported that decryption
worked on a physical begonia with the earlier pre-Wi-Fi-fix AERA image; the
exact FBE generation was not recorded. See
[docs/DECRYPTION.md](docs/DECRYPTION.md) for details.

## Recovery Wi-Fi and default USB ADB

- **Wi-Fi (unverified on new hardware builds):** the AERA native WLAN backend
  triggers bring-up with `sys.aera.wlan.up=1` and waits for the
  `wpa_supplicant` service. AERA-adapted bring-up scripts run the MediaTek
  WMT/WLAN stack in a private mount namespace and create
  `/tmp/recovery/sockets` owned by `wifi:wifi` (uid/gid `1010`). Both
  `wpa_supplicant.conf` files point at that directory and omit active
  `ctrl_interface_group`, because AOSP 16 `wpa_supplicant` runs as uid 1010
  with only `CAP_NET_ADMIN|CAP_NET_RAW` and aborts if it cannot `lchown()` its
  control directory. The legacy OrangeFox `foxwifi`/`foxweb`/`foxadb` dashboard
  helpers and `WIFI-BROWSER-TUTORIAL.md` were removed from the AERA tree.
- **Default USB ADB (unverified on new hardware builds):** `init.recovery.usb.rc`
  sets `sys.usb.controller "musb-hdrc"` in `early-init` and `sys.usb.config adb`
  on boot. The stale `ro.boot.usbcontroller` property trigger was removed
  because begonia does not export that boot property. `system.prop` also sets
  `persist.sys.usb.config=adb`. Wireless ADB remains opt-in and uses AERA's
  secure pairing flow rather than insecure automatic wireless ADB.

## Device tree notes

- Prebuilt kernel (`Image.gz`), DTB and DTBO are kept in
  `device/xiaomi/begonia/prebuilt/`.
- The tree supports both the stock physical partition layout and a
  dynamic/`super` layout via dual entries in the recovery fstab.
- EROFS and ext4 are supported for read-only system/vendor partitions;
  `/data` supports ext4 and f2fs.
- `aera_begonia.mk` sets the AERA UI flags, including adaptive resolution for
  the 1080x2340 panel (`AERA_UI_ADAPTIVE_RESOLUTION := 1`). The public AERA
  branch supplies the scaled framebuffer rendering code, including upstream
  fix `ecc59bbb`.
- The inherited OrangeFox compatibility settings remain in the tree; the
  legacy OrangeFox dashboard files were removed. See
  `device/xiaomi/begonia/README.md`.

## Repository layout

```text
.github/workflows/build.yml         CI build, packaging and release workflow
scripts/patch_vold_dynamic_fbe.py   runtime FBE v1/v2 vold patch
device/xiaomi/begonia/              AERA begonia device tree
docs/DECRYPTION.md                  FBE patch details and build checks
docs/TESTING.md                     hardware test checklist and current status
CREDITS.md                          upstream projects and references
```

## Flashing and safety

This is an **unofficial beta** recovery. Back up your data and verify
checksums before flashing. Use `fastboot flash recovery` with the image (or
flash the signed zip from an existing recovery) only if you understand the
risk; no on-device verification is claimed by this repository. Keep a known
good recovery/stock image available.

## Credits

See [CREDITS.md](CREDITS.md). In particular, this project builds on the public
work of `methylphetamine`, the AERA Recovery Project, TeamWin Recovery
Project, OrangeFox Recovery, and community MT6785/MT6768 bring-up work.

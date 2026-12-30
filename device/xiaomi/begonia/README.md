# AERA device tree for Xiaomi Redmi Note 8 Pro (begonia)

Device configuration for building AERA Recovery R1.0 (Android 16 / `aera-16.0`)
for the Xiaomi Redmi Note 8 Pro.

| Item | Value |
| --- | --- |
| Device | Xiaomi Redmi Note 8 Pro |
| Codename | `begonia` |
| SoC | MediaTek Helio G90T (MT6785) |
| Display | 1080 x 2340 |
| Recovery partition | 64 MiB (`67108864` bytes) |
| Kernel | Prebuilt 4.14 `Image.gz` + DTB/DTBO |
| Lunch target | `twrp_begonia-bp2a-eng` |
| Build target | `adbd recoveryimage` |

## Build

After syncing the AERA `aera-16.0` manifest, place this tree at
`device/xiaomi/begonia` and apply the vold FBE patch:

```sh
python3 scripts/patch_vold_dynamic_fbe.py aosp/system/vold/FsCrypt.cpp
export AERA_BUILD_DEVICE=begonia
export ALLOW_MISSING_DEPENDENCIES=true
source build/envsetup.sh
lunch twrp_begonia-bp2a-eng
mka adbd recoveryimage -j2
```

The normal build path is the GitHub Actions workflow in this repository, which
also handles disk/memory trimming and output packaging.

## Files

- `twrp_begonia.mk` — product makefile; inherits `device.mk` and the AERA /
  OrangeFox settings.
- `aera_begonia.mk` — AERA-specific UI, display and feature flags.
- `BoardConfig.mk` — MT6785 board/kernel/AVB/partition/crypto configuration.
- `device.mk` — packages, keymaster/gatekeeper libs, fastbootd, Wi-Fi and
  recovery helper files.
- `fox_begonia.mk` — inherited OrangeFox compatibility settings used by the
  shared bring-up.
- `recovery/root/` — recovery init scripts, vendor keymaster blobs, TEE
  assets, Wi-Fi firmware/tools/configs, BusyBox and recovery fstab.
- `recovery/root/init.recovery.wifi.rc` — AERA WLAN services (`wpa_supplicant`,
  `wmt-launcher`, `wlan-assistant`) triggered by `sys.aera.wlan.up=1`.
- `recovery/root/system/bin/wifi-ns.sh`, `wifi-start.sh`, `wifi-env.sh` —
  MediaTek WMT/WLAN bring-up adapted from the OrangeFox begonia stack for
  AERA's ramdisk paths and `/vendor/etc/wifi/wpa_supplicant.conf`.
- `recovery/root/init.recovery.usb.rc` — configfs USB setup with explicit
  `sys.usb.controller "musb-hdrc"` and `sys.usb.config adb` for default USB
  ADB.
- `prebuilt/` — prebuilt kernel, DTB and DTBO.

## Configuration notes

- **Partitions:** `recovery.fstab` carries both logical/dynamic entries and
  physical `by-name` entries so one image can boot either layout. Read-only
  partitions use explicit EROFS + ext4 entries; `/data` supports ext4 and
  f2fs. `fastbootd` is included for logical partitions.
- **Crypto:** `TW_INCLUDE_CRYPTO`, FBE and metadata decryption are enabled.
  `TW_USE_FSCRYPT_POLICY := 1` keeps legacy v1 tar backup descriptors; actual
  decryption reads the installed ROM fstab and the policy present on
  `/data/misc` via `scripts/patch_vold_dynamic_fbe.py`. See the repository's
  `docs/DECRYPTION.md`.
- **Display:** AERA adaptive resolution is enabled with
  `AERA_UI_ADAPTIVE_RESOLUTION := 1` and `AERA_SCREEN_H := 2340`. The public
  AERA `aera-16.0` branch supplies the scaling code, including upstream fix
  `ecc59bbb` for scaled framebuffer surface ownership. Hardware confirmation
  that the UI fits the panel is still pending.
- **Wi-Fi:** AERA's native WLAN backend triggers the init services with
  `sys.aera.wlan.up=1`. `wifi-ns.sh` runs each helper in a private mount
  namespace and gives `/tmp/recovery` and `/tmp/recovery/sockets` to
  `wifi:wifi` (`1010:1010`) with mode `0770`; both `wpa_supplicant.conf` copies
  use `ctrl_interface=/tmp/recovery/sockets` and no active
  `ctrl_interface_group`. This matches AOSP 16 `wpa_supplicant`, which drops to
  uid 1010 with only `CAP_NET_ADMIN|CAP_NET_RAW` and cannot `lchown()` a
  root-owned directory or group. The legacy OrangeFox `foxadb`/`foxweb`/
  `foxwifi` dashboard helpers and `system/etc/foxwifi`/`foxwww` were removed.
- **Default USB ADB:** `init.recovery.usb.rc` sets
  `sys.usb.controller "musb-hdrc"` in `early-init` (the bootloader does not
  export `ro.boot.usbcontroller`) and `sys.usb.config adb`; `system.prop` sets
  `persist.sys.usb.config=adb`. Wireless ADB remains opt-in and secure via the
  AERA UI.
- **Kernel/ramdisk:** The prebuilt kernel only supports gzip ramdisk
  decompression, so the ramdisk must stay gzip-compressed.
- **AVB:** Test-key AVB signing is configured with rollback index location 1;
  see `BoardConfig.mk`.

## Verification status

CI statically verifies the WLAN/USB configuration and inspects the packed
ramdisk; details are in the repository workflow. **No physical begonia device
was available to the maintainers**, so no maintainer hardware verification is
claimed. A user reported that `/data` decryption worked on the earlier
pre-Wi-Fi-fix image (FBE generation not recorded) but Wi-Fi did not work. The
Wi-Fi and default USB ADB fixes in this tree, plus display fit, touch,
MTP/sideload and dynamic-partition behaviour, still need device testing.

## Credits

Based on the public `methylphetamine/aera-begonia-build` tree, the TeamWin and
OrangeFox begonia bring-up, and AERA Recovery Project conventions. See the
repository root `CREDITS.md`.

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
- `recovery/root/` — prebuilt recovery kernel modules/scripts, vendor keymaster
  blobs, TEE assets, Wi-Fi firmware/tools and recovery fstab.
- `prebuilt/` — prebuilt kernel, DTB and DTBO.
- `WIFI-BROWSER-TUTORIAL.md` — documentation inherited from the OrangeFox tree
  for its Wi-Fi dashboard tools.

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
- **Kernel/ramdisk:** The prebuilt kernel only supports gzip ramdisk
  decompression, so the ramdisk must stay gzip-compressed.
- **AVB:** Test-key AVB signing is configured with rollback index location 1;
  see `BoardConfig.mk`.

## Verification status

CI verifies the image builds and the FBE patch markers exist. **No physical
begonia device was available during this repository's preparation**, so this
device tree is not claimed to be functionally verified on hardware. Boot,
display fit, touch, ADB/MTP, Wi-Fi, decryption and flashing need device testing.

## Credits

Based on the public `methylphetamine/aera-begonia-build` tree, the TeamWin and
OrangeFox begonia bring-up, and AERA Recovery Project conventions. See the
repository root `CREDITS.md`.

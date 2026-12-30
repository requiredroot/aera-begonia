# Testing status and hardware checklist

No physical Redmi Note 8 Pro (`begonia`) device was available while this
repository was prepared. CI can verify that the Android 16 source syncs, the
vold FBE patch applies, and the recovery image/zip build; it cannot verify
booting or hardware behaviour.

## Current status

| Check | Status | Evidence / notes |
| --- | --- | --- |
| Source sync and build | Pending verification run in this repo | Upstream run `49074478450` built the image from the same tree; see README |
| FBE patch markers | Checked by workflow | Workflow fails if anchors are missing |
| Package files and SHA-256 | Checked by workflow | `SHA256SUMS` generated before upload/release |
| Boots to AERA UI | **Not verified on hardware** | Needs physical begonia |
| UI fits 1080x2340 panel | **Addressed in source, not verified on hardware** | An earlier image was reported off-screen / not fitting. The earliest green upstream artifact (`41024972572`, `353c726`) predates adaptive resolution commit `6cd56c4`; this tree enables it (`AERA_UI_ADAPTIVE_RESOLUTION := 1`, `AERA_SCREEN_H := 2340`). The public AERA `aera-16.0` branch also includes upstream fix `ecc59bbb` for scaled framebuffer surface ownership. A rebuilt image contains both; confirm on device. |
| Touch and side keys | Not verified | Needs physical begonia |
| ADB / MTP / sideload | Not verified | Needs physical begonia |
| `/data` decryption (FBE v1) | Not verified | Needs physical begonia with v1 data |
| `/data` decryption (FBE v2 / metadata) | Not verified | Needs physical begonia with a v2 ROM |
| Backup / restore / format data | Not verified | Needs physical begonia; back up first |
| Dynamic partitions / fastbootd | Not verified | Needs physical begonia |
| Wi-Fi / recovery network tools | Not verified | Needs physical begonia |
| Release creation from manual dispatch | Pending verification run in this repo | Fixed to pass an explicit tag; do not claim until run completes |

## Suggested hardware test order

Keep a stock boot/recovery image and a full backup of `/data` before testing.
Test the image without relying on it as the only recovery, if possible.

1. Verify `sha256sum recovery.img` against the release `SHA256SUMS`.
2. Flash the recovery image (or signed zip from an existing recovery) and boot
   directly into recovery; check that the AERA UI is fully visible and touch
   coordinates match the panel. In recovery logs, confirm the engine reports
   `logical 1440x3120 on physical 1080x2340` and that
   `minui could not scale the adaptive frame` does not appear.
3. Check touch, physical keys, brightness/screen timeout, battery/temperature
   and reboot/poweroff actions.
4. Check ADB, MTP, USB storage/sideload and log capture.
5. Test backup/restore to internal storage or SD card.
6. Test decryption with FBE v1 data (PIN/pattern/password) and then with an
   FBE v2 / metadata-encrypted ROM if available.
7. Test formatting `/data` and flashing a zip/image; check dynamic partitions
   and fastbootd if using a `super` layout.
8. Test Wi-Fi and network tools if needed.

Record firmware/ROM version, security patch level, exact steps and logs for
each result. Do not mark an item verified until it has been reproduced on the
device.

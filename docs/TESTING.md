# Testing status and hardware checklist

No physical Redmi Note 8 Pro (`begonia`) device was available to the
maintainers while this repository was prepared. CI verifies that the Android
16 source syncs, the vold FBE patch markers exist, the WLAN/USB source
configuration is present, and the packed recovery ramdisk contains the expected
files; it cannot verify booting or hardware behaviour. Hardware results below
are user-reported where noted.

## Current status

| Check | Status | Evidence / notes |
| --- | --- | --- |
| Source sync and build | Pending verification run in this repo | Upstream run `49074478450` built the image from the same tree; see README |
| FBE patch markers | Checked by workflow | Workflow fails if anchors are missing |
| WLAN/USB source and packed ramdisk checks | Checked by workflow | Static source checks plus post-build `$OUT/recovery/root` and `ramdisk-recovery.img` cpio verification |
| Package files and SHA-256 | Checked by workflow | `SHA256SUMS` generated before upload/release |
| `/data` decryption | **Hardware-confirmed working by a user (earlier image; FBE generation not recorded)** | User reported decryption worked on a physical begonia with the pre-Wi-Fi-fix AERA R1.0 image, then reported Wi-Fi was not working. FBE v1 vs v2/metadata was not recorded separately; see `docs/DECRYPTION.md`. |
| Wi-Fi / recovery network tools | **Fix applied in source, not verified on hardware** | The earlier image shipped no `wpa_supplicant.conf` and AOSP 16 `wpa_supplicant` aborts when its control directory/`ctrl_interface_group` cannot be set up after dropping to uid 1010. New image ships both configs, WMT bring-up scripts, `/tmp/recovery/sockets` owned by `wifi:wifi`/`1010:1010` and no active `ctrl_interface_group`. User reported Wi-Fi did not work on the earlier image. |
| Default USB ADB | **Fix applied in source, not verified on hardware** | `init.recovery.usb.rc` explicitly sets `sys.usb.controller "musb-hdrc"` in `early-init` (begonia does not export `ro.boot.usbcontroller`) and `sys.usb.config adb`; `system.prop` sets `persist.sys.usb.config=adb`. Wireless ADB remains opt-in/paired. |
| Boots to AERA UI | **Not verified on hardware** | Needs physical begonia |
| UI fits 1080x2340 panel | **Addressed in source, not verified on hardware** | An earlier image was reported off-screen / not fitting. The earliest green upstream artifact (`41024972572`, `353c726`) predates adaptive resolution commit `6cd56c4`; this tree enables it (`AERA_UI_ADAPTIVE_RESOLUTION := 1`, `AERA_SCREEN_H := 2340`). The public AERA `aera-16.0` branch also includes upstream fix `ecc59bbb` for scaled framebuffer surface ownership. A rebuilt image contains both; confirm on device. |
| Touch and side keys | Not verified | Needs physical begonia |
| ADB / MTP / sideload (host-side) | Not verified | Needs physical begonia |
| Backup / restore / format data | Not verified | Needs physical begonia; back up first |
| Dynamic partitions / fastbootd | Not verified | Needs physical begonia |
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
4. **Default USB ADB:** connect USB to a host and confirm `adb devices` lists
   the device without changing USB mode. If it does not enumerate, capture
   before rebooting:
   `getprop sys.usb.controller sys.usb.config sys.usb.state sys.usb.configfs persist.sys.usb.config init.svc.adbd`,
   `getprop | grep -i usb`, `ls -l /sys/class/udc`, `dmesg`, and
   `/tmp/recovery.log` (or the recovery log path). Confirm wireless ADB remains
   off unless explicitly started from AERA's paired/devices UI.
5. Check MTP, USB storage/sideload and log capture.
6. Test backup/restore to internal storage or SD card.
7. Test decryption with FBE v1 data (PIN/pattern/password) and, if available,
   an FBE v2 / metadata-encrypted ROM. Record which generation was tested.
8. Test formatting `/data` and flashing a zip/image; check dynamic partitions
   and fastbootd if using a `super` layout.
9. **Wi-Fi:** open the AERA WLAN page and toggle Wi-Fi on. If it fails, capture
   the following **before rebooting** (the state is in `/tmp` and logs):
   - `getprop | grep -Ei 'sys.aera.wlan.up|init.svc.(wpa_supplicant|wmt-launcher|wlan-assistant)|vendor.connsys|wmt|wlan'`
   - `cat /tmp/wifi-start.log`
   - `cat /tmp/wifi-wmt_launcher.log` and `cat /tmp/wifi-wlan_assistant.log`
   - `cat /tmp/recovery/wmt-loader.log`
   - `ls -la /tmp /tmp/recovery /tmp/recovery/sockets`
   - `ls -l /tmp/recovery/.wmt*`
   - `ps -A | grep -E 'wpa_supplicant|wmt_launcher|wlan_assistant'`
   - `grep -E ' /tmp( |/) ' /proc/self/mountinfo /proc/1/mountinfo`
   - `dmesg | tail -n 200`
   - `logcat -d -v brief -s wpa_supplicant wmt_loader` (if `logcat` is
     available)

Record firmware/ROM version, security patch level, exact steps and logs for
each result. Do not mark an item verified until it has been reproduced on the
device.

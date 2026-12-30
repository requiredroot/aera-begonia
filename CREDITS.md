# Credits and references

This repository is an unofficial community project. It does not represent
official AERA Recovery support for begonia unless stated otherwise by the AERA
project.

## Build setup and device tree

- **`methylphetamine/aera-begonia-build`** — public baseline for this builder
  workflow, begonia AERA device tree and runtime FBE v1/v2 vold patch.
  <https://github.com/methylphetamine/aera-begonia-build>
- **AERA Recovery Project** — Android 16 manifest and recovery sources.
  <https://github.com/AERA-Recovery> and
  <https://github.com/AERA-Recovery/android_manifest>
- **TeamWin Recovery Project (TWRP)** — recovery base and device tree lineage.
  <https://github.com/TeamWin>
- **OrangeFox Recovery** — inherited begonia bring-up, dark theme/FBE work and
  compatibility settings. <https://gitlab.com/OrangeFox>

## Community references consulted

These projects were consulted for public configuration and bring-up ideas;
their code is not bundled unless present in the inherited device tree above.

- **AERA lancelot test builds by Justablock** — reference for MT6768/MT6785
  AERA configuration and newer ROM compatibility notes.
  <https://lancelot.justablock.tech/aera> and
  <https://justablock.tech/projects/aera-recovery/>
- **Redmi Note 10S (rosemary) recovery device trees** — same MT6785 family
  reference. <https://github.com/RedmiNote10S/recovery_device_redmi_rosemary>

## Device tree and blobs

Original copyright and license notices in `device/xiaomi/begonia` are retained.
Prebuilt kernel, DTB/DTBO, firmware and vendor keymaster/gatekeeper blobs are
carried from the inherited begonia device tree; check the original notices and
sources before redistributing.

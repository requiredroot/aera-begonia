# Runtime FBE v1/v2 decryption patch

`scripts/patch_vold_dynamic_fbe.py` patches `system/vold/FsCrypt.cpp` in the
AERA source checkout before the build. AERA's vold is Android 16 based, while
the begonia device tree is shared with the OrangeFox bring-up; the patch ports
the dynamic FBE handling to AERA's code shape.

## What the patch changes

1. **Prefer the installed ROM fstab.** If `/etc/additional.fstab` exists and
   parses, vold uses it instead of the recovery fallback fstab for `/data`
   encryption options. This lets a ROM bring its own FBE generation, metadata
   encryption and wrapped-key flags.
2. **Detect the policy really installed on `/data/misc`.** vold reads the
   installed policy from `/data/misc` (with a legacy dirent fallback) and
   overrides the fstab version. The kernel UAPI value for FBE v1 is `0`, while
   vold's `EncryptionOptions::version` uses `1`, so the value is normalized.
3. **Do not apply v2-only options to v1 data.** If the installed policy is v1,
   hardware-wrapped keys and `FSCRYPT_POLICY_FLAG_IV_INO_LBLK_32` are disabled,
   including in the wrapped-key retry path.
4. **Create parent directories.** `/data/misc` and `/data/misc/vold` are
   created before `user_keys` because recovery mounts `/data` before Android
   init has created those parents.

## Build-time verification

The workflow applies the patch, then greps for the expected markers and fails
the build if any are missing:

- `FBE: using installed ROM fstab /etc/additional.fstab`
- `FBE: installed /data policy is v`
- `if (retry && s_data_options.version != 1)`
- `s_data_options.use_hw_wrapped_key = !s_data_options.use_hw_wrapped_key;`
- `s_data_options.use_hw_wrapped_key = false;`
- `prepare_dir("/data/misc/vold"`

If upstream changes those anchors, update the patch rather than shipping an
image without the checks.

## Hardware status

A user tested the earlier pre-Wi-Fi-fix AERA R1.0 image on a physical begonia
and reported that `/data` decryption worked; the exact FBE generation (v1 vs
v2/metadata) was not recorded. Maintainers did not have a physical device, so
this is a user report rather than a maintainer reproduction. On a physical
begonia it is still useful to record and test at least:

- FBE v1 data (legacy/current begonia ROM) with PIN, pattern and password;
- FBE v2 data from a ROM that formats `/data` as v2;
- metadata-encrypted and non-metadata-encrypted `/data`;
- formatted/unencrypted `/data` and "no lock" setups;
- backup/restore of encrypted data and reboot after decryption.

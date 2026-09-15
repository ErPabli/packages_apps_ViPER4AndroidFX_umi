# ViPER4AndroidFX for RisingOS / Xiaomi Mi 10

AOSP prebuilt integration of ViPER4Android for RisingOS.

## Versions

- ViPER4Android app: **2.0.5**
- ViPER4Android-RE driver: **2.0.2**
- Driver type: **RE / non-AIDL**

## Upstream application

Repository:

`likelikeslike/ViPER4Android`

Tag:

`2.0.5`

Commit:

`b72295c45f96d3d84d4a8b858c4898faf5bab0a6`

APK SHA-256:

`91bbab68fb2bdbfebca8628ae0202ec737afa01c263e1e638d5bb32a1d12bd0a`

## Upstream DSP driver

Repository:

`likelikeslike/ViPERFX_RE`

Tag:

`v2.0.2`

Commit:

`306a606f74a1c18f7cdd4d1b63e5829efae430c3`

ARM library SHA-256:

`8ec88cdb04e37a2136b3e69b4d17c43bbc0265c12b6c327af96e2f0c12ebe2eb`

ARM64 library SHA-256:

`ceb6493d477eebfdc72a5a00ab086e6aa50bc3edb4f35661e1fb4609d9a1bda0`

## RisingOS integration

The upstream APK and DSP libraries are unmodified.

This repository only provides the AOSP integration required by the ROM:

- Soong prebuilt definitions
- `system_ext` privileged installation
- vendor ARM/ARM64 sound-effect libraries
- replacement of AudioFX/MusicFX
- privileged `MODIFY_AUDIO_ROUTING` allowlist

The experimental ViPER4Android AIDL migration is intentionally not used.

## Device

Primary integration target:

- Xiaomi Mi 10
- codename: `umi`
- Qualcomm SM8250
- RisingOS / Android 17

# ViPER4AndroidFX for RisingOS / Xiaomi Mi 10

AOSP prebuilt integration of ViPER4Android for RisingOS.

## Versions

- ViPER4Android app: **2.1.2**
- ViPER4Android-RE driver: **2.1.2**
- Driver type: **RE / non-AIDL**

## Upstream application

Repository:

`likelikeslike/ViPER4Android`

Tag:

`2.1.2`

Commit:

`99dcea9bb001e9b756659bce1702be92e1234e4a`

APK SHA-256:

`e53c3b9d6594e74961e66997a1b8b54736dfc0748f283a2ad47a384e8d3d9bae`

## Upstream DSP driver

Repository:

`likelikeslike/ViPERFX_RE`

Tag:

`v2.1.2`

Commit:

`997a6e97e65543965fac4c90a91f4ad11bda7ed1`

ARM library SHA-256:

`e9a00b7b59d39a6f68ed5925b1ca5d6e2f2d85ef5ebaad27bdfa3118865f8dda`

ARM64 library SHA-256:

`ad0c7978e9076f9f4b2f4a4869e2e9144d56a02b89f013f0885deb7be452177b`

## RisingOS integration

The upstream APK and DSP libraries are unmodified.

This repository only provides the AOSP integration required by the ROM:

- Soong prebuilt definitions
- `system_ext` privileged installation
- vendor ARM/ARM64 sound-effect libraries
- replacement of AudioFX/MusicFX
- privileged `MODIFY_AUDIO_ROUTING` allowlist

The experimental ViPER4Android AIDL migration is intentionally not used.

The app and the driver must be updated together. Since 2.1.0 the app sends typed
parameter values that older drivers reject, so app 2.1.x does not work with
driver 2.0.x.

## Device

Primary integration target:

- Xiaomi Mi 10
- codename: `umi`
- Qualcomm SM8250
- RisingOS / Android 17

# Meizu M5s (m5s)

Device tree for the Meizu M5s for LineageOS 20.0.

## Specifications

| | |
|---|---|
| Model | M1612 |
| SoC | MediaTek MT6753 |
| CPU | 8x ARM Cortex-A53 |
| GPU | Mali-T720 MP3 |
| RAM | 3 GB |
| Display | 720x1280, 320 dpi |

## Status

- A complete ROM built from this branch has not been tested on the device.
- Boot, display, touch, Bluetooth, mobile network, camera, audio, sensors, power: untested
- Wi-Fi: vendor HAL service not integrated; untested
- GPS: service disabled until its vendor dependencies are resolved
- Fingerprint: Goodix HAL not integrated
- SELinux: permissive
- Vendor ABI compatibility shims: partial

## Building

This is a standalone device tree. There is no complete public LineageOS 20
manifest for `m5s`. In a LineageOS 20.0 checkout, place this branch at
`device/meizu/m5s` and supply the matching dependencies below.
The [public manifests](https://github.com/ReMeizu/android_local_manifests_meizu)
cover other product configurations.

Required external inputs:

- The matching vendor tree (`vendor/meizu/m5s`) with firmware and platform compatibility changes.
- A prebuilt `prebuilt-kernel/Image.gz-dtb` matching [EXPECTED.txt](prebuilt-kernel/EXPECTED.txt);
  the build rejects a missing or different kernel. Kernel source:
  [Linux 4.9 for the M5s](https://github.com/ReMeizu/android_kernel_meizu_m5s/tree/lineage-20.0-m5s) (no tested boot image yet).
- The audio configs `configs/audio/audio_effects.xml`, `audio_policy_configuration.xml` and
  `a2dp_audio_policy_configuration.xml`, which are not included in this tree.

After adding the required inputs, build from the Android source root.

```sh
source build/envsetup.sh
breakfast m5s
brunch m5s
```

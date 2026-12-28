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

> **Do not flash builds of this branch yet.** The kernel is configured with the
> charger driver of the M5c (FAN5405). The M5s has a different charger chip (BQ25890).

- A complete ROM built from this branch has not been tested on the device.
- Boot, display, touch, Bluetooth, mobile network, camera, audio, sensors, power: untested
- Wi-Fi: vendor HAL service not integrated; untested
- GPS: service disabled until its vendor dependencies are resolved
- Fingerprint: Goodix HAL not integrated
- SELinux: permissive
- Vendor ABI compatibility shims: partial

## Building

Project members can use [meizu_m5s.xml](https://github.com/ReMeizu/android_local_manifests_meizu/blob/lineage-20.0/meizu_m5s.xml).
It includes private repositories, so for a public checkout place this branch at
`device/meizu/m5s` in a LineageOS 20.0 tree and supply the dependencies below.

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

## Shared hardware packages

The [MT6753 product rules](https://github.com/ReMeizu/android_device_meizu_common/blob/lineage-20.0/products/mt6753.mk)
supply common hardware services and permissions for M2 Note and M5s.
Sync `device/meizu/common` together with this project. The board keeps its
own kernel, vendor libraries, USB configuration, thermal policy and memtrack selection.

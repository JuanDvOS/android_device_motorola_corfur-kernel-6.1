# Moto G71 5G (`corfur`) Linux 6.1 kernel prebuilts

This repository contains experimental ARM64 kernel with built-in KernelSU v3.3.2 prebuilts for Halcyon 17.0 on the Motorola Moto G71 5G (`corfur`, Snapdragon 695 / SM6375). The [device tree](https://github.com/JuanDvOS/android_device_motorola_corfur-6.1) uses this repository at `device/motorola/corfur-kernel` and reads the artifacts from `device/motorola/corfur-kernel/6.1`.

## Contents

| Path under `6.1/` | Contents |
| --- | --- |
| `Image` | Linux `6.1.145-android14-0-sedona` ARM64 kernel with built-in KernelSU v3.3.2 |
| `dtb/`, `dtbo.img` | Merged Blair base DTB and DT overlays for corfur DVT1B and DVT1D |
| `modules/`, `vendor_modules/` | Recovery and vendor kernel modules, with separate load lists |
| `kernel-headers/`, `kernel-uapi-headers.tar.gz` | Exported headers for the Android build |

## Rebuilding

Sync a kernel workspace using the [corfur kernel manifest](https://github.com/JuanDvOS/kernel_manifest/blob/lineage-24.0-malmofw-kernelSU/default.xml). Run the [kernel builder](https://github.com/JuanDvOS/kernel_build) from the workspace root with LLVM 18 and `pahole` available:

```sh
./build.sh CORFUR --llvm /path/to/llvm-18/bin
```

The builder writes to `prebuilt/CORFUR/6.1/`. When updating the Android prebuilts, keep the Image, device trees, modules, load lists and headers from the same build together.

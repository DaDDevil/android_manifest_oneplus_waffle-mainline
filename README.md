# OnePlus 12 (`waffle` / SM8650) Mainline AOSP Local Manifest

One-click `local_manifests` XML to fetch the OnePlus 12 mainline AOSP device tree, proprietary firmware blobs, and Linux 7.4+ kernel source into an AOSP workspace.

## Included Repositories

| AOSP Path | GitHub Repository | Branch |
| :--- | :--- | :--- |
| `device/linaro/dragonboard` | [`DaDDevil/android_device_linaro_dragonboard`](https://github.com/DaDDevil/android_device_linaro_dragonboard) | `aosp-bringup` |
| `vendor/oneplus/waffle` | [`DaDDevil/android_vendor_oneplus_waffle-mainline`](https://github.com/DaDDevil/android_vendor_oneplus_waffle-mainline) | `aosp-bringup` |
| `kernel/oneplus/sm8650-mainline` | [`DaDDevil/linux`](https://github.com/DaDDevil/linux) | `aosp-bringup` |

## Server One-Click Sync & Build

```bash
# 1. Initialize AOSP
mkdir -p ~/aosp && cd ~/aosp
repo init -u https://android.googlesource.com/platform/manifest -b main

# 2. Install local_manifests XML
mkdir -p .repo/local_manifests
curl -sSfL https://raw.githubusercontent.com/DaDDevil/android_manifest_oneplus_waffle-mainline/aosp-bringup/waffle_mainline.xml \
    -o .repo/local_manifests/waffle_mainline.xml

# 3. Sync everything (AOSP + device tree + 209 firmware blobs + kernel source)
repo sync -c -j$(nproc) --force-sync

# 4. Fetch Linaro shared vendor package & compile kernel (requires Rust-for-Linux toolchain for 7.4+ Rust Binder)
./device/linaro/dragonboard/fetch-vendor-package.sh
./device/linaro/dragonboard/waffle/build-kernel.sh

# 5. Build AOSP for OnePlus 12 (waffle) — defaults to non-destructive sda15 loop-image boot (WAFFLE_LOOP_BOOT=true)
source build/envsetup.sh
lunch waffle-trunk_staging-userdebug
m -j$(nproc)

# Optional: software-rendering build for initial display bringup
# make WAFFLE_GFX_MODE=swr -j$(nproc)

# 6. Package raw loop-image bundle (waffle-aosp-loop-bundle.tar.zst) for phone deployment
./device/linaro/dragonboard/waffle/pack-loop-bundle.sh
```

## Non-Destructive Deployment on Phone (Zero Repartition / Zero Wipe of ColorOS `userdata`)

Copy `out/target/product/waffle/waffle-aosp-loop-bundle.tar.zst` to the phone, extract it, and run:

```bash
su -c "./install-on-phone.sh"
```

Then reboot to fastboot and boot directly from RAM (never flashing stock partitions):

```bash
fastboot boot boot.img
```

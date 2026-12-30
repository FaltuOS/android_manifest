# FALTU OS

*Naam Faltu, kaam nahi.*

Android 17 QPR2 ROM based on [PixelOS](https://github.com/PixelOS-AOSP).

## Sync

```bash
repo init -u https://github.com/FaltuOS/android_manifest.git -b faltu-17-qpr2 --git-lfs
repo sync
```

## Build

Add the device, vendor and kernel trees for your device, then:

```bash
source build/envsetup.sh
breakfast <device>
m faltu
```

A device tree that already builds on PixelOS `seventeen-qpr2` should work without renaming anything.

## Credits

[PixelOS](https://github.com/PixelOS-AOSP), [LineageOS](https://github.com/LineageOS) and the [Android Open Source Project](https://source.android.com).

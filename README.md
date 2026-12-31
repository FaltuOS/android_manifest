# FALTU OS

*Naam Faltu, kaam nahi.*

Android 17 QPR2 ROM based on [PixelOS](https://github.com/PixelOS-AOSP).

## Branches

| Branch | Android | Use it for |
|---|---|---|
| `faltu-17-qpr2-stable` | 17 QPR2 | Building. Every project is locked to a tested commit. |
| `faltu-17-qpr2` | 17 QPR2 | Development. Follows PixelOS, and may break. |

## Sync

```bash
repo init -u https://github.com/FaltuOS/android_manifest.git -b faltu-17-qpr2-stable --git-lfs
repo sync
```

## Build

Add the device, vendor and kernel trees for your device, then:

```bash
source build/envsetup.sh
breakfast <device> user
m faltu
```

Without `user`, breakfast makes a userdebug build.

A device tree that already builds on PixelOS `seventeen-qpr2` should work without renaming anything.

## Signing

Builds are signed with the public test keys, unless you put your own keys in `vendor/lineage-priv/keys`. Official builds use the private keys of FALTU OS, so switching between an official build and your own needs a data format.

## Credits

[PixelOS](https://github.com/PixelOS-AOSP), [LineageOS](https://github.com/LineageOS) and the [Android Open Source Project](https://source.android.com).

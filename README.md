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

## Add your device

Every device needs its own trees. Write them into `.repo/local_manifests/<device>.xml`, and run `repo sync` again:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote name="devices" fetch="https://github.com/YOUR_NAME/" />
  <project path="device/BRAND/DEVICE" name="YOUR_DEVICE_TREE" remote="devices" revision="YOUR_BRANCH" />
  <project path="vendor/BRAND/DEVICE" name="YOUR_VENDOR_TREE" remote="devices" revision="YOUR_BRANCH" />
  <!-- The kernel, and the common trees if your device has them -->
</manifest>
```

A device tree that already builds on PixelOS `seventeen-qpr2` should work without renaming anything. Its product makefile is called `custom_<device>.mk`, and inherits `vendor/custom/config/common_full_phone.mk`.

## Name the maintainer

About phone can show who maintains the device. Put this into `custom_<device>.mk` of your device tree, above the line that inherits `vendor/custom`:

```make
FALTU_MAINTAINER := Your Name
```

Every build can have it, official or not. Without it, About phone has no such line.

## Build

```bash
source build/envsetup.sh
breakfast <device> user
m faltu
```

Without `user`, breakfast makes a userdebug build. The ROM is in `out/target/product/<device>/` then.

## Signing

Builds are signed with the public test keys, unless you put your own keys in `vendor/lineage-priv/keys`. Official builds use the private keys of FALTU OS, so switching between an official build and your own needs a data format.

## Credits

[PixelOS](https://github.com/PixelOS-AOSP), [LineageOS](https://github.com/LineageOS) and the [Android Open Source Project](https://source.android.com).

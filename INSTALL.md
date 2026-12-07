# Standalone installation guide

## Device and status

The tested device was an LG G8X LM-G850EMW (mh2lm) with an unlocked bootloader. The experiment used the Nura LG G8X kernel package 7.0.0-r18 and an ext4 Umbrel root filesystem on internal UFS. It did not need USB storage or a microSD card after boot.

The working development disk contains a configured Umbrel instance and saved Wi-Fi settings. A clean public installer is pending. The instructions below describe how to validate an installer when a matched, clean pair is available.

## Prepare the phone

1. Back up anything you need from Android and keep the files required to restore your ROM. Installing the standalone root filesystem to userdata replaces Android's data filesystem.
2. Connect a data-capable USB cable to your computer. Enter Fastboot and verify the detected device with Android Platform Tools.

        fastboot devices
        fastboot getvar current-slot

## Test a matched boot image and root disk

The boot ramdisk looks for the LG G8X internal userdata partition and checks its ext4 UUID before mounting it. A boot image and root filesystem from different builds will fail this check unless their UUIDs match. The ramdisk also marks the modem storage partitions read-only.

1. With a clean matched release, verify both asset checksums and follow that release's userdata installation instructions. This step erases Android userdata.
2. Ask Fastboot to load the matching boot image into RAM.

        fastboot boot umbrel-g8x-standalone-boot.img

3. Verify the initial Umbrel setup loads on local networking. Create your own Umbrel account and verify the dashboard. For a kiosk build, check the display fills the screen and the on-screen keyboard works.
4. Verify the phone can reach the dashboard over Wi-Fi after disconnecting USB. Check the filesystem size separately. The test image exposed about 16 GiB, and full-size expansion was not verified.

Permanent standalone boot was not verified. This guide ends at temporary boot validation.

## Source references

- [Nura LG G8X project](https://github.com/gauravsuman007/nura-g8x)
- [Nura kernel source and package recipe documentation](https://nura.eco/source-code/)
- [umbrelOS source and license](https://github.com/getumbrel/umbrel)

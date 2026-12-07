# LG G8X standalone UmbrelOS clean build

Download the matching files from the [public preview release](https://github.com/dpkQ/umbrel-native-lg-g8x/releases/tag/v0.1.0-preview).

Target device is the LG G8X LM-G850EMW (mh2lm). The build uses the Nura 7.0.0-r18 kernel. Keep the boot image and userdata image together. Compare their SHA-256 hashes with SHA256SUMS.

The compressed userdata file expands to a raw 16 GiB ext4 disk image. It is intended for internal userdata. Writing it replaces Android userdata and erases the existing data there. Decompress it before writing. Use a Fastboot client that can split sparse writes for the device's maximum transfer size. Confirm the exact device and partition before writing.

## Write the clean image and test boot

Back up the phone and keep a known-good Android restore package. Enter Fastboot with an unlocked bootloader and verify the phone with Fastboot Devices. Use XZ Utils or 7-Zip to extract the .xz archive and keep the resulting .ext4 filename. Writing the following image replaces all current userdata. The 64 MiB sparse transfer limit is for the USB transfer.

    fastboot devices
    fastboot -S 64M flash userdata umbrel-g8x-standalone-clean-userdata.ext4

Wait for Fastboot to report success. Then load the matching image into RAM:

    fastboot boot umbrel-g8x-standalone-boot.img

Keep the data cable connected for initial setup. The image configures a USB Ethernet interface at 169.254.237.2/16. If the laptop's USB Ethernet adapter does not acquire a link-local address, assign it 169.254.237.1 with subnet mask 255.255.0.0. Open http://169.254.237.2/ from the laptop, create a new Umbrel account, and connect to Wi-Fi from Umbrel settings. Then use the phone's Wi-Fi IP to check the dashboard without USB.

The image includes the WCN3990 Wi-Fi firmware and supplicant configuration. The guarded radio service checks that the modem storage partitions are read-only before it runs. No Wi-Fi profile or Umbrel account is preconfigured. Linux password login is locked and SSH is disabled for the initial setup.

This clean build has been checked offline. Initial USB setup, Wi-Fi association, and dashboard startup still need an on-device test with these exact files.

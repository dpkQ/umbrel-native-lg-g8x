# Standalone UmbrelOS on LG G8X

Experimental native Linux boot of umbrelOS on the LG G8X LM-G850EMW (mh2lm) using the Nura device kernel. Umbrel runs directly on the phone. This is distinct from the [Droidspaces setup](https://github.com/dpkQ/umbrel-droidspaces-lg-g8x), which runs Umbrel inside Android.

## Tested on the phone

- Temporary Fastboot boot with an Umbrel root filesystem served from a Windows laptop over USB. The laptop could open the dashboard.
- After adding the matching Wi-Fi firmware and enabling wpa_supplicant in the test environment, the phone connected to Wi-Fi.
- App Store cards loaded after the official catalog was populated. App installation was outside this test.
- Umbrel was installed onto internal userdata and booted using a standalone image. The phone displayed the Umbrel dashboard in a fullscreen browser, and touch typing and login passed.
- The installed root filesystem exposed about 16 GiB. Online expansion failed. Offline expansion and permanent boot were not verified before returning the phone to AxionOS.

## Boot approaches

The first test used Fastboot to load a boot image into RAM and USB to reach the root filesystem. It required an unlocked bootloader and did not require OTG or a microSD card. The standalone test used an internal ext4 root filesystem on userdata and a separate boot image. Replacing the Android userdata filesystem erases Android data.

This repository currently documents the experiment. A clean installer, exact source and build inputs, and a reproducible standalone installation procedure are pending. The development root filesystem was used for interactive testing and is not a release image.

See the [standalone installation guide](INSTALL.md) for the tested setup, boot checks, and known limits.

# HakiOS RAM Boot for Windows

Windows x64 launcher for temporarily booting a compatible image from RAM using
the standard `fastboot boot` command. It does not flash, unlock, or wipe the
device.

## Download

[Download the standalone Windows app](https://github.com/atmahasan/hakios-ramboot-windows/raw/refs/heads/main/HakiosRamBoot-standalone.zip)

Extract the ZIP and run `HakiosRamBoot.exe`. The app includes the .NET runtime.
You still need Android Platform-Tools (`fastboot.exe`), an unlocked bootloader,
and an image built for the exact device.

## POCO F5 status

The upstream HakiOS repository does not currently include a ready POCO F5
(marble) port or image. This launcher cannot create one; do not boot an image
built for another device.

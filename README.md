# Redmibook14-2025-OpenCore
OpenCore for Redmibook 14 2025, with an i5-12450H

## Notice
This is made for macOS Tahoe

Please see [Post-install](https://github.com/MIAMIcooler/Redmibook14-2025-OpenCore#post-install) for details 

## Downloads
1.0.9: [OpenCore](https://github.com/MIAMIcooler/Redmibook14-2025-OpenCore/releases/download/1.0.9/OC.zip) [WXe-Graphics](https://github.com/MIAMIcooler/Redmibook14-2025-OpenCore/releases/download/1.0.9/WXe-Graphics.pkg)

## What works
1. Graphics acceleration (after patching)
2. Wi-Fi and Bluetooth
3. USB-C (power and data); USB A
4. Camera (wow)

## What doesn't work
1. HDMI output (bugs out and hangs)
2. Reboot (force turn it off after 'MACH Reboot')

## Installation
1. Download macOS recovery image using macrecovery:
```
./macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000000000 -os latest download
```
2. Copy the EFI folder and com.apple.recovery.boot to the USB
3. Install macOS as you would
   **Note: reboot is broken.** YUou'll need to force it off after 'MACH Reboot'

## Post-install
The OOBE is laggy as hell because the wallpaper is animated. After the setup, change the wallpaper to a photo for stability

For graphics acceleration to work, you'll need to instal WhateverXe-Graphics (in Releases)

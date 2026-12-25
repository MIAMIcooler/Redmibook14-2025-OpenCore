# Redmibook14-2025-OpenCore
OpenCore for Redmibook 14 2025, with an i5-12450H

## Notice
This is made for macOS Tahoe

Graphics are buggy 

## Downloads
Later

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

# Installing the Nightly Build

This guide covers how to flash the Mixxx Pi nightly image to an SD card.
This image is unstable and has not been tested but contains up to date versions of Debian and Mixxx. 

## Requirements

- Raspberry Pi 3, 4, 400, or 5
- SD card (16GB or larger recommended)
- PC with SD card slot or USB SD card reader
- Image file from the [Nightly Release](https://github.com/fayaaz/mixxx-pi-gen/releases/tag/nightly)

## Download the Image

1. Go to the [Nightly Release](https://github.com/fayaaz/mixxx-pi-gen/releases/tag/nightly) page
2. Download the `mixxx-pi-*.zip` file under Assets
3. Extract the `.img` file

## Flash the SD Card

### Using Balena Etcher (Recommended)

1. Download and install [Balena Etcher](https://etcher.balena.io/)
2. Click **Flash from file** and select the `.img` file
3. Click **Select target** and choose your SD card
4. Click **Flash**

### Using `dd` (Linux/macOS)

```bash
# Identify your SD card device (e.g., /dev/sdX or /dev/diskN)
lsblk

# Flash the image (replace X with your device)
sudo dd if=mixxx-pi.img of=/dev/sdX bs=4M status=progress conv=fsync
```

## First Boot Setup

### Pi 3 - Important Fix (Older Images Only)

If using an image older than v0.9.0 on a Pi 3:

1. After flashing, open `/boot/cmdline.txt` on the SD card
2. Remove `threadirqs` from the command line
3. Save and eject

### Initial Startup

1. Insert the SD card into your Pi
2. Connect power, monitor, keyboard, and optionally ethernet
3. Power on - Mixxx should start automatically after ~60 seconds

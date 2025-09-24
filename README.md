# Lenovo Legion Y530 Hackintosh - macOS Sequoia 15.x

![macOS Version](https://img.shields.io/badge/macOS-Sequoia%2015.x-brightgreen.svg)
![OpenCore Version](https://img.shields.io/badge/OpenCore-1.0.2-blue.svg)
![License](https://img.shields.io/badge/License-MIT-purple.svg)

A fully functional Hackintosh EFI configuration for **Lenovo Legion Y530** running **macOS Sequoia 15.x** with OpenCore bootloader.

## ⚠️ Disclaimer
This EFI configuration is specifically designed for the Lenovo Legion Y530. Use at your own risk. Make sure to backup your current EFI and create a recovery USB before proceeding.

## 💻 Hardware Configuration

| Component | Model |
|-----------|--------|
| **CPU** | Intel Core i5-8300H / i7-8750H |
| **GPU** | Intel UHD Graphics 630 + NVIDIA GTX 1050/1060 (Disabled) |
| **RAM** | 8GB/16GB DDR4 2666MHz |
| **Storage** | NVMe SSD |
| **Audio** | Realtek ALC236 |
| **Ethernet** | Realtek RTL8111 |
| **WiFi/Bluetooth** | Intel AC 9560 / Broadcom BCM94352Z |
| **Trackpad** | I2C HID |

## ✅ What's Working

- [x] **macOS Sequoia 15.x** full compatibility
- [x] **Hardware acceleration** (Intel UHD 630)
- [x] **Audio** (ALC236 with combo jack auto-switching)
- [x] **WiFi & Bluetooth** (Intel/Broadcom)
- [x] **Ethernet** (Realtek RTL8111)
- [x] **USB ports** (properly mapped)
- [x] **Trackpad** (I2C with gestures)
- [x] **Keyboard** (with function keys)
- [x] **Battery indicator**
- [x] **Sleep/Wake**
- [x] **Hibernation** (mode 25)
- [x] **iServices** (iMessage, FaceTime, etc.)
- [x] **Brightness control**
- [x] **Audio jack detection**
- [x] **NumLock functionality**

## ❌ Not Working

- [ ] **NVIDIA GTX 1050/1060** (disabled for better battery life)
- [ ] **HDMI** (connected to disabled NVIDIA GPU)
- [ ] **Card Reader**

## 🔧 BIOS Configuration

### Accessing Advanced BIOS Settings
**Important**: Legion Y530 requires special key combination to access advanced BIOS settings:

1. **Power off** the laptop completely
2. **Press and hold**: `Fn + D + O`
3. **While holding**, press the power button to boot
4. **Release keys** when you see a blue box on screen
5. **Press F2** to enter BIOS with advanced options

### Required BIOS Settings

| Setting | Value | Location |
|---------|--------|----------|
| **Boot Mode** | UEFI | Boot |
| **Storage Mode** | AHCI | Configuration |
| **Secure Boot** | Disabled | Security |
| **Kernel Debug Serial Port** | Legacy UART | Advanced → Debug settings → Legacy UART |
| **Force unlock on all GPIO pads** | Enabled | Advanced → PCH-IO Configuration → Security Configuration |
| **CFG Lock (MSR_E2)** | Disabled | Advanced → Power & Performance → CPU - Power Management |
| **DVMT Pre-Allocated Memory** | 64MB | Advanced → System Agent (SA) Configuration → Graphics Configuration |

**⚠️ Critical**: The "Force unlock on all GPIO pads" setting is essential for trackpad functionality in macOS.

## 🚀 Installation Guide

### 1. Pre-Installation
1. **Backup** your current EFI partition
2. **Create** a macOS Sequoia installer USB
3. **Copy** this EFI to your USB installer's EFI partition

### 2. SMBIOS Configuration
**⚠️ Important**: You must generate your own SMBIOS values for iServices to work:

1. Use **GenSMBIOS** or similar tool
2. Generate values for **MacBookPro15,3**
3. Replace in `config.plist`:
   - SystemSerialNumber
   - MLB (Main Logic Board)
   - SystemUUID
   - ROM (use your WiFi MAC address)

### 3. Installation Process
1. **Boot** from USB installer
2. **Format** disk as APFS with GUID partition scheme
3. **Install** macOS Sequoia
4. **Copy** EFI to internal drive's EFI partition
5. **Reboot** and enjoy!

## 🔊 Audio Configuration

This EFI includes a complete audio solution using **ALCPlugFix-Swift** for combo jack functionality.

### Audio Features
- **Realtek ALC236** with layout-id 18
- **Auto-switching** between speakers and headphones
- **Microphone detection** on combo jack
- **Volume boost** for optimal levels
- **Persistent settings** across reboots

### Post-Installation Audio Setup

The ALCPlugFix-Swift is pre-configured but needs to be installed after macOS setup:

1. **Download ALCPlugFix-Swift**: https://github.com/black-dragon74/ALCPlugFix-Swift
2. **Extract** to your Downloads folder
3. **Replace** the included `custom.plist` with our optimized version:

```bash
# Navigate to ALCPlugFix-Swift folder
cd ~/Downloads/ALCPlugFix-Swift-RELEASE-1/

# Copy our optimized config
sudo cp /path/to/optimized/custom.plist /usr/local/bin/ALCPlugFix.plist
sudo chmod 644 /usr/local/bin/ALCPlugFix.plist
sudo chown root:wheel /usr/local/bin/ALCPlugFix.plist

# Run installer
sudo ./install.sh
# When prompted, enter: /usr/local/bin/ALCPlugFix.plist
```

### Audio Troubleshooting
- **Low volume**: ALCPlugFix-Swift should auto-boost volume
- **No jack detection**: Ensure `alcverbs=1` boot argument is present
- **No audio**: Check System Preferences → Sound for correct output device

## 📡 WiFi/Bluetooth Solutions

### Intel WiFi (Stock Card)
- Uses **AirportItlwm.kext** for WiFi
- Uses **IntelBluetoothFirmware.kext** for Bluetooth
- Native WiFi speed and stability

### Broadcom Upgrade (Recommended)
- **BCM94352Z** for better macOS compatibility
- Uses **AirportBrcmFixup.kext** + **BrcmPatchRAM3.kext**
- Full native WiFi and Bluetooth support

### Bluetooth Mouse Lag Fix
If experiencing Bluetooth mouse lag during WiFi downloads:

1. **Use 5GHz WiFi** when possible (eliminates 2.4GHz interference)
2. **Boot arguments** include: `brcmfx-delay=200 brcmfx-driver=0 brcmfx-aspm=0`
3. **USB port mapping** eliminates bandwidth conflicts

## 🔋 Power Management

### Hibernation Support
- **Hibernation mode 25** fully working
- **Fast wake** from sleep
- **Battery optimization** for longer usage

### Sleep/Wake Issues
If experiencing sleep/wake problems:
- Check **USB port mapping** is properly configured
- Ensure **GPRW/PTSWAK** ACPI patches are enabled
- Disable **Power Nap** in System Preferences

## 🖱️ Input Devices

### Trackpad (I2C)
- **VoodooI2C.kext** + **VoodooI2CHID.kext**
- **Multi-touch gestures** support
- **Disable VoodooPS2Trackpad** to avoid conflicts

### Keyboard
- **VoodooPS2Controller.kext** for keyboard
- **Function keys** working
- **NumLock** functionality restored

## 🔧 Troubleshooting

### Common Issues

**1. Black screen after boot**
- Check BIOS settings (especially DVMT)
- Verify boot arguments include `-igfxblt`

**2. Trackpad not working**
- Ensure "Force unlock GPIO pads" is enabled in BIOS
- Check VoodooI2C kexts are loaded

**3. Audio issues**
- Install ALCPlugFix-Swift post-installation
- Check `alcverbs=1` boot argument

**4. WiFi not working**
- For Intel: Update AirportItlwm.kext
- For Broadcom: Check AirportBrcmFixup.kext

**5. iServices not working**
- Generate unique SMBIOS values
- Check ROM value matches your WiFi MAC
- Ensure serial number is invalid on Apple's website

### Boot Arguments Explained

| Argument | Purpose |
|----------|---------|
| `keepsyms=1` | Better panic debugging |
| `alcverbs=1` | Enable ALCPlugFix compatibility |
| `brcmfx-delay=200` | Fix Bluetooth lag |
| `brcmfx-driver=0` | WiFi/Bluetooth coexistence |
| `brcmfx-aspm=0` | Disable power management conflicts |
| `dart=0` | Disable VT-d |
| `-igfxblt` | Intel graphics fixes |
| `-vi2c-force-polling` | Force I2C polling for trackpad |
| `usbcore.autosuspend=-1` | Disable USB power saving |

## 📋 Kext List

### Essential Kexts
- **Lilu.kext** - Patching engine
- **WhateverGreen.kext** - Graphics patches
- **AppleALC.kext** - Audio driver
- **VirtualSMC.kext** + plugins - Hardware monitoring

### WiFi/Bluetooth
- **AirportBrcmFixup.kext** - Broadcom WiFi
- **BrcmPatchRAM3.kext** - Broadcom Bluetooth
- **BlueToolFixup.kext** - Bluetooth compatibility

### Input
- **VoodooI2C.kext** + **VoodooI2CHID.kext** - Trackpad
- **VoodooPS2Controller.kext** - Keyboard

### USB & Power
- **USBToolBox.kext** + **USBPorts.kext** - USB mapping
- **YogaSMC.kext** - Lenovo laptop support

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📜 Credits

- **OpenCore Team** - Bootloader
- **Acidanthera** - Most kexts
- **RehabMan** - Various patches and guides
- **black-dragon74** - ALCPlugFix-Swift
- **chilledHamza** - Original Legion Y530 configuration reference
- **Hackintosh Community** - Endless support and guides

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Important Notes

1. **Generate your own SMBIOS** - Never use the included values for iServices
2. **Test thoroughly** before daily use
3. **Keep backups** of working configurations
4. **Stay updated** with OpenCore releases
5. **Respect software licenses** - Only use with legitimately purchased macOS

---

**Enjoy your Hackintosh! 🍎💻**

For support, please open an issue in this repository or visit the Hackintosh communities.
# OpenCore EFI for Lenovo ThinkPad T14 Gen 1 (Intel)

OpenCore EFI configuration for the Lenovo ThinkPad T14 Gen 1 (Intel) laptop.

---

## Hardware Specifications

- **Laptop Model**: Lenovo ThinkPad T14 Gen 1 (Intel)
- **Processor**: Intel 10th Gen Core Processor (Comet Lake)
- **Graphics**: Intel UHD Graphics (Comet Lake)
- **SMBIOS**: MacBookPro16,3

---

## Hardware Status Summary

| Feature | Status | Details / Kexts |
| :--- | :---: | :--- |
| **Graphics Acceleration** | Working | Intel UHD Graphics acceleration via `WhateverGreen.kext` |
| **Keyboard & Brightness Keys** | Working | via `VoodooPS2Controller.kext` & `BrightnessKeys.kext` |
| **Trackpad & TrackPoint** | Working | via `VoodooPS2Controller.kext` |
| **Bluetooth** | Working | via `IntelBluetoothFirmware.kext`, `IntelBTPatcher.kext` & `BlueToolFixup.kext` |
| **Wi-Fi** | Working | via `itlwm.kext` |
| **Ethernet (LAN)** | Working | via `IntelMausiEthernet.kext` |
| **Battery Indicator & Status** | Working | via `SMCBatteryManager.kext` |
| **NVMe & Storage** | Working | via `NVMeFix.kext` |
| **USB Ports** | Working | via `USBToolBox.kext` & `UTBMap.kext` |
| **Power Management & Sensors** | Working | via `VirtualSMC.kext`, `SMCProcessor.kext`, `SMCLightSensor.kext`, `SMCSuperIO.kext` & `YogaSMC.kext` |
| **SD Card Reader** | Working | via `Sinetek-rtsx.kext` |
| **Sound / Audio** | Not Working | Internal sound / speakers do not work |
| **Microphone** | Not Working | Internal microphone does not work |

> **Note**: Bluetooth, Wi-Fi, graphics acceleration, power management, trackpad/trackpoint, and all other essential hardware features work fine. Internal sound (speakers) and internal microphone are currently not working.

---

## Setup Checklist & Credits

1. **SMBIOS Credentials**:
   - Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate your own unique `SystemSerialNumber`, `SystemUUID`, and `MLB` for `MacBookPro16,3`.
   - Update `OC/config.plist` under `PlatformInfo -> Generic`.

2. **Bootloader Configuration**:
   - Configuration includes OpenCore along with `refindplus` for dual-boot environment management.

---

## EFI Structure

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
├── Microsoft/
├── OC/
│   ├── ACPI/
│   ├── Drivers/
│   ├── Kexts/
│   ├── Resources/
│   ├── Tools/
│   └── config.plist
└── refindplus/
```

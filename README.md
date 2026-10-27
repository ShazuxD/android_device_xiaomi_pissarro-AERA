# TWRP Device Configuration for Xiaomi 11i / Redmi Note 11 Pro+ 5G (pissarro)

## Device specifications

| Basic                   | Spec Sheet                                                                                                                     |
| -----------------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| CPU                     | Octa-core (2x2.5 GHz Cortex-A78 & 6x2.0 GHz Cortex-A55)                                                                        |
| Chipset                 | MediaTek MT6877 Dimensity 920 5G (6 nm)                                                                                       |
| GPU                     | Mali-G68 MC4                                                                                                                   |
| Memory                  | 6/8 GB RAM                                                                                                                     |
| Shipped Android Version | 11.0                                                                                                                           |
| Storage                 | 128 GB                                                                                                                     |
| Battery                 | Non-removable Li-Po 5160 mAh battery                                                                                           |
| Display                 | 1080 x 2400 pixels, 20:9 ratio, 6.67 inches, AMOLED, 1B colors, 120Hz, HDR10+ (~395 ppi density)                               |
| Camera (Back)(Main)     | 108 MP, f/1.89, 26mm (wide), 1/1.52", 0.7µm, PDAF                                                                                 |
| Camera (Front)          | 16 MP                                                                                                                          |

# Status
Current state of features (from [here](https://twrp.me/faq/OfficialMaintainer.html)):

### Blocking checks
- [x] Correct screen/recovery size
- [x] Working Touch, screen
- [x] Backup to internal/microSD
- [x] Restore from internal/microSD
- [x] reboot to system
- [x] ADB

### Medium checks
- [x] update.zip sideload
- [x] UI colors (red/blue inversions)
- [x] Screen goes off and on
- [x] F2FS/EXT4 Support, exFAT/NTFS where supported
- [x] all important partitions listed in mount/backup lists
- [ ] backup/restore to/from external (USB-OTG) storage (not supported by the device)
- [x] backup/restore to/from adb (https://gerrit.omnirom.org/#/c/15943/)
- [x] decrypt /data
- [x] Correct date

### Minor checks
- [x] MTP export
- [x] reboot to bootloader
- [x] reboot to recovery
- [x] poweroff
- [x] battery level
- [x] temperature
- [x] encrypted backups
- [x] input devices via USB (USB-OTG) - keyboard, mouse and disks (not supported by the device)
- [x] USB mass storage export
- [x] set brightness
- [x] vibrate
- [x] screenshot
- [x] partition SD card

# Building
```bash
source build/envsetup.sh
lunch twrp_pissarro-eng
mka bootimage -j$(nproc --all)
```

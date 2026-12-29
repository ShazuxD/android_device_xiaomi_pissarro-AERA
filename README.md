# TWRP Device Configuration for Xiaomi 11i / Redmi Note 11 Pro+ 5G (pissarro)
# AERA DEVICE Cnfiguration for Xiaomi 11i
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
- Not tested

### Blocking checks
- [ ] Correct screen/recovery size
- [ ] Working Touch, screen
- [ ] Backup to internal/microSD
- [ ] Restore from internal/microSD
- [ ] reboot to system
- [ ] ADB

### Medium checks
- [ ] update.zip sideload
- [ ] UI colors (red/blue inversions)
- [ ] Screen goes off and on
- [ ] F2FS/EXT4 Support, exFAT/NTFS where supported
- [ ] all important partitions listed in mount/backup lists
- [ ] backup/restore to/from external (USB-OTG) storage (not supported by the device)
- [ ] backup/restore to/from adb (https://gerrit.omnirom.org/#/c/15943/)
- [ ] decrypt /data
- [ ] Correct date

### Minor checks
- [ ] MTP export
- [ ] reboot to bootloader
- [ ] reboot to recovery
- [ ] poweroff
- [ ] battery level
- [ ] temperature
- [ ] encrypted backups
- [ ] input devices via USB (USB-OTG) - keyboard, mouse and disks (not supported by the device)
- [ ] USB mass storage export
- [ ] set brightness
- [ ] vibrate
- [ ] screenshot
- [ ] partition SD card

# Building
```bash
source build/envsetup.sh
lunch twrp_pissarro-bp2a-eng
mka adbd bootimage -j$(nproc --all)
```

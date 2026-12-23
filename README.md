# JioRouter AX6000 `6101` (`JIDU6101`) - 1-Click OpenWrt Auto Flasher (Windows)

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=for-the-badge)](Start_6101_Auto_Flash.bat)
[![Target](https://img.shields.io/badge/OpenWrt-25.12.6%20MT7986A-00B5E2?style=for-the-badge)](https://openwrt.org/)
[![Router Model](https://img.shields.io/badge/JioRouter-JIDU6101-0F4C81?style=for-the-badge)](#-supported-router)

Automated **1-click Windows flasher** to safely backup stock NAND partitions, unlock Root SSH, and flash **OpenWrt 25.12.6** onto **JioRouter AX6000 `JIDU6101` (`MediaTek Filogic MT7986A`)** routers without modifying the stock `ubi` slot.

---

## Supported Router

| Series | Model | SoC / Target | Default IP | Default Post-Reset WebUI Password |
| :--- | :--- | :--- | :--- | :--- |
| **JioRouter `6101`** | `JIDU6101` ONLY | MediaTek `MT7986A` (`mediatek/filogic`) | `192.168.31.1` | `Admin@2002` *(or custom password)* |

> **Critical Hardware Warning:** `JIDU6101` uses different firmware binaries from `6J01` (`JIDU6201/6401/6601/6701`) and completely different hardware from `6J11` (`Qualcomm ipq95xx`). This flasher verifies `/proc/mtd` and `/tmp/deviceModel` and automatically aborts if any non-`JIDU6101` router is detected.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| [`Start_6101_Auto_Flash.bat`](Start_6101_Auto_Flash.bat) | Master 1-click Windows launcher (auto-checks Python 3 + `requests` + `pyreadline3` + `scp.exe`) |
| [`maxshell_daddy.py`](maxshell_daddy.py) | Stock Jio WCGI JSON-RPC (`setDosPreventions`) Root SSH unlocker |
| [`flash_6101_firmware.sh`](flash_6101_firmware.sh) | On-router pre-flight check, `ubiformat /dev/mtd6` (`ubi2`), `fdt rm /signature` U-Boot env setup |
| [`plink.exe`](plink.exe) | Bundled PuTTY CLI SSH client for automated backup & flash |
| `openwrt-25.12.6-mediatek-filogic-jiorouter_ax6000-jidu6101-initramfs-factory.ubi` | Initial OpenWrt RAM boot image written to `ubi2` |
| `openwrt-25.12.6-mediatek-filogic-jiorouter_ax6000-jidu6101-squashfs-sysupgrade.bin` | Permanent OpenWrt flash image uploaded via LuCI |

---

## How the 4-Step Auto Flow Works

```mermaid
flowchart LR
    S0["Step 0/4: Check Python 3, requests, scp, SHA-256"] --> S1["Step 1/4: Unlock Root SSH via maxshell_daddy.py"]
    S1 --> S2["Step 2/4: Verify JIDU6101 + ubi2 & Backup MTDs + bootpass"]
    S2 --> S3["Step 3/4: Upload /tmp/jidu-factory.ubi & Flash ubi2 + Bootcmd"]
    S3 --> S4["Step 4/4: Boot OpenWrt 192.168.1.1 -> LuCI Sysupgrade"]
```

1. **Before running:** Reset or connect PC LAN cable to the `JIDU6101` router (`192.168.31.1`) and complete the initial router setup wizard setting the WebUI admin password to `Admin@2002` (or enter your current password when prompted).
2. Double-click **`Start_6101_Auto_Flash.bat`**.
3. Wait for automatic backup (`backups\6101_Backup_YYYYMMDD_HHMMSS\`), SHA-256 verified flash to `ubi2`, and reboot into OpenWrt (`192.168.1.1`).
4. When LuCI opens at `http://192.168.1.1/cgi-bin/luci/admin/system/flash`, log in (`root`, blank password) and flash:
   `openwrt-25.12.6-mediatek-filogic-jiorouter_ax6000-jidu6101-squashfs-sysupgrade.bin`.

---

## If Stock Firmware Is `R3.2.3+` (SSH Exploit Patched)

Stock `6101` builds **below `R3.2.3`** allow software SSH unlock via `maxshell_daddy.py`.
If your `JIDU6101` ships with **`R3.2.3` or newer**, Jio patched the `/WCGI` command injection bug. In that case:
- Connect a **3.3V USB-to-TTL UART** adapter (`TX` / `RX` / `GND` at `115200` baud) on the `JIDU6101` board.
- Interrupt U-Boot and TFTP-boot `openwrt-25.12.6-mediatek-filogic-jiorouter_ax6000-jidu6101-initramfs-kernel.bin` using `fdt rm /signature; bootm`, then run sysupgrade via LuCI.

---

## Credits

- OpenWrt & JioRouter `6101` research: `the-diy-daddy/6j01_6j11` & `wpfyorg/idu-unlock`.

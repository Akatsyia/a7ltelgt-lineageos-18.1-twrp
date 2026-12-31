# Samsung Galaxy A7 SM-A700L — LineageOS 18.1 + TWRP 3.7.0-11 (Unofficial)

Unofficial **LineageOS 18.1 (Android 11)** port and **TWRP 3.7.0-11** custom recovery for the
**Samsung Galaxy A7 2015 SM-A700L** (`a7ltelgt`, MSM8939, Korea LG U+).

> **Status:** flashed and booted on a physical SM-A700L — confirmed working and stable.
> Capacitive **Home, Back and Recents** keys work, and **LTE data** has been tested working
> (By.U in Indonesia). Use at your own risk; flashing custom software voids your warranty and
> can wipe your data.

## Device

| | |
|---|---|
| Device | Samsung Galaxy A7 (2015) |
| Model | SM-A700L |
| Codename | `a7ltelgt` |
| SoC | Qualcomm Snapdragon 615 (MSM8939) |
| ROM | LineageOS 18.1 (Android 11), UNOFFICIAL port (based on `a73g` / SM-A700H) |
| Recovery | TeamWin TWRP 3.7.0-11 (built from `twrp-11` / AOSP Android 11) |
| Build date | 2026-12-31 |

## Downloads

All release binaries are attached to the **[latest Release](../../releases/latest)**.
Documentation and checksums are in this repository.

| File | Size | Purpose |
|---|---:|---|
| `lineage-a7ltelgt-18.1-20261231.zip` | 528.5 MB | LineageOS 18.1 ROM — flash inside TWRP |
| `twrp-a7ltelgt-3.7.0-20261231.tar` | 15.0 MB | **TWRP for Odin — slot AP** (contains `recovery.img`) |
| `twrp-a7ltelgt-3.7.0-20261231.img` | 15.0 MB | TWRP raw image — Heimdall (`--RECOVERY`) |
| `twrp-a7ltelgt-stock-recovery-20261231.tar` | 13.1 MB | Stock A700L recovery — Odin AP (for restoring recovery) |
| `gapps-a11-arm-32-20261231.zip` | 184.9 MB | MindTheGapps 11.0.0, ARM 32-bit (optional) |
| `boot-a7ltelgt-20261231.img` | 7.0 MB | Boot image from the port (kernel + A700L DTB) |
| `dt-a7ltelgt-20261231.img` | 628 KB | QCDT v3 device tree blob (A700L, `a7-kor` r05/r06/r08) |
| [`sha256sums-a7ltelgt-20261231.txt`](sha256sums-a7ltelgt-20261231.txt) | 1 KB | SHA-256 checksums for all files |
| [`GUIDE-a7ltelgt-TWRP-3.7.0-20261231.txt`](GUIDE-a7ltelgt-TWRP-3.7.0-20261231.txt) | 5 KB | TWRP flashing & recovery guide |
| [`GUIDE-a7ltelgt-ROM-18.1-20261231.txt`](GUIDE-a7ltelgt-ROM-18.1-20261231.txt) | 3 KB | ROM port details & flashing guide |

> **Note:** `boot-a7ltelgt-20261231.img` is a raw boot image for verification/fastboot use — **do not**
> put it in Odin's AP slot. Only use `twrp-a7ltelgt-3.7.0-20261231.tar` in Odin AP.

### SHA-256

```
fc0ee0436d8647ae1c367b7d78006fe755ffff24046c5ff0540e35d5ce7b31d1  twrp-a7ltelgt-3.7.0-20261231.img
8a35f4608da7f28fb92339af76180173bac84acd8f1444528b2fa27fd485e6d4  twrp-a7ltelgt-3.7.0-20261231.tar
fe2f6fc2e6a45decca0bcb29beba320fa98d6c67260a991dadb15e6f77213c32  twrp-a7ltelgt-stock-recovery-20261231.tar
c726f5d7d0bd1656b69a050bb29d6c822888ba9529bba91e0d590357f7843b38  lineage-a7ltelgt-18.1-20261231.zip
8a3d4df1bdfbc5052811b23583c4295dae7290f3f816a9c5d10fbaca07776610  boot-a7ltelgt-20261231.img
7cd74f26d872a201b623db191810052f79310f19066f752961e116ba527ef42b  dt-a7ltelgt-20261231.img
61970c00265334c4b0ea70389b3f6beb827590c0ae1569473ee24cd1fda6ff42  gapps-a11-arm-32-20261231.zip
```

Verify with `sha256sum -c sha256sums-a7ltelgt-20261231.txt` (Linux) or compare with
`Get-FileHash <file> -Algorithm SHA256` (Windows PowerShell).

## Installation

### 1. Flash TWRP (Odin, Windows)

1. Power off the phone, then boot to **Download Mode**: hold **Vol Down + Home + Power**, press **Vol Up**.
2. Open **Odin** (run as Administrator), connect the phone, wait for the COM port (blue/green).
3. Put `twrp-a7ltelgt-3.7.0-20261231.tar` in the **AP** slot. Leave all other slots empty.
4. Check only **Auto Reboot** and **F. Reset Time**. Do **not** enable Re-Partition or Nand Erase.
5. Click **Start** and wait for **PASS!**.
6. Immediately boot into recovery: hold **Vol Up + Home + Power** until the TWRP logo appears.

> Because this is a Samsung device, **uncheck "Auto Reboot" in Odin** if you want to manually enter
> recovery right after flashing, so the stock recovery does not overwrite TWRP on normal boot.

Heimdall alternative (Linux):

```bash
heimdall flash --RECOVERY twrp-a7ltelgt-3.7.0-20261231.img --no-reboot
```

### 2. Flash LineageOS in TWRP

1. In TWRP: **Settings → disable "Zip signature verification"** (the ROM ZIP is modified, so the
   original signature is invalid).
2. **Backup** at least **EFS** (and Modem/Persist if listed) to microSD/OTG. Do not wipe EFS/Modem.
3. **Wipe → Format Data** (type `yes`) — recommended when coming from Android 6 stock and for clean GApps.
4. **Install** `lineage-a7ltelgt-18.1-20261231.zip`.
5. *(Optional)* **Install** `gapps-a11-arm-32-20261231.zip` (ARM 32-bit, MindTheGapps 11.0.0) before the first boot.
6. **Reboot → System**. First boot may take **5–15 minutes**.

### 3. Recovery / rollback

- Restore stock recovery: flash `twrp-a7ltelgt-stock-recovery-20261231.tar` in Odin **AP** (data/system
  are not erased).
- Full restore: flash the stock SM-A700L firmware (`A700LKLS1CRL1`) with Odin using BL/AP/CP/CSC.
- If the phone is stuck at the Samsung logo: hold **Power** 10–15 seconds to reboot/exit, then enter
  Download Mode again and restore as above.

## Notes & known limitations

- **Tested:** TWRP 3.7.0-11 (v2, with `libcryptfs_hw.so` and `vendor.qti.hardware.cryptfshw@1.0.so`
  in the ramdisk) flashes via Odin AP and boots on a physical SM-A700L; LineageOS 18.1 flashes and
  boots and is reported working and stable. Home, Back and Recents capacitive keys work.
- **Touchkey fix:** the rebuilt kernel fixes the Abov `mc96ft16xx` driver so the Back and Recents
  capacitive keys stay reliable: the firmware checksum matches the built-in firmware
  (`0x0b` / `0xB114`), a failed firmware check no longer aborts probe/input-device registration,
  the controller always runs in its power-on single-detect mode (Samsung dual-detect and runtime
  mode-change commands are disabled), I2C retry/reset handling is fixed (clean 20 ms reset pulse
  and boot delay), and key status is polled every 40 ms alongside the interrupt with per-key state
  tracking so missed interrupts or releases cannot leave the keys unresponsive or stuck. Both the
  ROM ZIP and the standalone boot image contain this fix.
- **TWRP v2 fix:** v1 failed to start because `libcryptfs_hw.so` was missing from the ramdisk
  (`system_ext` library). v2 copies `libcryptfs_hw.so` + its HIDL dependency into `/system/lib` in
  the ramdisk. All 188 ELF files resolve their `DT_NEEDED` dependencies.
- **Data encryption (FDE):** decryption was not tested and may not work (Android 11 `cryptfs_hw`
  expects a HIDL service not present in stock Android 6 A700L). If `/data` cannot be mounted, format
  it in TWRP (data will be lost).
- **Network / LTE:** LTE data was tested working with a By.U SIM in Indonesia. 3G was unreliable in
  testing; the port uses `a73g` (SM-A700H) vendor blobs, so 3G/UMTS behaviour may differ from stock
  A700L. Voice/SMS, VoLTE and other network modes were not exhaustively tested.
- **Not exhaustively tested:** camera, sensors, NFC, VoLTE, ADB/MTP, long-term stability.
- **Performance:** the hardware is from 2015 (Snapdragon 615, 2 GB RAM), so occasional lag under
  Android 11 is expected. Reducing animations, limiting background apps and keeping free storage
  helps responsiveness and battery life.
- **If the phone boots to Download/Odin mode unexpectedly** after flashing the boot image,
  re-flash `twrp-a7ltelgt-3.7.0-20261231.tar` in Odin **AP**, then reboot to system.
- Keep a copy of the SM-A700L stock firmware available as a fallback before flashing.

## Credits & license

- LineageOS, TeamWin Recovery Project (TWRP), MindTheGapps.
- Device port, TWRP build, and packaging: Akatsyia.
- Released under the MIT License — see [LICENSE](LICENSE).

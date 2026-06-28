# Fimi X8 SE 2019 — Camera Firmware Unbrick Guide

> **English** | [Italiano](#guida-in-italiano)

This guide explains how to recover (unbrick) the camera module of a **Xiaomi Fimi X8 SE (2019)** when the **Vision** and **Camera** firmware entries show **N/A** in the Fimi app, or the drone boots with blinking lights and no camera response.

The procedure was tested and confirmed working on **Windows 11** in June 2026.

---

## Symptoms

- Fimi app → Firmware version → "Vision" and/or "Camera" show **N/A**
- Drone powers on but camera is unresponsive
- Green/red lights blinking, yellow light solid

## Root cause

The camera module runs on an **Ambarella A12S** SoC. Its firmware partitions (BST, BLD, kernel, rootfs…) can become corrupted after a failed OTA update, leaving the module stuck in USB boot mode (VID `0x4255` PID `0x000A`).

---

## What you need

| # | Item | Where to get it |
|---|------|----------------|
| 1 | **Fimi X8 SE 2019 camera firmware** (`.elf` file) | [wischbgr/FimiX8-SDFG](https://github.com/wischbgr/FimiX8-SDFG) — look for `A12-A-V010SP17RTM190614R3382-CN-E-Release-*.elf` |
| 2 | **TrendVision USB-III** (DirectUSB-III.exe) | Included in TrendVision action camera toolkits; search for `DirectUSB-Setup-v2.2.28.0.exe` |
| 3 | **Zadig** (USB driver installer) | [zadig.akeo.ie](https://zadig.akeo.ie/) |
| 4 | **Ambarella libusb driver** (for 64-bit Windows) | Included in this repo → `driver/` folder |
| 5 | A USB-A to USB-micro cable | — |
| 6 | A Windows PC (tested on Windows 11) | — |

> **Note:** The `.elf` firmware file is ~50 MB. Do **not** include it in this repo — download it directly from the source above.

---

## Step-by-step guide

### Step 1 — Install TrendVision USB-III (DirectUSB)

1. Run `DirectUSB-Setup-v2.2.28.0.exe` **as Administrator**.
2. Accept defaults. It installs to `C:\Program Files (x86)\TrendVision\USB-III\`.

### Step 2 — Install the Ambarella USB driver (disable signature enforcement first)

Windows 11 blocks unsigned drivers by default. You need to temporarily disable driver signature verification:

1. Open **Start → Settings → System → Recovery → Advanced startup → Restart now**.
2. After reboot: **Troubleshoot → Advanced options → Startup Settings → Restart**.
3. Press **7** (Disable driver signature enforcement).
4. Once Windows boots, open PowerShell **as Administrator**.
5. Navigate to the `driver/` folder in this repo and run:
   ```powershell
   .\install.bat
   ```
   Confirm when prompted and wait for the driver to install.

> **Alternative (easier):** Use **Zadig** instead of `install.bat`:
> 1. Connect the camera module in download mode (see Step 4).
> 2. Open Zadig → Options → List All Devices.
> 3. Select **Ambarella USB generic class** (VID `0x4255`, PID `0x000A`).
> 4. Choose driver: **libusb-win32** → Install Driver.

### Step 3 — Install TrendVision USB-III and verify

After the driver is installed, verify it works:
```powershell
Get-PnpDevice | Where-Object { $_.HardwareID -like "*4255*" }
```
You should see the device listed as `OK`.

### Step 4 — Put the camera in download mode

The camera module must be in USB boot mode for the flash to work. The Fimi X8 SE camera typically enters this mode automatically when its firmware is corrupted — just power on the drone with USB connected.

If the camera does **not** enumerate (no `0x4255:0x000A` device appears):
1. Disconnect USB.
2. Power off the drone completely (remove battery).
3. Hold the small button on the camera module.
4. While holding, reconnect USB (or re-insert battery).

Confirm the device is visible:
```powershell
Get-PnpDevice | Where-Object { $_.HardwareID -like "*4255*" }
```

### Step 5 — Flash the firmware

Open PowerShell **as Administrator** and run (adjust the `.elf` path to where you downloaded it):

```powershell
& "C:\Program Files (x86)\TrendVision\USB-III\DirectUSB-III.exe" `
  /BD:s2lbub `
  /FP:"C:\path\to\A12-A-V010SP17RTM190614R3382-CN-E-Release-3B9EE45A9A8AE6F5FB2437641C236DE9.elf" `
  /D
```

**What to expect:**
- Tool detects device → `State is BOOT`
- DRAM init succeeds
- ELF is converted and sent (~50 MB, takes ~2 minutes)
- All partitions written:
  ```
  PART_BST:   success
  PART_BLD:   success
  PART_UPD:   success
  PART_SYS:   success
  PART_DSP:   success
  PART_ROM:   success
  PART_LNX:   success
  PART_LFS:   success
  Firmware Programming Success!
  Finish(0)...
  ```

### Step 6 — Reboot and verify

1. Disconnect USB.
2. Power off the drone.
3. Power on normally.
4. Open the Fimi app → Firmware version — **Vision** and **Camera** should now show version numbers instead of N/A.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `Found 0 AMBA device!` | Driver not installed correctly. Redo Step 2 with Zadig. |
| `BLD execute failed` | Camera not in download mode. Redo Step 4. |
| `Set interface failed(-5)` | USB interface lost — reconnect and retry. |
| `State is BOOT` (no progress) | Normal — the tool handles it automatically. |
| Tool hangs after `Wait firmware programming...` | Wait up to 3 minutes; the ELF is large. |

---

## Technical notes

- The camera SoC is **Ambarella A12S** (S2L family), hence the `/BD:s2lbub` board parameter.
- `State is BOOT` means the camera's BST+BLD are intact in flash — the tool uploads `ambhal.bin` + the stock BLD, which transitions the device to `State is LOAD`, then writes all partitions.
- The original firmware ELF is already publicly available at [wischbgr/FimiX8-SDFG](https://github.com/wischbgr/FimiX8-SDFG); credit to the community there for preserving it.

---

## Credits

- [wischbgr/FimiX8-SDFG](https://github.com/wischbgr/FimiX8-SDFG) — firmware files and original community research
- [Ambarella](https://www.ambarella.com/) — DirectUSB protocol
- [TrendVision](https://www.trendvision.net/) — DirectUSB-III tool
- [libusb](https://libusb.info/) / [Zadig](https://zadig.akeo.ie/) — USB driver tooling

---

---

## Guida in Italiano

Questa guida spiega come recuperare (unbrick) il modulo camera del **Xiaomi Fimi X8 SE (2019)** quando le voci **Vision** e **Camera** mostrano **N/A** nell'app Fimi, o il drone si avvia con luci lampeggianti e la camera non risponde.

Procedura testata e funzionante su **Windows 11** (giugno 2026).

### Sintomi

- App Fimi → Versione firmware → "Vision" e/o "Camera" mostrano **N/A**
- Il drone si accende ma la camera non risponde
- Luci verde/rossa lampeggianti, gialla fissa

### Cause

Il modulo camera usa un SoC **Ambarella A12S**. Le sue partizioni firmware possono corrompersi dopo un aggiornamento OTA fallito, lasciando il modulo bloccato in modalità boot USB (VID `0x4255` PID `0x000A`).

### Cosa serve

Vedi la tabella nella sezione inglese — i link sono gli stessi.

### Procedura

Segui gli stessi passi della sezione inglese (Step 1–6). Il comando PowerShell è identico.

### Note tecniche

- Il SoC è **Ambarella A12S** (famiglia S2L), da cui il parametro `/BD:s2lbub`.
- `State is BOOT` è normale — il tool gestisce automaticamente la sequenza di boot e flash.
- Il file `.elf` del firmware è disponibile pubblicamente su [wischbgr/FimiX8-SDFG](https://github.com/wischbgr/FimiX8-SDFG); non includerlo in questo repo per ragioni di copyright.

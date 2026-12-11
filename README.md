# Dell XPS 15 7590 — OpenCore EFI for macOS 26 (Tahoe)

A working-but-imperfect OpenCore 1.0.8 EFI for the **Dell XPS 15 7590**, tested on
**macOS 26.7.3 (build 25G342)** with the SMBIOS spoofed as `MacBookPro16,1`.
It is one person's real configuration, with the problems found along the way written
down honestly, so you can save time. It is **not** a polished or guaranteed build.

> **Use at your own risk.** Back up your disk and your current EFI before touching anything.
> Everything here comes from a single laptop. Your unit may differ.
> Not affiliated with Dell, Apple, or any of the upstream projects.

*Ringkasan singkat (Bahasa Indonesia):* EFI OpenCore untuk Dell XPS 15 7590 (macOS 26 Tahoe).
Serial, MLB, ROM, UUID dan kredensial Wi-Fi sudah dikosongkan. Wajib generate SMBIOS sendiri.
Baca bagian **Known issues** sebelum memakai, terutama soal baterai dan Thunderbolt.

## Tested hardware

| Part | Detail |
|---|---|
| Laptop | Dell XPS 15 7590 (4K Sharp IPS panel) |
| CPU | Intel Core i7-9750H |
| iGPU | Intel UHD Graphics 630 (`AAPL,ig-platform-id` = `00009b3e`) |
| dGPU | NVIDIA GTX 1650, **disabled** with `SSDT-dGPU-Off.aml` (not supported by macOS) |
| RAM / Storage | 16 GB / Micron 2400 NVMe 512 GB |
| Wi-Fi | Intel, via `itlwm` + HeliPort |
| macOS | 26.7.3 (25G342) |
| OpenCore | 1.0.8 |

## What works / what does not

Status is from this one unit. "Works" means used for a while without a known problem.

| Area | Status | Notes |
|---|---|---|
| Boot macOS | Works | Booted from a USB stick (see below). Picker is `Builtin`, timeout 0. |
| Internal 4K display | Works | Metal 3. Looks like 1920x1080 HiDPI. |
| External monitor over HDMI | Works | 2560x1440 at 100 Hz was verified. |
| Audio | Works | `AppleALC` + `SimpleHDA`, `alcid=30`. |
| Keyboard | Works | `VoodooPS2Controller`. |
| Touchpad | Works | `VoodooI2C` + `VoodooI2CHID`, needs `SSDT-XOSI.aml` and the `_OSI` to `XOSI` ACPI patch. |
| Wi-Fi | Works | **`itlwm` + HeliPort** (macOS 15+). It does not appear as a system Wi-Fi service. Add HeliPort to Login Items. `AirportItlwm` is enabled only for kernels up to 23.x. |
| Bluetooth | **Unstable** | `IntelBluetoothFirmware` + `BlueToolFixup` with `-ibtcompatbeta`. On this unit `bluetoothd` caused two kernel panics (`IOGMD: not wired for the IODMACommand`). Bluetooth was turned off. `IntelBTPatcher` is disabled (it only supports up to 24.x). |
| Battery status | Works | `SMCBatteryManager`. |
| Brightness keys | Works | `BrightnessKeys`, `SSDT-PNLF.aml`. |
| SD card reader | Included | `RealtekCardReader` + `RealtekCardReaderFriend`. Not heavily tested. |
| USB ports | Works | `USBPorts.kext` is made for this model. USB-C works as plain USB. |
| Thunderbolt / USB4 | **No** | "No drivers are loaded". There is no Thunderbolt SSDT in this EFI. |
| USB-C charger wattage | **Not readable** | The adapter always reads as 60 W with a fixed serial, whatever is plugged in. This is fake data from the emulated SMC. |
| Fan RPM | **Not readable** | `powermetrics --samplers smc` prints `Invalid key detected!` and garbage RPM. CPU die temperature does read correctly. |
| Sleep / wake | Not verified | Lid-close sleep was entered on battery. Wake behaviour was not checked. |
| dGPU (GTX 1650) | Off | Not supported by macOS. |

## Known issues you should read first

1. **Do not remove the battery.** With the battery physically removed, the EC/BIOS locked the CPU to **1500 MHz**
   even at 100% load. With the battery installed the same load ran at **2788 MHz**. macOS reported no thermal
   limit at all (`CPU_Speed_Limit = 100`, thermal level 0). The limit is in firmware, not in OpenCore or CPUFriend.
   CPUFriend's table in this EFI allows up to 4500 MHz.
2. **Power connector.** On the author's unit, intermittent AC/battery switching (seen in `pmset -g log`)
   and unexpected hard reboots happened. A loose DC jack was the most likely cause. Check yours before blaming the EFI.
3. **Thunderbolt controller has no driver**, so macOS does not manage it. Heat near the USB-C port was suspected
   on the author's unit but never measured. Disabling Thunderbolt in the BIOS is the safe thing to try first.
4. **iGPU clock and `igfxfw=2`.** `igfxfw=2` loads Apple's GuC firmware. Without it, the iGPU stayed pinned at
   350 MHz while GPU busy was 89–95% (measured with `powermetrics`). With it, the clock reached 750–850 MHz.
   After re-adding it, the author saw one episode of high heat and a self-reboot, and the cause was never identified.
   An untested alternative is the WhateverGreen `rps-control` option (`igfxrpsc=1`). It is not set here.
5. **Bluetooth panics** (see the table). Leave Bluetooth off, or remove the three Bluetooth kexts, if you see them.
6. **Spotlight and Electron apps** are heavy right after a fresh boot. Fans spin up for the first 10–30 minutes.
   This is normal and is not an overheating sign by itself (CPU die was 54–56 C in that state).

## Before you boot: you must edit `config.plist`

The shared `config.plist` has **placeholders** instead of identifiers. Generate your own:

1. Run [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (or `macserial`) for `MacBookPro16,1`.
2. In `EFI/OC/config.plist` set `PlatformInfo > Generic`: `SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`.
   `ROM` should be your real network MAC address (6 bytes). Never reuse someone else's serial.
3. In `EFI/OC/Kexts/itlwm.kext/Contents/Info.plist`, the Wi-Fi entry is `YOUR_SSID` / `YOUR_PASSWORD`.
   Edit it, or leave it as is and connect through HeliPort.

Boot arguments used: `keepsyms=1 alcid=30 -wegnoegpu agdpmod=vit9696 -cdfon igfxonln=1 -ibtcompatbeta igfxfw=2`

| Argument | Purpose |
|---|---|
| `alcid=30` | AppleALC layout for this laptop's codec. |
| `-wegnoegpu` | Tell WhateverGreen to ignore the disabled NVIDIA GPU. |
| `agdpmod=vit9696` | Avoid the black screen on unsupported discrete/hybrid setups. |
| `-cdfon` | WhateverGreen graphics option carried over from the author's earlier setup. Its exact effect on this unit was not tested. |
| `igfxonln=1` | Force all displays online. |
| `-ibtcompatbeta` | Bluetooth compatibility on new macOS (needed by `BlueToolFixup`). |
| `igfxfw=2` | Load Apple GuC firmware (see issue 4). |
| `keepsyms=1` | Keep symbols in panic logs. |

## BIOS settings

- **SATA Operation: AHCI.** This laptop shipped with `RAID On`, which hides the NVMe drive from macOS.
  Linux still boots in AHCI mode, so dual boot keeps working. If you switch the BIOS back to `RAID On`, macOS can no longer see its disk.
- Standard OpenCore requirements apply (Secure Boot off, and so on). Check the OpenCore install guide for your BIOS version.

## How it was booted

The author booted OpenCore from a **USB stick** (FAT32, `EFI/BOOT/BOOTx64.efi` plus `EFI/OC`).
Installing it to the internal EFI partition (copy `EFI/BOOT` and `EFI/OC`) should also work, but the author did not boot from it.
Do that only after the USB version boots macOS reliably. If the internal EFI partition is shared with Linux, keep a backup of the
Linux bootloader first (for example, rename the existing `BOOTx64.efi` before replacing it), so you can restore it later.

## Contents of this EFI

**ACPI** (`EFI/OC/ACPI`):

| File | Purpose |
|---|---|
| `SSDT-AWAC.aml` | Use the legacy RTC clock. |
| `SSDT-EC-USBX-LAPTOP.aml` | Fake EC and USB power properties for a laptop. |
| `SSDT-PLUG-DRTNIA.aml` | CPU power management plugin type. |
| `SSDT-PMC.aml` | Native NVRAM support on 300-series chipsets. |
| `SSDT-PNLF.aml` | Backlight control. |
| `SSDT-XOSI.aml` | Fake `_OSI` answers, needed for the I2C touchpad (with the `_OSI` to `XOSI` patch). |
| `SSDT-dGPU-Off.aml` | Power off the NVIDIA GTX 1650. |

**Kexts** (`EFI/OC/Kexts`, versions as shipped): Lilu 1.7.2, VirtualSMC 1.3.8 (with SMCProcessor, SMCBatteryManager,
SMCDellSensors), WhateverGreen 1.7.1, AppleALC 1.9.8, SimpleHDA 1.0.3, CPUFriend 1.3.0 with a custom
`CPUFriendDataProvider`, ECEnabler 1.0.6, NVMeFix 1.1.3, BrightnessKeys, VoodooPS2Controller 2.3.7,
VoodooI2C 2.9.1 with VoodooI2CHID, itlwm 2.3.0, AirportItlwm 2.3.0 (old kernels only), IntelBluetoothFirmware 2.4.0,
BlueToolFixup 2.7.2, IntelBTPatcher 2.4.0 (disabled), RealtekCardReader 0.9.8 and RealtekCardReaderFriend 1.0.5,
and `USBPorts.kext`.

**Drivers:** `OpenRuntime.efi`, `HfsPlus.efi`, `NvmExpressDxe.efi`, `ResetNvramEntry.efi`. **Tool:** `OpenShell.efi`.

**Graphics properties** on `PciRoot(0x0)/Pci(0x2,0x0)` include `AAPL,ig-platform-id 00009b3e`, `device-id 9b3e0000`,
`framebuffer-unifiedmem 00000080`, `AAPL,GfxYTile`, `enable-hdmi20`, and DPCD link-rate and backlight fixes.

**Security:** `SecureBootModel = Disabled`, `Vault = Optional`, `csr-active-config = 00000000` (SIP enabled).

## Useful checks

```bash
# real CPU clock under load (needs sudo)
sudo powermetrics --samplers cpu_power -i 2000 -n 3 | grep "CPU Average frequency"
# CPU die temperature
sudo powermetrics --samplers smc -i 2000 -n 3 | grep "CPU die"
# iGPU clock / busy
sudo powermetrics --samplers gpu_power -i 1000 -n 5
# AC / battery switching history (look for flapping)
pmset -g log | grep -E "Using (AC|Batt)" | tail
```

## Credits and licences

OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, CPUFriend, ECEnabler, NVMeFix, BrightnessKeys,
VoodooPS2, VoodooI2C, itlwm / HeliPort, IntelBluetoothFirmware and the Realtek card reader kexts are by their
respective authors, and each keeps its own licence. The binaries in this repository are believed to be upstream builds
(not independently verified), except for `config.plist`, `CPUFriendDataProvider`, `USBPorts` and the SSDTs, which are
specific to this laptop. Please get fresh upstream releases when you can.

The original material here (this README and the laptop-specific configuration) is under the [MIT licence](LICENSE).
Third-party binaries keep their own licences.

Contributions and test reports from other XPS 15 7590 owners are welcome. Please open an issue with your macOS and BIOS version.

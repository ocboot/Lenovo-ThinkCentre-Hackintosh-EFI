# Lenovo ThinkCentre — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-8-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo ThinkCentre** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo M900 Tiny** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkCentre-Hackintosh-EFI/releases/download/latest/Lenovo-M900-Tiny-EFI.7z) · [Details](https://ocboot.com/lenovo-m900-tiny-efi/) |
| **Lenovo ThinkCentre K70** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkCentre-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkCentre-K70-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkcentre-k70-efi/) |
| **Lenovo ThinkCentre M710q M910x P320 Tiny** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkCentre-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkCentre-M710q-M910x-P320-Tiny-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkcentre-m710q-m910x-p320-tiny-efi/) |
| **Lenovo ThinkCentre M720q M920q M920x NEC8** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkCentre-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkCentre-M720q-M920q-M920x-NEC8-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkcentre-m720q-m920q-m920x-nec8-efi/) |
| **Lenovo ThinkCentre M8600t** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkCentre-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkCentre-M8600t-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkcentre-m8600t-efi/) |
| **Lenovo ThinkCentre M90n-1** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkCentre-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkCentre-M90n-1-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkcentre-m90n-1-efi/) |
| **Lenovo ThinkCentre M920t** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkCentre-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkCentre-M920t-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkcentre-m920t-efi/) |
| **Lenovo ThinkCentre M930q NEC10** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkCentre-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkCentre-M930q-NEC10-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkcentre-m930q-nec10-efi/) |

## Model Notes & BIOS Settings

### Lenovo M900 Tiny

EFI for Lenovo ThinkCentre M900 Tiny Desktop (i5-6500T) running macOS Monterey.

In BIOS, make sure to set Device -> iGPU memory to 128MB, SATA Mode to AHCI, and disable Legacy Boot/CSM.

### Lenovo ThinkCentre M710q M910x P320 Tiny

For iGPU installation using a DP cable, set Primary Video to IGD and iGPU memory (DVMT Pre-Allocated) to 128MB in BIOS.

Audio: the internal speaker is too quiet / not properly supported, while the 3.5mm headphone jack and HDMI audio output work.

Both HDMI and DP outputs work. In theory, this EFI is universal across ThinkStation P320 Tiny, ThinkCentre M710q, M910x, and NEC7.

### Lenovo ThinkCentre M720q M920q M920x NEC8

Hackintosh EFI for Lenovo ThinkCentre M920x running macOS Monterey 12.4.

The Lenovo ThinkCentre Tiny M720q is a widely tested, mature Hackintosh mini PC. The NEC PC-MKM21CZG4 mini PC is essentially identical to the M720q; tested with an i7-8700 ES CPU (universal across 8th Gen iGPUs). Use a direct DP cable without adapters. The wireless card was upgraded to BCM94352Z (requires OCLP patches on macOS Ventura and newer).

Note: This EFI also supports M920q setups using HDMI-to-DVI or DP-to-DVI cables—if your monitor only has a DVI port while the M920q only has HDMI/DP, this config drives the iGPU without a black screen.

### Lenovo ThinkCentre M90n-1

Hackintosh EFI for Lenovo ThinkCentre M90n-1 mini PC.

Set iGPU memory (DVMT Pre-Allocated) to 128MB in BIOS to support 4K monitors.

No other special configuration required; overall compatibility is solid.

### Lenovo ThinkCentre M920t

EFI for Lenovo ThinkCentre M920t-N000 Desktop (i7-8700).

Includes two configs: one for dGPU setups and one for iGPU-only setups.

Notes:
- For iGPU-only with HDMI, go to BIOS -> Video Setup, set Primary Video to IGD, and set iGPU memory (DVMT Pre-Allocated) to 128MB.
- Due to the high USB port count, all USB 2.0 ports are recognized, while 3 USB 3.0 ports will not work.

### Lenovo ThinkCentre M930q NEC10

EFI for Lenovo ThinkCentre M930q-N000 Desktop (i9-10900, 10th Gen iGPU) running macOS Ventura 13.0.

Equipped with a BCM94360Z3 wireless card (Wi-Fi/BT supported). Installed via HDMI; other ports such as DP are already defined in the config but untested.

Also compatible with macOS Monterey.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-ThinkCentre-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.

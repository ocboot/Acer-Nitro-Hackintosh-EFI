# Acer Nitro — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Acer Nitro** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Acer Nitro AN515-52** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Nitro-Hackintosh-EFI/releases/download/latest/Acer-Nitro-AN515-52-EFI.7z) · [Details](https://ocboot.com/acer-nitro-an515-52-efi/) |
| **Acer Nitro AN515-55 AN517-52** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Nitro-Hackintosh-EFI/releases/download/latest/Acer-Nitro-AN515-55-AN517-52-EFI.7z) · [Details](https://ocboot.com/acer-nitro-an515-55-an517-52-efi/) |
| **Acer Nitro AN517-51 AN515-54** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Nitro-Hackintosh-EFI/releases/download/latest/Acer-Nitro-AN517-51-AN515-54-EFI.7z) · [Details](https://ocboot.com/acer-nitro-an517-51-an515-54-efi/) |

## Model Notes & BIOS Settings

### Acer Nitro AN515-52

EFI is universally compatible with Predator PH315-52, PH317-53, Nitro 5 AN515-54, AN517-51, Nitro 7 AN715-51, and Aspire 7 A715-74G (8th/9th Gen models).

To disable Secure Boot, you must first set an Administrator/Supervisor Password under BIOS Security.

Set SATA mode to AHCI.

To unlock the Advanced menu in Acer BIOS, press ctrl+s inside Advanced. If it doesn't show up, exit BIOS, re-enter, and press it again.

Supports i5-8300H & i7-8750H.

Possibly compatible:

Predator Helios 300 PH315-51

### Acer Nitro AN515-55 AN517-52

BIOS configuration is required; see the instructions in the EFI package for details.

Working: iGPU, audio, Ethernet, Wi-Fi, Bluetooth, trackpad, battery status, CPU power management.

144Hz display — do not enable HiDPI.

External display output is impossible as it is wired directly to the dGPU.

The default storage mode is RAID. Press ctrl+s in BIOS Main to reveal the hidden menu and change SATA mode to AHCI.

Suitable for variants including RTX 2060 with 144Hz panel.

INTEL VTD in BIOS must be enabled.

Supported: i5-10300H, i7-10750H, i7-10870H variants (60Hz & 144Hz).

Compatible with both AN517-52 and AN515-55.

Unsupported: i5-10200H

### Acer Nitro AN517-51 AN515-54

Compatible models:

AN515-54 AN517-51

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Acer-Nitro-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.

# Linux firmware (NVIDIA SHIELD Tablet)

These files are firmware binaries needed for some of [linux-tn8](https://github.com/JordanViknar/linux-tn8/tree/tn8-experimental)'s kernel modules to function.

The following kernel modules use those :

- `brcmfmac` (Wi-Fi)
- `hci_bcm` (Bluetooth)
- `nouveau` (GPU)

Considering the default kernel configuration currently has all modules built-in, those files would ideally be placed inside the initramfs.

> [!WARNING]
> Tested on an NVIDIA SHIELD Tablet **K1**. Might work with other models, might not.

## List of files

> [!NOTE]
> Usually renamed compared to their original filename, as to work with the mainline kernel.

| Firmware file | Used by | Hardware feature | Version | Origin ROM | Original location |
| --- | --- | --- | --- | ---| --- |
| `lib/firmware/brcm/BCM4334B0.nvidia,tn8.hcd` | `hci_bcm` | Bluetooth | `Nvidia Shield BCM43241B0 37.4MHz BT4.0 Class 1-0099` <br> `build 0101` | *Identical between the K1 images.* | `/system/etc/firmware/bcm43241.hcd` |
| `lib/firmware/brcm/brcmfmac43241b0-sdio.nvidia,tn8.bin` | `brcmfmac` | Wi-Fi | `BCM4324/2 wl0: Oct 20 2016 16:45:25 version 6.10.10.5 (r666210) FWID 01-5b7f1de3` | **NVIDIA SHIELD Tablet K1 Recovery OS Image 5.2.0** | `/system/vendor/firmware/bcm43241/fw_bcmdhd.bin` |
| `lib/firmware/brcm/brcmfmac43241b0-sdio.txt` | `brcmfmac` | Wi-Fi | *N/A* | *Identical between the K1 images.* | `/data/misc/wifi/firmware/nvram_43241.txt.US` <br> *(It's a modified version of `/system/etc/nvram_43241.txt` with `ccode=US`)* |

Any other file is from [linux-firmware](https://gitlab.com/kernel-firmware/linux-firmware).

## To-do

- Check for later/SHIELD Tablet-exclusive versions of the NVIDIA files.

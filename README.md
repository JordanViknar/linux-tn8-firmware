# Linux firmware (NVIDIA SHIELD Tablet)

> [!NOTE]
> You MIGHT find use in these files even on devices other than the NVIDIA SHIELD Tablet (for example, if you have the same Wi-Fi/Bluetooth chip).
> 
> If you decide to walk down that path, good luck. ;D

These files are firmware binaries needed for some of [linux-shieldtablet](https://github.com/JordanViknar/linux-shieldtablet/tree/tn8)'s kernel modules to function.

The following kernel modules use those :

- `brcmfmac` (Wi-Fi)
- `hci_bcm` (Bluetooth)
- `nouveau` (GPU)
- `tegra-vic` (Video Image Compositor)
- `xhci-tegra` (USB 3.0 xHCI host controller)

Considering the default kernel configuration currently has all modules built-in, those files would ideally be placed inside the initramfs.

> [!WARNING]
> Tested on an NVIDIA SHIELD Tablet **K1**. Should work with other models, might not.

## List of files

> [!NOTE]
> Usually renamed compared to their original filename, as to work with the mainline kernel.

| Firmware file | Used by | Hardware feature | Version / Build date | linux-firmware version | Origin ROM | Original location |
| --- | --- | --- | --- | --- | ---| --- |
| `lib/firmware/brcm/BCM4334B0.nvidia,shieldtablet.hcd` | `hci_bcm` | Bluetooth | `Nvidia Shield BCM43241B0 37.4MHz BT4.0 Class 1-0099` <br> `build 0101` | N/A | *Identical between the K1 images.* | `/system/etc/firmware/bcm43241.hcd` |
| `lib/firmware/brcm/brcmfmac43241b0-sdio.nvidia,shieldtablet.bin` | `brcmfmac` | Wi-Fi | `BCM4324/2 wl0: Oct 20 2016 16:45:25 version 6.10.10.5 (r666210) FWID 01-5b7f1de3` | `BCM4324/2 wl0: Sep  9 2014 10:45:13 version 6.10.197.41.200.16 (r501551) FWID 01-9b3a9b32` | **NVIDIA SHIELD Tablet K1 Recovery OS Image 5.2.0** | `/system/vendor/firmware/bcm43241/fw_bcmdhd.bin` |
| `lib/firmware/brcm/brcmfmac43241b0-sdio.txt` | `brcmfmac` | Wi-Fi | N/A | N/A | *Identical between the K1 images.* | `/data/misc/wifi/firmware/nvram_43241.txt.US` <br> *(It's a modified version of `/system/etc/nvram_43241.txt` with `ccode=US`)* |
| `lib/firmware/nvidia/tegra124/vic03_ucode.bin` | `tegra-vic` | Video Image Compositor (VIC) | *Unknown* | *Unknown* | *Identical between the K1 images.* | `/system/vendor/firmware/tegra12x/vic03_ucode.bin` |
| `lib/firmware/nvidia/tegra124/xusb.bin` | `xhci-tegra` | USB 3.0 xHCI host controller | `2015-01-09 10:10:54 UTC` | `2014-09-16 02:10:07 UTC` | **NVIDIA SHIELD Tablet K1 Recovery OS Image 5.2.0** | `/system/etc/firmware/tegra12x_xusb_firmware` <br> *(Image also has `tegra_xusb_firmware` dated `2014-05-02 02:22:50 UTC`)* |

Any other file is from [linux-firmware](https://gitlab.com/kernel-firmware/linux-firmware).

## To-do

- Check for later/SHIELD Tablet-exclusive versions of the GK20A files.

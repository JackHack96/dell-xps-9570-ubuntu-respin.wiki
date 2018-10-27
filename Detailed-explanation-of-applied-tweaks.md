This guide will give you a detailed explanation of each applied tweak in the ISO.

## Contents
1. [GRUB](#grub)
2. [Intel and nVidia cards](#intel-and-nvidia-cards)
3. [WiFi](#wifi)
4. [Power management](#power-management)

## GRUB
The first tweak applied to the ISO is the list of boot options at in the GRUB entry. The added options are the following:
```shell
acpi_rev_override=1 acpi_osi=Linux scsi_mod.use_blk_mq=1 nouveau.modeset=0 nouveau.runpm=0 mem_sleep_default=deep
```
* `acpi_rev_override=1 acpi_osi=Linux`
These two are pretty common in the Linux world, and they simply make some changes in the way ACPI works (because many laptops comes with non-standard ACPI).
* `scsi_mod.use_blk_mq=1`
This is a simple tweak to force the Linux kernel using block multi-queue mode, allowing a better usage of the NVME drive.
* `nouveau.modeset=0 nouveau.runpm=0`
These the more important, as they allow to prevent nouveau (the open source nVidia driver) from managing the nVidia card.
* `mem_sleep_default=deep`
This fixes the resume problems with the nVidia card.
## Intel and nVidia cards
After installing the official nVidia binary driver (currently version 410), the script creates a systemd service named `gpuoff`. This is a simple workaround for disabling the nVidia discrete card at boot, because PRIME is not working properly (if you have a normal Ubuntu installation, you'll notice that even if you switch using the Intel card, the nVidia one will still be on, consuming unnecessary power.
The `gpuoff` service simply issues a command at startup that power off the discrete card (that's why you'll see a red "FAILED" message on the startup log when disabling the splash screen).
## WiFi
The build script simply downloads the latest firmware available for the Atheros WiFi card from [here](https://github.com/kvalo/ath10k-firmware).
## Power management
For lowering power consumption, TLP gets automatically installed, together with powertop (a tool which lets you analyze in detail the various consumption of the system parts).
Other than that, few experimental options for the Intel card are activated:
```shell
options i915 enable_fbc=1 enable_psr=2 enable_guc=-1 disable_power_well=0 fastboot=1
```
Being experimental, they can have some impact on smoothness (especially `enable_psr=2`), but they can easily be turned off as covered by the troubleshooting page you can find in the wiki.
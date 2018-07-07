This guide will give you a detailed explanation of each applied tweak in the ISO.

## Contents
1. [GRUB](#GRUB)
2. [Intel and nVidia cards](#Intel-and-nVidia-cards)
3. [WiFi](#WiFi)
4. [Power management](#Power-management)

### GRUB
The first tweak applied to the ISO is the list of boot options at in the GRUB entry. The added options are the following:
```shell
acpi_rev_override=1 acpi_osi=Linux scsi_mod.use_blk_mq=1 nouveau.modeset=0 nouveau.runpm=0
```
The last two are the more important, as they allow to prevent nouveau (the open source nVidia driver) from managing the nVidia card. The first two instead are pretty common in the Linux world, and they simply make some changes in the way ACPI works (because many laptops comes with non-standard ACPI). The one in the middle is a simple tweak to force the Linux kernel using block multi-queue mode, allowing us to use BFQ or Kyber I/O schedulers.
### Intel and nVidia cards

### WiFi
### Power management
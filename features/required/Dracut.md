## Why dracut?
This feature installs `dracut`, a substitute for `mkinitcpio`. There are a
couple reasons why LadOS uses `dracut` over `mkinitcpio`:
- `dracut` supports unified kernel images

    Unified kernel images combine the linux kernel and initramfs into one EFI
    binary which can be loaded by a boot loader.
    This improves security since only EFI binaries can be signed by secure boot
    keys.
    However, the initramfs image cannot be signed on its own, which means it can
    be maliciously altered.
    If the initramfs image is bundled with the kernel, then the initramfs image
    can be protected with secure boot since the combined image can be signed.
    This fits perfectly with full-disk-encryption where the boot partition is
    left unencrypted, since modifying the boot binaries would result in secure
    boot preventing the system from booting.

- `dracut` has a great auto-detection system

    `dracut` automatically determines which modules to load based on your system
    and also automatically generates the kernel parameters required to boot
    your system.
    Additionally, it simplifies the `mkinitcpio` hook system by automatically
    determining which modules have to be loaded in which order.


## The Feature
The install process does the following:
- Install `dracut`
- Add the appropriate GPU drivers to dracut's configuration file
- Download and install the appropriate CPU ucode
- Disable `mkinitcpio` pacman hooks
- Install `dracut` pacman hooks and install scripts
- Generate the main kernel commandline parameters:
    * root
    * rootfstype
    * rootflags
    * add\_efi\_memmap
    * resume
    * swap\_file\_offset
    * rd.luks.name (for encrypted systems)


## Configuration
This feature requires no additional configuration or user input.
Everything is installed automatically.

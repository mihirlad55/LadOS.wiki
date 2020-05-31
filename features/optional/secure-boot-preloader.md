## The Feature
This feature installs and sets up secure boot with preloader.
A pacman hook is also installed which overrides the default rEFInd pacman hook
(executed when rEFInd is upgraded) and specifies the path to the PreLoader.efi
binary in the refind-install command, which handles installing PreLoader.


## Advantages Over secure-boot-custom or secure-boot-shim
Preloader is easier to use and doesn't require keeping track of keys.
You simply have to enroll the hash of the EFI binaries at boot.
For more info, check out Rod Smith's
[article](http://www.rodsbooks.com/efi-bootloaders/controlling-sb.html)


## Configuration
This feature has no additional configuration.


## Online Resources
- http://www.rodsbooks.com/efi-bootloaders/secureboot.html
- http://www.rodsbooks.com/efi-bootloaders/controlling-sb.html
- https://wiki.archlinux.org/index.php/Unified\_Extensible\_Firmware\_Interface/Secure\_Boot


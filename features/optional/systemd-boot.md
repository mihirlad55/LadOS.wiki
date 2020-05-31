## The Feature
This feature installs systemd-boot along with a boot entry to boot the system.
Systemd-boot is meant to be more of a backup boot loader for LadOS as rEFInd is
the main bootloader, so it is not guaranteed to be fully support other features
as rEFInd is.

For example, recovery-mode will only create a boot entry for rEFInd.


## Configuration
This feature has no additional configuration.

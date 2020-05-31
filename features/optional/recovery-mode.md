## The Feature
This feature installs a recovery partition which is essentially the archiso
which is very useful as a fallback option if your system ever breaks.
This requires close to 1GB of space to install the partition and comes with an
unconfigured LadOS repo.
If the 
[secure-boot-shim](https://github.com/mihirlad55/LadOS/wiki/secure-boot-shim)
or
[secure-boot-custom](https://github.com/mihirlad55/LadOS/wiki/secure-boot-custom)
feature was installed, the recovery mode EFI binaries will also be signed, so
it can be booted with secure boot enabled.
The feature will add a recovery mode entry to rEFInd with additional options to
boot into EFI Shell V1 or EFI Shell V2.


## Configuration
To install this feature, the recovery mode must have been built using the
make-iso.sh script and included in the LadOS iso when installing the OS.

An alternative way to build the recovery mode feature is to run the `build.sh`
script in the `build/recovery` folder and copy the
`build/recovery/work/iso/recovery` folder into `conf/recovery-mode/` folder.

TODO: add an option to the make-iso script to build just recovery mode.

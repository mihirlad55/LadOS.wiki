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
To install this feature, the recovery mode files have to be generated. 
If they are not already built and in the `conf/recovery-mode/recovery` folder,
they can be built by navigating to the `build/` folder and running
`./make-iso.sh make_recovery`.

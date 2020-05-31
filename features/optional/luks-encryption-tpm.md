## The Feature
This feature creates a new key for a LUKS encrypted root partition which is
sealed in your computer's TPM.
Additionally, a dracut module is installed which allows your computer to unseal
the TPM at boot and retreive the encryption key to unlock the root partition
automatically.
The feature also installs a service and script that automatically regenerates
a LUKS key and reseals the TPM if the boot process has been modified (i.e. by
updating the kernel).


## Is it Secure?
The TPM is designed to record hashes of various points of the boot process, if
any of the chosen hashes at the time of sealing the secret are changed (which
would be caused by a modification or alteration of the normal boot process), the
TPM will refuse to unlock and reveal the encryption key.

Windows 10 computers use the TPM for bitlocker in a similar way.


## Configuration
This feature has no additional configuration.


## Online Resources
- [dracut-luks-tpm2](https://github.com/mihirlad55/dracut-luks-tpm2)
- https://medium.com/@pawitp/full-disk-encryption-on-arch-linux-backed-by-tpm-2-0-c0892cab9704
- https://medium.com/@pawitp/the-correct-way-to-use-secure-boot-with-linux-a0421796eade

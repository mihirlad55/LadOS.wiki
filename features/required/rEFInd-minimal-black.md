## The Feature
This feature installs the rEFInd boot manager and installs the
[rEFInd-minimal-black](https://github.com/andersfischernielsen/rEFInd-minimal-black)
theme.
The feature also installs the following custom refind configuration:
- Timeout: 20 seconds
- Only use manual boot stanzas
- If scanning is enabled only scan `/EFI/{BOOT,Dell,Microsoft,systemd}`
- Hide graphics for windows and linux

In addition, an Arch Linux, Windows 10, and disabled Systemd Boot entry is
added.


## Configuration
There is no additional configuration for this feature.

The install configuration files can be found at `conf/install/`

## conf.sh
`conf.sh.sample` contains a sample configuration which should be duplicated and
renamed `conf.sh` to edit. You can edit this file to configure some default
installation settings such as the default locale, timezone, etc. to avoid
having to specify this during the installation.

[conf.sh.sample](https://github.com/mihirlad55/LadOS/blob/master/conf/install/conf.sh.sample)


## hosts
The `hosts` file can be edited to include additional entries for
the `/etc/hosts` file. The default entries included by the installation process
are:
```
localhost   127.0.0.1
::1         127.0.0.1
```
These entries should not be included.


## network.conf
The `network.conf` file can be edited to include a wpa\_supplicant formatted
configuration to be used during the installation process. For example,
```
network={
    ssid="Example WiFi"
    psk="Example Password"
}
```
can be used to connect to `Example WiFi` with `Example Password` during the
installation process.

[network.conf.sample](https://github.com/mihirlad55/LadOS/blob/master/conf/install/network.conf.sample)


## Online Resources
- [Arch Wiki - wpa\_supplicant](https://wiki.archlinux.org/index.php/wpa_supplicant)
- [wpa\_supplicant.conf man page](https://jlk.fjfi.cvut.cz/arch/manpages/man/wpa_supplicant.conf.5)

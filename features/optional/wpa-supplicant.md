## The Feature
This feature installs `wpa_supplicant` and `dhcpcd` along with existing user
configuration for a network card.
It also enables systemd services to start both `wpa_supplicant` and `dhcpcd` on
boot and connect to a network found in the configuration file.
Additionally, it adds a wpa-cli-notify script and systemd service notifies the
logged in user when a connection is established or lost.


## Configuration
The `network.conf` file can be edited to include a wpa\_supplicant formatted
configuration to be installed. For example,
```
network={
    ssid="Example WiFi"
    psk="Example Password"
}
```

[network.conf.sample](https://github.com/mihirlad55/LadOS/blob/master/conf/wpa-supplicant/network.conf.sample)


## Online Resources
- [Arch Wiki - wpa\_supplicant](https://wiki.archlinux.org/index.php/wpa_supplicant)
- [wpa\_supplicant.conf man page](https://jlk.fjfi.cvut.cz/arch/manpages/man/wpa_supplicant.conf.5)

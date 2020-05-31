# Install Configuration

You can edit `conf/install/defaults.sh` to configure some default installation
settings such as the default locale, timezone, etc. to avoid having to specify
this during the installation.

The `conf/install/hosts` file can be edited to include additional entries for
the /etc/hosts file. The default entries included by the installation process
are:
```
localhost   127.0.0.1
::1         127.0.0.1
```

The `conf/install/network.conf` file can be edited to include a wpa\_supplicant
formatted configuration to be used during the installation process.
For example,
```
network={
    ssid="Example WiFi"
    psk="Example Password"
}
```
can be used to connect to `Example WiFi` with `Example Password` during the
installation process.

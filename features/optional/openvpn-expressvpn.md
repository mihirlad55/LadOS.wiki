## The Feature
This feature installs openvpn and configures it to use ExpressVPN servers. This
feature requires an ExpressVPN account.

Note: this feature requires configuration to be installed successfully.


## Configuration
Before installing this feature, any desired ExpressVPN servers should be
downloaded from https://www.expressvpn.com/setup#manual and copied (unmodified)
to the `conf/openvpn-expressvpn/client/` folder.

In addition, a `login.conf` file in `conf/openvpn-expressvpn/client/` with the
following credential format can be created:
```
<username>
<password>
```

If this file is not created, you will be prompted for this info during the
feature install.

## The Feature
This feature installs a systemd powertop service which starts powertop on boot
and executes powertop --auto-tune to optimize power savings.

Note: This feature tends to cause USB disconnections on startup and should be
avoided in favor of TLP for auto-tunings.


## Configuration
This feature has no additional configuration.

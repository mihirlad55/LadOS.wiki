## The Feature
This feature installs a collection of custom user-level systemd services.
The following services are provided:
- **autorandr.service**: Automatically loads first detected screen layout
profile on startup.
- **battery-check-notify.service**: Monitors battery changes such as low
battery, battery full, and charger connected, and sends notifications to the
user.
- **compton.service**: Starts compton (compositor) as a service on boot
- **dunst.service**: Starts dunst (notification daemon) as a service on boot
- **nitrogen-delayed.service**: Restores desktop background image after compton
is loaded to fix any visual gitches caused by compton.
- **nitrogen.service**: Initially restores desktop background iamge on login
- **polybar.service**: Starts polybar for each monitor as a service on boot
- **redshift.service**: Starts redshift as a service on boot
- **startup-application@.service**: Template service for starting arbitrary
programs on boot. The installation starts slack, ferdi, and mailspring on boot
using this service.
- **startup.service**: Executes commands in $HOME/.startup file on login
- **suckless-notify.service**: Sends a notification if either my patched version
of dwm or st are behind suckless's master branch.
- **suckless-notify.timer**: Starts `suckless-notify.service` on login
- **update-notify.service**: Sends notification to user with the number of
system package and AUR package updates available.
- **update-notify.timer**: Starts `update-notify.service` every hour
- **xautolock.service**: Starts xautolock as a service on login
- **xbindkeys.service**: Starts xbindkeys as a service on startup


## Configuration
This feature has no additional configuration.


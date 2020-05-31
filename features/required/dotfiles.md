## The Feature
This feature clones and installs my
[dotfiles repo](https://github.com/mihirlad55/dotfiles)
which contains configuration files and scripts for various programs.
This feature also updates the name, email, and editor in the global git config
and the name and email in the doom emacs config.


## Configuration
The `conf/dotfiles/conf.sh.sample` file can be copied to `conf/dotfiles/conf.sh`
and the `CONF_FULL_NAME`, `CONF_EMAIL`, and `CONF_EDITOR` values can be set.
These values will be used to update the global git config and doom emacs config.

For example,
```
CONF_FULL_NAME="John Doe"
CONF_EMAIL="johndoe@gmail.com"
CONF_EDITOR="nvim"
```

If any of these values are not set in `conf.sh`, you will be prompted to enter
this information during the feature install.

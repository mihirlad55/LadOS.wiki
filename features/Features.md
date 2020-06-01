This repo contains two types of features: **required** and **optional**.
Required features are those that are either required to have a functional system
or those that I consider vital to defining what LadOS is. Optional features are
extra features that either improve the system in some additional way or fix a
system-specific issue.

Every feature can be installed manually from the `setup.sh` script located in
the root of the LadOS repo.
Simply launch the script and follow the on-screen menu.

```
$ ./setup.sh
-----Main Menu-----
1. Install LadOS
2. Install Required Features
3. Install Optional Features
4. Fixes
5. Scripts
6. Exit
Option:
```

Some features require extra configuration files, some require extra
configuration and can be set interactively, and some can optionally use extra
configuration while not being necessary.
Before choosing to install any features, check the wiki page of the feature to
confirm if there is any additional configuration required or any that would
simply make the installation process easier.

All the feature wiki pages can be accessed from the wiki sidebar on the right.

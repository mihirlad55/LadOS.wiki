## The Feature
This feature installs Microsoft Windows 10 fonts.
Note that the fonts are not included with LadOS and must be acquired on your
own.

There are 2 methods of installing this feature:
- Pre-compiled package:

    This way is only used if the package is found in cache or in a local pacman
    repo.
    It will simply install the packge using pacman.
    This method is mainly available as a far more efficient/faster method of
    installing the feature from a LadOS iso by pre-compiling the package using
    the second method and including the package in a local pacman repo for the
    feature to use during a full LadOS install.

- Build from scratch:

    This is the main method of installing the feature which involves compressing
    the fonts into a pacman package which can then be installed.


## Configuration
### Pre-compiled Package
If you are using the pre-compiled package method, the package will have to be
available in your pacman cache or in a pacman repo.
To test if this method will work, you can try `pacman -Ss ms-ttf-win10`.


### Build from Scratch
If you are building from scratch, you can follow these instructions adapted from
the PKGBUILD of the
[ms-ttf-win10 AUR package](https://aur.archlinux.org/cgit/aur.git/tree/PKGBUILD?h=ttf-ms-win10):

You can acquire fonts either from an installed and up-to-date Windows 10
system or the most recent install medium.

#### Using an Existing Windows 10 Installation
1. Copy the fonts from `C:\Windows\Fonts` and put them in the `conf/win10-fonts`
folder.

2. Copy the license file from
`C:\Windows\System32\Licenses\neutral\_Default\Core\license.rtf`
and put them in the `conf/win10-fonts` folder.


#### From a Windows 10 Install Medium
1. Download the Windows 10 Enterprise 90-day evaluation from
http://www.microsoft.com/en-us/evalcenter/evaluate-windows-10-enterprise

2. Extract the `sources/install.wim` file from the ISO.
The `install.wim` file is a Windows Imaging Format (wim) archive.

3. Extract the fonts from `/Windows/Fonts` and the license from
`/Windows/System32/Licenses/_Default/Core/license.rtf`
You can do this by using wimextract (wimlib package) or 7z (p7zip package).
The command below uses wimextract to extract the license and fonts.

    ```
    wimextract install.wim 1 \
    /Windows/{Fonts/"*".{ttf,ttc},System32/Licenses/neutral/"*"/"*"/license.rtf} \
    --dest-dir fonts
    ```

4. Copy the fonts and license from the extracted `fonts` folder to the
`conf/win10-fonts` folder.

Installation of wine-eac as your system wine is generally possible.

# General
After installing wine-eac as your system wine (as per distribution-specific instructions below), it is advisable to install winetricks, to run `wineboot -u` and to run `winetricks dxvk win7 hidewineexports=enable` to setup your prefix.

## Steam

You generally want to install steam using `winetricks steam`.

## EGS

You can use legendary to download and run EGS games:

https://github.com/derrod/legendary

# Instructions for various distributions
## Gentoo

These instructions are somewhat rough and will need revisions, so please keep that in mind.

1. `sudo emerge crossdev`. If you don't have a local overlay, you will need to make one. https://wiki.gentoo.org/wiki/Custom_repository
2. Run `sudo crossdev i686-w64-mingw32` to install the 32-bit mingw toolchain.
3. Run `sudo crossdev x86_64-w64-mingw32` to install the 64-bit mingw toolchain.
4. Modify `/usr/portage/app-emulation/wine-vanilla/wine-vanilla-9999.ebuild` to delete the `wine-5.9-Revert-makedep-Install-also-generated-typelib-for-in.patch` patch.
5. Run `ebuild /usr/portage/app-emulation/wine-vanilla/wine-vanilla-9999.ebuild digest` to make portage happy with the ebuild.
6. Unmask `app-emulation/wine-vanilla:9999`: `echo 'app-emulation/wine-vanilla:9999 **' | sudo tee -a /etc/portage/package.accept_keywords/wine`
7. Set `custom-cflags` use flag: `echo 'app-emulation/wine-vanilla:9999 custom-cflags' | sudo tee -a /etc/portage/package.use/wine`
8. Make the env directory in case it isn't made `sudo mkdir -p /etc/portage/env`
9. Make a env file: 
```
cat << END | sudo tee -a /etc/portage/env/wine-eac.conf
CFLAGS="-O2 -pipe -fno-stack-check"
CXXFLAGS="${CFLAGS}"

EXTRA_ECONF='--with-mingw'

# You might want to use a local git repository instead of blindly pulling from the internet
EGIT_OVERRIDE_REPO_WINE=https://github.com/Guy1524/wine.git
EGIT_OVERRIDE_BRANCH_WINE=easy-anti-cheat
END
```
10. `sudo emerge app-emulation/wine-vanilla:9999`
11. `sudo eselect wine set wine-vanilla-9999`

Note that you will need to repeat steps 5 and 6 every time the portage tree is updated and you want to rebuild wine-eac. A more permanent solution will be made in the future, but given the early state of things, this will sufficient for those who want to do testing.

### LTO

LTO is not compatible with wine-eac. If your system is using LTO, you will need to disable it for wine.
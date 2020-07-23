Here is a list of known issues:

* esync isn't compatible with wine-eac.
* Support for any Windows version other than Windows 7 is broken
* EAC breaks if Wine Exports are not hidden (WONTFIX)
* Loading EAC twice breaks things with error 32
* Old Intel CPUs (before Haswell, for example Ivy Bridge and Sandy Bridge) seem to fail due to unimplemented instructions
* Wine prefixes on NTFS are broken. (WONTFIX)
* There is no Proton build available yet.
* Building without mingw cross compiler toolchains results in broken builds. (tentatively WONTFIX)
* The tree is based on wine staging 5.5.

Unless the issue is marked WONTFIX, the issue is already known and will be fixed at some point in the future. Note that asking about them will not fix them sooner, so please be patient.
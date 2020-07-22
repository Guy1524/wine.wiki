# Installing Apex Legends in lutris

1. Use the lutris Apex Legends installer (not the Origin one):
https://lutris.net/games/apex-legends/
2. When the lutris install script finishes, launch Origin, login and fully install Apex Legends. Do *NOT* start Apex Legends.
3. Kill all wine processes.
4. Set `Runner Options` -> `Wine version` to a wine build that has EAC support, such as `lutris-eac-testing-5.5-5-x86_64`. See the lutris page for instructions on how to install it.
5. Set `Runner Options` -> `Output debugging info` to `Inherit from Environment`
6. Use winetricks to install `winhttp`. You right click on the game, select winetricks and follow the menus to install `winhttp`.
7. Now you may start Apex Legends.

# Troubleshooting

## General
Wine processes related to apex sometimes stay around when you close it. This causes problems. If you have issues with it not launching or EAC getting upset, try doing `pkill -9 -f -i '(wine|Processid|\.exe)'` to kill all apex/wine related processes. This will also kill processes from unrelated prefixes.

## Error 32
You started EAC twice on the same wineserver. Kill all wine/apex related processes and try again.

## Service start with 1053 error
Kill all wine processes (see above). Provided that everything is at the default locations from following these instructions, run `WINEPREFIX=${HOME}/Games/apex-legends ${HOME}/.local/share/lutris/runners/wine/lutris-eac-testing-5.5-5-x86_64/bin/wineboot -u`. Then try again.

## EAC screen disappearing with game window not appearing
This happens sometimes. We don't know what causes it. Kill all wine proceses and try again. Those who hit this usually get it to work after a few tries.

## Black screen
See pin for black screen issue. Alternatively, if you use the i3 WM, see this:
https://github.com/lutris/docs/blob/master/Origin.md#blank-window-with-i3-wm

## Some general origin tips can be found here
https://github.com/lutris/docs/blob/master/Origin.md
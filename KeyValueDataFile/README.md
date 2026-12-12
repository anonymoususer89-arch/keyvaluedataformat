# data.kv

Format: "name{key[value],key[value]}" (unique block "name"s, back-to-back blocks with no gaps between them).

## macOS icon
1. Open "kvIcon.png" in Preview, then copy with "Cmd+A" and "Cmd+C".
2. Pick "data.kv" in Finder and hit "Cmd+I".
3. Select the tiny top-left preview icon and paste with "Cmd+V".

## Windows icon
Windows links icons to the ".kv" extension rather than one file.
1. Turn "kvIcon.png" into "kvIcon.ico" using an icon converter or GIMP.
2. Point the "DefaultIcon" key under "HKEY_CURRENT_USER\Software\Classes\.kv" (or use File Types Manager) to the full path of "kvIcon.ico".

## Linux icon
Linux desktops map icons per file or by MIME rule.
1. Single file (GNOME Files): open **Properties** on "data.kv", click its icon, and choose "kvIcon.png".
2. All ".kv" files: add a "*.kv" MIME rule using "kvIcon.png" inside "~/.local/share/mime/packages/" and "~/.local/share/icons/", then update both caches.

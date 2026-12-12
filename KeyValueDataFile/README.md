# data.kv

Format: `name{key[value],key[value]}` (unique block `name`s, back-to-back blocks with no spaces or newlines between them).

## Add the icon on macOS
1. Open `kvIcon.png` in Preview, then press `Cmd+A` and `Cmd+C`.
2. Select `data.kv` in Finder and press `Cmd+I`.
3. Click the small icon in the top-left corner of the Info window and press `Cmd+V`.

## Add the icon on Windows
Windows assigns custom icons by file extension (`.kv`) or folder rather than pasting onto a single data file.
1. Convert `icon.png` to `icon.ico` (for example, in GIMP or an `.ico` converter).
2. Open File Types Manager (or add `DefaultIcon` under `HKEY_CURRENT_USER\Software\Classes\.kv` in Registry Editor) and set the default value to the full path of `icon.ico`.

## Add the icon on Linux
Linux desktops assign icons by MIME type or on a single file in the file manager.
1. Single file (GNOME Files / Nautilus): right-click `data.kv`, open **Properties**, click the icon preview, and pick `icon.png`.
2. All `.kv` files: register a custom MIME type for `*.kv` pointing to `icon.png` in `~/.local/share/mime/packages/` and `~/.local/share/icons/`, then refresh the MIME and icon caches.

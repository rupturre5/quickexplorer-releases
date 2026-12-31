# QuickExplorer

A file manager for Windows that looks like the Explorer of Windows 11 and, with **F9**, becomes a manager with two
panels. Free, with no licence keys and no plugins to install.

This repository holds only the program files; the source code is not public.
The "Source code" archives are added by GitHub to every release and cannot be removed; here they hold only the README, LICENSE and NOTICE.

## Download QuickExplorer 1.1.1

Click a file name to download it. Only the latest version is kept here.

| File | For | Size | SHA-256 |
|---|---|---|---|
| [QuickExplorer-Setup-1.1.1.exe](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.1.1/QuickExplorer-Setup-1.1.1.exe) | install or update | 68.9 MB | `743d341808ebfb9175b2c6a8fbea67b5f480b95a6442da1cc9c29e3650701305` |
| [QuickExplorer-1.1.1-portable.zip](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.1.1/QuickExplorer-1.1.1-portable.zip) | unpack and run, without installing; the settings stay in its folder | 24.5 MB | `a15ab4aa03f97d62f64d0aa1831ed6ee6e48760be2a09db0beb8d5720210fcc7` |

The files are not signed, so Windows may warn at the first start.

### What's new in 1.1.1

- The window always opens wholly on one screen, the one where the mouse is, so that its minimise, maximise and close buttons are in reach. Before, on small or enlarged screens it could open partly over the edge. The editor's window does the same.
- A file that appears in a folder at the very moment the folder is opened is no longer missing from the list. On a busy computer it could stay away until a refresh.
- When a transfer with a server stands still for a minute, the log says so, with the step and the file it stopped at.

### What's new in 1.1.0

- Opening and closing tabs no longer leaves memory behind, and the program needs a little less memory (about 74 MB instead of 77 MB right after the start on our test computer).
- Updates from Settings, About also work when the program is installed for all users: Windows asks for an administrator, then the new version is installed and started. "Update automatically" works there too.
- "Empty Recycle Bin" is in the right-click menu of the Recycle Bin on the left.
- The log says how long each step of the start took.

### What's new in 1.0.14

- "Properties" is in the right-click menu of the places on the left too: drives, folders and servers.
- On This PC it opens the page About of Windows' settings, and before Windows 10 the page System of the Control Panel.

### What's new in 1.0.13

- Settings, About: a button looks for a new version, downloads it, installs it and starts the program again.
- Settings, About: "Update automatically", off at first: looks after the start and once a day, and installs when you close the program. The file is installed only when its SHA-256 is the one published here.
- Both are for the program installed for your account; the portable one and the one installed for all users open the download page.

### What's new in 1.0.11

- Search: a button in the search box chooses what to look for: pictures, videos, music, documents, archives, programs or folders. It works on servers too.
- Settings, Search: hidden files, system files and OneDrive can be left out of the index, and you choose how often it is brought up to date.
- Settings, Explorer: QuickExplorer in the place of Windows Explorer, one thing at a time: folders and drives, Win+E, "Show in folder", an entry in Explorer's right-click menu, and starting with Windows. One button gives everything back.
- Folders from other programs open in a new tab or in a new window, as you choose.
- Nilesoft Shell, when it is installed, is no longer loaded into the program.

### What's new in 1.0.9

- The program and its installer no longer need the Visual C++ Redistributable: they carry what they use of it. On a
  Windows without that package, 1.0.8 and older do not start and say that `vcruntime140.dll` is missing.

### What's new in 1.0.8

- CD, DVD and ISO drives show a full bar in the usual colour with their size, no longer a red one with "0 B free".
- "Open in Terminal" is in the right-click menu only once on Windows 11.
- Without a graphics card, moving the mouse over the window takes less than half the processor time it took.
- "Show in folder" of browsers and other programs also selects the file when its folder was opened by its short name (`ADMINI~1`).

## What it does

- **Panels:** one or two, each with tabs, as details, icons or a tree; drives, network drives, phones and the Recycle Bin.
- **Files:** copy, move, rename and delete, with undo on local drives; renames many at once, compares and synchronises folders, finds duplicates.
- **Search:** finds names while you type, from an index of the drives, and texts inside files.
- **Servers:** FTP, FTPS, SFTP, SCP, NFS and S3 in the right panel, with saved sessions.
- **Archives:** ZIP, TAR and TAR.GZ open as folders; RAR, 7-Zip and GZ can be read and unpacked; ISO images open as drives.
- **Preview and editor:** pictures, texts and music, and a text editor with colours for about 30 languages.
- **Languages:** Bulgarian, Croatian, Czech, English, German, Greek, Hungarian, Polish, Romanian, Serbian, Slovak and Slovenian.

F1 in the program opens the help, with all the keys.

## License

QuickExplorer is licensed under the [Apache License 2.0](LICENSE). Copyright 2026 Alexandru Gabriel Vasile; see [NOTICE](NOTICE).

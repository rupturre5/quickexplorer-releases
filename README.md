# QuickExplorer

A file manager for Windows and Linux that looks like the Explorer of Windows 11 and, with **F9**, becomes a manager with two
panels. Free, with no licence keys and no plugins to install.

This repository holds only the program files; the source code is not public.
The "Source code" archives are added by GitHub to every release and cannot be removed; here they hold only the README, LICENSE and NOTICE.

## Download QuickExplorer 1.2.9

Click a file name to download it. Only the latest version is kept here.

### Windows

| File | For | Size | SHA-256 |
|---|---|---|---|
| [QuickExplorer-Setup-1.2.9.exe](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.2.9/QuickExplorer-Setup-1.2.9.exe) | install or update | 70.9 MB | `58afac071b4eb982742b176dead89395cd9fd1c126ae3e85a4573b5a20268023` |
| [QuickExplorer-1.2.9-portable.zip](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.2.9/QuickExplorer-1.2.9-portable.zip) | unpack and run, without installing; the settings stay in its folder | 25.1 MB | `68e2d2c015f040c38ff8327de2b488b6012565c9279baaeb9058ba2f94c24949` |

The files are not signed, so Windows may warn at the first start.

### Linux (version 1.2.3)

| File | For | Install | Size | SHA-256 |
|---|---|---|---|---|
| [quickexplorer_1.2.3_amd64.deb](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.2.9/quickexplorer_1.2.3_amd64.deb) | Debian, Ubuntu and alike | `sudo apt install ./quickexplorer_1.2.3_amd64.deb` | 29.9 MB | `1f9c1ad0d0f4ace44d4bfe4089480e3d1d7043bba30dc1b4891157bd65180e47` |
| [quickexplorer-1.2.3-1.x86_64.rpm](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.2.9/quickexplorer-1.2.3-1.x86_64.rpm) | Fedora, RHEL and alike | `sudo dnf install ./quickexplorer-1.2.3-1.x86_64.rpm` | 27.4 MB | `fa02d190cb4c417a65d3cdc7f4daf200cf82b7ae3fbeabbb48073d0f3132d6a3` |
| [QuickExplorer-1.2.3-linux-x64.tar.gz](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.2.9/QuickExplorer-1.2.3-linux-x64.tar.gz) | any other, or without an administrator | `./install.sh` in the unpacked folder (`./install.sh --uninstall` removes it) | 41.0 MB | `a4a42dddecd0abf52de50fcaef701280403ebd2eb2bbf9c78b1e5d5c6b6e333c` |

64-bit (x86-64), with glibc 2.28 or later: Debian 10, Ubuntu 18.10, RHEL 8 and newer. The packages are not signed.

Not in the version for Linux yet: playing music in the preview, dragging files to other programs, HEIC and AVIF pictures, phones and cameras as devices of their own, and the right-click commands of other programs.

Tested on Ubuntu 22.04 (GNOME) only. The .rpm was not installed on a real system yet, and Windows shares and the work as administrator (`pkexec`) were checked less than the rest.

On X11 without a graphics card (many virtual machines), the window manager of GNOME 42 keeps some memory for every redraw of any OpenGL window, so also of this one. In a Wayland session this was not seen.

### What's new in 1.2.9 (Windows)

- Transfers with servers and storages (copying, synchronising, copying between servers) keep their state in ordinary memory instead of the small memory of a thread, which now is larger too. Nobody reported a crash in 1.2.8; this is a precaution.
- Pausing, continuing and synchronising were also tested against FileZilla Server 1.13.1, over FTP and FTPS. Nothing had to be changed for it.

### What's new in 1.2.8 (Windows)

- Transfers: copying with the built-in engine can now be paused, resumed and cancelled, also to and from SFTP, SCP, FTP, NFS and S3.
- Transfers: the new list under Tools > Transfers (Ctrl+J) shows what is running, paused, finished, failed or interrupted. A transfer that was interrupted, for example because the program was closed, can be continued from there. "Clear list" removes those that are over.
- Transfers: a file that somebody changed at the destination in the meantime is not overwritten when a transfer is continued; it is reported.
- Transfers: uploads of 500 MB and more to SFTP and NFS start that file again after a pause. Copies to a phone are in the list, but cannot be continued after an interruption.
- Phones: a folder with pictures shows its first files at once, while the rest is still being read, and Large icons and Extra large icons show the pictures of the phone.
- Phones: deleting no longer reports an error for files that were in fact deleted.
- NFS: cancelling a transfer no longer disturbs the connection that shows the folders.
- The gear for the general settings is larger.

### What's new in 1.2.7 (Windows)

- Phones: folders open much faster. The contents are now read in one go instead of picture by picture: with a simulated phone and 3,000 pictures in Camera, about 1 second instead of 60. With a phone that does not support this, the files appear in the list as they are read, not only at the end.
- Phones: this works both with "Transferring files" and with "Transferring images", also when the phone is switched from one to the other while QuickExplorer is open. With "Transferring images" a phone usually shows only its picture folders.
- Phones: the details pane shows the picture that is selected. Files over 48 MB are shown with the phone's own small picture, if it has one.
- Phones: counting for Properties waits while a folder is being opened, so that it does not slow it down.
- Phones: a selection with folders in it is now copied by Windows, not by QuickCopy. QuickCopy 1.3.1 can leave out what is in a folder when files are copied at the same time, without reporting it. Files alone still go to QuickCopy, if it is installed and chosen.
- Recycle Bin: emptying it now shows a progress bar, can be stopped, and says what could not be deleted and why. It also removes the leftovers of older items, which Windows neither shows nor deletes.
- The log no longer contains the address of a phone's folder, which included the phone's serial number.

### What's new in 1.2.6 (Windows)

- Phones: Properties now works for a phone and for what is on it (right-click, Ctrl+R, or F3 on a folder). For folders and selections: where they are, the size, and how many files and folders are in them; for the phone and its storage: used space, free space and capacity. It only reads; nothing on the phone is changed.
- Counting a folder with many pictures takes a while over USB: the numbers grow in the window until it is done, and closing the window stops it.

### What's new in 1.2.5 (Windows)

- Phones: copying from a phone goes through QuickCopy, when QuickCopy 1.3.0 or later is installed and "Copy, move and delete with" in Settings > Copying is not set to the program's own engine. With an older QuickCopy, or without it, Windows copies, as before.
- Moving from a phone and copying to a phone stay with Windows: QuickCopy writes and deletes nothing on a phone.
- The built-in copy engine is the one of QuickCopy 1.3.0.

### What's new in 1.2.4 (Windows)

- Phones: a cause was repaired for which the internal storage of some phones did not open and said "The parameter is incorrect". Confirmed on a real phone.
- Phones: This PC shows how much space is free on a phone, as for drives. The phone has to be unlocked and allow access to its files.

### What's new in 1.2.3

- Photo viewer: a double-click on the picture leads back to the list, with that picture selected.
- Repaired: a picture of a server or an archive that was opened from the viewer in the Windows program and changed there can be put back again. (In 1.2.0 and 1.2.1 the change stayed on this computer.)
- Repaired: the links under Settings > About to QuickCopy, S3 Tool and QuickSearch lead to their public pages.

### What's new in 1.2.1

- The program also speaks Italian, Spanish, French and Portuguese: 16 languages in all, with the help.
- Photo viewer: the buttons at the bottom stay hidden; a small oval bar shows where they are, and they come when the mouse is on it.
- Photo viewer: a right-click opens a menu with zoom, turning, copying, moving and deleting, and Exit, which returns to the list with that picture selected.
- Repaired: the photo viewer's buttons for zooming in, zooming out and the whole picture did nothing in 1.2.0. (The keys and the wheel worked.)

### What's new in 1.2.0

- New: a photo viewer. A double-click or Enter on a picture shows it over the whole screen; the arrow keys and the mouse wheel lead through the pictures of the folder, a click zooms in where the mouse is, and Esc returns to the list with that picture selected. The keys follow FastStone Image Viewer.
- It reads JPEG, PNG, GIF, WebP (also moving ones), BMP, TIFF and ICO by itself, and HEIC and AVIF where Windows has the extension from the Microsoft Store. Turning a picture only changes the view, never the file. A picture from a server or an archive is shown alone, without the others of its folder.
- Settings has a page for it, Photos, where it can also be switched off; the help has a chapter with its keys, in all 12 languages.
- Long lists in the settings open higher, so that all their lines are seen.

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
- **Photo viewer:** pictures over the whole screen, the others of the folder one key away.
- **Preview and editor:** pictures, texts and music, and a text editor with colours for about 30 languages.
- **Languages:** Bulgarian, Croatian, Czech, English, French, German, Greek, Hungarian, Italian, Polish, Portuguese, Romanian, Serbian, Slovak, Slovenian and Spanish.

F1 in the program opens the help, with all the keys.

## License

QuickExplorer is licensed under the [Apache License 2.0](LICENSE). Copyright 2026 Alexandru Gabriel Vasile; see [NOTICE](NOTICE).

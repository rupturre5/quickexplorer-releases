# QuickExplorer

A file manager for Windows and Linux that looks like the Explorer of Windows 11 and, with **F9**, becomes a manager with two
panels. Free, with no licence keys and no plugins to install.

This repository holds only the program files; the source code is not public.
The "Source code" archives are added by GitHub to every release and cannot be removed; here they hold only the README, LICENSE and NOTICE.

## Download QuickExplorer 1.3.5

Click a file name to download it. Only the latest version is kept here.

### Windows

| File | For | Size | SHA-256 |
|---|---|---|---|
| [QuickExplorer-Setup-1.3.5.exe](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.3.5/QuickExplorer-Setup-1.3.5.exe) | install or update | 71.1 MB | `97a043fda2af2bf25a1d33609a1400fc31fe84dc3abc0048afb9419793d5bdbe` |
| [QuickExplorer-1.3.5-portable.zip](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.3.5/QuickExplorer-1.3.5-portable.zip) | unpack and run, without installing; the settings stay in its folder | 25.2 MB | `f480be583775bcd71cac4615fd6a3b95e495f9c535a3dae4bd3e75a5716a9ca0` |

The files are not signed, so Windows may warn at the first start.

### Linux

| File | For | Install | Size | SHA-256 |
|---|---|---|---|---|
| [quickexplorer_1.3.5_amd64.deb](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.3.5/quickexplorer_1.3.5_amd64.deb) | Debian, Ubuntu and alike | `sudo apt install ./quickexplorer_1.3.5_amd64.deb` | 30.2 MB | `c4d6817bc7243247f45964b1a9554265cd5f6f1d22bf52cd3ebe77d9ccd1cfd1` |
| [quickexplorer-1.3.5-1.x86_64.rpm](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.3.5/quickexplorer-1.3.5-1.x86_64.rpm) | Fedora, RHEL and alike | `sudo dnf install ./quickexplorer-1.3.5-1.x86_64.rpm` | 27.7 MB | `17b9099a4f52d0b9e93a1251dfc8f8d50de57d0ee0ae011e8ff7c3f108d79000` |
| [QuickExplorer-1.3.5-linux-x64.tar.gz](https://github.com/rupturre5/quickexplorer-releases/releases/download/v1.3.5/QuickExplorer-1.3.5-linux-x64.tar.gz) | any other, or without an administrator | `./install.sh` in the unpacked folder (`./install.sh --uninstall` removes it) | 41.3 MB | `66b9244046263d3ff746ba47d705d7aba83873d0a9e9bd2c3e85b02a76f8ee69` |

64-bit (x86-64), with glibc 2.28 or later: Debian 10, Ubuntu 18.10, RHEL 8 and newer. The packages are not signed.

For phones and cameras the packages `gvfs-backends` and `libmtp-runtime` (Debian, Ubuntu), or `gvfs-mtp` and `gvfs-gphoto2` (Fedora, RHEL), are recommended; the .deb and .rpm name them.

Not in the version for Linux yet: playing music in the preview, dragging files to other programs, HEIC and AVIF pictures, and the right-click commands of other programs.

Tested on Ubuntu 22.04 (GNOME) only. Phones were tested with a simulated one, not with a real one yet. The .rpm was not installed on a real system yet, and Windows shares and the work as administrator (`pkexec`) were checked less than the rest.

On X11 without a graphics card (many virtual machines), the window manager of GNOME 42 keeps some memory for every redraw of any OpenGL window, so also of this one. In a Wayland session this was not seen.

### What's new in 1.3.5 (Linux, since 1.3.0)

- Settings, About: a new version is downloaded, checked and installed by the program itself, and then started; until now the button only opened the download page. With the .deb or .rpm the system asks for an administrator; what `./install.sh` installed for one user needs none. "Update automatically" works too. To come from 1.3.0, install this version by hand once.
- Repaired: in 1.3.0, looking for a new version ended with an error when the public page had a newer version for Windows only.
- Very large folders stay quick (measured on Windows with 50,000 files: with all of them selected, the window is redrawn in less than a millisecond instead of about 150), and the list is sorted on several processors.
- A large folder of a share is shown while it is still being read, and so is a large folder of an S3 storage.
- A file opened from an archive or a server always goes into a new temporary folder.
- Repaired: after an update that came while the program was open, it could not ask for an administrator or open the editor until it was started again.

### What's new in 1.3.5 (Windows)

- Very large folders stay quick: with 50,000 files selected, the window is redrawn in less than a millisecond instead of about 150, and the list is sorted on several processors.
- A large folder of a share is shown while it is still being read, and so is a large folder of an S3 storage: the first files no longer wait for the last one.
- A file opened from an archive or a server always goes into a new temporary folder. Until now, what an earlier run had left there could, rarely, lead to a question whether to replace it.
- Measured with 50,000 files on a disk and on a Windows share, and 5,000 on an S3 test server.

### What's new in 1.3.3 (Windows)

- Phones: the folder Camera is read ahead as soon as the memory of the phone is open, and DCIM is shown at once. When you get to Camera, its list is often there already.
- Phones: a large folder is read one property at a time, so a picture that you open waits for one of these questions at most, and no longer for all of them.
- Transfers on this computer are written down in the list before anything is copied. Until now, one could be missing from it when the program was ended by force in the first moment, on a busy computer.
- Tested with a simulated phone with 3,000 pictures, and confirmed on a real one: the folder with the pictures opens at once.

### What's new in 1.3.0 (Linux, since 1.2.9)

- Phones: the photo viewer goes through all the pictures of a phone's folder with the arrow keys and the mouse wheel, and can copy, move and delete them there. Deleting always asks first.
- Phones: Ctrl+C, Ctrl+X and Ctrl+V work for the files of a phone in every view, for pasting in QuickExplorer. Other programs only get the names of the files.
- Phones: small pictures, and pictures that are opened, no longer wait until the phone has told the sizes and dates of a whole large folder; and a small picture that the phone did not give is asked for again.
- Small pictures in the lists may take up to 2 GB of memory; those not seen for longest leave first. Settings > View has a choice from 128 MB to 8 GB. They leave the memory 10 seconds after changing to Details or the tree.
- With two panels, changing to Details changes both of them.
- Files that are fetched for a moment lie in a temporary folder that only your user can read.

### What's new in 1.3.0 (Windows)

- Phones: new small pictures, and pictures that are opened, no longer wait until the phone has told the sizes and dates of a whole large folder. In 1.2.10 the program could seem stuck there. A picture that is opened comes before the small ones.
- Phones: what a phone is sending is read to its end when you go on to another picture, as some phones may not bear it when it is broken off; and a small picture that the phone did not give is asked for again.
- These repairs were confirmed on a real phone.
- Small pictures in the lists may take up to 2 GB of memory; those not seen for longest leave first. Settings > View has a choice from 128 MB to 8 GB. They leave the memory 10 seconds after changing to Details or the tree.
- With two panels, changing to Details changes both of them.

### What's new in 1.2.10 (Windows)

- Phones: the photo viewer goes through all the pictures of a phone's folder with the arrow keys and the mouse wheel, and can copy, move and delete them there. Deleting always asks first.
- Phones: Ctrl+C, Ctrl+X and Ctrl+V work for the files of a phone in every view. They can be pasted in QuickExplorer and in Windows Explorer; in Windows Explorer, files that were cut are only copied and stay on the phone.
- Less memory: the small pictures of Large icons and Extra large icons take at most 96 MB, and leave the memory about half a minute after these views are left.
- Tested with a simulated phone on Windows 11, not with a real one yet.

### What's new in 1.2.9 (Linux, since 1.2.3)

- Phones and cameras connected over USB are in This PC, with their free space: open, copy, move, delete, rename and create folders. A phone has to be unlocked and allow access to its files.
- Phones: a folder with thousands of pictures opens at once, because the phone is asked for the whole folder in one go: with a simulated phone and 2,000 pictures in 0.2 seconds, against 11 seconds through the desktop's own access. It works with "Transferring files" and with "Transferring images".
- Phones: the small pictures appear in Large icons and Extra large icons, and the details pane and the photo viewer show the pictures of the phone.
- Phones: while QuickExplorer shows a phone, other file managers do not; half a minute after the last use, or when something is written on the phone, it goes back to the desktop.
- Transfers: copying with the built-in engine can be paused, resumed and cancelled, also to and from SFTP, SCP, FTP, NFS, S3 and phones.
- Transfers: the new list under Tools > Transfers (Ctrl+J) shows what is running, paused, finished, failed or interrupted. What was interrupted, even by a crash or by pulling out the phone, can be continued from there. A file that somebody changed at the destination in the meantime is not overwritten.
- Recycle Bin: emptying it shows a progress bar, can be stopped, and says what could not be deleted and why.
- NFS: cancelling a transfer no longer disturbs the connection that shows the folders.
- The gear for the general settings is larger.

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

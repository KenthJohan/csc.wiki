# qtcreator


## Install on MinGW-w64 (MSYS2)
```bash
pacman -Syu
pacman -S base-devel git mercurial cvs wget p7zip
pacman -S mingw-w64-x86_64-toolchain
pacman -S mingw-w64-x86_64-qt5-static
pacman -S mingw64/mingw-w64-x86_64-qt-creator
```
If `Qt5Gui.dll` missing entry point when starting `qtcreator` reinstall msys2.


https://blog.agx.co/index.php/2017/11/09/how-to-build-static-qt-application-on-windows-even-with-qt-creator/
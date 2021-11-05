## Install on MinGW-w64 (MSYS2)
```bash
git clone https://libwebsockets.org/repo/libwebsockets
cd libwebsockets
mkdir build
cmake -G"MinGW Makefiles" .. -DCMAKE_INSTALL_PREFIX="C:\msys64\mingw64"
mingw32-make -j4
mingw32-make install
```
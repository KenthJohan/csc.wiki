# nanomsg-next-gen
https://github.com/nanomsg/nng<br>
NNG, like its predecessors nanomsg (and to some extent ZeroMQ), is a lightweight, broker-less library, offering a simple API to solve common recurring messaging problems, such as publish/subscribe, RPC-style request/reply, or service discovery. The API frees the programmer from worrying about details like connection management, retries, and other common considerations, so that they can focus on the application instead of the plumbing.
NNG is implemented in C, requiring only C99 and CMake to build. It can be built as a shared or a static library, and is readily embeddable. It is also designed to be easy to port to new platforms if your platform is not already supported.
Link with `-lnng`.

## Install on MinGW-w64 (MSYS2)
```bash
git clone https://github.com/nanomsg/nng
cd nng && mkdir build && cd build
cmake -G"MinGW Makefiles" .. -DCMAKE_INSTALL_PREFIX="C:\msys64\mingw64"
mingw32-make -j4
mingw32-make test
mingw32-make install
```
If cmake does not work try:
```bash
pacman -R cmake
pacman -S mingw-w64-x86_64-cmake
```


## QTCreator qmake
```
DEFINES += NNG_STATIC_LIB
LIBS += -Wl,-Bstatic
LIBS += -lnng
LIBS += -lws2_32 -lmswsock -ladvapi32 -lkernel32 -luser32 -lgdi32 -lwinspool -lshell32 -lole32 -loleaut32 -luuid -lcomdlg32 -ladvapi32
```
These instructions were written by @flend, and provide more detail on setting up the specific MinGW environment and what commands to run.

## Building Brogue

Building on Windows requires a Linux-like build environment: you'll need
GNU Make and a C compiler such as MinGW.

The rest of this guide assumes you have installed MinGW and the MinGW
binaries for make and gcc are in your PATH. It also assumes the
Windows command line or PowerShell are used to input commands.

Edit `config.mk` to configure the build.

### libtcod version (GRAPHICS=YES)

1. Build tcod.dll - see the instructions below
for how to build libtcod on Windows. This includes extracting SDL and
it is assumed in this guide that SDL has been extracted in the
location specified by the guide.

2. Build brogue as follows:

```
mingw32-make.exe CC=gcc C_INCLUDE_PATH="libtcod\SDL-1.2.15\include\SDL" LIBRARY_PATH="libtcod\SDL-1.2.15\lib" SDL_CONFIG="libtcod\SDL-1.2.15\bin\sdl-config"
```

(if SDL is extracted elsewhere, alter the paths above)

3. Copy tcod.dll to the bin directory:

```
cp .\libtcod\tcod.dll bin
```

4. Copy SDL.dll from the SDL extract to bin:

```
cp .\libtcod\SDL-1.2.15\bin\SDL.dll bin
```

5. Launch brogue.exe!

```
cd .\bin
brogue.exe
```

(note brogue.exe requires the DLLs in the same directory, so you must
launch from the bin directory)

## Building libtcod

### SDL 1.2 dependency

You can obtain the development library for SDL 1.2
(SDL-devel-1.2.15-mingw32.tar.gz) from
https://www.libsdl.org/download-1.2.php.

The following instructions assume that the library is unzipped in this
directory (libtcod), e.g. so that the files are within
libtcod\SDL-1.2.15

If SDL is unzipped elsewhere, alter the relevant paths. We do not
install the SDL libraries and headers, instead referring to the
relevant paths when we invoke make.

### Building tcod.dll

Build tcod.dll as follows:

```
mingw32-make.exe CC=gcc C_INCLUDE_PATH="SDL-1.2.15\include\SDL" LIBRARY_PATH="SDL-1.2.15\lib" SDL_CONFIG="SDL-1.2.15\bin\sdl-config" tcod.dll
```
**Prerequisites (alternative versions may work)**
- Development environment:
  - OSX 10.10.3
- OSX and iOS platforms:
  - XCode 6.3.1 (clang 3.6)
  - [Command-line tools](https://developer.apple.com/downloads)
- Android platform:
  - [NDK r10e](https://developer.android.com/tools/sdk/ndk) (GCC 4.9)
  - [SDK Tools r24.2.0](http://developer.android.com/tools/sdk/tools-notes.html), with SDK Platform 16
- Emscripten platform:
  - [1.33.0](https://github.com/kripken/emscripten/tree/1.33.0) built [manually](https://kripken.github.io/emscripten-site/docs/building_from_source/building_emscripten_from_source_on_mac_os_x.html)  
- Windows (mxe) platform:
  - [boot2docker 1.7.0](http://boot2docker.io)

**Starting point**
- Android: define the `NDK_PATH` variable, e.g.  
    `export NDK_PATH=~/DEV/android-ndk`
- Emscripten: define the `EMSCRIPTEN_PATH` variable, e.g.  
    `export EMSCRIPTEN_PATH=~/DEV/emscripten`  
- Windows (mxe): launch [the docker container](https://github.com/thewtex/cross-compilers/tree/master/windows-x86) with a volume mounted under `/root`, e.g.  
  `run --rm -it -v ~/DEV:/root/DEV:rw thewtex/cross-compiler-windows-x86`

1) Download and unpack Boost 1.58:  
```
cd chronotext-boost
source setup.sh
```

2) Build for the relevant platforms:
```
./build-osx.sh
./build-ios.sh
./build-android.sh
./build-emscripten.sh
./build-mxe.sh
``` 

**Notes:**
- The following static libs are built by default (packaged by platform, in the `dist` folder):
  - `system`
  - `filesystem`
  - `iostreams`
- Edit any of the `build-*.sh` files in order to add/remove libs.
- Windows (mxe): add a couple of critical packages to [the docker container](https://github.com/thewtex/cross-compilers/tree/master/windows-x86) (which only includes `gcc`):
  - `make zlib`
  - `make bzip2`
**Prerequisites (alternative versions may work)**
- Development environment:
  - OSX 10.10.3
- OSX and iOS targets:
  - XCode 6.3.1 (clang 3.6)
  - [Command-line tools](https://developer.apple.com/downloads)
- Android target:
  - [NDK r10e](https://developer.android.com/tools/sdk/ndk) (GCC 4.9)
  - [SDK Tools r24.2.0](http://developer.android.com/tools/sdk/tools-notes.html), with SDK Platform 16
- Emscripten target:
  - [1.32](https://kripken.github.io/emscripten-site/docs/building_from_source/building_emscripten_from_source_on_mac_os_x.html)  

***Starting point***
- Pick a branch:
  - [1.53](../tree/1.53)
  - [1.55](../tree/1.55)
  - [1.58](../tree/1.58)
- Android: define the `NDK_PATH` variable, e.g.  
    `export NDK_PATH=~/DEV/android-ndk`
- Emscripten: define the `EMSCRIPTEN_PATH` variable, e.g.  
    `export EMSCRIPTEN_PATH=~/DEV/emscripten`

1) Download, unpack (and patch, if necessary) Boost:  
`./setup.sh`

2) Build for the target of your choice:  
- `./build-macosx.sh`  
- `./build-ios.sh`  
- `./build-android.sh`  
- `./build-emscripten.sh`  

**Notes:**
- The following static libs are built by default (in the `lib` folder):
  - `system`
  - `filesystem`
  - `iostreams`
- Edit any of the `build-*.sh` files in order to add/remove libs.

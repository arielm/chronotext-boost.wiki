**Pre-requisites:**
- OSX 10.10.3 (other versions may work.)
  - It should be relatively straightforward to adapt to Linux platforms...
- OSX and iOS:
  - XCode 6.3.1 (other versions may work.)
  - [Command Line Tools](https://developer.apple.com/downloads) for your OSX + XCode pair.
- Android:
  - [NDK r10e](https://developer.android.com/tools/sdk/ndk) (any version supporting GCC 4.9 should work.)
  - [SDK Tools r24.2.0](http://developer.android.com/tools/sdk/tools-notes.html), with SDK Platform 16 (other versions may work.)
  - Define the `NDK_PATH` variable, e.g.  
    `export NDK_PATH=~/DEV/android-ndk`
- Emscripten:
  - [1.32](https://kripken.github.io/emscripten-site/docs/building_from_source/building_emscripten_from_source_on_mac_os_x.html) (other versions may work.)
  - Define the `EMSCRIPTEN_PATH` variable, e.g.  
    `export EMSCRIPTEN_PATH=~/DEV/emscripten`  

**Starting point**
- Pick a branch:
  - [1.53](../tree/1.53)
  - [1.55](../tree/1.55)
  - [1.58](../tree/1.58)

1) Download, unpack and patch (if necessary) Boost:  
`./setup.sh`

2) Build for the platform of your choice:  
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

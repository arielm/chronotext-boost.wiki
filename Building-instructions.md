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
  - [1.32.0](https://github.com/kripken/emscripten/tree/1.32.0) built [manually](https://kripken.github.io/emscripten-site/docs/building_from_source/building_emscripten_from_source_on_mac_os_x.html)  

**Starting point**
- Pick a branch:
  - [1.53](../tree/1.53)
  - [1.55](../tree/1.55)
  - [1.58](../tree/1.58)
- Android: define the `NDK_ROOT` variable, e.g.  
    `export NDK_ROOT=~/DEV/android-ndk`
- Emscripten: define the `EMSCRIPTEN_ROOT` variable, e.g.  
    `export EMSCRIPTEN_ROOT=~/DEV/emscripten`  

1) Download and unpack Boost:  
```
cd chronotext-boost
./setup.sh
```

2) Build for the relevant platforms:
```
./build-osx.sh
./build-ios.sh
./build-android.sh
./build-emscripten.sh
``` 

**Notes:**
- The following static libs are built by default (in the `lib/*` folder):
  - `system`
  - `filesystem`
  - `iostreams`
- Edit any of the `build-*.sh` files in order to add/remove libs.

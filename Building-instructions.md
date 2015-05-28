**Pre-requisites:**
- OSX 10.10.3 (other versions may work)
- OSX and iOS:
  - XCode 6.1.1 (other versions may work)
  - *Command Line Tools* for your OSX + XCode pair.
- Android:
  - [NDK r10e](https://developer.android.com/tools/sdk/ndk) (any version supporting GCC 4.9 should work)
  - [SDK Tools r24.2.0](http://developer.android.com/tools/sdk/tools-notes.html), with SDK Platform 16 (other versions may work)
- Emscripten:
  - [1.32](https://kripken.github.io/emscripten-site/docs/building_from_source/building_emscripten_from_source_on_mac_os_x.html) (other versions may work)

**Starting point**
- Pick a branch:
  - [1.53](https://github.com/arielm/chronotext-boost/tree/1.53)
  - [1.55](https://github.com/arielm/chronotext-boost/tree/1.55)
  - [1.58](https://github.com/arielm/chronotext-boost/tree/1.58)

1) Download, unpack and patch boost:  
`./init.sh`

2) Build for the platform of your choice:  
- `./build-macosx.sh`  
- `./build-ios.sh`  
- `./build-android.sh`  
- `./build-emscripten.sh`  

**Notes:**
- The following static libs are built by default (in the `boost\stage` folder):
  - `system`
  - `filesystem`
  - `iostreams`
- Edit any of the `build-*.sh` files in order to add/remove libs, etc.
- Be sure to use the *local* `boost` folder when *including* (because of the patches that may have been applied to headers...)
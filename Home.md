**Topics**
- [Building instructions](https://github.com/arielm/chronotext-boost/wiki/Building-instructions)
- [Basic code sample](https://github.com/arielm/chronotext-boost/wiki/Basic-code-sample)

**Reference**
- [Boost: Getting Started on Unix Variants](http://www.boost.org/doc/libs/1_58_0/more/getting_started/unix-variants.html)
- [Cinder & the Boost Libraries](http://libcinder.org/docs/dev/_cinder_boost.html)
- [MysticTreeGames / Boost-for-Android](https://github.com/MysticTreeGames/Boost-for-Android)
- [crystax / android-platform-ndk](https://github.com/crystax/android-platform-ndk/blob/master/build/tools/build-boost.sh)
- [Using Boost Build with Emscripten](http://border-town.com/blog.php?id=2013-08-11_23_45_43)
- [Initial post on emscripten-discuss](https://groups.google.com/forum/#!topic/emscripten-discuss/7934m6EY3Bk)

**Notes**
- The patches applied to [1.53](https://github.com/arielm/chronotext-boost/tree/1.53) and [1.55](https://github.com/arielm/chronotext-boost/tree/1.55) are from the [Boost-for-Android](https://github.com/MysticTreeGames/Boost-for-Android/tree/master/patches) repository.
  - However, the [following defines](https://github.com/MysticTreeGames/Boost-for-Android/blob/master/patches/boost-1_55_0/boost-1_55_0.patch#L51-58) are not declared:
    - `_REENTRANT` and `_GLIBCXX__PTHREADS`: it is *apparently* enough to declare them *upfront* (i.e. [when building](https://github.com/arielm/chronotext-boost/blob/1.55/configs/android.jam#L40-41).)
    - `BOOST_ASIO_DISABLE_STD_ATOMIC`: the issue *should* be solved when building using NDK r10e, GCC 4.9 and android-16.
  - TODO: verify further (e.g. via [issue 42735](https://code.google.com/p/android/issues/detail?id=42735).)
- The patches (pre)applied to [1.58](https://github.com/arielm/chronotext-boost/tree/1.58) are from [Crystax](https://github.com/crystax/android-vendor-boost-1-58-0).
  - TODO: test further.
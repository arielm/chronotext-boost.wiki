**Topics**
- [Building instructions](https://github.com/arielm/chronotext-boost/wiki/Building-instructions)
- [Basic code sample](https://github.com/arielm/chronotext-boost/wiki/Basic-code-sample)

**Reference**
- [Getting Started on Unix Variants](http://www.boost.org/doc/libs/1_58_0/more/getting_started/unix-variants.html)
- [Cinder & the Boost Libraries](http://libcinder.org/docs/dev/_cinder_boost.html)
- [MysticTreeGames / Boost-for-Android](https://github.com/MysticTreeGames/Boost-for-Android)
- [Using Boost Build with Emscripten](http://border-town.com/blog.php?id=2013-08-11_23_45_43)
- [Post on emscripten-discuss](https://groups.google.com/forum/#!topic/emscripten-discuss/7934m6EY3Bk)

**Notes**
- The *patches* currently applied to 1.53 and 1.55 are from the [Boost-for-Android](https://github.com/MysticTreeGames/Boost-for-Android/tree/master/patches) repository.
- However, this [sub-patch](https://github.com/MysticTreeGames/Boost-for-Android/blob/master/patches/boost-1_55_0/boost-1_55_0.patch#L51-58) is not applied for the following reasons (to be confirmed):
  - `_REENTRANT` and `_GLIBCXX__PTHREADS` defines: it is apparently *enough* to declare them *upfront* (i.e. [when building](https://github.com/arielm/chronotext-boost/blob/master/configs/android.jam#L45-46).)
  - `BOOST_ASIO_DISABLE_STD_ATOMIC` define: the issue should be solved when building using NDK r10e, GCC 4.9 and android-16.
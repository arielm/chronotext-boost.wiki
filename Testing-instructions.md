**Prerequisites:**
- iOS: device connected and accessible via [`ios-deploy`](https://github.com/phonegap/ios-deploy)
- Android: device connected and accessible via [`adb`](http://developer.android.com/tools/help/adb.html)
- Emscripten: [`node`](https://nodejs.org) accessible from the command-line
- Windows (mxe): [this docker container](https://github.com/thewtex/cross-compilers/tree/master/windows-x86) accessible via [boot2docker](http://boot2docker.io)

**Starting point:**
- Boost:
  - [Building instructions](https://github.com/arielm/chronotext-boost/wiki/Building-instructions)
  - Define the `BOOST_PATH` variable, e.g.  
    `export BOOST_PATH=~/DEV/chronotext-boost`
- GoogleTest:
  - [Building instructions](https://github.com/arielm/chronotext-gtest/wiki/Building-instructions)
  - Define the `GTEST_PATH` variable, e.g.  
    `export GTEST_PATH=~/DEV/chronotext-gtest`

Build and run [TestBoost.cpp](../blob/master/test/TestBoost.cpp) on the relevant platforms:
```
cd test

$RUN_TEST -DPLATFORM=osx
$RUN_TEST -DPLATFORM=ios
$RUN_TEST -DPLATFORM=android
$RUN_TEST -DPLATFORM=emscripten
$RUN_TEST -DPLATFORM=mxe
```

Expected output:
```
[==========] Running 4 tests from 1 test case.
[----------] Global test environment set-up.
[----------] 4 tests from TestBoost
[ RUN      ] TestBoost.TestIEquals
[       OK ] TestBoost.TestIEquals (0 ms)
[ RUN      ] TestBoost.TestLexicalCast
[       OK ] TestBoost.TestLexicalCast (0 ms)
[ RUN      ] TestBoost.TestFileSystem
[       OK ] TestBoost.TestFileSystem (0 ms)
[ RUN      ] TestBoost.TestFilteringStream
[       OK ] TestBoost.TestFilteringStream (0 ms)
[----------] 4 tests from TestBoost (0 ms total)

[----------] Global test environment tear-down
[==========] 4 tests from 1 test case ran. (0 ms total)
[  PASSED  ] 4 tests.
```

**Notes:**
- A platform-agnostic [CMakeLists.txt](../blob/master/test/CMakeLists.txt) is used, together with [CTestConfig.cmake](../blob/master/test/CTestConfig.cmake)
- `$RUN_TEST` is a shortcut to `"ctest -S $GTEST_PATH/cmake/run.cmake -VV"`
  - It invokes this [CTest script](https://github.com/arielm/chronotext-gtest/blob/master/cmake/run.cmake)
  - Pass `-V` instead of `-VV` in order to reduce verbosity
**Pre-requisites:**
- OSX 10.10.3 (other versions may work.)
- OSX:
  - XCode 6.1.1 (other versions may work.)
  - *Command Line Tools* for your OSX + XCode pair.
- Emscripten:
  - [1.32](https://kripken.github.io/emscripten-site/docs/building_from_source/building_emscripten_from_source_on_mac_os_x.html) (other versions may work.)

1) Download [hello_boost.cpp](https://gist.github.com/arielm/235df15019da46df5495)

2) Define the `BOOST_PATH` variable, e.g.
```
export BOOST_PATH=~/Documents/chronotext-boost/boost_1_53_0
```

**OSX**
```
xcrun clang++ hello_boost.cpp -v -std=c++11 -stdlib=libc++ -I${BOOST_PATH} -L${BOOST_PATH}/stage/macosx/lib -lboost_system -lboost_filesystem -lboost_iostreams
./a.out
```

**Emscripten**
```
emcc hello_boost.cpp -v -Wno-warn-absolute-paths -std=c++11 -I${BOOST_PATH} -L${BOOST_PATH}/stage/emscripten/lib -lboost_system -lboost_filesystem -lboost_iostreams
node a.out.js
```

Expected output:
```
12345
/Users/arielm/Documents/bar.jpg
16
ABC | 12
123.456
99
16
N5boost9iostreams18basic_array_sourceIcEE
0x508a28, 0x508a38 | 16
```
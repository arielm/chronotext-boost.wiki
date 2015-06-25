**Prerequisites**
- Emscripten: [`node`](https://nodejs.org) accessible from the command-line

**Starting point**
- [Building instructions](https://github.com/arielm/chronotext-boost/wiki/Building-instructions)
- Define the `BOOST_PATH` variable, e.g.  
`export BOOST_PATH=~/DEV/chronotext-boost`

Build and run [HelloBoost.cpp](../blob/master/samples/HelloBoost.cpp) on the relevant platforms:
```
cd samples

./run-osx.sh
./run-emscripten.sh
./run-mxe.sh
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

**Notes**
- Check the [testing instructions](https://github.com/arielm/chronotext-boost/wiki/Testing-instructions) for a more advanced example:
  - Based on CMake and GoogleTest.
  - Running on Android and iOS devices.

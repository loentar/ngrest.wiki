This is HOWTO build ngrest from source code without using ngrest installer.

## Install dependencies 

To build ngrest you must have git, CMake and GCC installed. To install it:

```
sudo apt-get install git cmake g++
```

## Clone source code

```
mkdir -p ~/install/ngrest
cd ~/install/ngrest
https://github.com/loentar/ngrest.git
```

## Build

```
mkdir -p build
cd build
cmake -DCMAKE_BUILD_TYPE=DEBUG -DWITH_EXAMPLES=1 ../ngrest
make
```

The `-DCMAKE_BUILD_TYPE=DEBUG` flag is to build debug version. Omit this flag to build release version.

The `-DWITH_EXAMPLES=1` flag is to build examples.

## Start ngrest server

```
cd deploy/bin
./ngrestserver
```

Open ngrest services tester in web browser: http://localhost:9098/ngrest/services .
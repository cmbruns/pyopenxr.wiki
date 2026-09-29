I lost my old notes. This is a sketch trying to reconstruct them.

Python 3.14 is the first version to ship the android.py build script with the python source code.

I started working on this by September 21, 2025, using a pre-release of Python 3.14

A good approach for the future might be to start with prebuilt python for android. https://www.python.org/downloads/android/
But we still need the cross-compiling infrastructure to build the other things we need.

In addition to cross compiling python itself for android, pyopenxr requires cross compiling some python module dependencies
  * libffi
  * openssl
  * numpy

`android_env.sh` I use the following shell script to set up the android cross compiling environment. NOTE I should probably not use the redundant NDK folder and take everything from the android-sdk folder instead, which has an ndk subfolder in it.
```bash
export API=24
export NDK=$HOME/android/android-ndk-r27d
export ANDROID_NDK_HOME=$NDK
export TOOLCHAIN=$NDK/toolchains/llvm/prebuilt/linux-x86_64
export NDK_BIN=$TOOLCHAIN/bin
export PATH=$TOOLCHAIN/bin:$PATH
export TARGET=aarch64-linux-android
export PREFIX=$HOME/android/cpython/cross-build/${TARGET}/prefix
export CPPFLAGS="-I$PREFIX/include"
export LDFLAGS="-L$PREFIX/lib"
export JAVA_HOME=/usr/lib/jvm/default-java
export ANDROID_HOME=$HOME/android/android-sdk/
export CC=${TOOLCHAIN}/bin/${TARGET}${API}-clang
export CXX=${TOOLCHAIN}/bin/${TARGET}${API}-clang++
export AR=${TOOLCHAIN}/bin/llvm-ar
export RANLIB=${TOOLCHAIN}/bin/llvm-ranlib
export PYTHON=$HOME/android/cpython/cross-build/build/python
```

Use CMake to build OpenXRSDKSource in and android-only build folder

set cmake variables `ANDROID_ABI=arm64-v8a` and `ANDROID_PLATFORM=android-21` BEFORE loading the toolchain file

```
cd ~/git/OpenXR-SDK-Source/build_android
make
sudo make install
cd src/api_layers
make
sudo make install
```

```bash
# Set up cross build environment
cd ~/android
source android_env.sh

# Remove previous pyopenxr installation
cd $PREFIX/lib/python3.14/site-packages
rm -rf xr
rm -rf pyopenxr*-info
cd ../..
ls *.zip
rm python314.zip

# Build and install pyopenxr
cd ~/git/pyopenxr
$PYTHON -m build --wheel
$PYTHON -m pip install dist/pyopenxr-<version>-py3-none-any.whl --target $PREFIX/lib/python3.14/site-packages --no-deps --ignore-installed --upgrade

# Create a new python zip file
cd $PREFIX/lib
cd python3.14/site-packages
find . -name '*.pyc' -delete
find . -name '*.dll' -delete
cd ..
zip -r ../python314.zip ./*
cd ..
ls -lrt
```

After a new build, transfer the following files to the android app project:
 * lib
    * libc++_shared.so
    * libff.so
    * libpython3.14.so
    * python314.zip, which includes the whole python install tree, including:
        * site-packages/xr, numpy, OpenGL (even though another unpacked version of xr is in the app project, for live editing)
 * include
    * openxr
    * python3.14
 * api_layers

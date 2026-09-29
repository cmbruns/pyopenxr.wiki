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

After a new build, transfer the following files to the android app project:
* libc++_shared.so
* libff.so
* libpython3.14.so
* python314.zip
    * the whole python install tree, including:
    * site-packages/xr, numpy, OpenGL
    * even though an unpacked version of xr is in the app project, for live editing.

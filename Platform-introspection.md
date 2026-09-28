PyOpenXR needs to figure out which platform binary modules to load. These functions might help:


| Property  \\ Platform         | Ubuntu 22 x86_64   | Windows 10 | Quest 3 | RaspiOS |
| ----------------------------- | ------------------ | ---------- | ------- | ------- |
| `platform.system()`           | Linux              | Windows    | Android | Linux   |
| `platform.machine()`          | x86_64             | AMD64      | aarch64 | aarch64 |
| `platform.architecture()`     | ('64bit', 'ELF') | ('64bit', 'WindowsPE') | ('64bit', '') | ('64bit', 'ELF') |
| `platform.release()`          | 6.8.0-138-generic  | 10         | 14      | 6.18.50+rpt-rpi-v8 |
| `platform.uname['system']`    | Linux              | Windows    | Android | Linux |
| `platform.uname['release']`   | 6.8.0-138-generic  | 10         | 14      | 6.18.50+rpt-rpi-v8 |
| `platform.uname['machine']`   | x86_64             | AMD64      | aarch64 | aarch64 |
| `platform.uname['processor']` | x86_64             |            |         |         |
| `sys.platform`                | linux              | win32      | android | linux   |
| `sys.byteorder`               | little             | little     | little  | little  |
| `sys.maxsize`                 | 0x7FFFFFFFFFFFFFFF | 0x7FFFFFFFFFFFFFFF | 0x7FFFFFFFFFFFFFFF | 0x7FFFFFFFFFFFFFFF |
| `os.environ`                  | SNAP_ARCH=amd64    | OS=Windows_NT<br>PROCESSOR_ARCHITECTURE=AMD64 | ANDROID_ROOT=/system<br>ANDROID_DATA=/data<br>BOOTCLASSPATH=/apex/... |         |
| `struct.calcsize('P')`        | 8                  | 8           | 8      | 8       |

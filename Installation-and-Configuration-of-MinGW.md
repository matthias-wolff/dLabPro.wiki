This page describes how to install and configure MinGW for dLabPro.
Please follow the step:

1. Download and run `mingw-get-setup.exe` from [mingw.org](http://mingw.org)
2. Enter your preferd installation directory in the first dialog and continue.
3. In Installation Manager mark the following packages for installation:
  - `mingw32-base`
  - `mingw32-gcc-g++`
  - `msys-base`
4. On the left side switch to `All Packages` and mark the following packages for installation:
  - `mingw32-pthreads-w32` with Class `dev`
5. Install MinGW by Menu > `Installation` > `Apply Changes`
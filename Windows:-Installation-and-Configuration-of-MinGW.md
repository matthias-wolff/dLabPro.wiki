_These instructions apply to Windows users only!_

Install and configure MinGW for dLabPro as follows:

1. Download and run `mingw-get-setup.exe` from [mingw.org](http://mingw.org)
2. Enter your preferred installation directory in the first dialog and continue.
3. In Installation Manager mark the following packages for installation:
  - `mingw32-base`
  - `mingw32-gcc-g++`
  - `msys-base`
4. On the left side switch to `All Packages` and mark the following packages for installation:
  - `mingw32-pthreads-w32` (Class `dev`)
5. Install MinGW by `Menu` > `Installation` > `Apply Changes`
# How to build sh3redux

#### Developers' Note: It is **STRONGLY** recommended that you use GCC 6.2.x+ -w64 or clang 3.8.x+. Using an older version is unsupported and may not work. It is also recommended that you use a compiler that supports 64-bit executables, thought 32-bit should be fine. 

Firstly, you must gather the required dependencies to build SILENT HILL 3: Redux. These are

1. SDL2
2. GLEW
3. FTGL and Freetype
4. zlib

These can either be installed in a default location (Linux and cmake) or copied to the local directory (Windows and Code::Blocks). If installed locally, they must be put into /lib/i686 and /lib/x86_64. The .gitignore will insure they are not pushed to the repository. This goes for the /include/ directories as well.

The dlls for these libraries must then be copied into the appropriate /bin/ folder. 

#### Developers' Note: Currently, compiling the i686 version of sh3redux requires that you copy a few dlls from the GCC installation to the /bin/ directory. The cause of this is currently unknown, and happens while using mingw-w64 with the -m32 flag. 
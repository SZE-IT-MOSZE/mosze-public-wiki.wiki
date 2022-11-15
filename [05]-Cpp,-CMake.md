# C++ segédanyagok

## Fejlesztés Windows alatt - Visual Studio toolchain
Windows alatt egyre hasonlóbb a programok fejlesztése, mint POSIX/Linux rendszerek alatt. A Visual Studio kiegészítő fejlesztőeszközei elérhetőek a következő programok segítségével (a példában :
- Command Prompt: "Developer Command Prompt for VS 2022"
- Powershell: "Developer Powershell for VS 2022"

A szintaxis innentől kezdve nagyon hasonló a POSIX és Linux kompatibilis szoftverekkel.

## CMake segédanyagok

### Visual Studio - CMake

* CMake GUI: https://cmake.org/download/
* CMake telepítése csomagkezelővel (Chocolatey): https://community.chocolatey.org/packages/cmake
* CMake projekt importálása Visual Studio-ba: https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-170
* Visual Studio Solution (*.sln) és projekt (*.vcxproj) generálása: https://discourse.cmake.org/t/how-to-use-cmake-to-generate-visual-studio-sln-and-vcxproj/5878
* Windows alatt futtatás és generálás GUI segítségével: https://cmake.org/runningcmake/

#### CMake segítségével Visual Studio Solution generálása

Hozzunk létre egy mappát (pl. build, vagy sln), ahova szeretnénk a kimenetet elkészíteni.

A CMake-nek a következő parancsot szükséges kiadni (A 17 tetszőleges Visual Studio Verzióval helyettesíthető):
```
cmake .. -G "Visual Studio 17 2022"
```

Parancssor helyett használható a CMake GUI is, amiből a CMake összes funkcionalitása elérhető.
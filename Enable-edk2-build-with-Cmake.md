### CMake resources:
* [CMake official help](https://cmake.org/cmake/help/latest/)
* [An Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/)
* [Youtube: CMake Tutorial](https://www.youtube.com/watch?v=nlKcXPUJGwA&list=PLalVdRk2RC6o5GHu618ARWh0VO0bFlif4&index=1)
* [Youtube: How to CMake Good](https://www.youtube.com/watch?v=_yFPO1ofyF0&list=PLK6MXr8gasrGmIiSuVQXpfFuE1uPT615s)
* [Youtube: CppCon 2019: Craig Scott "Deep CMake for Library Authors"](https://www.youtube.com/watch?v=m0DwB4OvDXk). [Slides Link](https://github.com/CppCon/CppCon2019/blob/master/Presentations/deep_cmake_for_library_authors/deep_cmake_for_library_authors__craig_scott__cppcon_2019.pdf).
* [Youtube: CppCon 2017: Mathieu Ropert “Using Modern CMake Patterns to Enforce a Good Modular Design”](https://www.youtube.com/watch?v=eC9-iRN2b04). [Slides Link](https://github.com/CppCon/CppCon2017/blob/master/Tutorials/Using%20Modern%20CMake%20Patterns%20to%20Enforce%20a%20Good%20Modular%20Design/Using%20Modern%20CMake%20Patterns%20to%20Enforce%20a%20Good%20Modular%20Design%20-%20Mathieu%20Ropert%20-%20CppCon%202017.pdf).
* How to make CMake targeting multiple platforms in a single build: https://stackoverflow.com/questions/25365513/how-to-make-cmake-targeting-multiple-platforms-in-a-single-build
* BoF: Multibuild for Zephyr RTOS: https://www.youtube.com/watch?v=ZZJ-r94MUnI

### Enable cmake (https://cmake.org/) for edk2 build
* Build tool to convert legacy INF/DEC/DSC to cmake CMakeLists.txt
* Enabling branch: https://github.com/shijunjing/edk2/tree/cmake

### working notes
* 20201005: Add CMakeLists.txt and test cmake build for PeiPcdLib
```
~/wksp_efi/edk2-fork2/cmakebuild$ git diff master --name-only
CMakeLists.txt
MdePkg/Library/PeiPcdLib/CMakeLists.txt
```
```
~/wksp_efi/edk2-fork2$ git checkout cmake
~/wksp_efi/edk2-fork2$ mkdir cmakebuild && cd cmakebuild
~/wksp_efi/edk2-fork2/cmakebuild$ cmake .. -DCMAKE_VERBOSE_MAKEFILE=ON -G "Unix Makefiles"
~/wksp_efi/edk2-fork2/cmakebuild$ cmake --build .
~/wksp_efi/edk2-fork2/cmakebuild$ make
~/wksp_efi/edk2-fork2/cmakebuild$ rm * -r -f
~/wksp_efi/edk2-fork2/cmakebuild$ cmake .. -DCMAKE_VERBOSE_MAKEFILE=ON -G "Ninja"
~/wksp_efi/edk2-fork2/cmakebuild$ ninja -v
C:\Project\edk2git\edk2-fork\cmakebuild> cmake .. -DCMAKE_VERBOSE_MAKEFILE=ON -G "Visual Studio 14"
C:\Project\edk2git\edk2-fork\cmakebuild> cmake --build .
```

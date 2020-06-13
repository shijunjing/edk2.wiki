## Tutorial link: 
[https://clang.llvm.org/docs/LibASTMatchersTutorial.html](https://clang.llvm.org/docs/LibASTMatchersTutorial.html)

### Step0: (note: build "MinSizeRel" type instead, turn on ccache)
```
jshi19@ub2-uefi-b01:~/llvm/llvm-project$ mkdir LibASTMatchersTutorial/ && cd LibASTMatchersTutorial/
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ cmake -G Ninja ../llvm -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra" -DCMAKE_BUILD_TYPE="MinSizeRel" -DLLVM_TARGETS_TO_BUILD="X86" -DCMAKE_INSTALL_PREFIX=../minsizerelinstall/ -DLLVM_ENABLE_Z3_SOLVER=OFF -DLLVM_CCACHE_BUILD=ON
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ ninja
```

```
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ ninja check
... ...
... ...
********************
********************
Failed Tests (3):
  Clang :: Tooling/clang-check-offload.cpp
  lit :: googletest-timeout.py
  lit :: shtest-timeout.py
Testing Time: 569.85s
  Unsupported      : 17095
  Passed           : 41058
  Expectedly Failed:    86
  Failed           :     3
FAILED: CMakeFiles/check-all
cd /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial && /usr/bin/python3.6 /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/./bin/llvm-lit -sv --param USE_Z3_SOLVER=0 /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/tools/clang/tools/extra/test /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/tools/clang/tools/extra/clangd/test/../unittests /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/tools/clang/tools/extra/clangd/test /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/tools/clang/test /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/utils/lit /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/test
ninja: build stopped: subcommand failed.

jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ ninja clang-test
... ...
... ...
********************
********************
Failed Tests (1):
  Clang :: Tooling/clang-check-offload.cpp


Testing Time: 324.44s
  Unsupported      :   489
  Passed           : 18172
  Expectedly Failed:    22
  Failed           :     1
FAILED: tools/clang/test/CMakeFiles/check-clang
cd /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/tools/clang/test && /usr/bin/python3.6 /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/./bin/llvm-lit -sv --param USE_Z3_SOLVER=0 /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/tools/clang/test
ninja: build stopped: subcommand failed.

jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ ninja install
... ...
-- Up-to-date: /home/jshi19/llvm/llvm-project/releaseinstall/lib/cmake/llvm/./UseLibtool.cmake
-- Up-to-date: /home/jshi19/llvm/llvm-project/releaseinstall/lib/cmake/llvm/./FindGRPC.cmake
-- Up-to-date: /home/jshi19/llvm/llvm-project/releaseinstall/lib/cmake/llvm/./HandleLLVMOptions.cmake
-- Up-to-date: /home/jshi19/llvm/llvm-project/releaseinstall/lib/cmake/llvm/./CheckCompilerVersion.cmake

```

### Meet the ld link cannot find the libstdc++ issue after configure CMAKE_CXX_COMPILER (optional, even waste time...)
```
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ ccmake ../llvm/
```
![](https://github.com/shijunjing/WikiDoc/blob/master/LLVM_tutorial/CMAKE_CXX_COMPILER_1.jpg)
```
     Change Dir: /home/jshi19/llvm/llvm-project/LibASTMatchersTutorial/CMakeFiles/CMakeTmp

     Run Build Command(s):/usr/bin/ninja cmTC_13757 && [1/2] Building CXX object
 CMakeFiles/cmTC_13757.dir/testCXXCompiler.cxx.o
     [2/2] Linking CXX executable cmTC_13757
     FAILED: cmTC_13757
     : && /home/jshi19/llvm/llvm-project/releaseinstall/bin/clang++
 CMakeFiles/cmTC_13757.dir/testCXXCompiler.cxx.o  -o cmTC_13757   && :
     /usr/bin/ld: cannot find -lstdc++
     clang-11: error: linker command failed with exit code 1 (use -v to see invocation)
     ninja: build stopped: subcommand failed.
```

Solve above issue by creating the soft link for libstdc++.so as below. Details see: [https://ubuntuforums.org/archive/index.php/t-15120.html](https://ubuntuforums.org/archive/index.php/t-15120.html)
```
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ sudo ln -s /usr/lib32/libstdc++.so.6 /usr/lib32/libstdc++.so
```

### Step 1: Create a ClangTool
```
jshi19@ub2-uefi-b01:~/llvm/llvm-project$ mkdir clang-tools-extra/loop-convert
jshi19@ub2-uefi-b01:~/llvm/llvm-project$ echo 'add_subdirectory(loop-convert)' >> clang-tools-extra/CMakeLists.txt
jshi19@ub2-uefi-b01:~/llvm/llvm-project$ vim clang-tools-extra/loop-convert/CMakeLists.txt
... ...

jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ cmake -G Ninja ../llvm -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra" -DCMAKE_BUILD_TYPE="MinSizeRel" -DLLVM_TARGETS_TO_BUILD="X86" -DCMAKE_INSTALL_PREFIX=../minsizerelinstall/ -DLLVM_ENABLE_Z3_SOLVER=OFF -DLLVM_CCACHE_BUILD=ON
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ ninja
```
Also test in windows VM w10-uefi-b01
```
C:\steven\LLVM\llvm-project\_build_debug>cmake ..\llvm -G "Visual Studio 15 2017" -A x64 -DCMAKE_VERBOSE_MAKEFILE=ON  -DCMAKE_BUILD_TYPE="Debug" -DLLVM_ENABLE_ASSERTIONS=ON -Thost=x64 -DLLVM_ENABLE_PROJECTS=clang;clang-tools-extra  -DCMAKE_INSTALL_PREFIX=C:\steven\LLVM\llvm-project\_install_debug -DLLVM_ENABLE_Z3_SOLVER=OFF -DLLVM_TARGETS_TO_BUILD="X86"
```
### Tutorial link: 
[https://clang.llvm.org/docs/LibASTMatchersTutorial.html](https://clang.llvm.org/docs/LibASTMatchersTutorial.html)

```
jshi19@ub2-uefi-b01:~/llvm/llvm-project$ mkdir LibASTMatchersTutorial/ && cd LibASTMatchersTutorial/
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ cmake -G Ninja ../llvm -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra" -DLLVM_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE="Release" -DLLVM_TARGETS_TO_BUILD="X86" -DCMAKE_INSTALL_PREFIX=../releaseinstall/
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ ninja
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

```

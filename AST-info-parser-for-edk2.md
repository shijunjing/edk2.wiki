Edk2 AST parser based on Clang LibTooling and LibASTMatchers [https://github.com/shijunjing/edk2/wiki/Try-tutorial-for-building-tools-using-LibTooling-and-LibASTMatchers](https://github.com/shijunjing/edk2/wiki/Try-tutorial-for-building-tools-using-LibTooling-and-LibASTMatchers)

```
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ git status
On branch edk2-metrics

jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ cmake -G Ninja ../llvm -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra" -DCMAKE_BUILD_TYPE="MinSizeRel" -DLLVM_TARGETS_TO_BUILD="X86" -DCMAKE_INSTALL_PREFIX=../minsizerelinstall/ -DLLVM_ENABLE_Z3_SOLVER=OFF -DLLVM_CCACHE_BUILD=ON
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ ninja edk2-ast-parser
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ bin/edk2-ast-parser ~/llvm/wrongcode/loop-convert/simple-loops.cc
Error while trying to load a compilation database:
Could not auto-detect compilation database for file "/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc"
No compilation database found in /home/jshi19/llvm/wrongcode/loop-convert or any parent directory
fixed-compilation-database: Error while opening fixed database: No such file or directory
json-compilation-database: Error while opening JSON database: No such file or directory
Running without flags.
Potential array-based loop discovered.
```


